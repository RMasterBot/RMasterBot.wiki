# Documentation
API Endpoints Description

## Usage
```
node doc <application>                                 list all endpoints
node doc <application> <http_method>                   list all endpoints using given method
node doc <application> <endpoint_url>                  endpoint detail
node doc <application> <http_method> <endpoint_url>    endpoint detail using given method
node doc <application> parameters                      list all parameters
```

## Options
| Argument      | Description                       |
| ------------- | :---------------------------------|
| application   | use specific application network  |
| http_method   | get, post, patch, delete          |
| endpoint_url  | /v1/me/                           |