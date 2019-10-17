# Resource Tickets

**Endpoints:**

```Shell
GET localhost:3000/api/v1/tickets
GET localhost:3000/api/v1/tickets/{id}
GET localhost:3000/api/v1/events/{event_id}/tickets
```

**Example requests:**

```Shell
curl -X GET localhost:3000/api/v1/tickets
```

**Response:**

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