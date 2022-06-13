# Show all kode wilayah

**URL** : `/kode-wilayah/`

**Method** : `GET`

**Auth required** : NO

**Permissions required** : None

**Data constraints** : `{}`

## Success Responses

**Condition** : User can not see any Kodewilayah.

**Code** : `200 OK`

**Content** : 
```json
{
    "data": []
}
```

### OR

**Condition** : User can see one or more kode wilayah.

**Code** : `200 OK`

**Content** :

```json
{
    "data": [
        {
            "kodewilayah": "110101",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Bakongan"
        },
        {
            "kodewilayah": "110102",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Kluet Utara"
        },
        {
            "kodewilayah": "110103",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Kluet Selatan"
        },
        {
            "kodewilayah": "110104",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Labuhan Haji"
        },
        {
            "kodewilayah": "110105",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Meukek"
        },
        {
            "kodewilayah": "110106",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Samadua"
        },
        {
            "kodewilayah": "110107",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Sawang"
        },
        {
            "kodewilayah": "110108",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Tapaktuan"
        },
        {
            "kodewilayah": "110109",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Trumon"
        },
        {
            "kodewilayah": "110110",
            "provinsi": "Aceh",
            "kabupatenkota": "Kab. Aceh Selatan",
            "kecamatan": "Pasi Raja"
        }
    ]
}
```