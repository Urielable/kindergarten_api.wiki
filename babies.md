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

### Update activity log baby

Metodo: **PUT**

Endpoint: `api/v1/user_token`

In: 

```json
{
  "activity_log": {
    "activity_id": 8,
    "stop_time": "2018-03-17 12:30",
    "comments": "todo chido"
  }
}
```
Example:

```bash
curl --request PUT \
  --url http://0.0.0.0:3001/api/v1/babies/1/activity_logs/101 \
  --header 'content-type: application/json' \
  --data '{
  "activity_log": {
    "activity_id": 8,
    "stop_time": "2018-03-17 12:30",
    "comments": "todo chido"
  }
}'
```

Response:

```json
{
  "activity_log": {
    "activity_log_id": 101,
    "assistant_id": 5,
    "baby_id": 1,
    "comments": "todo chido",
    "start_time": "2018-03-17T11:30:00-06:00",
    "stop_time": "2018-03-17T12:30:00-06:00",
    "status": "Terminada"
  }
}
```

Error:

```json
401
Unathorized
```
