User has the following structure:

```php
{
  id: int,
  name: string,
  email: string,
  email_verified_at: dateTime,
  cellphone: int,
  cellphone_verified_at: dateTime,
  password: string,
  status: UserStatus,
  lang: UserLang,
  two_factor_provider: TwoFactorProvider,
  two_factor_enabled: boolean
  role_id: int,
  role: Role,
  remember_token: string,
  fcm_token: string,
  avatar: string,
  created_at: dateTime,
  updated_at: dateTime,
  deleted_at: dateTime
}
```

The `Role` is an object, their format can be found on their documentation page.

The `UserStatus`, `UserLang`, and `TwoFactorProvider` are enums, their possible values can be found at their documentation page.

## Routes

Bellow the `user` route list:

| METHOD    | URI                 | NAME          |
| --------- | ------------------- | ------------- |
| GET HEAD  | /users              | users.index   |
| POST      | /users              | users.store   |
| GET HEAD  | /users/{id}         | users.show    |
| PUT PATCH | /users/{id}         | users.update  |
| DELETE    | /users/{id}         | users.destroy |
| PUT PATCH | /users/{id}/approve | users.approve |
| PUT PATCH | /users/{id}/block   | users.block   |


### Soft Delete

In some cases, generally, when the model in question is part of the main functionality of the system, we do not want to lose the model's activity trail so we prefer to work with * SOFT DELETE *, which consists of activating or deactivating the model. This practice is very common in the case of customers or products, in this case in addition to traditional methods, two more must be created, they are:

| METHOD | URI                           | NAME              |
| ------ | ----------------------------- | ----------------- |
| DELETE    | users/{id}/destroy | users.forceDestroy |
| PUT    | users/{id}/restore | users.restore |


**Note**: In APIs that use SOFT DELETE by default, listings should only bring active models.

### Response

```json
{
  "id": 9,
  "name": "Helon",
  "avatar": "https://lh3.googleusercontent.com/a-/AOh14Gh6hmLyCZXH8yc3Y29YwU253nVijKi7fN0Bv7Td=s96-c",
  "email": "henrique@makepro.com.br",
  "cellphone": 32676785446,
  "status": "pendent",
  "role": "customer",
  "two_factor_enabled":false
  "email_verified_at": "2021-03-30T14:11:03.000000Z",
  "cellphone_verified_at": "2021-03-30T14:11:03.000000Z",
  "fcm_token": null,
  "lang": "pt",
  "created_at": "2021-03-30T14:11:03.000000Z",
  "updated_at": "2021-03-30T14:11:03.000000Z",
  "deleted_at": null
}
```
