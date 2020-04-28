Catalogs api:

### Status catalog

Metodo: **GET**

Endpoint: `/api/v1/catalogs/activity_status`

Example:

```bash
curl --request GET \
  --url http://0.0.0.0:3001/api/v1/catalogs/activity_status
```

Response:

```json
{
  "status": [
    {
      "id": 0,
      "value": "Todos"
    },
    {
      "id": 1,
      "value": "En progreso"
    },
    {
      "id": 2,
      "value": "Terminada"
    }
  ]
}
```

### Assitants catalog

Metodo: **GET**

Endpoint: `/api/v1/catalogs/assistants`

Example:

```bash
curl --request GET \
  --url http://0.0.0.0:3001/api/v1/catalogs/assistants
```

Response:

```json
{
  "assistants": [
    {
      "id": 1,
      "value": "Idona Rodgers"
    },
    {
      "id": 2,
      "value": "Basia Reeves"
    },
    {
      "id": 3,
      "value": "Charlotte Skinner"
    },
    {
      "id": 4,
      "value": "Lysandra Solis"
    },
    {
      "id": 5,
      "value": "Samantha Porter"
    },
    {
      "id": 6,
      "value": "Iliana Dillon"
    },
    {
      "id": 7,
      "value": "Aphrodite Ballard"
    },
    {
      "id": 8,
      "value": "Francesca Baxter"
    },
    {
      "id": 9,
      "value": "Ria Robles"
    },
    {
      "id": 10,
      "value": "Kay Brewer"
    }
  ]
}
```

### babies catalog

Metodo: **GET**

Endpoint: `/api/v1/catalogs/babies`

Example:

```bash
curl --request GET \
  --url http://0.0.0.0:3001/api/v1/catalogs/babies
```

Response:

```json
{
  "babies": [
    {
      "id": 1,
      "value": "Merritt Ferdinand Gibbs Winifred Pollard"
    },
    {
      "id": 2,
      "value": "Cherokee Zeus Huff Dahlia Castro"
    },
    {
      "id": 3,
      "value": "Justin Edan Jacobs Miriam Vincent"
    },
    {
      "id": 4,
      "value": "Felicia Ali Walker Anjolie Herring"
    },
    :::
    :::
  ]
}
```