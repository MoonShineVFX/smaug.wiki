分類用 api (category)

## Get Category
取得分類清單

```
GET http://localhost:3000/api/categories
```
### request
#### query parameters
No request parameters are required.

### response
回傳一個包含所有分類的陣列，每個分類都包含以下欄位：

欄位名稱 | 資料型態 | 說明
-- | -- | --
id | string | 類別的唯一識別碼
name | string | 類別名稱
parentId | string | 父類別的唯一識別碼。若為 null，表示該類別為最上層類別。

其中，每一個物件代表一個類別。若該類別為最上層類別，parentId 的值會是 null；若該類別有父類別，parentId 的值會是該父類別的 id。

Example:
```
[
  { "id": "adx3tz6cjg41h7gjez9um1jo", "name": "2D Asset", "parentId": null },
  {
    "id": "nq5y55idhtshv45vyjmwv0gc",
    "name": "FX",
    "parentId": "adx3tz6cjg41h7gjez9um1jo"
  },
  { "id": "myc7xojcbtpgof87v56zic3e", "name": "3D Asset", "parentId": null },
  {
    "id": "nk2po3hjot9r3me3nofsmqin",
    "name": "Accessories",
    "parentId": "myc7xojcbtpgof87v56zic3e"
  },
  {
    "id": "l31xll0tqcjhzvz8moz3qlj8",
    "name": "Animal",
    "parentId": "myc7xojcbtpgof87v56zic3e"
  },
  {
    "id": "nha2ryavpbudh77x63y7810u",
    "name": "Fish",
    "parentId": "l31xll0tqcjhzvz8moz3qlj8"
  },
  ...
]

```
### Error
如果無法完成請求，將返回一個錯誤回應，該回應具有非2xx HTTP狀態代碼和包含描述性消息的JSON主體中的error字段。

HTTP狀態代碼 | 描述
-- | --
500 | 內部服務器錯誤。


