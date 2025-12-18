### 아이템 구매 API

**기능 설명**
- 사용자가 특정 아이템을 구매합니다.
- 구매 성공 시 잔여 예치금 및 보유 아이템 정보를 반환합니다.

---

**기본정보**

```
POST /cocobuffet/v1/items/purchase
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
| item_id   | Long   | Y        | -             | 101     | 구매할 아이템 ID  |

#### Body Example

```json
{
  "item_id": 101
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
| remaining_deposit      | Long     | 85000         | 구매 후 남은 예치금(원)          |

### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "remaining_deposit": 85000
  }
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
