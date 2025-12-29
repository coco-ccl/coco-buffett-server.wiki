## 회원 주식 정보 조회 API

**기능 설명**
- 회원의 예치금 및 보유 주식 리스트를 조회합니다.

---

**기본정보**

```
GET /cocobuffett/v1/members/{member_id}/stocks
Host:
```

---

### Request

#### Path Variable

| Name     | Type   | Required | Default Value | Example | Description |
|----------|--------|----------|---------------|---------|-------------|
| member_id | String | Y        | -             | 12345 | 회원 id |

---

### Response

| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| code                     | Integer  | 0              | 결과 코드                 |
| message                  | String   | success        | 결과 메시지               |
| data                     | Object   | -              | 조회 데이터               |

📌 data 필드 상세
| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| deposit             | Long     | 1000000        | 회원 예치금(원)           |
| stocks              | Json Array    | -              | 보유 주식 리스트         |

📌 stocks 필드 상세
| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| name       | String   | Apple Inc.     | 주식 이름                 |
| ticker     | String   | AAPL           | 주식 티커                 |
| quantity   | Integer  | 5              | 보유 수량(주)             |
| current_price   | Integer  | 50000              | 현재 가격             |

#### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "deposit": 1000000,
    "stocks": [
      {
        "name": "Apple Inc.",
        "ticker": "AAPL",
        "quantity": 5,
        "current_price": 5000,
      },
      {
        "name": "Tesla Inc.",
        "ticker": "TSLA",
        "quantity": 2,
        "current_price": 5000,
      }
    ]
  }
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
