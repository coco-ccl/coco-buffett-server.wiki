### 주식 거래 API

**기능 설명**
- 사용자가 특정 주식을 매수 또는 매도합니다.
- 거래 성공 시 잔여 예치금 및 해당 주식의 보유 수량을 반환합니다.

---

**기본정보**

```
POST /cocobuffett/v1/stocks/trade
Host:
```

---

### Request

#### Header

| Name          | Type   | Required | Example                   | Description         |
|---------------|--------|----------|---------------------------|---------------------|
| Authorization | String | Y        | Bearer eyJhbGciOiJIUzI1… | 사용자 인증 토큰    |

#### Body

| Name      | Type    | Required | Default Value | Example | Description                        |
|-----------|---------|----------|---------------|---------|------------------------------------|
| ticker    | String  | Y        | -             | AAPL    | 거래할 주식 티커                   |
| tradeType | String  | Y        | -             | BUY     | 거래 유형(BUY: 매수, SELL: 매도)   |
| quantity  | Integer | Y        | -             | 3       | 거래 수량(주)                      |
| price     | Long    | Y        | -             | 195000  | 거래 단가(원)                      |

#### Body Example

```json
{
  "ticker": "AAPL",
  "tradeType": "BUY",
  "quantity": 3,
  "price": 195000
}
```

---

### Response

| Name                        | Type     | Example   | Description                          |
|-----------------------------|----------|-----------|--------------------------------------|
| code                        | Integer  | 0         | 결과 코드                            |
| message                     | String   | success   | 결과 메시지                          |

#### Response Example

```json
{
  "code": 0,
  "message": "success"
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
