Activity logs Api:

### Create activity logs

Metodo: **POST**

Endpoint: `api/v1/babies/<baby_id>/activity_logs`

In: 

```json
{
  "activity_log": {
    "baby_id": 1,
    "assistant_id": 5,
    "activity_id": 8,
    "start_time": "2018-03-17 11:30"
  }
}
```

Example:

```bash
curl --request POST \
  --url http://localhost:3000/api/v1/babies/2/activity_logs \
  --header 'content-type: application/json' \
  --data '{
  "{
  "activity_log": {
    "baby_id": 1,
    "assistant_id": 5,
    "activity_id": 8,
    "start_time": "2018-03-17 11:30"
  }
}' 
```

Response:

```json
{
  "activity_log": {
    "activity_log_id": 108,
    "assistant_id": 5,
    "baby_id": 1,
    "comments": null,
    "start_time": "2018-03-17T11:30:00-06:00",
    "status": "En progreso"
  }
}
```

Error response:

```json
# Status Code: 400 - Bad Request
{
  "errors": {
    "assistant": [
      "El asistente es requerido."
    ],
    "assistant_id": [
      "El asistente no puede ir en blanco."
    ]
  }
}
```

### List activity logs

Metodo: **GET**

Endpoint: `api/v1/babies/<baby_id>/activity_logs`

```bash
curl --request GET \
  --url http://<host>/api/v1/babies/5/activity_logs
```

Respuesta:

```json
{
  "activities": [
    {
      "activity_log_id": 101,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": "todo chido",
      "assistant_name": "Samantha Porter",
      "baby_name": "Merritt",
      "start_time": "2018-03-17T17:30:00.000Z",
      "stop_time": "2018-03-17T18:30:00.000Z",
      "status": "Terminada"
    },
    {
      "activity_log_id": 102,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "baby_name": "Merritt",
      "start_time": "2018-03-17T11:30:00.000Z",
      "status": "En progreso"
    },
    {
      "activity_log_id": 103,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "baby_name": "Merritt",
      "start_time": "2018-03-17T11:30:00.000Z",
      "status": "En progreso"
    },
    {
      "activity_log_id": 104,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "baby_name": "Merritt",
      "start_time": "2018-03-17T17:30:00.000Z",
      "status": "En progreso"
    },
    {
      "activity_log_id": 105,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "baby_name": "Merritt",
      "start_time": "2018-03-17T17:30:00.000Z",
      "status": "En progreso"
    },
    {
      "activity_log_id": 106,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "baby_name": "Merritt",
      "start_time": "2018-03-17T17:30:00.000Z",
      "status": "En progreso"
    }
  ]
}
```
