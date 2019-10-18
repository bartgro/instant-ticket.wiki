# Resources Orders

## Orders draft

**Endpoint**

```Shell
GET /api/v1/orders/draft
```

***

**Example Request**

```
curl -X GET http://0.0.0.0:3000/api/v1/orders/draft
```

**Example response**

```JSON
{
  "order": {
    "comment": null,
    "shipping_type_id": null,
    "shipping_cost": null,
    "summary": null,
    "address_attributes": {
      "first_name": null,
      "last_name": null,
      "address": null,
      "zip_code": null,
      "city": null,
      "country": null,
      "email": null,
      "phone": null,
      "order_id": null
    },
    "line_items_attributes": [
      {
        "unit_price": null,
        "quantity": null,
        "order_id": null,
        "event_name": null
      }
    ]
  }
}
```

## Orders create

**Endpoint**

```Shell
POST /api/v1/orders
```

**Order params**

| Name                  | Data Type | Optional |
|-----------------------|-----------|----------|
| comment               | string    | true     |
| shipping_type_id      | integer   | false    |
| address_attributes    | object    | false    |
| line_items_attributes | array     | false    |

**Address attributes params**

| Name        | Data Type | Optional |
|-------------|-----------|----------|
| first_name  | string    | false    |
| last_name   | string    | false    |
| address     | string    | false    |
| zip_code    | string    | false    |
| city        | string    | false    |
| country     | string    | false    |
| email       | string    | false    |
| phone       | string    | true     |
 

**Line items attributes params**

| Name        | Data Type | Optional |
|-------------|-----------|----------|
| ticket_id   | string    | false    |
| quantity    | string    | false    |

***

**Example request**

```
curl -X POST \
  http://0.0.0.0:3000/api/v1/orders \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
	"comment": "Hello",
	"shipping_type_id": 1,
	"address_attributes": {
		"first_name": "John",
		"last_name": "Snow",
		"address": "coolest street 12",
		"zip_code": "123-123",
		"city": "Wroclove",
		"country": "Poland",
		"email": "john@snow.com"
	},
	"line_items_attributes": [
		{
			"ticket_id": 4,
			"quantity": 1
		}
	]
}'
```

**Example response**

```JSON
{
  "order": {
    "id": 15,
    "comment": "Hello",
    "shipping_type_id": 1,
    "shipping_cost": "1.09",
    "summary": {
      "full_cost": {
        "amount": "62.46",
        "currency": "EUR"
      }
    },
    "address": {
      "first_name": "John",
      "last_name": "Snow",
      "address": "Coolest Street 12",
      "zip_code": "123-123",
      "city": "Wroclove",
      "country": "Poland",
      "email": "johm@snow.com",
      "phone": null,
      "order_id": 15
    },
    "line_items": [
      {
        "unit_price": "61.37",
        "quantity": 1,
        "order_id": 15,
        "event_name": "Poliwhirl"
      }
    ]
  }
}
```

## Order check out

**Endpoint**

```Shell
POST /api/v1/orders/check-out
```

**Parameters**

| Name        | Data Type | Optional |
|-------------|-----------|----------|
| id          | integer   | false    |

***

**Example request**

```Shell
curl -X POST \
  http://0.0.0.0:3000/api/v1/orders/check-out \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{ "id": 13 }
'
```

**Example responses**

**200**

```JSON
{
    "status": "success",
    "code": 200,
    "message": "Your order has been confirmed"
}
```

**400**

```JSON
{
    "status": "error",
    "code": 400,
    "message": "Something went wrong, please check your order and try again"
}
```

**404**

```JSON
{
    "status": "error",
    "code": 404,
    "message": "Not found"
}
```

## Order pay

```Shell
POST /api/v1/orders/pay
```

**Parameters**

| Name        | Data Type | Optional |
|-------------|-----------|----------|
| order_id    | integer   | false    |
| token       | string    | false    |

***

**Example request**

```Shell
curl -X POST \
  http://0.0.0.0:3000/api/v1/orders/pay \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{ "order_id": 20, "token": "token" }
'
```

**Example responses**

**200**

```JSON
{
    "status": "success",
    "code": 200,
    "message": "You wasted your money successfully"
}
```

**404**

```
{
    "status": "error",
    "code": 404,
    "message": "Not found"
}
```