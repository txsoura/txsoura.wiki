## Translation

The default app language is `en`, and has available `['en','pt','es']` with possibility to add more. To change the language, you must make a request with a `Locale` header.

```http
GET /api/v1/addresses
```

| Header   | Type     | Value | Description                                                 |
| :------- | :------- | :---- | :---------------------------------------------------------- |
| `Locale` | `string` | pt    | This a option feature, you must provide `en` , `es` or `pt` |
<br/>

`PS:` The selected locale will only be used in non-authenticated routes. In private routes, the locale will be the authenticated user-preferred language
