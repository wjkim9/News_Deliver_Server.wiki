# **🗃️Global Redis**

**개요**

Global Redis 시스템은 **멋쟁이 뉴스 배달부** 서비스의 핵심 인프라로, JWT 토큰 저장소와 캐시 데이터 관리를 담당합니다. 이중화된 Redis 인스턴스를 통해 데이터 안정성과 서비스 연속성을 보장하며, 고성능 토큰 관리 시스템을 제공합니다.

본 시스템은 **이중화 저장소**, **자동 Failover**, **토큰 생명주기 관리**를 핵심으로 합니다.

## **📂시스템 구조**

```
📁 Global/Redis
├── RedisService.java
└── Config/
    └── RedisConfig.java

📁 Docker Infrastructure  
├── redis-session1/ (Primary)
│   ├── redis-session1.conf
│   └── data volume
├── redis-session2/ (Backup)
│   ├── redis-session2.conf
│   └── data volume
└── redis-cache/
    └── cache data volume
```

**구성 요소별 책임 설명**
- **RedisService**: JWT 토큰의 이중화 저장/조회 및 Failover 처리
- **RedisConfig**: 다중 Redis 인스턴스 설정 및 연결 관리
- **redis-session1**: Primary JWT 토큰 저장소 (포트: 6380)
- **redis-session2**: Backup JWT 토큰 저장소 (포트: 6381)
- **redis-cache**: 일반 캐시 데이터 저장소 (포트: 6379)

## **역할 및 책임 (Responsibility)**

| **기능** | **설명** |
|----------|----------|
| JWT 토큰 이중화 저장 | Primary + Backup Redis에 토큰을 동시 저장하여 데이터 안정성 확보 |
| 자동 Failover | Primary Redis 장애 시 Backup Redis로 자동 전환하여 서비스 연속성 보장 |
| 토큰 생명주기 관리 | 액세스 토큰(16분), 리프레시 토큰(24시간) 자동 만료 처리 |
| 로그아웃 토큰 무효화 | 사용자 로그아웃 시 모든 Redis 인스턴스에서 토큰 완전 삭제 |
| 캐시 데이터 관리 | 일반적인 애플리케이션 캐시 데이터 저장 및 관리 |

## **기능 설명**

### **1. 이중화된 JWT 토큰 저장**

JWT 토큰을 Primary와 Backup Redis 모두에 저장하여 데이터 안정성을 확보합니다.

#### **토큰 저장 과정**
```java
// 액세스 토큰 저장
saveAccessToken(kakaoId, accessToken)
→ Primary Redis: "access_token:{kakaoId}" = token (16분 TTL)
→ Backup Redis: "access_token:{kakaoId}" = token (16분 TTL)

// 리프레시 토큰 저장  
saveRefreshToken(kakaoId, refreshToken)
→ Primary Redis: "refresh_token:{kakaoId}" = token (24시간 TTL)
→ Backup Redis: "refresh_token:{kakaoId}" = token (24시간 TTL)
```

**주요 특징**
- **동시 저장**: Primary 실패 시에도 Backup에는 저장되어 서비스 연속성 유지
- **자동 만료**: TTL 설정으로 토큰 생명주기 자동 관리
- **예외 처리**: 한쪽 Redis 실패가 전체 작업을 중단시키지 않음

### **2. 자동 Failover 토큰 조회**

Primary Redis 장애 시 자동으로 Backup Redis에서 토큰을 조회합니다.

#### **Failover 조회 과정**
```java
getAccessToken(kakaoId):
1. Primary Redis에서 토큰 조회 시도
   ├─ 성공 → 토큰 반환
   └─ 실패 → Backup Redis 조회
2. Backup Redis에서 토큰 조회 시도
   ├─ 성공 → 토큰 반환 (경고 로그 기록)
   └─ 실패 → null 반환
```

**Failover 장점**
- **무중단 서비스**: Redis 인스턴스 장애 시에도 서비스 중단 없음
- **투명한 복구**: 클라이언트는 장애를 인지하지 못함
- **모니터링**: 장애 상황을 로그로 추적 가능

### **3. Redis 인스턴스 구성**

#### **Primary Redis (redis-session1)**
```yaml
# 포트: 6380
# 용도: JWT 토큰 주 저장소
# 설정: 128MB 메모리, AOF 영속성, LRU 정책
maxmemory: 128mb
maxmemory-policy: allkeys-lru
appendonly: yes
appendfsync: everysec
```

#### **Backup Redis (redis-session2)**
```yaml
# 포트: 6381  
# 용도: JWT 토큰 백업 저장소
# 설정: Primary와 동일한 구성
maxmemory: 128mb
maxmemory-policy: allkeys-lru
appendonly: yes
appendfsync: everysec
```

#### **Cache Redis (redis-cache)**
```yaml
# 포트: 6379
# 용도: 일반 캐시 데이터 저장
# 설정: 표준 Redis 캐시 구성
```

### **4. Spring Boot 연동 설정**

#### **다중 Redis 연결 구성**
```java
@Configuration
public class RedisConfig {
    
    // Primary Redis 연결
    @Bean(name = "redisSession1ConnectionFactory")
    @Primary
    public RedisConnectionFactory redisSession1ConnectionFactory()
    
    // Backup Redis 연결
    @Bean(name = "redisSession2ConnectionFactory")
    public RedisConnectionFactory redisSession2ConnectionFactory()
    
    // Primary Redis Template
    @Bean(name = "redisSession1Template")
    @Primary
    public RedisTemplate<String, Object> redisSession1Template()
    
    // Backup Redis Template
    @Bean(name = "redisSession2Template")
    public RedisTemplate<String, Object> redisSession2Template()
}
```

**연결 특징**
- **Lettuce 커넥션**: 비동기 논블로킹 Redis 클라이언트 사용
- **String Serializer**: 키와 값 모두 문자열로 직렬화
- **Bean 분리**: 각 Redis 인스턴스별로 독립적인 템플릿 제공

### **5. 토큰 생명주기 관리**

#### **토큰 만료 시간**
```java
// JwtConfig에서 설정된 만료 시간 사용
액세스 토큰: 16분 (960초)
리프레시 토큰: 24시간 (86400초)
```

#### **자동 만료 처리**
```java
// Redis TTL을 활용한 자동 만료
redisTemplate.opsForValue().set(key, token, ttl, TimeUnit.SECONDS);
→ TTL 만료 시 Redis에서 자동 삭제
→ 별도의 정리 작업 불필요
```

### **6. 로그아웃 시 토큰 무효화**

사용자 로그아웃 시 모든 Redis 인스턴스에서 토큰을 완전 삭제합니다.

#### **토큰 삭제 과정**
```java
deleteTokens(kakaoId):
1. Primary Redis에서 액세스/리프레시 토큰 삭제
2. Backup Redis에서 액세스/리프레시 토큰 삭제
3. 삭제 결과 로깅
```

**보안 특징**
- **완전 삭제**: 양쪽 Redis에서 모두 제거
- **즉시 무효화**: 로그아웃 즉시 토큰 사용 불가
- **세션 종료**: 클라이언트 측 토큰도 함께 제거

### **7. 모니터링 및 로깅**

#### **상세 로깅**
```java
// 성공 시
log.debug("Primary Redis에서 Access Token 조회 성공: kakaoId={}", kakaoId);

// Failover 시  
log.warn("Backup Redis에서 Access Token 조회 성공 (Primary 없음): kakaoId={}", kakaoId);

// 실패 시
log.error("Access Token 조회 실패: kakaoId={}, error={}", kakaoId, e.getMessage());
```

**모니터링 포인트**
- **토큰 저장/조회 성공률**
- **Failover 발생 빈도**
- **Redis 인스턴스 상태**
- **응답 시간 추적**

## **인프라 구성**

### **Docker Compose 구성**
```yaml
# Primary Redis
redis-session1:
  image: redis:7.2
  container_name: redis-session1
  ports: ["6380:6379"]
  volumes: 
    - redis-session1-data:/data
    - ./redis/redis-session1.conf:/usr/local/etc/redis/redis.conf

# Backup Redis  
redis-session2:
  image: redis:7.2
  container_name: redis-session2
  ports: ["6381:6379"]
  volumes:
    - redis-session2-data:/data
    - ./redis/redis-session2.conf:/usr/local/etc/redis/redis.conf

# Cache Redis
redis-cache:
  image: redis:7.2
  container_name: redis-cache
  ports: ["6379:6379"]
  volumes:
    - redis-cache-data:/data
```

### **네트워크 구성**
```yaml
networks:
  - backend  # 모든 Redis 인스턴스는 backend 네트워크 공유
```

## **성능 및 안정성**

### **메모리 최적화**
- **제한된 메모리**: JWT 토큰 특성상 128MB로 충분
- **LRU 정책**: 메모리 부족 시 오래된 토큰부터 제거
- **효율적 저장**: 문자열 직렬화로 메모리 사용량 최소화

### **데이터 영속성**
- **AOF 백업**: 매초마다 변경사항 디스크에 기록
- **장애 복구**: Redis 재시작 시 데이터 자동 복구
- **이중화 보장**: 한쪽 Redis 데이터 손실 시 다른 쪽에서 복구

### **고가용성**
- **무중단 서비스**: Primary 장애 시 Backup으로 자동 전환
- **투명한 복구**: 클라이언트는 장애를 인지하지 못함
- **빠른 응답**: 메모리 기반 저장으로 밀리초 단위 응답

## **보안 고려사항**

### **토큰 보안**
- **제한된 생명주기**: 토큰 자동 만료로 보안 리스크 최소화
- **완전 삭제**: 로그아웃 시 모든 토큰 즉시 무효화
- **암호화된 토큰**: JWT 자체의 서명으로 위변조 방지

### **네트워크 보안**
- **내부 네트워크**: Docker 내부 네트워크로 외부 접근 차단
- **포트 격리**: 각 Redis 인스턴스별 독립적인 포트 사용
- **접근 제어**: Spring Security와 연동된 인증된 접근만 허용

## **기타 특징**

- **확장성**: 필요시 추가 Redis 인스턴스 손쉽게 추가 가능
- **유지보수성**: 각 Redis 인스턴스가 독립적으로 관리됨
- **모니터링**: 상세한 로깅으로 운영 상황 실시간 추적
- **성능**: 메모리 기반 저장으로 초고속 토큰 관리