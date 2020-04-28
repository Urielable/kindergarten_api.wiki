Babies Api:

### Get babies

Metodo: **GET**

Endpoint: `api/v1/babies`

Example:

```bash
curl --request GET \
  --url http://0.0.0.0:3001/api/v1/babies
```

Response:

```json
{
  "babies": [
    {
      "id": 1,
      "name": "Merritt",
      "months": 74,
      "mother_name": "Winifred Pollard",
      "father_name": "Ferdinand Gibbs",
      "address": "4480 Egestas. Av.",
      "phone": "1-446-909-2123"
    },
    {
      "id": 2,
      "name": "Cherokee",
      "months": 68,
      "mother_name": "Dahlia Castro",
      "father_name": "Zeus Huff",
      "address": "311-7263 Cras St.",
      "phone": "1-704-365-7793"
    },
    {
      "id": 3,
      "name": "Justin",
      "months": 64,
      "mother_name": "Miriam Vincent",
      "father_name": "Edan Jacobs",
      "address": "5466 Luctus Street",
      "phone": "1-462-622-9957"
    },
    {
      "id": 4,
      "name": "Felicia",
      "months": 55,
      "mother_name": "Anjolie Herring",
      "father_name": "Ali Walker",
      "address": "436-5429 Fermentum Street",
      "phone": "1-348-621-8566"
    },
    :::::
    :::::
  ]
}
```