### 돈 추가 API

**기능 설명**
- 게임에 사용할 수 있는 돈을 추가합니다

---

**기본정보**

```
POST /cocobuffett/v1/members/money
Host:
```

---

### Request

#### Header

| Name          | Type   | Required | Example              | Description            |
|---------------|--------|----------|----------------------|------------------------|
| Authorization | String | Y        | Bearer {token}       | 액세스 토큰    |


#### Body

| Name     | Type   | Required | Default Value | Example | Description       |
|----------|--------|----------|---------------|---------|-------------------|
| amount   | Integer   | Y        | -             | 5000     | 추가할 금액  |

#### Body Example

```json
{
  "amount": 5000
}
```

---

## Response

| Name                       | Type     | Example       | Description                     |
|----------------------------|----------|---------------|---------------------------------|
| code                       | Integer  | 0             | 결과 코드                        |
| message                    | String   | success       | 결과 메시지                      |
| data                       | Object   | -             | 구매 결과 데이터                 |

📌 data 필드 상세
| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| deposit      | Long     | 85000         | 보유 금액          |

### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "deposit": 85000
  }
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
