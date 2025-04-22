
# 📡 Axios 인스턴스 설정 (`config.ts`)

본 프로젝트에서는 API 호출의 일관성과 재사용성을 위해 `axios` 인스턴스를 설정하여 사용하고 있습니다.

---

## ✅ 설정 목적

- API 요청의 **기본 URL을 중앙에서 관리**
- **JWT 등 인증 정보**를 추후 헤더에 쉽게 추가 가능
- `axios` 설정을 모듈화하여 **코드 중복 최소화**

---

## ⚙️ 주요 설정

```ts
import axios from "axios";

const baseURL = import.meta.env.VITE_API_URL;

export const api = axios.create({
  baseURL,
  withCredentials: true,
});
```

| 설정 항목 | 설명 |
|-----------|------|
| `baseURL` | `.env`에 정의된 API 서버 주소 사용 (`VITE_API_URL`) |
| `withCredentials: true` | 쿠키 기반 인증 또는 세션 유지용 설정 |

---

## 🧪 사용 예시

```ts
import { api } from "./config";

api.get("/games")
   .then((res) => console.log(res.data))
   .catch((err) => console.error(err));
```

---

## 💡 확장 포인트

- 인터셉터(`api.interceptors`)를 사용한 **요청/응답 가로채기 로직**
- 인증 실패 시 토큰 갱신, 공통 에러 핸들링 로직 추가 가능
- `Content-Type`, 인증 헤더 설정 등 공통 헤더 자동화 가능

---

## 📦 위치

```
src/
┗ 📂 api/
  ┗ 📜 config.ts
```
