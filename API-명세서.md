# 📘 API 명세서

본 문서는 gudokjohayo 팀에서 개발한 게임 정보 추천 서비스의 API 명세를 정리한 문서입니다.  
API는 RESTful 구조를 따르며, 인증 및 에러 응답 형식은 일관된 패턴을 유지합니다.

---

## 🔐 인증 관련 API

### 로그인  
`POST /v1/auth/login`

- 카카오 / 디스코드 / 스팀 로그인
- `provider`에 따라 `access_token` 또는 `steam_id` 전달

### 로그아웃  
`POST /v1/auth/logout`

- 액세스 토큰 무효화

---

## 👤 사용자 관련 API

### 회원 정보 조회  
`GET /v1/users/profile`

- 사용자 프로필 및 선호 카테고리 조회

### 닉네임 중복 확인  
`GET /v1/users/check_nickname?nickname=...`

- 닉네임 유효성 및 중복 확인

### 디스코드 링크 중복 확인  
`GET /v1/check_discord_link?discord_link=...`

- 등록된 디스코드 링크 중복 여부 확인

### 회원 정보 수정  
`PUT /v1/users/profile`

- 닉네임, 디스코드 링크, 카테고리 수정

---

## 🎮 게임 관련 API

### 게임 검색 및 필터링  
`GET /v1/games`

- 쿼리, 카테고리, 가격, 평점 등 조건 기반 검색

### 게임 상세 정보  
`GET /v1/games/{game_id}`

### 가격 히스토리 그래프  
`GET /v1/games/{game_id}/price-trend`

### 역대 최저가 조회  
`GET /v1/games/{game_id}/lowest-price`

### 현재가(플랫폼별) 조회  
`GET /v1/games/{game_id}/current-price`

### 관련 영상 조회  
`GET /v1/games/{game_id}/video`

### 자동완성 키워드 추천  
`GET /v1/games/autocomplete?keyword=...`

### 메인 페이지 데이터  
`GET /v1/games/main`

- 현재 할인 중 / 인기 게임 / 사용자 선호 카테고리별 추천

---

## 💬 댓글 API

### 댓글 목록 조회  
`GET /v1/games/{game_id}/comment`

### 댓글 작성  
`POST /v1/games/{game_id}/comment`

### 댓글 수정  
`PUT /v1/games/comment/{comment_id}`

### 댓글 삭제  
`DELETE /v1/games/comment/{comment_id}`

---

## 🧩 디스코드 서버 API

### 서버 목록 조회  
`GET /v1/games/{game_id}/server`

### 서버 등록  
`POST /v1/games/{game_id}/server`

### 서버 삭제  
`DELETE /v1/games/{game_id}/server/{server_id}`

### 내 서버 목록  
`GET /v1/users/server`

---

## 🔎 게임 가격 링크 관련 API

### 최저가 외부 링크 조회  
`GET /v1/games/lowest_price_link/{game_id}`

### 플랫폼별 현재가 및 할인가  
`GET /v1/games/prices_by_platform/{game_id}`

---

## 🧪 외부 API 활용

- **Steam AppDetails**: 게임 정보 조회  
- **YouTube API**: 관련 영상 조회  
- **Steam Stats**: 실시간 플레이어 수 조회  
- **Steam Review**: 최신 평가 조회  
- **Discord API**: 초대 링크 유효성 확인

---

## ⚠️ 예외 응답 형식

### 400 Bad Request  
{
  "timestamp": "2025-04-22T13:00:00",
  "message": "bad_request",
  "error": "잘못된 요청입니다",
  "path": "/v1/..."
}

### 404 Not Found 
{
  "message": "not_found"
}

### 500 Internal Server Error
{
  "message": "internal_server_error"
}

---

## 📌 기타 사항
모든 API 응답은 message 필드와 data 필드를 포함합니다.

인증이 필요한 API는 401 Unauthorized, 권한 부족 시 403 Forbidden 에러를 반환합니다.