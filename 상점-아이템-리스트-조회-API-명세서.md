### 아이템 리스트 조회 API

**기능 설명**
- 게임 내에서 구매 또는 장착 가능한 모든 아이템 리스트를 조회합니다.
- 각 아이템의 ID, 종류(type), 색상(color)을 반환합니다.

---

**기본정보**

```
GET /cocobuffet/v1/items
Host:
```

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
| itemId       | Long     | 101           | 아이템 ID              |
| type         | String   | top           | 종류(top/bottom/etc)   |
| color        | String   | green         | 아이템 색상            |

#### Response Example

```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "itemId": 101,
      "type": "top",
      "color": "green"
    },
    {
      "itemId": 202,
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
