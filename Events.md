# Resource Events

## Events index

**Endpoint**

```Shell
GET /api/v1/events
```

**Query parameters**

| Name | Data Type | Optional |
| ---- | --------- |----------|
| from | date      | true     |
| to   | date      | true     |

---

**Example request**

```Shell
curl -X GET localhost:3000/api/v1/events
```

**Example response**

```JSON
{
    "events": [
        {
            "id": 1,
            "name": "Kabutops",
            "start_at": "2019-09-03T00:00:00.000Z",
            "end_at": "2019-09-06T00:00:00.000Z",
            "description": "Transmitting the feed won't do anything, we need to parse the virtual adp hard drive!",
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
    ]
}
```

## Events show

```Shell
GET /api/v1/events/{id}
```

**Parameters**

| Name | Data Type | Optional |
| ---- | --------- |----------|
| id   | integer   | false    |

***

**Example request**

```Shell
curl -X GET localhost:3000/api/v1/events/1
```

**Example response**

```JSON
{
  "event": {
    "id": 1,
    "name": "Kabutops",
    "start_at": "2019-09-03T00:00:00.000Z",
    "end_at": "2019-09-06T00:00:00.000Z",
    "description": "Transmitting the feed won't do anything, we need to parse the virtual adp hard drive!",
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
}
```