Users:

### Create User

Metodo: **POST**

Endpoint: `api/v1/users`

In: 

```json
{
"user":
  {
    "name":"Luke Skywalker",
    "email":"luke@starwars.com",
    "password": "12345678",
    "password_confirmation":"12345678"
  }
}
```
Example:

```bash
curl --request PUT \
  --url http://localhost:3000/api/v1/babies/2/activity_logs/105 \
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
  "user": {
    "id": 3,
    "name": "Luke Skywalker",
    "email": "yoda@starwars.com",
    "password": "12345678",
    "password_digest": "$2a$12$WYWupIVN3zHi0wC6Ji/i1OE0cJzvjHC4QjuKAyZ.syc9zMtiE3aMm",
    "created_at": "2020-04-28T02:33:21.470-05:00",
    "updated_at": "2020-04-28T02:33:21.470-05:00"
  }
}
```

Error:

```json
 {
  "email": [
    "El correo ya esta registrado."
  ]
}
```
### Get Token

Metodo: **POST**

Endpoint: `api/v1/user_token`

In: 

```json
{
"auth":
  {
    "email":"luke@starwars.com",
    "password": "12345678"
  }
}
```
Example:

```bash
curl --request POST \
  --url https://api.miss-line.com/api/v1/user_token \
  --header 'content-type: application/json' \
  --data '{
"auth":
  {
    "email":"luke@starwars.com",
    "password": "12345678"
  }
}'
```

Response:

```json
{
  "jwt": "eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1ODgxMTI3NzMsInN1YiI6MX0.nMQQlC50tTVS9gbQRg-_R3vYPKBvQ2bgncR6kalNVtw"
}
```

Error:

```json
404
No body returned
```



