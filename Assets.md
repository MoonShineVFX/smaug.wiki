取的 Asset 的詳細資訊

## Get Assets Detail
取得指定 id 的 3D 模型資訊

### Query Parameters
```
GET /api/assets?id=mnbvcx //(未完成)
```

參數名稱 | 必要性 | 資料型態 | 說明
-- | -- | -- | --
id | 是 | string | 模型 ID

### Response
Success
回傳 HTTP 狀態碼 200。
```
{
  id: string,
  thumbnails: string,
  name: string,
  categorylist: string,
  tages: [
    { id: string, name: string },
    { id: string, name: string }
  ],
  renders: [
    { id: string, name: string, value: string, url: string },
    { id: string, name: string, value: string, url: string }
  ],
  downloads: [
    [
      { id: string, name: string, format: string, fileSize: string },
      { id: string, name: string, format: string, fileSize: number, size: string }
    ],
    [
      { id: string, name: string, format: string, fileSize: string },
      { id: string, name: string, format: string, fileSize: number, size: string }
    ]
  ],
  publishedAt: string,
  author: string
```
}

### Error
如果無法完成請求，將返回錯誤，HTTP 狀態碼為 4xx 或 5xx。

