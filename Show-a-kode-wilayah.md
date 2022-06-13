# Show Single Kode wilayah

Show a single kode wilayah.

**URL** : `/kode-wilayah/:pk/`

**URL Parameters** : `pk=[string]` where `pk` is the kodewilayah itself.

**Method** : `GET`

**Auth required** : NO

**Permissions required** : NONE

**Data**: `{}`

## Success Response

**Condition** : If kode wilayah exists.

**Code** : `200 OK`

**Content example**

```json
{
    "data": {
        "kodewilayah": "357807",
        "provinsi": "Jawa Timur",
        "kabupatenkota": "Kota Surabaya",
        "kecamatan": "Genteng"
    }
}
```

## Error Responses

**Condition** : If `pk` parameter is not a valid kode wilayah (6 integers).

**Code** : `400 BAD REQUEST`

**Content** : 
```json
{
    "statusCode": 400,
    "error": "Bad Request",
    "message": "params/kode must match pattern \"^\\d{6}$\""
}
```

### OR

**Condition** : If kode wilayah with given `pk` does not exist.

**Code** : `404 NOT FOUND`

**Content** : 
```json
{
    "message": "Kode wilayah not found",
    "error": "Not Found",
    "statusCode": 404
}
```
 