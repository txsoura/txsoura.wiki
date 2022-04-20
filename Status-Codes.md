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
| 403  | `FORBIDDEN`              | Logged in, but without permission                             |
| 404  | `NOT FOUND`             | Route, URL, or model not found                                |
| 405  | `METHOD NOT ALLOWED`    | Url exists, but not the verb that you are going through (example: POST on the GET route) |
| 422  | `UNPROCESSABLE ENTITY`  | Validation error                                             |
| 429  | `TO MANY REQUEST`       | Too many requests in a short time                            |
| 500  | `INTERNAL SERVER ERROR` | Internal server error                                        |
| 501  | `HTTP NOT IMPLEMENTED`  | In development                                               |
| 502  | `BAD GATEWAY`           | When the server has an error, usually when it gave space limit, ram, Nginx off |
| 503  | `SERVICE UNAVAILABLE`   | Webservice has been shut down (php artisan down)             |
| 504  | `GATEWAY TIMEOUT`       | Took longer than the configured execution time limit         |
