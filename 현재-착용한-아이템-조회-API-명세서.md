## 현재 착용한 아이템 조회 API

**기능 설명**
- 사용자가 현재 착용 중인 아이템 정보를 조회합니다.
- 각 부위별로 어떤 아이템을 착용하고 있는지 반환합니다.
  - 예: top(상의), bottom(하의), shoes(신발) 등

---

**기본정보**

```
GET /cocobuffett/v1/items/equipped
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
| item_id    | String     | "101"       | 아이템 ID              |
| type         | String   | top           | 종류(top/bottom/etc)   |
| color        | String   | green         | 아이템 색상            |

#### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "item_id": "101",
      "type": "top",
      "color": "green"
    },
    {
      "item_id": "202",
      "type": "bottom",
      "color": "black"
    }
  ]
}
```

---

### Return code

| HTTP Status | code | message | Description |
|------------|------|---------|-------------|
| 200        | 0    | success | 요청 성공   |
