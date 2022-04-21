

## Welcome 

This routes, are used to test the app & see the app version:

`API:`

```http
GET /api/v1/
```

`Access Token:`

```http
GET /access/tokens/v1/
```

`Integrate:`
```http
GET /app/token/
```

### Response

```javascript
 {
   "name":"app name",
   "version":"0.12.11.1",
   "locale":"pt"
 }
```
<br/>

## Authorization

All private `API` and `Access Token` routes require a bearer token in header.

```http
GET /api/v1/addresses
```

| Header          | Type     | Value            | Description                                    |
| :-------------- | :------- | :--------------- | :--------------------------------------------- |
| `Authorization` | `string` | Bearer {{token}} | **Required**. Your bearer authentication token |
<br/>

## Routes prefixes
All routes should be prefixed with the frontend app. The available options are `admin` and `app`. If the request came from `admin` must be like this:

```http
GET /api/v1/admin/addresses
```

## Responses

Many API endpoints return the JSON representation of the resources created or edited. However, if an invalid request is submitted, or some other error occurs, returns a JSON response in the following format:

```javascript
{
  "message" : string,
  "error" : string,
  "errors": json,
  "data"    : string
}
```

The `message` attribute describes if the transaction was successful or not.

The `error`  attribute contains a message commonly used to indicate errors.

The `errors`  attribute contains a JSON commonly used to indicate validations errors.

The `data` attribute contains any other metadata associated with the response. This will be an escaped string containing JSON data.
<br/>