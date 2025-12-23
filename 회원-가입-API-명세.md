### 회원가입 API

**기능 설명**
- 신규 회원을 생성합니다.

---

**기본정보**

```
POST /cocobuffett/v1/members/signup
Host:

```

---

### Request

#### Body

| Name     | Type   | Required | Default Value | Example  | Description     |
|----------|--------|----------|---------------|----------|-----------------|
| member_id       | String | Y        | -             | user001  | 로그인 아이디   |
| password | String | Y        | -             | p@ssword | 비밀번호        |
| nickname | String | Y        | -             | 홍길동   | 닉네임          |

#### Body Example

```json
{
  "member_id": "user001",
  "password": "p@ssword",
  "nickname": "홍길동"
}
```

---

### Response

| Name           | Type   | Example              | Description   |
|----------------|--------|----------------------|---------------|
| code           | Integer | 0              | 결과 코드      |
| message        | String | 회원가입이 완료되었습니다. | 결과 메시지 |

#### Response Example

```json
{
  "code": 0,
  "message": "success"
}
```

---

### Return code

| HTTP Status | code                  | message 예시                 | Description     |
|------------|-----------------------|------------------------------|-----------------|
| 200        | 0     | success           | 요청 성공     |
