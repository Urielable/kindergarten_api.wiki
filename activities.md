Activities api:

### List activities

Metodo: **GET**

Endpoint: `api/v1/activities`

```
Example:

```bash
curl --request GET \
  --url http://0.0.0.0:3001/api/v1/activities \
  --header 'authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1ODgwNjk1OTMsInN1YiI6MX0.RXyePWBxpKnuBJHU61AP9p4ijmYw8wmBTWbZbDKANE4'
```

Response:

```json
{
  "activities": [
    {
      "id": 1,
      "name": "Actividad de grupo",
      "description": "A aliquet scelerisque per adipiscing proin id a condimentum scelerisque parturient a lobortis a eget condimentum venenatis parturient adipiscing velit dictumst."
    },
    {
      "id": 2,
      "name": "Tomar alimentos",
      "description": "Dis inceptos euismod pharetra nibh pulvinar ad non platea tristique imperdiet parturient vestibulum a nascetur lorem sem.Adipiscing id proin velit."
    },
    {
      "id": 3,
      "name": "Ejercicios de destreza manual",
      "description": "A ad hendrerit phasellus arcu sem consequat parturient inceptos parturient ac facilisi suscipit nec dictum non urna vestibulum posuere eget."
    },
    {
      "id": 4,
      "name": "Lectura",
      "description": "Mi scelerisque semper suspendisse praesent nullam leo habitant arcu fermentum condimentum in vestibulum nam ad ipsum convallis orci mi adipiscing a a.Justo vulputate neque parturient quam."
    },
    {
      "id": 5,
      "name": "Siesta",
      "description": "Tellus a volutpat condimentum nibh habitant a sapien porta parturient maecenas praesent dapibus ullamcorper dictumst eget vitae."
    },
    {
      "id": 6,
      "name": "Dinámica al aire libre",
      "description": "A aliquet scelerisque per adipiscing proin id a condimentum scelerisque parturient a lobortis a eget condimentum venenatis parturient adipiscing velit dictumst."
    },
    {
      "id": 7,
      "name": "Dibujar",
      "description": "Mi blandit mattis himenaeos consequat facilisis eu elit venenatis mattis rhoncus sagittis dapibus aliquet a a feugiat scelerisque lacinia cubilia orci."
    },
    {
      "id": 8,
      "name": "Juego",
      "description": "Lobortis a velit a suspendisse tristique elit metus parturient scelerisque a fermentum vestibulum inceptos cum sociosqu consectetur."
    }
  ]
}
```
