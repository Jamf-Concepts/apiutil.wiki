![](./images/jamfapiIcon.png)


## The jamfapi Command Line Utility

jamfapi(1)

### NAME  

jamfapi – A command-line tool for interacting with Jamf APIs.

### SYNOPSIS  

```sh
jamfapi [OPTIONS]
```

### DESCRIPTION  

jamfapi simplifies the process of making API calls to Jamf product APIs. A companion GUI app is run prior to calling the command line binary to setup target server URLs and authentication credentials. 

### OPTIONS  


| Argument                              | Description |
|---------------------------------------|-------------|
| `--target <NAME>`                     | Specifies the target API server and authentication for the request by its display name. <br>*(Optional if only one target has been configured for the app, required otherwise)* |
| `--method <METHOD>`                   | The HTTP method for the API request, e.g. GET, POST, PUT, PATCH, DELETE. <br>*(Optional. A get will be performed if not specified)* |
| `--path <PATH>`                       | Specifies the API endpoint, relative to the base server URL. For example, `/JSSResource/buildings` or `/api/v1/buildings/id/9`. <br>*(Required if making an API call. Calling a target with no endpoint will return a bearer token.)*|
| `--data <PAYLOAD>`                    | Specifies the payload body for endpoints (POST/PUT/PATCH) and methods that accept data. <br>*(Omit unless data is required by the HTTP method)* |
| `--accept <MIME_TYPE>`                | Overrides the default `Accept` header. Used for endpoints that can return data in multiple formats (Jamf Pro's Classic API can return data as either JSON or XML). *(Optional, "application/JSON") will be requested if not specified* |
| `--content`, `--content-type <MIME_TYPE>` | Overrides the `Content-Type` header for the request. <br>*(Optional, defaults to "text/XML" for Classic API, "application/JSON" for Jamf Pro API)* |



### EXAMPLES  

Get a list of buildings:  
```
jamfapi --target "pro-prod" --endpoint "/JSSResource/buildings"
```

Create a new building:  
```
jamfapi --method "POST" --endpoint "/JSSResource/buildings" --data "<building><name>Building Name</name></building>"
```
### EXIT STATUS  

```
0      : success
1      : error
```

### SEE ALSO  

Jamf API documentation: [https://developer.jamf.com/](https://developer.jamf.com/)
