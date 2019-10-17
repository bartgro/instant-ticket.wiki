# Resource Tickets

## Tickets index

**Endpoint**

```Shell
GET localhost:3000/api/v1/tickets
```

***

**Example requests:**

```Shell
curl -X GET localhost:3000/api/v1/tickets
```

**Example response:**

```JSON
{
  "tickets": [
    {
      "id": 1,
      "type": "standard",
      "price": {
        "amount": "69.07",
        "currency": "EUR"
      },
      "stock": {
        "available": 0
      }
    },
    {
      "id": 2,
      "type": "vip",
      "price": {
        "amount": "96.96",
        "currency": "EUR"
      },
      "stock": {
        "available": 62
      }
    }
  ]
}
```

## Show ticket

**Endpoint**

```Shell
GET http://0.0.0.0:3000/api/v1/tickets/{id}
```

***

**Example request**

```Shell
curl -X GET localhost:3000/api/v1/tickets/1
```

**Example response**

```JSON
{
  "tickets": [
    {
      "id": 1,
      "type": "prairie dog",
      "price": {
        "amount": "69.07",
        "currency": "EUR"
      },
      "stock": {
        "available": 0
      }
    }
  ]
}
```

## Event's tickets

**Endpoint**

```Shell
GET /api/v1/events/{event_id}/tickets
```
| Name     | Data Type | Optional |
|----------|-----------|----------|
| event_id | integer   | false    |

***

**Example request**

```Shell
curl -X GET http://0.0.0.0:3000/api/v1/events/1/tickets
```

**Example response**

```JSON
{
  "tickets": [
    {
      "id": 1,
      "type": "prairie dog",
      "price": {
        "amount": "69.07",
        "currency": "EUR"
      },
      "stock": {
        "available": 0
      }
    },
    {
      "id": 2,
      "type": "hippopotamus",
      "price": {
        "amount": "96.96",
        "currency": "EUR"
      },
      "stock": {
        "available": 62
      }
    },
    {
      "id": 3,
      "type": "wasp",
      "price": {
        "amount": "58.64",
        "currency": "EUR"
      },
      "stock": {
        "available": 20
      }
    }
  ]
}
```