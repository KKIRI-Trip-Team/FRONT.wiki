# 사용 라이브러리 역할
## 1. @toss/ky

### 역할: HTTP 클라이언트 라이브러리로 서버와의 API 통신을 담당
### 인증에서의 기능: 쿠키에 저장된 토큰을 자동으로 요청에 포함시켜 전송
### 특징: fetch API를 기반으로 하며, 응답 타입 변환, 타임아웃, 재시도 등의 기능 제공

## 2. React Query (Tanstack Query)

### 역할: 서버 상태 관리 라이브러리로 API 요청과 응답 데이터를 캐싱하고 관리
### 인증에서의 기능: 사용자 정보 요청을 캐싱하고, 토큰 상태에 따른 재요청 관리
### 특징: 로딩/에러 상태 관리, 자동 재요청, 데이터 캐싱 기능 제공

## 3. Zustand

### 역할: 클라이언트 상태 관리 라이브러리
### 인증에서의 기능: 인증 상태(로그인 여부, 사용자 정보)를 저장하고 앱 전체에서 접근 가능하게 함
### 특징: 단순한 API, React와 통합이 쉬움

## 4. Next.js

### 역할: React 기반 프레임워크로 페이지 라우팅과 서버/클라이언트 렌더링 담당
### 인증에서의 기능: API 라우트를 통해 인증 관련 엔드포인트 제공, 보호된 페이지 접근 제어
### 특징: SSR(Server-Side Rendering)과 CSR(Client-Side Rendering) 모두 지원

![image](https://github.com/user-attachments/assets/da614870-9d21-45ef-a238-062f4418bdf3)
```mermaid
sequenceDiagram
    participant User as 사용자
    participant Client as 클라이언트 (Next.js)
    participant State as 상태 관리 (Zustand)
    participant Query as 서버 상태 (React Query)
    participant API as API 클라이언트 (@toss/ky)
    participant Server as 서버
    
    %% 로그인 프로세스
    User->>Client: 로그인 페이지 방문
    Client->>User: 로그인 폼 표시
    User->>Client: 아이디/비밀번호 입력
    Client->>API: login() 함수 호출
    API->>Server: POST /api/auth/login
    Server->>Server: 사용자 검증
    Server->>API: 응답 + Set-Cookie (토큰 포함)
    API->>Client: 응답 데이터 반환
    Client->>Query: queryClient.setQueryData(['user'], data.user)
    Client->>State: setUser(), setAuthenticated(true)
    Client->>User: 로그인 성공 UI 표시
    
    %% 인증 상태 확인
    User->>Client: 인증 필요 페이지 방문
    Client->>Query: useQuery(['user'], fetchUserInfo)
    Query->>API: GET /api/auth/me (쿠키 자동 포함)
    API->>Server: 요청 + 쿠키
    Server->>Server: 토큰 검증
    Server->>API: 사용자 정보 반환
    API->>Query: 사용자 데이터 캐싱
    Query->>State: setUser(), setAuthenticated(true)
    State->>Client: isAuthenticated, user 제공
    Client->>User: 인증된 컨텐츠 표시
    
    %% 토큰 만료 및 갱신
    User->>Client: 페이지 상호작용
    Client->>API: API 요청 (토큰 만료)
    API->>Server: 요청 + 만료된 토큰
    Server->>API: 401 Unauthorized
    API->>Query: 에러 발생
    Query->>API: refreshToken() 자동 호출
    API->>Server: POST /api/auth/refresh (refreshToken 쿠키 포함)
    Server->>Server: refreshToken 검증
    Server->>API: 새 accessToken (Set-Cookie)
    API->>Query: 원래 요청 재시도
    Query->>Client: 새로운 데이터 제공
    Client->>User: UI 업데이트
    
    %% 로그아웃
    User->>Client: 로그아웃 버튼 클릭
    Client->>API: logout() 호출
    API->>Server: POST /api/auth/logout
    Server->>API: 쿠키 삭제 (Set-Cookie 만료)
    API->>Client: 응답
    Client->>Query: queryClient.clear()
    Client->>State: logout() (상태 초기화)
    Client->>User: 로그아웃 UI 표시