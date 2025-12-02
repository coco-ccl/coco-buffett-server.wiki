### 아이템 구매 API

**기능 설명**
- 사용자가 특정 아이템을 구매합니다.
- 구매 성공 시 잔여 예치금 및 보유 아이템 정보를 반환합니다.

---

**기본정보**

```
POST /cocobuffet/v1/items/{itemId}/purchase
Host:
```

---

### Request

#### Body

| Name     | Type   | Required | Default Value | Example | Description       |
|----------|--------|----------|---------------|---------|-------------------|
| itemId   | Long   | Y        | -             | 101     | 구매할 아이템 ID  |
| quantity | Integer| Y        | 1             | 1       | 구매 수량         |

#### Body Example

```json
{
  "itemId": 101,
  "quantity": 1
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
| remainingDeposit      | Long     | 85000         | 구매 후 남은 예치금(원)          |

### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "remainingDeposit": 85000
  }
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
