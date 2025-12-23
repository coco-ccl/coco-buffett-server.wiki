### 거래 가능 주식 리스트 조회 API

**기능 설명**
- 현재 거래 가능한 주식 리스트를 조회합니다.
- 각 주식의 이름, ticker, 현재가 정보를 반환합니다.

---

**기본정보**

```
GET /cocobuffett/v1/stocks/list
Host:
```

---

### Response

| Name                      | Type     | Example        | Description               |
|---------------------------|----------|----------------|---------------------------|
| code                      | Integer  | 0              | 결과 코드                 |
| message                   | String   | success        | 결과 메시지               |
| data                      | Array    | -              | 거래 가능 주식 리스트    |

📌 data 필드 상세
| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| name               | String   | Apple Inc.     | 주식 이름                 |
| ticker             | String   | AAPL           | 주식 티커                |
| currentPrice       | Long     | 195000         | 현재 주가(원)             |

#### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "name": "Apple Inc.",
      "ticker": "AAPL",
      "currentPrice": 195000
    },
    {
      "name": "Tesla Inc.",
      "ticker": "TSLA",
      "currentPrice": 245000
    }
  ]
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
