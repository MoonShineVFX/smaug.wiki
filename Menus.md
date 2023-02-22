此 API 用於獲取網站菜單的資訊。返回一個 JSON 格式的陣列，其中包含菜單項目的 ID 和名稱。

## Get menu

```
GET http://localhost:3000/api/menus
```

### Request
此 API 為 HTTP GET 請求，不需要傳遞任何參數。
在 header 的 authrization 有帶入 bearar 的 token 會回傳登入的 menu。

### Response
返回菜單列表，表示為JSON對象的數組。 每個對象都包含以下字段：


字段 | 類型 | 描述
-- | -- | --
id | string | 該菜單的唯一標識符。
name | string | 該菜單的名稱。

Example:
```josn
[
  {
    "id": "clef2h6x00007d2vgi3yknf0l",
    "name": "Home"
  },
  {
    "id": "clef2h6x50009d2vgqyk9d56j",
    "name": "Tags"
  },
  {
    "id": "clef2h6x8000bd2vgj5s53dwj",
    "name": "Favorite"
  },
  {
    "id": "clef2h6xb000dd2vgouzqe9k1",
    "name": "Download"
  }
]

```

### Error
如果無法完成請求，將返回一個錯誤回應，該回應具有非2xx HTTP狀態代碼和包含描述性消息的JSON主體中的error字段。

HTTP狀態代碼 | 描述
-- | --
500 | 內部服務器錯誤。



