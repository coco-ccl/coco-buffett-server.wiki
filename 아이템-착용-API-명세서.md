### 아이템 착용 API

**기능 설명**
- 사용자가 특정 아이템을 착용합니다.

---

**기본정보**

```
POST /cocobuffett/v1/items/equip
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
| item_id   | String   | Y        | -             | "101"     | 착용할 아이템 ID  |

#### Body Example

```json
{
  "item_id": "101"
}
```

---

## Response

| Name                       | Type     | Example       | Description                     |
|----------------------------|----------|---------------|---------------------------------|
| code                       | Integer  | 0             | 결과 코드                        |
| message                    | String   | success       | 결과 메시지                      |

### Response Example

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
