<a name="Request"></a>

## Request
**Kind**: global class  

* [Request](#Request)
    * [new Request()](#new_Request_new)
    * _instance_
        * [.validHttpMethods](#Request+validHttpMethods)
        * [.defaultValues](#Request+defaultValues)
        * [.extractParameterMethodForRequest(parameters)](#Request+extractParameterMethodForRequest) ⇒ <code>string</code>
        * [.extractParameterPathForRequest(parameters)](#Request+extractParameterPathForRequest) ⇒ <code>string</code>
        * [.extractParameterHostnameForRequest(parameters)](#Request+extractParameterHostnameForRequest) ⇒ <code>string</code>
        * [.extractParameterPortForRequest(parameters)](#Request+extractParameterPortForRequest) ⇒ <code>int</code>
        * [.extractParameterHeadersForRequest(parameters)](#Request+extractParameterHeadersForRequest) ⇒ <code>object</code>
        * [.extractParameterGetForRequest(parameters)](#Request+extractParameterGetForRequest) ⇒ <code>object</code>
        * [.checkParameterPostForRequest(parameters)](#Request+checkParameterPostForRequest) ⇒ <code>object</code>
        * [.extractParameterFilesForRequest(parameters)](#Request+extractParameterFilesForRequest) ⇒ <code>object</code>
        * [.extractParameterAuthForRequest(parameters)](#Request+extractParameterAuthForRequest) ⇒ <code>string</code>
        * [.extractParameterHttpModuleForRequest(parameters)](#Request+extractParameterHttpModuleForRequest) ⇒ <code>string</code>
        * [.formatParametersForRequest(parameters)](#Request+formatParametersForRequest) ⇒ <code>[CleanParameters](#Request..CleanParameters)</code>
        * [.transformParameterGet(values)](#Request+transformParameterGet) ⇒ <code>string</code>
        * [.request(parameters, callback)](#Request+request)
        * [.RError()](#Request+RError) ⇒ <code>RError</code>
    * _inner_
        * [~DefaultValues](#Request..DefaultValues) : <code>Object</code>
        * [~RawParameters](#Request..RawParameters) : <code>Object</code>
        * [~CleanParameters](#Request..CleanParameters) : <code>Object</code>
        * [~Response](#Request..Response) : <code>Object</code>
        * [~requestCallback](#Request..requestCallback) : <code>function</code>

<a name="new_Request_new"></a>

### new Request()
Make a HTTP Request

<a name="Request+validHttpMethods"></a>

### request.validHttpMethods
List of Valid Http Methods

**Kind**: instance property of <code>[Request](#Request)</code>  
**Properties**

| Type |
| --- |
| <code>Array.&lt;string&gt;</code> | 

<a name="Request+defaultValues"></a>

### request.defaultValues
Default values

**Kind**: instance property of <code>[Request](#Request)</code>  
**Properties**

| Type |
| --- |
| <code>[DefaultValues](#Request..DefaultValues)</code> | 

<a name="Request+extractParameterMethodForRequest"></a>

### request.extractParameterMethodForRequest(parameters) ⇒ <code>string</code>
Extract "method" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>string</code> - A validate Methods belong to validHttpMethods  
**Throws**:

- <code>RError</code> REQ-000 parameters empty
- <code>RError</code> REQ-001 method not a string
- <code>RError</code> REQ-002 method empty
- <code>RError</code> REQ-003 method invalid


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterPathForRequest"></a>

### request.extractParameterPathForRequest(parameters) ⇒ <code>string</code>
Extract "prefix" and "path" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>string</code> - Concat prefix and path  
**Throws**:

- <code>RError</code> REQ-004 parameters empty
- <code>RError</code> REQ-005 path not a string
- <code>RError</code> REQ-006 pathPrefix not a string


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterHostnameForRequest"></a>

### request.extractParameterHostnameForRequest(parameters) ⇒ <code>string</code>
Extract "hostname" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>string</code> - Hostname  
**Throws**:

- <code>RError</code> REQ-007 parameters empty
- <code>RError</code> REQ-008 hostname not a string
- <code>RError</code> REQ-009 hostname empty


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterPortForRequest"></a>

### request.extractParameterPortForRequest(parameters) ⇒ <code>int</code>
Extract "port" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>int</code> - Port  
**Throws**:

- <code>RError</code> REQ-010 parameters empty
- <code>RError</code> REQ-011 port not a number
- <code>RError</code> REQ-012 port invalid


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterHeadersForRequest"></a>

### request.extractParameterHeadersForRequest(parameters) ⇒ <code>object</code>
Extract "headers" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>object</code> - Literal object Headers  
**Throws**:

- <code>RError</code> REQ-013 parameters empty
- <code>RError</code> REQ-014 headers invalid


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterGetForRequest"></a>

### request.extractParameterGetForRequest(parameters) ⇒ <code>object</code>
Extract "get" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>object</code> - Literal object Get  
**Throws**:

- <code>RError</code> REQ-015 parameters empty
- <code>RError</code> REQ-016 get invalid


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+checkParameterPostForRequest"></a>

### request.checkParameterPostForRequest(parameters) ⇒ <code>object</code>
Extract "post" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>object</code> - Literal object Post  
**Throws**:

- <code>RError</code> REQ-017 parameters empty
- <code>RError</code> REQ-018 post invalid


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterFilesForRequest"></a>

### request.extractParameterFilesForRequest(parameters) ⇒ <code>object</code>
Extract "files" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>object</code> - Literal object Files  
**Throws**:

- <code>RError</code> REQ-019 parameters empty
- <code>RError</code> REQ-020 files invalid
- <code>RError</code> REQ-021 file not found
- <code>RError</code> REQ-022 file error


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterAuthForRequest"></a>

### request.extractParameterAuthForRequest(parameters) ⇒ <code>string</code>
Extract "auth" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>string</code> - Auth  
**Throws**:

- <code>RError</code> REQ-023 parameters empty
- <code>RError</code> REQ-024 auth (basic) invalid


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+extractParameterHttpModuleForRequest"></a>

### request.extractParameterHttpModuleForRequest(parameters) ⇒ <code>string</code>
Extract "HttpModule" from parameters

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>string</code> - HttpModule  
**Throws**:

- <code>RError</code> REQ-025 parameters empty
- <code>RError</code> REQ-026 httpModule invalid


| Param | Type |
| --- | --- |
| parameters | <code>object</code> | 

<a name="Request+formatParametersForRequest"></a>

### request.formatParametersForRequest(parameters) ⇒ <code>[CleanParameters](#Request..CleanParameters)</code>
Format parameters for Request

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[CleanParameters](#Request..CleanParameters)</code> - Parameters  

| Param | Type |
| --- | --- |
| parameters | <code>[RawParameters](#Request..RawParameters)</code> | 

<a name="Request+transformParameterGet"></a>

### request.transformParameterGet(values) ⇒ <code>string</code>
Transform get object to query string

**Kind**: instance method of <code>[Request](#Request)</code>  

| Param | Type |
| --- | --- |
| values | <code>object</code> | 

<a name="Request+request"></a>

### request.request(parameters, callback)
Do the Request

**Kind**: instance method of <code>[Request](#Request)</code>  
**Throws**:

- <code>RError</code> REQ-027 readStreamFile error


| Param | Type |
| --- | --- |
| parameters | <code>[CleanParameters](#Request..CleanParameters)</code> | 
| callback | <code>[requestCallback](#Request..requestCallback)</code> | 

<a name="Request+RError"></a>

### request.RError() ⇒ <code>RError</code>
Create a RError object for Exception

**Kind**: instance method of <code>[Request](#Request)</code>  
<a name="Request..DefaultValues"></a>

### Request~DefaultValues : <code>Object</code>
Default values

**Kind**: inner typedef of <code>[Request](#Request)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| hostname | <code>string</code> | <code>&quot;&quot;</code> | Hostname |
| httpModule | <code>string</code> | <code>&quot;http&quot;</code> | Http module from nodejs |
| path | <code>string</code> | <code>&quot;/&quot;</code> | Path |
| pathPrefix | <code>string</code> | <code>&quot;&quot;</code> | Prefix to path |
| port | <code>int</code> | <code>80</code> | Port |

<a name="Request..RawParameters"></a>

### Request~RawParameters : <code>Object</code>
Raw Parameters

**Kind**: inner typedef of <code>[Request](#Request)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| method | <code>string</code> | Method |
| path | <code>string</code> | Path |
| hostname | <code>string</code> &#124; <code>undefined</code> | Hostname |
| port | <code>int</code> &#124; <code>undefined</code> | Port |
| headers | <code>Object</code> &#124; <code>undefined</code> | Headers |
| get | <code>Object</code> &#124; <code>undefined</code> | Get |
| post | <code>Object</code> &#124; <code>undefined</code> | Post |
| files | <code>Object</code> &#124; <code>undefined</code> | Files |
| auth | <code>string</code> &#124; <code>undefined</code> | Auth |
| httpModule | <code>string</code> &#124; <code>undefined</code> | Http module from nodejs |

<a name="Request..CleanParameters"></a>

### Request~CleanParameters : <code>Object</code>
Clean Parameters

**Kind**: inner typedef of <code>[Request](#Request)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| method | <code>string</code> | Method |
| path | <code>string</code> | Path |
| hostname | <code>string</code> | Hostname |
| port | <code>int</code> | Port |
| headers | <code>Object</code> | Headers |
| get | <code>Object</code> | Get |
| post | <code>Object</code> | Post |
| files | <code>Object</code> | Files |
| auth | <code>string</code> | Auth |
| httpModule | <code>string</code> | Http module from nodejs |

<a name="Request..Response"></a>

### Request~Response : <code>Object</code>
Response from request send to callback

**Kind**: inner typedef of <code>[Request](#Request)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| statusCode | <code>int</code> | Status Code from request |
| headers | <code>Object</code> | Headers from request |
| data | <code>string</code> | Data from request |

<a name="Request..requestCallback"></a>

### Request~requestCallback : <code>function</code>
This callback is displayed as part of the Request class.

**Kind**: inner typedef of <code>[Request](#Request)</code>  

| Param | Type | Description |
| --- | --- | --- |
| error | <code>Error</code> &#124; <code>null</code> | Error |
| response | <code>[Response](#Request..Response)</code> &#124; <code>null</code> | Response |
