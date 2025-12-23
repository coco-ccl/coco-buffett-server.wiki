### 아이템 리스트 조회 API

**기능 설명**
- 게임 내에서 구매 또는 장착 가능한 모든 아이템 리스트를 조회합니다.
- 각 아이템의 ID, 종류(type), 색상, 가격, 보유 여부를 반환합니다.

---

**기본정보**

```
GET /cocobuffett/v1/items/list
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

| Name                | Type     | Example       | Description            |
|---------------------|----------|---------------|------------------------|
| code                | Integer  | 0             | 결과 코드              |
| message             | String   | success       | 결과 메시지            |
| data                | Array    | -             | 아이템 리스트          |

📌 data 필드 상세
| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| item_id       | String     | "101"           | 아이템 ID              |
| type         | String   | top           | 종류(top/bottom/etc)   |
| color         | String   | green           | 아이템 색상   |
| price        | Integer   | 1000         | 아이템 가격            |
| is_owned        | Boolean   | green         | 보유 여부            |

#### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "item_id": "101",
      "type": "top",
      "color": "green",
      "price": 500,
      "is_owned": true
    },
    {
      "item_id": "202",
      "type": "bottom",
      "color": "black",
      "price": 800,
      "is_owned": false
    }
  ]
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
