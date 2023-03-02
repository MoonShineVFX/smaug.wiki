取得 Asset 表列

## Get Assets List (未完成)
取得指定 category ID 的 Asset 資訊

### Request
```
GET /api/assets?cid=mnbvcx
```
#### Query Parameters

參數名稱 | 必要性 | 資料型態 | 說明
-- | -- | -- | --
cid | 是 | string | Category ID

### Response
Success
回傳 HTTP 狀態碼 200。
回傳資料
```javascript
[
  {
    id: "as-1",
    name: "Tasty burger",
    preview: "https://ddinktqu5prvc.cloudfront.net/wjvsbay/wjvsbay_Thumb_HighPoly_thumb.jpg",
    categoryName: '3D assets',
    updateAt: null,
    createAt: "2023-02-10"
  },
  {
    id: "as-2",
    name: "Tasty burger",
    preview: "https://ddinktqu5prvc.cloudfront.net/wjvsbay/wjvsbay_Thumb_HighPoly_thumb.jpg",
    categoryName: '3D assets',
    updateAt: null,
    createAt: "2023-02-10"
  },
  ...
]
```

|欄位名稱|資料型態|說明|
---|---|---
|id|字串|3D 資產的唯一識別碼|
|name|字串|3D 資產的名稱|
|preview|字串|3D 資產的縮圖 URL|
|categoryName|字串|3D 資產的類別|
|updateAt|字串|3D 資產的最後更新時間，可能為 null|
|createAt|字串|3D 資產的建立時間，以 ISO 8601 格式表示 (yyyy-MM-ddTHH:mm:ssZ)|


### Error
如果無法完成請求，將返回錯誤，HTTP 狀態碼為 4xx 或 5xx。

