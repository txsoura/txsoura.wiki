Account has the following structure:

```php
{
  id: bigInt,
  name: string,
  type: AccountType,
  data: json,
  customer_id: Customer,
  created_at: dateTime,
  updated_at: dateTime,
  deleted_at: dateTime
}
```

The `Customer` is a object, their format can be found at their documentation page.

The `AccountType` is an enum, their possible values can be found at their documentation page.

## Routes

Bellow the `account` route list:

| METHOD    | URI             | NAME           |
| --------- | --------------- | -------------- |
| GET HEAD  | /customers/{id}/accounts      | accounts.index   |
| POST      | /customers/{id}/accounts      | accounts.store   |
| GET HEAD  | /customers/{id}/accounts/{id} | accounts.show    |
| PUT PATCH | /customers/{id}/accounts/{id} | accounts.update  |
| DELETE    | /customers/{id}/accounts/{id} | accounts.destroy |



### Response

```json
{
    "id": 1,
    "name": "nubank",
    "type": "bank",
    "data": {
        "name": "teste",
        "bank_agency": "7867",
        "bank_account": "978",
        "bank_account_type": "Corrente",
        "bank": "nu",
        "bank_code": "5465"
    },
    "customer_id": 5,
    "created_at": "2021-03-13T21:27:03.000000Z",
    "updated_at": "2021-03-13T21:27:03.000000Z",
    "deleted_at": null
}
```

