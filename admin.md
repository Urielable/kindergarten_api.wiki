Administrator api:

### Activity logs

Metodo: **POST**

Endpoint: `api/v1/admin/activity_logs`

In: 

```json
baby_id
assistant_id
status
```
Example:

```bash
curl --request GET \
  --url 'http://0.0.0.0:3001/api/v1/admin/activity_logs?baby_id=1&assistant_id=5&status=2' \
  --header 'authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1ODgwNjk1OTMsInN1YiI6MX0.RXyePWBxpKnuBJHU61AP9p4ijmYw8wmBTWbZbDKANE4'
```

Response:

```json
{
  "activities": [
    {
      "activity_log_id": 101,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": "todo chido",
      "assistant_name": "Samantha Porter",
      "activity_name": "Juego",
      "duration": 60,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 11:30:00 -0600",
      "stop_time": "2018-03-17 12:30:00 -0600",
      "status": "Terminada"
    },
    {
      "activity_log_id": 102,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Ejercicios de destreza manual",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 05:30:00 -0600",
      "status": "En progreso"
    },
    {
      "activity_log_id": 103,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Ejercicios de destreza manual",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 05:30:00 -0600",
      "status": "En progreso"
    },
    {
      "activity_log_id": 104,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Ejercicios de destreza manual",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 11:30:00 -0600",
      "status": "En progreso"
    },
    {
      "activity_log_id": 105,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Ejercicios de destreza manual",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 11:30:00 -0600",
      "status": "En progreso"
    },
    {
      "activity_log_id": 106,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Juego",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 11:30:00 -0600",
      "status": "En progreso"
    },
    {
      "activity_log_id": 107,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Juego",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 11:30:00 -0600",
      "status": "En progreso"
    },
    {
      "activity_log_id": 108,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Juego",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 11:30:00 -0600",
      "status": "En progreso"
    },
    {
      "activity_log_id": 109,
      "assistant_id": 5,
      "baby_id": 1,
      "comments": null,
      "assistant_name": "Samantha Porter",
      "activity_name": "Juego",
      "duration": 0,
      "baby_name": "Merritt Ferdinand Gibbs Winifred Pollard",
      "start_time": "2018-03-17 11:30:00 -0600",
      "status": "En progreso"
    }
  ]
}
```

Error:

```json
{
  "errors": {
    "activity_logs": "No se encontraron actividades."
  }
}
```