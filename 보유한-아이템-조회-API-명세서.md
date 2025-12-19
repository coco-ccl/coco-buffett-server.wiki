## 내가 보유한 아이템 조회 API

**기능 설명**
- 로그인한 사용자가 보유한 아이템 목록을 조회합니다.
- 각 아이템의 ID, 종류(type), 색상, 가격, 보유 여부를 반환합니다.

---

**기본정보**

```
GET /cocobuffet/v1/items/owned/me
Host:
```

---

### Request

#### Header

| Name          | Type   | Required | Example                   | Description         |
|---------------|--------|----------|---------------------------|---------------------|
| Authorization | String | Y        | Bearer eyJhbGciOiJIUzI1… | 사용자 인증 토큰    |


---

### Response

| Name             | Type     | Example   | Description            |
|------------------|----------|-----------|------------------------|
| code             | Integer  | 0         | 결과 코드              |
| message          | String   | success   | 결과 메시지            |
| data             | Json Array    | -         | 보유 아이템 리스트     |

📌 data 필드 상세
| Name                     | Type     | Example        | Description               |
|--------------------------|----------|----------------|---------------------------|
| item_id    | Long     | 101       | 아이템 ID              |
| type         | String   | top           | 종류(top/bottom/etc)   |
| color        | String   | green         | 아이템 색상            |
| price        | Integer   | green         | 아이템 색상            |
| is_owned        | Boolean   | green         | 보유 여부            |


#### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "item_id": 101,
      "type": "top",
      "color": "green",
      "price": 500,
      "is_owned": true
    },
    {
      "item_id": 202,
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
