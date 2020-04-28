Series api:

### Baby activities series

Metodo: **GET**

Endpoint: `api/v1/graphs/baby_activities`

IN

```json
baby_id
```

Example:

```bash
curl --request GET \
  --url 'http://0.0.0.0:3001/api/v1/graphs/baby_activities?baby_id=2'
```

Response:

```json
{
  "series": [
    [
      38,
      "Siesta"
    ],
    [
      30,
      "Ejercicios de destreza manual"
    ],
    [
      36,
      "Ejercicios de destreza manual"
    ]
  ]
}
```

### Activities durations series

Metodo: **GET**

Endpoint: `api/v1/graphs/activity_durations`

IN

```json
baby_id
```

Example:

```bash
curl --request GET \
  --url http://0.0.0.0:3001/api/v1/graphs/activity_durations
```

Response:

```json
{
  "series": [28,45,12,36,49,20,54,35,7,48,10,43,31,37,18,16,35,57,44,30,37,16,35,7,15,60,44,45,19,18,41,57,38,9,18,17,37,10,59,36,58,40,11,46,57,31,47,47,8,55,55,45,18,44,53,57,32,34,17,30,26,43,55,50,27,28,36,8,10,45,16,26,60,13,54,23,10,43,27,41,18,9,40,34,30,18,48,34,46,20,60,56,47,35,36,11,39,56,57,7,60
  ]
}
```