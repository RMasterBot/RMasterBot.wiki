# Description
Base of all http/https requests.  
You can send file in POST.  

# Class
Request is the name of this class.  
Request hasn't inheritance.  

## Constructor
Request()  

## Attributes
```
validHttpMethods = ["CHECKOUT", "CONNECT", "COPY", "DELETE", "GET", "HEAD", "LINK", "LOCK", "M-SEARCH", "MERGE",
    "MKACTIVITY", "MKCALENDAR", "MKCOL", "MOVE", "NOTIFY", "OPTIONS", "PATCH", "POST", "PROPFIND", "PROPPATCH", "PURGE",
    "PUT", "REPORT", "SEARCH", "SUBSCRIBE", "TRACE", "UNLINK", "UNLOCK", "UNSUBSCRIBE","VIEW"];

defaultValues = {
    hostname: "",
    httpModule: "http",
    path: "/",
    pathPrefix: "",
    port: 80
  };
```
## Methods
* string checkParameterMethodForRequest(**object** parameters)
* string checkParameterPathForRequest(**object** parameters)
* string checkParameterHostnameForRequest(**object** parameters)
* int checkParameterPortForRequest(**object** parameters)
* string checkParameterHeadersForRequest(**object** parameters)
* string checkParameterGetForRequest(**object** parameters)
* string checkParameterPostForRequest(**object** parameters)
* array checkParameterFilesForRequest(**object** parameters)
* string checkParameterAuthForRequest(**object** parameters)
* string checkParameterHttpModuleForRequest(**object** parameters)
* object formatParametersForRequest(**object** parameters)
* string transformParameterGet(**object** values)
* string transformParameterHeader(**object** values)
* void request(**object** parameters, **function** callback)
* RError RError()

## module.exports
Request