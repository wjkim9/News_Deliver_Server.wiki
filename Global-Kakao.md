# Global Kakao

**📌 기술 스택 - Kakao OAuth2 & API Integration**

## ✅ 사용 이유
- **카카오톡 메시지 전송**: 뉴스 배달 서비스의 핵심 기능인 카카오톡으로 맞춤형 뉴스 전송
- **단일 소셜 로그인**: 서비스 특성상 카카오톡 발송이 필수이므로 카카오 로그인만 지원
- **OAuth2 표준 준수**: 안전하고 표준화된 인증 방식으로 사용자 정보 보호
- **토큰 관리 최적화**: 리프레시 토큰을 통한 장기간 API 호출 권한 유지
- **사용자 편의성**: 별도 회원가입 없이 카카오 계정으로 간편 로그인

## 🔁 대안 기술
- **네이버/구글 소셜 로그인**: 메시지 전송 기능 없어 서비스 목적에 부적합
- **SMS/이메일 발송**: 카카오톡 대비 도달률과 사용자 경험 떨어짐  
- **자체 회원가입**: 사용자 진입 장벽 높아지고 개발 복잡도 증가
- **Firebase Auth**: 카카오 API 연동을 위해서는 결국 OAuth2 필요

## 📈 장점 및 단점

| 구분 | 내용 |
|------|------|
| ✅ **장점** | • 카카오톡 API와 완벽한 연동으로 메시지 전송 가능<br>• Spring Security OAuth2와 표준 호환<br>• 높은 사용자 가입률 (카카오 계정 보급률 90%+)<br>• 리프레시 토큰으로 장기간 서비스 이용 가능 |
| ⚠️ **단점** | • 카카오 서비스 의존성 (정책 변경 위험)<br>• 다른 소셜 로그인 배제로 사용자 선택권 제한<br>• 카카오 API 호출 제한 및 비용 발생 가능성<br>• 토큰 관리 복잡성 (이중 토큰 구조) |

## 🔧 사용 방식 및 로직 구조

### OAuth2 인증 플로우
```
1. 사용자 → 카카오 로그인 버튼 클릭
2. 카카오 → 인증 서버로 리다이렉트
3. 사용자 → 카카오 계정으로 로그인
4. 카카오 → Authorization Code 발급
5. 서버 → Code로 Access Token + Refresh Token 획득
6. 서버 → 카카오 사용자 정보 조회
7. 서버 → DB에 사용자 정보 저장
8. 서버 → 자체 JWT 토큰 발급
9. 클라이언트 → JWT로 서비스 이용
```

### 이중 토큰 구조
```java
// 카카오 토큰 (외부 API 호출용)
Auth Entity {
    String kakaoRefreshToken; // 카카오 API 호출을 위한 토큰
    User user;                 // 연관된 사용자
}

// 서비스 자체 토큰 (내부 인증용)  
Redis {
    "access_token:{kakaoId}": "our_jwt_access_token",   // 16분
    "refresh_token:{kakaoId}": "our_jwt_refresh_token"  // 24시간
}
```

### 주요 컴포넌트

#### 1. OAuth2LoginSuccessHandler
```java
@Override
public void onAuthenticationSuccess(HttpServletRequest request,
                                  HttpServletResponse response, 
                                  Authentication authentication) {
    // 1. 카카오 사용자 정보 추출
    String kakaoId = oauth2User.getAttribute("id").toString();
    
    // 2. 카카오 리프레시 토큰 추출 및 저장
    String kakaoRefreshToken = extractKakaoRefreshToken(authentication);
    
    // 3. 사용자 정보 DB 저장 (신규/기존 구분)
    User user = findOrCreateUser(kakaoId);
    saveKakaoRefreshToken(user, kakaoRefreshToken);
    
    // 4. 자체 JWT 토큰 발급 및 Redis 저장
    String accessToken = jwtTokenProvider.generateAccessToken(kakaoId);
    String refreshToken = jwtTokenProvider.generateRefreshToken(kakaoId);
    
    // 5. 프론트엔드로 리다이렉트
    response.sendRedirect(createRedirectUrl(accessToken, refreshToken, user));
}
```

#### 2. KakaoTokenProvider
```java
public String getAccessToken(String kakaoId) {
    // 1. 사용자 조회
    User user = userRepository.findByKakaoId(kakaoId)
        .orElseThrow(() -> new AuthException(ErrorCode.USER_NOT_FOUND));
    
    // 2. Auth 정보 조회
    Auth auth = authRepository.findByUser(user)
        .orElseThrow(() -> new AuthException(ErrorCode.KAKAO_TOKEN_INVALID));
    
    // 3. 리프레시 토큰으로 액세스 토큰 발급
    return refreshAccessToken(auth.getKakaoRefreshToken());
}

public String refreshAccessToken(String refreshToken) {
    // 카카오 API 호출로 새 액세스 토큰 발급
    HttpHeaders headers = new HttpHeaders();
    headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);
    
    MultiValueMap<String, String> params = new LinkedMultiValueMap<>();
    params.add("grant_type", "refresh_token");
    params.add("client_id", kakaoClientId);
    params.add("client_secret", kakaoClientSecret);
    params.add("refresh_token", refreshToken);
    
    // REST API 호출 및 응답 처리
}
```

### 데이터베이스 구조
```sql
-- 사용자 기본 정보
CREATE TABLE user (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    kakao_id VARCHAR(255) UNIQUE NOT NULL,
    join_date DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 카카오 인증 정보
CREATE TABLE auth (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    kakao_refresh_key VARCHAR(255),
    user_key BIGINT,
    FOREIGN KEY (user_key) REFERENCES user(id)
);
```

### Spring Security 설정
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .oauth2Login(oauth2 -> oauth2
                .userInfoEndpoint(userInfo -> userInfo
                    .userService(customOAuth2UserService))
                .successHandler(oAuth2LoginSuccessHandler))
            .addFilterBefore(jwtAuthenticationFilter, 
                           UsernamePasswordAuthenticationFilter.class)
            .build();
    }
}
```

## 🛠 개선 사항 또는 한계점

### 현재 구조의 장점
- **서비스 특화**: 카카오톡 메시지 전송에 최적화된 인증 시스템
- **토큰 이중화**: 카카오 토큰과 자체 JWT의 분리로 보안성 향상
- **자동 갱신**: 리프레시 토큰을 통한 seamless한 토큰 관리
- **확장성**: 추후 카카오페이, 카카오맵 등 다른 카카오 API 쉽게 연동 가능

### 현재 한계점
- **단일 제공자 의존**: 카카오 서비스 장애 시 전체 서비스 영향
- **정책 변경 위험**: 카카오 API 정책 변경에 민감
- **토큰 관리 복잡성**: 카카오 토큰 + JWT 토큰의 이중 관리
- **사용자 제한**: 카카오 계정이 없는 사용자 서비스 이용 불가

### 향후 개선 방향
- **토큰 갱신 자동화**: 스케줄러를 통한 만료 예정 토큰 사전 갱신
- **에러 핸들링 강화**: 카카오 API 오류에 대한 세분화된 대응 로직
- **모니터링 추가**: 
  - 카카오 API 호출 성공률 추적
  - 토큰 갱신 실패율 모니터링
  - 일일 API 호출량 추적
- **백업 전략**: 카카오 서비스 장애 시 대체 알림 수단 (이메일, SMS) 준비

### 보안 강화 방안
```java
// 토큰 암호화 저장
public void saveKakaoRefreshToken(User user, String refreshToken) {
    String encryptedToken = encryptionService.encrypt(refreshToken);
    auth.updateKakaoRefreshToken(encryptedToken);
}

// API 호출 제한
@RateLimiter(name = "kakao-api", fallbackMethod = "fallbackGetAccessToken")
public String getAccessToken(String kakaoId) {
    // 카카오 API 호출 로직
}
```

### 성능 최적화
```java
// 토큰 캐싱 (Redis)
@Cacheable(value = "kakao-tokens", key = "#kakaoId")
public String getCachedAccessToken(String kakaoId) {
    return getAccessToken(kakaoId);
}

// 배치 토큰 갱신
@Scheduled(cron = "0 0 */6 * * *") // 6시간마다
public void refreshExpiredTokens() {
    // 만료 예정 토큰들 일괄 갱신
}
```

### 메시지 전송 연동 예시
```java
@Service
public class KakaoMessageService {
    public void sendCustomNews(String kakaoId, List<News> newsList) {
        String accessToken = kakaoTokenProvider.getAccessToken(kakaoId);
        
        // 카카오톡 메시지 템플릿 구성
        KakaoMessageTemplate template = createNewsTemplate(newsList);
        
        // 카카오 API 호출
        sendMessage(accessToken, template);
    }
}
```