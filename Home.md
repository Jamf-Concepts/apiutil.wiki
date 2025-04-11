
![](./images/jamfapiIcon.png)



<!--
![GitHub release (latest by date)](https://img.shields.io/github/v/release/Concepts/jamfapi?display_name=tag) ![GitHub all releases](https://img.shields.io/github/downloads/Concepts/jamfapi/total)  ![GitHub latest release](https://img.shields.io/github/downloads/Concepts/jamfapi/latest/total)
 ![GitHub issues](https://img.shields.io/github/issues-raw/Concepts/jamfapi) ![GitHub closed issues](https://img.shields.io/github/issues-closed-raw/Concepts/jamfapi)
 -->


# Jamf API Helper

A macOS app to simplify the creation of admin API scripts

The project is offered under the terms of the [Jamf Concepts Use Agreement](https://resources.jamf.com/documents/jamf-concept-projects-use-agreement.pdf). 


&nbsp;

# Project Summary

The application has two components:

The macOS GUI app is used to add  "targets". These are the connection information for your Jamf servers. Since they include login secrets, the app will store these in your user keychain. 

The second component is a command-line binary used to access the keychain information and simplify API calls. 

Say we're writing a script to pull down information about all the computers enrolled in Jamf Pro. We would first need to write some code to obtain a bearer token using the API's auth endpoint, and if we're being diligent, we would add the ability to refresh tokens as they near expiration and invalidate them when they're no longer needed. Then we'd need a looping structure with some logic to fetch all pages from the `/api/v1/computers-inventory` endpoint, concatenating or processing the pages as we go. 

The Jamf API Helper app simplifies all of that. Once we've saved our credentials, instead of writing the 50-line script described above, now it's just a one-liner...

`jamfapi --endpoint "/api/v1/computers-inventory"`

The jamfapi binary handles the rest. 

> **Note:** This project is intended for use by Jamf admins writing scripts to run on their own computers, not for scripts that run on the Macs they manage. Secrets sent to client devices, no matter the delivery mechanism or obfuscation used, are discoverable by users or malware. Secrets for cloud applications and functions should be handled using a secret manager supported by your cloud platform. 


&nbsp;


# Installation and Quick Start

### 1. Installation

Please only download the jamfapi app from [GitHub Releases](https://github.com/Jamf-Concepts/jamfapi/releases/latest). The app is signed by JAMF Software (483DWKW443). Install the .app file in your Applications folder. 

### 2. Configure a user

Open the app and click the `Add` button to enter an API user for your Jamf server. Do not add more than one for now. 

### 3. Try it out

Open Terminal and enter this command:

Jamf Pro example:
```
/Applications/jamfapi.app/Contents/MacOS/jamfapi --endpoint "/JSSResource/categories"
```

api/locations


The app will return a list of categories from your Jamf Pro server in JSON format. 


&nbsp;

# User's Guide

## Managing API Targets

At least one API target must be created before using the command line utility to make API calls. Opening the app will show a list of any items that have been saved. 

Initially, the list will be empty. Add API targets using the "Add" button. To update a target, highlight it and click the "Modify" button. As a security precaution, you will need to re-enter the authentication secret any time you modify a target. 


#### Configuring Targets

Target display names should be unique and descriptive. The name cannot contain spaces. 

<img src="images/env-list.png" width="600">

#### Jamf Pro

For Jamf Pro credentials, you may use either a [Client ID and Secret](https://learn.jamf.com/en-US/bundle/jamf-pro-documentation-current/page/API_Roles_and_Clients.html), or a [Username and Password](https://learn.jamf.com/en-US/bundle/jamf-pro-documentation-current/page/Jamf_Pro_User_Accounts_and_Groups.html). 

> You can and should create different API targets for different applications to limit the permissions granted to a login to only those that are required by an app. For example, if you are writing a reporting script, you can limit the scripts's user or client to read-only access when creating the login in Jamf Pro. 

<img src="images/addPro.png" width="600">

Use of the "Require local authentication" option is encouraged to help prevent mis-use of saved credentials. When enabled, any attempt to access the associated target information will require  authentication. For more information, please see "[How to keep a secret](secrets.md)". 

<img src="images/authenticate.png" width="900">




#### Jamf Protect

Jamf Protect utilizes an API Client and Secret:

<img src="images/addProtect.png" width="600">

#### Jamf School

Jamf School utilizes basic auth based on network ID and key:

<img src="images/addSchool.png" width="600">


&nbsp;

## Making API Calls

### SIMPLIFYING THE PATH TO THE COMMAND LINE EXECUTABLE


The command-line binary we'll be calling from Terminal or our shell scripts is buried inside the Jamf API Helper app. It's inside the bundle's `Contents/MacOS/` folder.  

![](images/binary.png)

If the jamfapi app is in your Applications folder, you could call the command line utility like this: 

`/Applications/jamfapi.app/Contents/MacOS/jamfapi  ...`

But that's a lot to type. We should create a shortcut so we can simply say `jamfapi  ...`

If you only need the shortcut for your own account, you can add an alias in your shell configuration file. The following is an example of adding the alias:

```sh
sh -c "echo '\nalias jamfapi=\"/Applications/jamfapi.app/Contents/MacOS/jamfapi\"' >> ~/.zshrc"
```

Any new terminal session will have the jamfapi alias available. If you want to update your current session, reload the shell configuration file:

```sh
source ~/.zshrc
```

As an alternative, if you wanted to make the simplified command line available to all users and shells, we can add a wrapper script to a directory that's already in macOS's default search path. 

```sh
sudo sh -c 'echo "#!/bin/bash\n/Applications/jamfapi.app/Contents/MacOS/jamfapi \"\$@\"" > /usr/local/bin/jamfapi; chmod +x "/usr/local/bin/jamfapi"'
```

&nbsp;
  
## Command Line Usage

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

`--target <Name>`

(Optional if only one target has been configured for the app, required otherwise) Specifies the target API server and authentication group for the request by its display name.  

`--method, --action <METHOD>`

(Optional) [Defaults to "GET" if not specified] The HTTP method for the API request (e.g., GET, POST, PUT, PATCH, DELETE). 

`--endpoint <PATH>`

Specifies the API endpoint, relative to the base server URL. For example, "/JSSResource/buildings" or "/api/v1/buildings/id/9".

`--data <PAYLOAD>`

(Omit unless data is required by the HTTP method) Specifies the payload body for endpoints and methods (e.g., POST, PUT, PATCH) that accept data.

`--accept <MIME_TYPE>`

(Optional) [default if not specified: "application/JSON"] Overrides the default `Accept` header for the request. The accept header may be specified if an endpoint supports multiple return options, such as in the case of the many Jamf Pro Classic API endpoints that can return results as either XML or JSON. 

`--content, --content-type <MIME_TYPE>`

(Optional) [If not specified, defaults to "text/XML" for calls to the Jamf Pro classic API and "application/JSON" for calls to the Jamf Pro API.] Overrides the `Content-Type` header for the request. 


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


&nbsp;

## Extended Usage Examples

#### A simple "GET"
```sh
jamfapi --endpoint "/JSSResource/buildings"
```

In this example, the only parameter specified is the endpoint. This is the simplest possible invocation of the utility. 

- The `--target` parameter has been omitted so the command would only work in a setup where only a single target has been configured in the application's keychain. 
- The HTTP `--method` parameter is omitted so "GET" will be used. 
- The `--accept` parameter is omitted so "application/json" output will be requested. 
- The `--content` parameter would not be applicable here since no data is being sent.  

If the Jamf Pro server has just one building configured and it is named "Apple Park", the output of the command would be:  

```sh
[
  {
    "size": 1,
    "building": {
      "id": 1,
      "name": "Apple Park"
    }
  }
]
```

#### Same request, more parameters

The following command will return the same result as the example above because all of the added parameter values match their defaults. There's no technical reason to specify default values explicitly but some developers like to put them in anyway to make the command more self-documenting. The parameter values in this example are wrapped in quotes. This is only technically required when a value contains an un-escaped shell delimiter character (e.g., a space), but some developers like to quote things anyway to make it easier to see that the enclosed string is the parameter's value. The "\\" at the end of all but the last line is the shell script "continuation character". It's used here as an example of how to break a command into multiple lines if you wish to improve your script's readability when a command has many parameters. 

```sh
jamfapi \
  --target "pro" \
  --method "get" \
  --accept "application/json" \
  --endpoint "/JSSResource/buildings"
```

#### Retrieving XML

The output returned by the previous examples has been in JSON format because it is the jamfapi command's default and we have not overridden it with an --accept parameter. But if we are using a Classic API endpoint, we also have the choice to request XML output adding the --accept parameter. 

```sh
jamfapi --target "pro-prod" --endpoint "/JSSResource/buildings" --accept "text/xml"
```

Historically, many API scripts using Jamf Pro's Classic API would request XML-formatted output because command line utilities for parsing XML (i.e. xpath and xmllint) came pre-installed in macOS while jq, the typical tool for parsing JSON, was not. But jq is included in more recent versions of macOS and is generally considered to be easier to use that xpath. However, you may require  data in XML format when you intend to modify it for use as the data for a subsequent POST or PUT to a Classic API endpoint. Jamf Pro's Classic API accepts only XML data for these http methods. 

#### Creating a new resource

In the examples section above, we showed how to use Jamf Pro's Classic API to create a new building entry. Because we're using a classic API endpoint, we supplied the data as XML. 

```sh
jamfapi --method "POST" --endpoint "/JSSResource/buildings" --data "<building><name>Apple Park</name></building>"
```

The buildings object endpoint has a sibling in the more modern Jamf Pro API that can be used to accomplish the same thing. But where the Classic API uses XML input, the Jamf Pro API requires JSON. Note that because the data value contains double-quotes and spaces, we wrap the value in single quotes. 

```sh
jamfapi --method "POST" --endpoint "/api/v1/buildings" --data '{"name": "Apple Park"}'
```

#### Pagination

To improve reliability, Jamf Pro API commands that return large numbers of records will return their results as a series of "pages" rather than attempting to return everything all at once. So a script that wants to process a large group of records typically requires some looping and logic to request multiple pages of data and concatenate the results. The jamfapi utility will take care of that for you, downloading all pages and returning them in a single response. However, if you want your script to process the chunks individually, you can include the pagination parameters in your URL. 

Returns all computers:

```sh
jamfapi --endpoint "/api/v1/computers-inventory"
```

[Returns the third page of 100 computers:]: #

[```sh jamfapi --endpoint "/api/v1/computers-inventory?page=3&page-size=100"```]: #


&nbsp; 

# Logging and Troubleshooting

Jamf API Helper logs will provide details about the actions you perform to assist in troubleshoot API call failures. 

To view additional logging, before using jamfapi.app, open Terminal and run a log stream command. You may omit the --style parameter if you want to include details like timestamp and log level on the log entries.

`log stream --info --predicate 'subsystem == "org.jamfie.jamfapi"' --style compact`

You can produce more easily readable logs by adding `--style compact` to the log command. 

In another Terminal tab or window, run a jamfapi command, for example:

`jamfapi --target <your target> --endpoint /api/v1/buildings`

The log stream should yield output similar to the following.

```
jamfapi: [org.jamfie.jamfapi:runSilently] Running silently with arguments: --env Prod-api --endpoint api/v1/buildings
jamfapi: [org.jamfie.jamfapi:runSilently] fetching password...
jamfapi: [org.jamfie.jamfapi:teamId] Resolving team ID...
jamfapi: [org.jamfie.jamfapi:teamId] found team ID: 483DWKW443
jamfapi: [org.jamfie.jamfapi:teamId] access group: 483DWKW443.jamfie.SharedJSK
jamfapi: [org.jamfie.jamfapi:teamId] sharedPrefix: JSK
jamfapi: [org.jamfie.jamfapi:retrieveCredentials] fetch credentials for service: jamfapi-environments, account: environments
jamfapi: [org.jamfie.jamfapi:retrieveCredentials] useApiClient: false
jamfapi: [org.jamfie.jamfapi:retrieveCredentials] keychainItemName: JSK-jamfapi-environments
jamfapi: [org.jamfie.jamfapi:credentialsLookup] keychain item count: 1 for JSK-jamfapi-environments
jamfapi: [org.jamfie.jamfapi:retrieveCredentials] fetch credentials for service: https://<your>.jamfcloud.com, account: a000aa0a-aa0a-a000-aa0a-a000aa0a0a0a0
jamfapi: [org.jamfie.jamfapi:retrieveCredentials] useApiClient: true
jamfapi: [org.jamfie.jamfapi:retrieveCredentials] keychainItemName: JSK-apiClient-<your>.jamfcloud.com
jamfapi: [org.jamfie.jamfapi:credentialsLookup] keychain item count: 2 for JSK-apiClient-<your>.jamfcloud.com
jamfapi: [org.jamfie.jamfapi:retrieveCredentials] found password/secret for: a000aa0a-aa0a-a000-aa0a-a000aa0a0a0a0
jamfapi: [org.jamfie.jamfapi:credentials] Found credential for a000aa0a-aa0a-a000-aa0a-a000aa0a0a0a0
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] get token - credentials
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]           type: Jamf Pro
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]   useApiClient: true
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]       username: a000aa0a-aa0a-a000-aa0a-a000aa0a0a0a0
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]  JamfProServer: https://<your>.jamfcloud.com
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] https://<your>.jamfcloud.com is using API client / secret for authentication
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] Attempting to retrieve token from https://<your>.jamfcloud.com/api/oauth/token
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] new token created for https://<your>.jamfcloud.com
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] https://<your>.jamfcloud.com will be renewed: false
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getVersion] Token retrieved from https://<your>.jamfcloud.com/uapi/v1/jamf-pro-version
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] https://<your>.jamfcloud.com Jamf Pro Version: 11.14.1-t1740408745756
jamfapi: [org.jamfie.jamfapi:tokenDelegate_getVersion] https://<your>.jamfcloud.com set to use Bearer
jamfapi: [org.jamfie.jamfapi:runSilently] Jamf Pro GET api/v1/buildings
jamfapi: [org.jamfie.jamfapi:jpapiService_getPage] api/v1/buildings found on page 0: 7
```

