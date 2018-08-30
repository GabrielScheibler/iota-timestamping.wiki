# IOTA-Timestamping

## Table of Contents
1. [API-Calls](#api-calls)
	- [getTimestamp](#gettimestamp)
	- [postTimestamp](#posttimestamp)
	- [getApiState](#getapistate)
	- [getAddress](#getaddress)
2. [Models](#models)
	- [AddressResponse](#addressresponse)
	- [ApiStateResponse](#apistateresponse)
	- [ResponseDto](#responsedto)
	- [TimestampDto](#timestampdto)
	- [TimestampListDto](#timestamplistdto)
	- [TimestampPostRequest](#timestamppostrequest)
3. [Response Errors](#response-errors)

<br><br>

# API-Calls
<br>





## *getTimestamp*
Finds and returns the timestamps in the tangle, verifying the passed hash, as well as the iota address corresponding to the hash.
```http
GET /timestamp/{hash}
```

<br>

### Parameters
|  Parameter  |  Type  |  Description  |  Pass  |
|-------------|:------:|---------------|:------:|
|hash|String|a sha-256 hash value in hex representation|path|

<br>

### Response
|  Parameter  |  Type  |  Description  |  Pass  |
|-------------|:------:|---------------|:------:|
|200|[ResponseDto](#responsedto)<[TimestampListDto](#timestampdto)\>|ResponseDto wrapping Data and Error Information|body|

<br>

### Example
*Request URL*
```http
GET /timestamp/cd66e3b26c4ba7347791bbd71647fdc3265bddfa29c921d81e270ccd47745e5f
```

*Response body*
```json
{
    "data": {
        "hash_string": "cd66e3b26c4ba7347791bbd71647fdc3265bddfa29c921d81e270ccd47745e5f",
        "address": "PGUCKHPF9DUBEFYAKDJEYFZGV9QBJIFGKAJCEHGINALGFA9HCALAL9PGQBHDMCNC99999999999999999",
        "timestamps": [
            {
                "confirm_status": true,
                "timestamp": 1534874864000,
                "address": "PGUCKHPF9DUBEFYAKDJEYFZGV9QBJIFGKAJCEHGINALGFA9HCALAL9PGQBHDMCNC99999999999999999",
                "transaction": "BW9YANDMNVNFWZSUCWIBWIWSBOLGJKAATBOSZLBOECWEBYCWCAMIQYGACFBORUELXNAUNPQLOKSJZ9999"
            }
        ]
    },
    "error_code": 200,
    "error_message": "OK"
}
```
---
<br>
<br>





## *postTimestamp*
A timestamp for the given hash is created in the Tangle. The request returns the timestamps in the tangle, verifying the passed hash. 

```http
POST /timestamp/create
```
<br>

### Parameters
|  Parameter  |  Type  |  Description  |  Pass  |
|-------------|:------:|---------------|:------:|
|timestampPostDto|[TimestampPostRequest](#timestamppostrequest)|a RequestDto for the post request.|body|

<br>

### Response
|  Parameter  |  Type  |  Description  |  Pass  |
|-------------|:------:|---------------|:------:|
|200|[ResponseDto](#responsedto)<[TimestampListDto](#timestampdto)\>|ResponseDto wrapping Data and Error Information|body|

<br>

### Example
*Request URL*
```http
POST /timestamp/create
```
*Request body*
```json
{
	"hash":"cd66e3b26c4ba73477914bd71648fdd3265bddfa29c921392e370dcd47745e55",
	"transfer_amount":0
}
```
<br>

*Response body*
```json
{
    "data": {
        "hash": "cd66e3b26c4ba7347791bbd71647fdc3265bddfa29c921d81e270ccd47745e5f",
        "address": "PGUCKHPF9DUBEFYAKDJEYFZGV9QBJIFGKAJCEHGINALGFA9HCALAL9PGQBHDMCNC99999999999999999",
        "timestamps": [
            {
                "confirm_status": true,
                "timestamp": 1534874864000,
                "address": "PGUCKHPF9DUBEFYAKDJEYFZGV9QBJIFGKAJCEHGINALGFA9HCALAL9PGQBHDMCNC99999999999999999",
                "transaction": "BW9YANDMNVNFWZSUCWIBWIWSBOLGJKAATBOSZLBOECWEBYCWCAMIQYGACFBORUELXNAUNPQLOKSJZ9999"
            }
        ]
    },
    "error_code": 200,
    "error_message": "OK"
}
```
---
<br>
<br>





## *getApiState*
Returns information about the state of the api.
Can be used to check if the Api is busy.
If the Api is busy it will not accept postTimestamp or getTimestamp requests.

```http
GET /state
```
<br>

### Parameters
No parameters

<br>

### Response
|  Parameter  |  Type  |  Description  |  Pass  |
|-------------|:------:|---------------|:------:|
|200|[ResponseDto](#responsedto)<[ApiStateResponse](#apistateresponse)\>|ResponseDto wrapping Data and Error Information|body|

<br>

### Example
*Request URL*
```http
GET /state
```

<br>

*Response body*
```json
{
    "data": {
        "busy": false,
        "time_started": 1535626747713
    },
    "error_code": 200,
    "error_message": "OK"
}
```
---
<br>
<br>




## *getAddress*
Translates the given hash into an iota address.
Timestamps verifying the hash will be posted to this address.

```http
GET /address/{hash}
```

<br>

### Parameters
|  Parameter  |  Type  |  Description  |  Pass  |
|-------------|:------:|---------------|:------:|
|hash|String|a sha-256 hash value in hex representation|path|

<br>

### Response
|  Parameter  |  Type  |  Description  |  Pass  |
|-------------|:------:|---------------|:------:|
|200|[ResponseDto](#responsedto)<[AddressResponse](#addressresponse)\>|ResponseDto wrapping Data and Error Information|body|

<br>

### Example

*Request URL*
```http
GET /address/cd66e3b26c4ba7347791bbd71648fdc3265bddfa29c921d91e370ccd47745e55
```

*Response body*
```json
{
    "data": {
        "address": "PGUCKHPF9DUBEFYAKDJEYFZGV9RBJIFGKAJCEHGINALGFAAHCAABL9PGQBHDMCDC99999999999999999",
        "hash": "cd66e3b26c4ba7347791bbd71648fdc3265bddfa29c921d91e370ccd47745e55"
    },
    "error_code": 200,
    "error_message": "OK"
}
```
---
<br>
<br>





# Models
<br>

## AddressResponse
ResponseObject for the [getAddress](#getaddress) request.

<br>

### Fields
|  Field  |  Type  |  Description  |
|---------|:------:|---------------|
|address|String|iota address generated from the hash|
|hash|String|the passed sha-256 hash|

<br>

### Example

```
{
 "address": "PGUCKHPF9DUBEFYAKDJEYFZGV9RBJIFGKAJCEHGINALGFAAHCAABL9PGQBHDMCDC99999999999999999",
 "hash": "cd66e3b26c4ba7347791bbd71648fdc3265bddfa29c921d91e370ccd47745e55"
}

```
---
<br>
<br>



## ApiStateResponse
ResponseObject for the [getApiState](#getapistate) request.

<br>

### Fields
|  Field  |  Type  |  Description  |
|---------|:------:|---------------|
|busy|boolean|expresses if API is currently busy processing another request|
|time_started|Int64|timestamp im millis when the API was started|

<br>

### Example

```
{
 "busy": false,
 "time_started": 1535637450250
}

```
---
<br>
<br>




## ResponseDto
Response Wrapper for all responses, wrapping requested data and error information.

<br>

### Fields
|  Field  |  Type  |  Description  |
|---------|:------:|---------------|
|data|<T\>|contains the requested data of type T. Is null if error has occurred|
|error_code|Int32| http status code|
|error_message|String|message giving more information about the occurred error|

<br>

### Example

```
{
    "data": {
        "address": "PGUCKHPF9DUBEFYAKDJEYFZGV9RBJIFGKAJCEHGINALGFAAHCAABL9PGQBHDMCDC99999999999999999",
        "hash": "cd66e3b26c4ba7347791bbd71648fdc3265bddfa29c921d91e370ccd47745e55"
    },
    "error_code": 200,
    "error_message": "OK"
}

```
---
<br>
<br>



## TimestampDto
Dto containing information about a timestamp.

<br>

### Fields
|  Field  |  Type  |  Description  |
|---------|:------:|---------------|
|confirm_status|boolean|is true if the timestamp has been confirmed by the iota network|
|timestamp|Int64|the post time of the timestamp in milliseconds|
|address|String|address to which the timestamp was posted|
|transaction|String|the transaction hash of the timestamp transaction|

<br>

### Example

```
{
 "confirm_status": true,
 "timestamp": 1535591831000,
 "address": "PGUCKHPF9DUBEFYAKDJEUBZGV9RBJIVGKAJCEHGINALGFACBSAABM9PGQBHDMCDC99999999999999999",
 "transaction": "VKDAZK9SFXZNCEUVAJMQLNAQ9O9F9M99CQSQHPWYRUSDGKUPUHABVJHZNRITRFWRC9QNKEYZGAZ9A9999"
}

```
---
<br>
<br>



## TimestampListDto
Dto containing information about all timestamps confirming a hash.

<br>

### Fields
|  Field  |  Type  |  Description  |
|---------|:------:|---------------|
|hash|String|the sha-256 hash value in hex representation, for which confirming timestamps are requested|
|address|String|the iota address that corresponds to this hash|
|timestamps|List<[TimestampDto](#timestampdto)\>|list of all timestamps found, confirming this hash|

<br>

### Example

```
{
        "hash": "cd66e3b26c4ba73477914bd71648fdd3265bddfa29c921392e370dcd47745e55",
        "address": "PGUCKHPF9DUBEFYAKDJEUBZGV9RBJIVGKAJCEHGINALGFACBSAABM9PGQBHDMCDC99999999999999999",
        "timestamps": [
            {
                "confirm_status": true,
                "timestamp": 1535591831000,
                "address": "PGUCKHPF9DUBEFYAKDJEUBZGV9RBJIVGKAJCEHGINALGFACBSAABM9PGQBHDMCDC99999999999999999",
                "transaction": "VKDAZK9SFXZNCEUVAJMQLNAQ9O9F9M99CQSQHPWYRUSDGKUPUHABVJHZNRITRFWRC9QNKEYZGAZ9A9999"
            },
            {
                "confirm_status": true,
                "timestamp": 1535590873000,
                "address": "PGUCKHPF9DUBEFYAKDJEUBZGV9RBJIVGKAJCEHGINALGFACBSAABM9PGQBHDMCDC99999999999999999",
                "transaction": "SUKFNUITAVCNUSEXUUHTDSTZ99DSJEBYWHSUUHRGRBXVBHKBDWURMNFCYOXQJISQHBH9JJCOTYVX99999"
            }
    ]
}

```
---
<br>
<br>




## TimestampPostRequest
RequestObject for the [postTimestamp](#posttimestamp) request.

<br>

### Fields
|  Field  |  Type  |  Description  |
|---------|:------:|---------------|
|hash|String|sha-256 hash in hex representation to be verified by a new timestamp|
|iota_amount|Int64|amount of iota to be used in the transaction to possibly speed up the confirmation process. Can be null|

<br>

### Example

```
{
 "hash": "cd66e3b26c4ba73477914bd71648fdd3265bddfa29c921392e370dcd47745e55",
 "iota_amount": 0
}

```
---
<br>
<br>


# Response Errors
The API will always return a [ResponseDto](#responsedto) with status code 200. This [ResponseDto](#responsedto) contains the requested data or information about the occurred error. Following errors can be returned occur.

|  Code  |  Message  |  Interpretation  |
|--------|---------|-----------|
|400|Bad Request|There was a problem with the request (malformed data, etc.)|
|420|Method Failed|The execution of the request failed|
|500|Internal Error|An error on the server occurred|
|503|Service Unavailable|The server is currently busy processing another request|
|504|Gateway Timeaout|Timed out while trying to connect to the iota network|


