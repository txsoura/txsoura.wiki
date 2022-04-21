Integrate is an option to integrate the guardian with other applications as a microservice in the same major ecosystem, where the connected applications have total control of guardian resources without restrictions.
All Integrate routes start with the `/app/token` prefix, where `app` is the registered app prefix in services & `token` is the generated app token in `.env`.

## Welcome 
This route is used to test the app & see the version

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

## Configure app
To integrate guardian with another app, first you must create a prefix of the application you want to integrate. 

> **Ex:** If my app name is `todo`, my prefix can be `tdo`

Execute the command `php artisan app:key tdo`, after that a key with the name `TDO_KEY` will be generated and added to `.env`. 

After generating the app key, open the services config in:
 ```http
 config/services.php
```
In services config file, scroll down and add an array, with prefix `tdo` as array name and generated `TDO_KEY` as key, how you ca see bellow:
```code
     'tdo' => [
         'key'     => env('TDO_KEY')
     ],
  
```

After that it´s done, after that your guardian requests should start with `/tdo/TDO_KEY/`, where `TDO_KEY` must be replaced with the key.
