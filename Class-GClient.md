<a name="gclient"></a>
Full name:     **\SKien\Google\GClient**    

---

### Class to connect to the google API using OAuth2 authentication.

This class only usese cURL.

Best practice is to use the OAuth client JSON configuration file,
which can be downloaded from Google Cloud Console, to set all project
and customer specific information (IDs, secrets, URIs).

Create a client configuration at https://console.cloud.google.com


**See Also:**
- <a target="_blank" href="https://console.cloud.google.com">https://console.cloud.google.com</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="get">`GET`|GET request|
|<a name="post">`POST`|POST request|
|<a name="put">`PUT`|PUT request|
|<a name="patch">`PATCH`|PATCH request|
|<a name="delete">`DELETE`|DELETE request|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) ||
| [addScope](#addscope) |Add scope that is neede for following API requests.|
| [buildAuthURL](#buildauthurl) |Build the URL to call the google OAuth2.|
| [fetchJsonResponse](#fetchjsonresponse) |Cleint request to the API.|
| [fetchTokens](#fetchtokens) |Send request to get access and refresh token from a passed auth code.|
| [getAccessToken](#getaccesstoken) |The current set access token.|
| [getAuthHeader](#getauthheader) |Get the OAuth HTTP header for API requests.|
| [getAuthURI](#getauthuri) |Getter for the current auth URI.|
| [getClientID](#getclientid) |Getter for the current client ID.|
| [getClientSecret](#getclientsecret) |Getter for the current client secret.|
| [getLastError](#getlasterror) |Error text if the last API request has failed.|
| [getLastResponseCode](#getlastresponsecode) |Response code of the last API request.|
| [getLastStatus](#getlaststatus) |Status if the last API request has failed.|
| [getProjectID](#getprojectid) |Getter for the current project ID.|
| [getRedirectURI](#getredirecturi) |Getter for the current redirect URI.|
| [getRefreshToken](#getrefreshtoken) |Getter for the current refresh token.|
| [getTokenURI](#gettokenuri) |Getter for the current token URI.|
| [isAccessTokenExpired](#isaccesstokenexpired) |Check, if the actual set access token has expired.|
| [parseHttpHeader](#parsehttpheader) |Parse the header of an HTTP response.|
| [refreshAccessToken](#refreshaccesstoken) |Refresh expired access token.|
| [setAccessToken](#setaccesstoken) |Set a saved access token.|
| [setAuthURI](#setauthuri) |Set the current auth URI.|
| [setClientID](#setclientid) |Set the current client ID.|
| [setClientSecret](#setclientsecret) |Set the current client secret.|
| [setError](#seterror) |Set information about the last error occured.|
| [setLogger](#setlogger) |Set a logger instance.|
| [setOAuthClient](#setoauthclient) |Set the OAuth2 client configuration from the google API console.|
| [setProjectID](#setprojectid) |Set the current project ID.|
| [setRedirectURI](#setredirecturi) |Set the current redirect URI.|
| [setTokenURI](#settokenuri) |Set the current token URI.|

## Methods

### __construct



```php
public GClient::__construct(\Psr\Log\LoggerInterface $oLogger = null)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oLogger` | **\Psr\Log\LoggerInterface**  |  |


[[go to top]](#gclient)

---
### addScope
Add scope that is neede for following API requests.


```php
public GClient::addScope(string|string[] $scope) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `scope` | **string &#124; string[]**  |  |


[[go to top]](#gclient)

---
### buildAuthURL
Build the URL to call the google OAuth2.


```php
public GClient::buildAuthURL(string $strLoginHint = '') : string

```
Description for the $strLoginHint param from google docs: <br/>
> When your application knows which user it is trying to authenticate, it may provide
> this parameter as a hint to the Authentication Server. Passing this hint will either
> pre-fill the email box on the sign-in form or select the proper multi-login session,
> thereby simplifying the login flow.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLoginHint` | **string**  | an **existing** google account to preselect in the login form. |

**Return Type:** *string*



[[go to top]](#gclient)

---
### fetchJsonResponse
Cleint request to the API.


```php
public GClient::fetchJsonResponse(string $strURI, int $iMethod, string[] $aHeader = [], string $data = '') : string|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strURI` | **string**  |  |
| `iMethod` | **int**  |  |
| `aHeader` | **string[]**  |  |
| `data` | **string**  |  |

**Return Type:** *string|false*



[[go to top]](#gclient)

---
### fetchTokens
Send request to get access and refresh token from a passed auth code.


```php
public GClient::fetchTokens(string $strAuthCode) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAuthCode` | **string**  | the code passed from accounts.google.com |

**Return Type:** *bool*



[[go to top]](#gclient)

---
### getAccessToken
The current set access token.


```php
public GClient::getAccessToken() : array

```



**Return Type:** *array*



[[go to top]](#gclient)

---
### getAuthHeader
Get the OAuth HTTP header for API requests.


```php
public GClient::getAuthHeader() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getAuthURI
Getter for the current auth URI.


```php
public GClient::getAuthURI() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getClientID
Getter for the current client ID.


```php
public GClient::getClientID() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getClientSecret
Getter for the current client secret.


```php
public GClient::getClientSecret() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getLastError
Error text if the last API request has failed.


```php
public GClient::getLastError() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getLastResponseCode
Response code of the last API request.


```php
public GClient::getLastResponseCode() : int

```



**Return Type:** *int*



[[go to top]](#gclient)

---
### getLastStatus
Status if the last API request has failed.


```php
public GClient::getLastStatus() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getProjectID
Getter for the current project ID.


```php
public GClient::getProjectID() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getRedirectURI
Getter for the current redirect URI.


```php
public GClient::getRedirectURI() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getRefreshToken
Getter for the current refresh token.


```php
public GClient::getRefreshToken() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### getTokenURI
Getter for the current token URI.


```php
public GClient::getTokenURI() : string

```



**Return Type:** *string*



[[go to top]](#gclient)

---
### isAccessTokenExpired
Check, if the actual set access token has expired.


```php
public GClient::isAccessTokenExpired(int $iOffset = 20) : bool

```
It is recommended to set an offset to give time for the execution of
the next request.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iOffset` | **int**  | additional offset until 'real' expiration |

**Return Type:** *bool*



[[go to top]](#gclient)

---
### parseHttpHeader
Parse the header of an HTTP response.


```php
public GClient::parseHttpHeader(string $strHeader) : array<string,string>

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strHeader` | **string**  |  |

**Return Type:** *array&lt;string,string&gt;*



[[go to top]](#gclient)

---
### refreshAccessToken
Refresh expired access token.


```php
public GClient::refreshAccessToken(string $strRefreshToken) : array

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strRefreshToken` | **string**  |  |

**Return Type:** *array*

new access token

[[go to top]](#gclient)

---
### setAccessToken
Set a saved access token.


```php
public GClient::setAccessToken(string|array $token) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `token` | **string &#124; array**  | accesstoken as string (JSON) or array |


[[go to top]](#gclient)

---
### setAuthURI
Set the current auth URI.


```php
public GClient::setAuthURI(string $strAuthURI) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAuthURI` | **string**  |  |


[[go to top]](#gclient)

---
### setClientID
Set the current client ID.


```php
public GClient::setClientID(string $strClientID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClientID` | **string**  |  |


[[go to top]](#gclient)

---
### setClientSecret
Set the current client secret.


```php
public GClient::setClientSecret(string $strClientSecret) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClientSecret` | **string**  |  |


[[go to top]](#gclient)

---
### setError
Set information about the last error occured.


```php
public GClient::setError(int $iResponseCode, string $strError, string $strStatus) : void

```
If any error can be detected before an API request is made, use this
method to set an reproduceable errormessage.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iResponseCode` | **int**  |  |
| `strError` | **string**  |  |
| `strStatus` | **string**  |  |


[[go to top]](#gclient)

---
### setLogger
Set a logger instance.


```php
public GClient::setLogger(\Psr\Log\LoggerInterface $oLogger) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oLogger` | **\Psr\Log\LoggerInterface**  |  |


[[go to top]](#gclient)

---
### setOAuthClient
Set the OAuth2 client configuration from the google API console.


```php
public GClient::setOAuthClient(string $strOAuthClient) : void

```
The method tries to extract
- $strClientID
- $strProjectID
- $strAuthURI
- $strTokenURI
- $strClientSecret
- $strRedirectURI
from the JSO config file.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strOAuthClient` | **string**  | filename or json-data |


[[go to top]](#gclient)

---
### setProjectID
Set the current project ID.


```php
public GClient::setProjectID(string $strProjectID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strProjectID` | **string**  |  |


[[go to top]](#gclient)

---
### setRedirectURI
Set the current redirect URI.


```php
public GClient::setRedirectURI(string $strRedirectURI) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strRedirectURI` | **string**  |  |


[[go to top]](#gclient)

---
### setTokenURI
Set the current token URI.


```php
public GClient::setTokenURI(string $strTokenURI) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTokenURI` | **string**  |  |


[[go to top]](#gclient)

---

