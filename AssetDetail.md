取的 Asset 的詳細資訊

## Get Assets Detail (未完成)
取得指定 id 的 3D 模型資訊

### Request
```
GET /api/assets?id=mnbvcx
```

#### Query Parameters

參數名稱 | 必要性 | 資料型態 | 說明
-- | -- | -- | --
id | 是 | string | 模型 ID

### Response
Success
回傳 HTTP 狀態碼 200。
回傳資料
```javascript
{
    id: "cat-1",
    thumbnails:
      "https://ddinktqu5prvc.cloudfront.net/wldhdhxva/wldhdhxva_Thumb_HighPoly_thumb.jpg",
    name: "Breakfast",
    categorylist: '3D assets\sexygirl\\',
    tages: [
      { id: "tags-1", name: "Rog" },
      { id: "tags-2", name: "Taiwan" },
    ],
    renders: [
      { id: "as-1-render-1", name: "Render Size", value: "1920x1080", url: "https://ddinktqu5prvc.cloudfront.net/wldhdhxva/wldhdhxva_Thumb_HighPoly_thumb.jpg" },
      { id: "as-1-render-2", name: "Render Size", value: "1920x1080", url: "https://ddinktqu5prvc.cloudfront.net/wldhdhxva/wldhdhxva_Thumb_HighPoly_thumb.jpg" },
    ],
    downloads: [
      [
        { id: "poiuyt", name: 'asset-1 高模', format: "FBX", fileSize: "1.1 GB" },
        { id: "lkjhhg", name: 'asset-1 高模貼圖)', format: "IMG", fileSize: 2233456789, size: "2K" }
      ],
      [
        { id: "asdfde", name: 'asset-1 中模', format: "FBX", fileSize: "1.1 GB" },
        { id: "lkjhhg", name: 'asset-1 中模貼圖)', format: "IMG", fileSize: 1233456789, size: "1K" }
      ]
    ],
    publishedAt: "2023-02-10",
    author: "username"
}
```
|欄位名稱|資料類型|說明|
|---|---|---|
|id | string | 資產的唯一識別碼|
|thumbnails | string | 資產縮圖的| URL
|name | string | 資產的名稱|
|categorylist | string | 資產所屬的分類列表|
|tages | array | 資產的標籤列表|
|renders | array | 資產的渲染圖片列表|
|downloads | array | 資產的下載列表，每個元素代表一個版本的下載|
|publishedAt | date | 資產的發佈日期|
|author | string | 資產的作者|

 tages、renders 和 downloads 是具有嵌套結構的複合型別。tages 是一個由多個物件所組成的陣列，每個物件包含 id 和 name 兩個欄位。renders 是一個由多個物件所組成的陣列，每個物件包含 id、name、value 和 url 四個欄位。downloads 是一個由多個版本所組成的陣列，每個版本又是一個由多個下載項目所組成的陣列，每個下載項目包含 id、name、format、diskUsage 和 size 五個欄位。




### Error
如果無法完成請求，將返回錯誤，HTTP 狀態碼為 4xx 或 5xx。

