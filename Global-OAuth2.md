# **🔐Global OAuth2**

**개요**

Global OAuth2 시스템은 **멋쟁이 뉴스 배달부** 서비스의 통합 인증 시스템으로, 카카오 소셜 로그인을 통한 사용자 인증과 권한 관리를 담당합니다. Spring Security OAuth2 Client를 기반으로 구축되어 안전하고 일관된 사용자 경험을 제공합니다.

본 시스템은 **카카오 전용 OAuth2**, **토큰 기반 인증**, **자동 사용자 관리**를 핵심으로 합니다.

## **📂시스템 구조**

```
📁 Global/OAuth2
├── CustomOAuth2UserService.java
├── OAuth2LoginSuccessHandler.java
└── OAuth2Config.java (설정)

📁 Security Integration
├── SecurityConfig.java
├── JwtAuthenticationFilter.java
└── Exception/
    └── ErrorCode.java

📁 Related Components
├── JWT/
│   └── JwtTokenProvider.java
├── Redis/
│   └── RedisService.java
└── Auth Domain/
    ├── User.java
    └── Auth.java
```

**구성 요소별 책임 설명**
- **CustomOAuth2UserService**: 카카오 OAuth2 사용자 정보 처리 및 검증
- **OAuth2LoginSuccessHandler**: 로그인 성공 후 토큰 발급 및 사용자 저장
- **SecurityConfig**: Spring Security OAuth2 설정 및 필터 체인 구성
- **ErrorCode**: OAuth2 관련 예외 처리 및 에러 코드 관리

## **역할 및 책임 (Responsibility)**

| **기능** | **설명** |
|----------|----------|
| 카카오 OAuth2 인증 | 카카오 소셜 로그인만을 허용하여 일관된 사용자 경험 제공 |
| 사용자 정보 처리 | 카카오에서 받은 사용자 정보 검증 및 DB 저장 |
| 토큰 발급 관리 | 로그인 성공 시 JWT 토큰 자동 발급 및 Redis 저장 |
| 세션 관리 | 무상태(Stateless) 인증으로 확장 가능한 세션 관리 |
| 보안 강화 | CSRF 방지, CORS 설정, 인증 필터 체인 구성 |

## **기능 설명**

### **1. 카카오 OAuth2 사용자 정보 처리**

카카오에서 제공하는 사용자 정보를 검증하고 Spring Security 인증 객체로 변환합니다.

#### **사용자 정보 로딩 과정**
```java
// CustomOAuth2UserService 처리 플로우
loadUser(OAuth2UserRequest userRequest):
1. 기본 OAuth2UserService로 사용자 정보 획득
2. OAuth2 제공자 검증 (카카오만 허용)
3. 카카오 사용자 정보 로깅 및 검증
4. 카카오 ID 추출
5. Spring Security OAuth2User 객체 생성
6. ROLE_USER 권한 부여
```

**핵심 특징**
- **단일 제공자 지원**: 카카오 OAuth2만 허용하여 보안 강화
- **자동 권한 부여**: 모든 인증된 사용자에게 ROLE_USER 권한 자동 부여
- **상세 로깅**: 디버깅과 모니터링을 위한 상세한 로그 기록

### **2. OAuth2 로그인 성공 처리**

로그인 성공 후 사용자 정보 저장, JWT 토큰 발급, 프론트엔드 리다이렉트를 처리합니다.

#### **로그인 성공 플로우**
```java
// OAuth2LoginSuccessHandler 처리 과정
onAuthenticationSuccess():
1. 카카오 사용자 정보에서 카카오 ID 추출
2. 카카오 리프레시 토큰 추출
3. User 테이블에 사용자 정보 저장 (신규/기존 구분)
4. Auth 테이블에 카카오 리프레시 토큰 저장
5. 서비스 자체 JWT 액세스/리프레시 토큰 생성
6. Redis에 JWT 토큰 저장
7. 토큰 정보와 함께 프론트엔드로 리다이렉트
```

**주요 기능**
- **자동 회원가입**: 신규 사용자 자동 생성 및 DB 저장
- **토큰 이중화**: 카카오 토큰과 서비스 자체 JWT 토큰 병행 관리
- **안전한 리다이렉트**: 토큰 정보를 포함한 프론트엔드 리다이렉트

### **3. Spring Security 통합 설정**

OAuth2와 JWT를 함께 사용하는 하이브리드 인증 시스템을 구성합니다.

#### **Security Filter Chain 구성**
```java
// SecurityConfig 주요 설정
securityFilterChain():
├─ CSRF 비활성화 (JWT 사용으로 인한)
├─ CORS 설정 (프론트엔드 연동)
├─ 세션 무상태 설정 (STATELESS)
├─ OAuth2 로그인 설정
│  ├─ loginPage: "/oauth2/authorization/kakao"
│  ├─ userInfoEndpoint: CustomOAuth2UserService
│  ├─ successHandler: OAuth2LoginSuccessHandler
│  └─ failureHandler: Custom Error Handler
├─ JWT 필터 추가 (JwtAuthenticationFilter)
└─ 예외 처리 설정
```

**보안 설정 특징**
- **하이브리드 인증**: OAuth2 로그인 + JWT 토큰 인증 병행
- **세분화된 접근 제어**: API별 인증 요구사항 개별 설정
- **통합 예외 처리**: 인증 실패 시 일관된 JSON 응답

### **4. API 접근 권한 설정**

다양한 API 엔드포인트별로 세분화된 접근 권한을 설정합니다.

#### **권한 매핑 테이블**
```java
// 접근 권한 설정
공개 API:
├─ /swagger-ui/** (Swagger 문서)
├─ /v3/api-docs/** (OpenAPI 문서)
├─ /api/hotopic (핫토픽 조회)
└─ /oauth2/** (OAuth2 로그인)

인증 불필요 API:
├─ /api/auth/refresh (리프레시 토큰으로 갱신)

인증 필요 API:
├─ /api/auth/logout (로그아웃)
├─ /api/auth/me (사용자 정보)
├─ /api/setting/** (사용자 설정)
├─ /sub/** (서브 서비스)
└─ 기타 모든 API
```

### **5. 토큰 관리 시스템**

OAuth2와 JWT 토큰을 병행 관리하는 이중 토큰 시스템입니다.

#### **토큰 유형별 관리**
```java
// 카카오 토큰 관리
카카오 리프레시 토큰:
├─ 저장 위치: Auth 테이블 (DB)
├─ 용도: 카카오 API 호출용 액세스 토큰 갱신
├─ 생명주기: 카카오 정책에 따름
└─ 관리: KakaoTokenProvider

// 서비스 자체 JWT 토큰 관리  
서비스 JWT 토큰:
├─ 액세스 토큰: 16분 TTL, API 인증용
├─ 리프레시 토큰: 24시간 TTL, 토큰 갱신용
├─ 저장 위치: Redis (이중화)
├─ 암호화: HMAC SHA-256
└─ 관리: JwtTokenProvider + RedisService
```

### **6. 예외 처리 시스템**

OAuth2 관련 모든 예외를 체계적으로 관리합니다.

#### **OAuth2 예외 코드 체계**
```java
// ErrorCode 분류 (AUTH_ERROR_6xx)
사용자 관련 (601~610):
├─ USER_NOT_FOUND: 사용자를 찾을 수 없음
├─ USER_CREATION_FAILED: 사용자 생성 실패
└─ USER_UNAUTHORIZED: 사용자 권한 없음

JWT 토큰 관련 (611~620):
├─ INVALID_TOKEN: 유효하지 않은 토큰
├─ EXPIRED_TOKEN: 만료된 토큰
├─ TOKEN_REFRESH_FAILED: 토큰 갱신 실패
└─ TOKEN_STORAGE_FAILED: 토큰 저장 실패

OAuth2/카카오 관련 (631~640):
├─ KAKAO_LOGIN_FAILED: 카카오 로그인 실패
├─ KAKAO_TOKEN_REFRESH_FAILED: 카카오 토큰 갱신 실패
├─ OAUTH2_PROVIDER_NOT_SUPPORTED: 지원하지 않는 제공자
└─ OAUTH2_PROCESS_FAILED: OAuth2 처리 실패
```

### **7. CORS 및 보안 설정**

프론트엔드와의 안전한 통신을 위한 CORS 및 보안 설정을 제공합니다.

#### **CORS 설정**
```java
// CorsConfiguration 설정
허용 도메인:
├─ http://localhost:3000 (개발용)
├─ https://yourdomain.com (운영용)

허용 메소드:
├─ GET, POST, PUT, DELETE, OPTIONS

허용 헤더:
├─ Authorization (JWT 토큰)
├─ Content-Type
└─ X-Requested-With

기타 설정:
├─ allowCredentials: true (쿠키 허용)
└─ maxAge: 3600 (프리플라이트 캐시)
```

## **인증 플로우**

### **OAuth2 로그인 플로우**
```
1. 사용자 → 프론트엔드에서 카카오 로그인 버튼 클릭
2. 프론트엔드 → /oauth2/authorization/kakao 요청
3. 서버 → 카카오 인증 페이지로 리다이렉트
4. 사용자 → 카카오에서 로그인 및 동의
5. 카카오 → 인증 코드와 함께 서버로 콜백
6. CustomOAuth2UserService → 카카오 사용자 정보 획득
7. OAuth2LoginSuccessHandler → 사용자 저장 및 JWT 토큰 발급
8. 서버 → 토큰 정보와 함께 프론트엔드로 리다이렉트
9. 프론트엔드 → 토큰 저장 및 로그인 완료
```

### **API 요청 인증 플로우**
```
1. 클라이언트 → Authorization 헤더에 JWT 토큰 포함하여 API 요청
2. JwtAuthenticationFilter → 토큰 추출 및 유효성 검증
3. 유효한 토큰인 경우 → SecurityContext에 인증 정보 설정
4. 컨트롤러 → 인증된 사용자 정보로 비즈니스 로직 처리
5. 서버 → API 응답 반환
```

### **토큰 갱신 플로우**
```
1. 클라이언트 → /api/auth/refresh에 리프레시 토큰으로 요청
2. JwtTokenProvider → 리프레시 토큰 유효성 검증
3. RedisService → Redis에서 토큰 존재 여부 확인
4. 유효한 경우 → 새로운 액세스 토큰 발급
5. RedisService → Redis에 새 토큰 저장
6. 서버 → 새로운 토큰 정보 응답
```

## **보안 고려사항**

### **OAuth2 보안**
- **제공자 제한**: 카카오 OAuth2만 허용하여 보안 벡터 최소화
- **상태 검증**: CSRF 공격 방지를 위한 state 파라미터 검증
- **리다이렉트 URI 검증**: 허용된 리다이렉트 URI만 사용

### **토큰 보안**
- **이중 토큰 시스템**: 카카오 토큰과 서비스 JWT 토큰 분리 관리
- **짧은 액세스 토큰**: 16분 TTL로 토큰 탈취 위험 최소화
- **토큰 무효화**: 로그아웃 시 모든 토큰 즉시 무효화

### **통신 보안**
- **HTTPS 강제**: 운영 환경에서 HTTPS 통신 필수
- **CORS 제한**: 허용된 도메인에서만 API 접근 가능
- **헤더 보안**: X-Frame-Options, X-Content-Type-Options 등 보안 헤더 설정

## **모니터링 및 로깅**

### **상세 로깅**
```java
// 로그 레벨별 기록 사항
DEBUG:
├─ OAuth2 제공자 정보
├─ 사용자 정보 상세 내용
└─ 토큰 생성/검증 과정

INFO:
├─ 로그인 성공/실패
├─ 사용자 생성/조회
└─ 토큰 발급/갱신

WARN:
├─ Failover 상황
├─ 비정상적인 요청
└─ 보안 관련 이벤트

ERROR:
├─ OAuth2 처리 실패
├─ 토큰 관련 오류
└─ 예상치 못한 예외
```

### **메트릭 추적**
- **로그인 성공률**: OAuth2 로그인 성공/실패 비율
- **토큰 발급률**: JWT 토큰 생성 성공률
- **API 인증률**: JWT 인증 성공/실패 비율
- **응답 시간**: 각 인증 단계별 처리 시간

## **확장성 및 유지보수**

### **확장 가능성**
- **다중 OAuth2 제공자**: 필요시 구글, 네이버 등 추가 지원 가능
- **권한 체계 확장**: 역할 기반 접근 제어(RBAC) 도입 가능
- **토큰 정책 변경**: 토큰 TTL, 암호화 방식 등 유연한 변경 가능

### **유지보수성**
- **모듈화된 구조**: 각 컴포넌트의 독립적인 수정 가능
- **설정 외부화**: application.yml을 통한 설정 관리
- **테스트 친화적**: Mock을 활용한 단위 테스트 지원

## **기타 특징**

- **무상태 인증**: 서버 세션에 의존하지 않는 확장 가능한 구조
- **자동 회원가입**: 별도 회원가입 절차 없이 소셜 로그인으로 즉시 서비스 이용
- **통합 예외 처리**: GlobalExceptionHandler와 연동된 일관된 에러 응답
- **API 문서 연동**: Swagger와 통합되어 인증이 필요한 API 명확히 표시