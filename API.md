

## Welcome 

These routes are used to test the app & see the app version:

`API:`

```http
GET /api/v1/
```

`Access Token:`

```http
GET /access/tokens/v1/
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

All private `API` and `Access Token` routes require a bearer token in the header.

```http
GET /api/v1/addresses
```

| Header          | Type     | Value            | Description                                    |
| :-------------- | :------- | :--------------- | :--------------------------------------------- |
| `Authorization` | `string` | Bearer {{token}} | **Required**. Your bearer authentication token |
<br/>

## Translation

The default app language is `en`, and has available `['en','pt','es']` with the possibility to add more. To change the language, you must make a request with a `Locale` header.

```http
GET /api/v1/addresses
```

| Header   | Type     | Value | Description                                                 |
| :------- | :------- | :---- | :---------------------------------------------------------- |
| `Locale` | `string` | pt    | This a option feature, you must provide `en` , `es` or `pt` |
<br/>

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

## Status Codes

API returns the following status codes:

| Code | Status                  | Description                                                  |
| :--- | :---------------------- | :----------------------------------------------------------- |
| 200  | `OK`                    | OK                                                           |
| 201  | `CREATED`               | Created successfully                                         |
| 202  | `ACCEPTED`              | Request accepted and will be processed soon                                         |
| 204  | `NO CONTENT`              | There is no content for this request                                         |
| 400  | `BAD REQUEST`           | The server cannot process the request due to a client error (example: malformed request syntax) |
| 401  | `UNAUTHORIZED`          | Not logged in, no token expired or invalid token            |
| 403  | `FORBIDEN`              | Logged in, but without permission                             |
| 404  | `NOT FOUND`             | Route, URL, or model not found                                |
| 405  | `METHOD NOT ALLOWED`    | Url exists, but not verb that you are going through (example: POST on the GET route) |
| 422  | `UNPROCESSABLE ENTITY`  | Validation error                                             |
| 429  | `TO MANY REQUEST`       | Too many requests in a short time                            |
| 500  | `INTERNAL SERVER ERROR` | Internal server error                                        |
| 501  | `HTTP NOT IMPLEMENTED`  | In development                                               |
| 502  | `BAD GATEWAY`           | When the server has an error, usually when it gave space limit, ram, Nginx off |
| 503  | `SERVICE UNAVAILABLE`   | Webservice has been shut down (PHP artisan down)             |
| 504  | `GATEWAY TIMEOUT`       | Took longer than the configured execution time limit         |


# Simple CRUD API structure

## CRUD

 Below is a table with base routes of APIs for a CRUD:

| METHOD    | URI                   | NAME              |
| --------- | --------------------- | ----------------- |
| GET HEAD  | api/v1/exchanges      | exchanges.index   |
| POST      | api/v1/exchanges      | exchanges.store   |
| GET HEAD  | api/v1/exchanges/{id} | exchanges.show    |
| PUT PATCH | api/v1/exchanges/{id} | exchanges.update  |
| DELETE    | api/v1/exchanges/{id} | exchanges.destroy |


## Soft Delete

In some cases, generally, when the model in question is part of the main functionality of the system, we do not want to lose the model's activity trail so we prefer to work with * SOFT DELETE *, which consists of activating or deactivating the model. This practice is very common in the case of customers or products, in this case in addition to traditional methods, two more must be created, they are:

| METHOD | URI                           | NAME              |
| ------ | ----------------------------- | ----------------- |
| DELETE    | api/v1/exchanges/{id}/force | exchanges.forceDestroy |
| PUT    | api/v1/exchanges/{id}/restore | exchanges.restore |


**Note**: In APIs that use SOFT DELETE by default, listings should only bring active models.

In the case of APIS that choose to use SOFT DELETE, the API by default will only list active models and that is why two important filters that must be created are:

- `?onlyTrashed=1`: return only deactivated models
- `?withTrashed=1`: return models of all status (active and deactivated)

# Default query params

## Model example

```typescript
interface Post{
   id: number;
   title: string; 
   conten: string;
   rating: number; 
   updated_at:string
   created_at:string;    
   deleted_at:string; // when has SoftDelete
}
```

## Include 

Whenever the `include` parameter is passed, the requested type will be included in the response object.

```http
GET api/v1/addresses?include=city
```

you can use chaining, in which case cities and states will be added, with another country object aligned.

`include=city.state.country`  

More than one include can be combined using the comma `(,)` to separate

`include=city.state.country,users`  

**P.S**: Remember that whenever the include is in the singular, it will be a simple object, when in the plural an array of objects will be passed.
<br/>

## Query search

Example: `?q=a`

They will make queries with operator * like * in several columns of the entity, in the case above, it would generate the following query in sql:

```sql
select * from title like “%a%” OR content like “%a%”
```


## Conditional query

### Multiple

Example: `?title=my title&rating=3` 

Most of the time the names of the model attributes can be used as a conditional rule. (notice the **AND** here):

```sql
select * from title = “my title” AND rating = 3”
```



### Single



Example: `?categoria_id=1` 

To filter the list by other related models, usually represented by model_id or models_ids, for example, to filter a list and models by category.

Remember that whenever the parameter in question is in the singular, you should receive only one id, and when in the plural you will receive an array of ids.

```sql
select * from model where categoria_id = 3
```



## Sort 

Example: `?sort=-rating,created_at`

Sorts the results. To use descending order we use the `-` sign in front of the attribute, and for ascending order, just remove the front sign. In addition, it is possible to use more than one sorting parameter by separating them with a comma.

```sql
select * from order by rating DESC, created_at ASC”
```

# Filter by date

Example: `?date_column=created_at&date_start=2018-05-05&date_end=2019-05-05` 

Filters the data by date ranges, in this case, all the records from 05/05/2018 to 05/05/2019 using as a parameter a `created_at` column that represents the creation date.

You can also specify the time, valid formats:  `Y-m-d` ou  `Y-m-d H:i` ou `Y-m-d H:i:s`

Of these 3 parameters, the only one that is mandatory is `date_column`:

- When passing just `date_start` will bring records from this date forward;
- When passing only `date_end` will bring records less than or equal to the date. 

```sql
select * from created_at >= "2018-05-05" AND created_at <= "2019-05-05”
```

# Filter by value

Example: `?value_column=rating&value_min=2&value_max=4` 

In a similar way to the filter by date, it is first necessary to specify which column should be consulted through the `value_column`, and in the sequence, it informs the interval, in this case, all the records with a rating between 2 and 4.
Valid formats: float, int

Of these 3 parameters, the only one that is mandatory is `value_column`:

- When passing only `value_min` will bring records greater or equal;
- When passing only `value_max` will bring records smaller or equal;

```sql
select * from rating >= 2 AND rating <= 4
```

# Limit

Example: `?take=5`

This parameter determines the maximum number of results you want for your search, in the case of the example I want 5 results. This parameter can be combined with the others to determine the number of results.

```sql
select * from limit 5
```

# Paginate

Example: `?paginate=5&page=1`

Configures the pagination of the results with the parameter `paginate` responsible for determining the number of results per page and` page` for determining the page in question that you want.

In the case of the example above, you should page every 5 results starting from page 1.
The `page` parameter is optional.

In this case, the server's response will be slightly different to allow a paging object to be built, see:

### Interface example 

```typescript
export interface Links {
    first: string;
    last: string;
    prev?: any;
    next: string;
}

export interface MetaLinks {
    url?: string;
    label: string;
    active: boolean;
}

export interface Meta {
    current_page: number;
    from: number;
    last_page: number;
    links: MetaLinks
    path: string;
    per_page: string;
    to: number;
    total: number;
}

export interface ResponsePaginate<T> {
    data: T[];
    links: Links;
    meta: Meta;
}

```



### JSON example:

```json
{
    "data": [...],
    "links": {
        "first": "http://laravel.test/api/v1/users?paginate=5&page=1",
        "last": "http://laravel.test/api/v1/users?paginate=5&page=2",
        "prev": null,
        "next": "http://laravel.test/api/v1/users?paginate=5&page=2"
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 2,
         "links": [
      {
        "url": null,
        "label": "&laquo; Previous",
        "active": false
      },
      {
        "url": "http:\/\/localhost:81\/api\/users?page=1",
        "label": "1",
        "active": true
      },
      {
        "url": "http:\/\/localhost:81\/api\/users?page=2",
        "label": "2",
        "active": false
      },
      {
        "url": "http:\/\/localhost:81\/api\/users?page=3",
        "label": "3",
        "active": false
      },
      {
        "url": "http:\/\/localhost:81\/api\/users?page=2",
        "label": "Next &raquo;",
        "active": false
      }
    ],
        "path": "http://laravel.test/api/v1/users",
        "per_page": "5",
        "to": 5,
        "total": 10
    }
}

```

## Filter 

Example: `?filter=bestRatingOfWeek`

Esses filtros são muito particular de cada projeto, e o mesmo tem que ser solicitado a criação para o dev backend, mais no geral toda vez que se precisa de uma consulta mais avançada pode ser usando esse apelo de filter, também pode ser passado mais de um filtro usando o separado pipe (|) 

Nesse exemplo a cima  é provavel que eu faria uma consulta nos posts com rating 4 e 5 rankeado na última semana.  Sempre que tiver um filtro disponivel tentar colocar no cabeçalho do postman.
