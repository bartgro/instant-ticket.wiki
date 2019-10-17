# Resource ShippingTypes

**Endpoint**

```Shell
GET localhost:3000/api/v1/shipping-types
```

***

**Example requests**

```Shell
curl -X GET localhost:3000/api/v1/shipping-types
```

**Example response**

```JSON
{
  "shipping_types": [
    {
      "id": 1,
      "name": "carrier pigeon",
      "price": {
        "amount": "1.09",
        "currency": "EUR"
      },
      "delivery_time": 2
    },
    {
      "id": 2,
      "name": "courier",
      "price": {
        "amount": "3.24",
        "currency": "EUR"
      },
      "delivery_time": 13
    }
  ]
}
```