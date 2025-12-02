### 현재 로그인한 회원 정보 조회 API

**기능 설명**
- 현재 로그인한 회원의 기본 정보를 조회합니다.
- 마이페이지 및 다른 화면에서 공통으로 사용되는 사용자 정보 데이터입니다.

---

**기본정보**

```
GET /cocobuffet/v1/members/me
Host:

```

---

### Request

#### Header

| Name          | Type   | Required | Example              | Description            |
|---------------|--------|----------|----------------------|------------------------|
| Authorization | String | Y        | Bearer {token}       | 액세스 토큰    |

---

### Response

| Name           | Type   | Example              | Description   |
|----------------|--------|----------------------|---------------|
| code           | Integer | 0              | 결과 코드      |
| message        | String | 회원가입이 완료되었습니다. | 결과 메시지 |
| data           | Json | 아래 참고              |       |

📌 data 필드 상세

| Field Name                | Type    | Example                        | Description                          |
|---------------------------|---------|--------------------------------|--------------------------------------|
| memberNo                  | Long    | 123                            | 회원 고유 no                          |
| id                        | String  | user001                        | 로그인 아이디                         |
| nickname                  | String  | 코코버핏짱                     | 닉네임                                |
| profileImageUrl           | String  | https://.../profile.png        | 프로필 이미지 URL(없으면 null)        |


#### Response Body 구조

```json
{
  "code": "SUCCESS",
  "message": "조회 성공",
  "data": {
    ...
  }
}
```

---

### Return code

| HTTP Status | code                  | message 예시                 | Description     |
|------------|-----------------------|------------------------------|-----------------|
| 200        | 0     | success           | 요청 성공     |
