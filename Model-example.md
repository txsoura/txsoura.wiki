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

The `Role` is a object, their format can be found at their documentation page.

The `UserStatus`, `UserLang` and `TwoFactorProvider` are enums, their possible values can be found at their documentation page.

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
