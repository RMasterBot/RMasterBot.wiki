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
* string checkParameterMethodForRequestApi(**object** parameters)
* string checkParameterPathForRequestApi(**object** parameters)
* string checkParameterHostnameForRequestApi(**object** parameters)
* int checkParameterPortForRequestApi(**object** parameters)
* string checkParameterHeadersForRequestApi(**object** parameters)
* string checkParameterGetForRequestApi(**object** parameters)
* string checkParameterPostForRequestApi(**object** parameters)
* array checkParameterFilesForRequestApi(**object** parameters)
* string checkParameterAuthForRequestApi(**object** parameters)
* string checkParameterHttpModuleForRequestApi(**object** parameters)
* object formatParametersForRequestApi(**object** parameters)
* string transformParameterGet(**object** values)
* string transformParameterHeader(**object** values)
* void requestApi(**object** parameters, **function** callback)
* exception RError()

## module.exports
Request