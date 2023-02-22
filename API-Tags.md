# 

This API provides a list of tags.

## Get Tags

Retrieves a list of all available tags.

```
GET /api/tags
```

### Request

No request parameters are required.

### Response

Returns a list of tags, represented as an array of JSON objects. Each object contains the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | The unique identifier for the tag. |
| `name` | string | The name of the tag. |

Example response:
```json
[
{
"id": "dwsnzyfif61x3zhnufeny2yh",
"name": "asus"
},
{
"id": "km3s8jisymlbh9ozekcpyh2s",
"name": "rog"
},
{
"id": "lxp31cb031x97cuen5h1nkf2",
"name": "taiwan"
},
{
"id": "w0teocrz0f27i71csmau1kca",
"name": "cyperpunk"
},
{
"id": "n5j6783kxg8wp562fpp1wms9",
"name": "east"
}
]
```


### Errors

If the request cannot be completed, an error response will be returned with a non-2xx HTTP status code and a JSON body containing an `error` field with a descriptive message.

| HTTP Status Code | Description |
|------------------|-------------|
| 500 | Internal server error. |