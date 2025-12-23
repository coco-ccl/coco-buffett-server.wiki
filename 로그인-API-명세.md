### 로그인 API

**기능 설명**
- 아이디 + 비밀번호로 로그인합니다.

---

**기본정보**

```
POST /cocobuffett/v1/members/signin
Host:

```

---

### Request

#### Body

| Name     | Type   | Required | Default Value | Example  | Description       |
|----------|--------|----------|---------------|----------|-------------------|
| member_id       | String | Y        | -             | user001  | 회원 아이디        |
| password | String | Y        | -             | p@ssword | 비밀번호          |

#### Body Example

```json
{
  "member_id": "user001",
  "password": "p@ssword"
}
```

---

### Response

| Name              | Type   | Example              | Description      |
|-------------------|--------|----------------------|------------------|
| code              | Integer | 0              | 결과 코드         |
| message           | String | 로그인 성공          | 결과 메시지        |
| data                       | Object   | -             | 구매 결과 데이터                 |

📌 data 필드 상세
| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| access_token      | String     | sdfsfs         | 토큰          |

### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "access_token": "123"
  }
}
```

---

### Return code

| HTTP Status | code                  | message 예시                 | Description     |
|------------|-----------------------|------------------------------|-----------------|
| 200        | 0     | success           | 요청 성공     |
