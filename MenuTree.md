取得菜單樹狀結構


### request

```
GET http://localhost:3000/api/menuTree
```

#### Query Parameters

欄位 | 型態 | 必填 | 說明
-- | -- | -- | --
id | String | 是 | 菜單節點的唯一識別碼

### Response
如果查詢成功，API 會回傳以下的 JSON 格式資料：


欄位 | 型態 | 說明
-- | -- | --
id | String | 菜單節點的唯一識別碼
name | String | 菜單節點的名稱
iconName | String | 菜單節點的圖示名稱
children | Array of Objects | 該菜單節點的子節點列表

子節點的資訊與父節點相同，以此達成樹狀結構。

### Error Response
如果查詢失敗，API 會回傳以下的 JSON 格式資料：

Example:
以下是一個取得 id 為 clef2h6x00007d2vgi3yknf0l 的菜單節點的範例：
```
GET http://localhost:3000/api/menuTree?id=clef2h6x00007d2vgi3yknf0l
```
Response:
```
{
    "id": "clef2h6x00007d2vgi3yknf0l",
    "name": "Home",
    "iconName": "ViewModule",
    "children": [
        {
            "id": "adx3tz6cjg41h7gjez9um1jo",
            "name": "2D Asset",
            "children": [
                {
                    "id": "nq5y55idhtshv45vyjmwv0gc",
                    "name": "FX",
                    "children": []
                }
            ]
        },
        {
            "id": "myc7xojcbtpgof87v56zic3e",
            "name": "3D Asset",
            "children": [
                {
                    "id": "nk2po3hjot9r3me3nofsmqin",
                    "name": "Accessories",
                    "children": []
                },
                {
                    "id": "l31xll0tqcjhzvz8moz3qlj8",
                    "name": "Animal",
                    "children": [
                        {
                            "id": "nha2ryavpbudh77x63y7810u",
                            "name": "Fish",
                            "children:[
                             ...
                            ]
                        },
                        ...
                }
        }
}
```