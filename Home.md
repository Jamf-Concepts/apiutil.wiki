
![](./images/jamfapiIcon.png)



![GitHub release (latest by date)](https://img.shields.io/github/v/release/Jamf-Concepts/jamfapi?display_name=tag) ![GitHub all releases](https://img.shields.io/github/downloads/Jamf-Concepts/jamfapi/total)


# Jamf API Helper

A macOS app to simplify the creation of admin API scripts

The project is offered under the terms of the [Jamf Concepts Use Agreement](https://resources.jamf.com/documents/jamf-concept-projects-use-agreement.pdf). 


&nbsp;

# Project Summary

The application has two components:

1. A macOS GUI app is used to add API "targets" to your user keychain. These hold connection information for your Jamf servers. 

2. A command-line binary used to access the keychain information and simplify API calls. 

Say we're writing a script to pull down information about all the computers enrolled in Jamf Pro. We would first need to write some code to obtain a bearer token using the API's auth endpoint, and if we're being diligent, we would add the ability to refresh tokens as they near expiration and invalidate them when they're no longer needed. Then we'd need a looping structure with some logic to fetch all pages from the `/api/v1/computers-inventory` endpoint, concatenating or processing the pages as we go. 

The Jamf API Helper app simplifies all of that. Once we've saved our credentials, instead of writing the 50-line script described above, now it's just a one-liner...

`jamfapi --endpoint "/api/v1/computers-inventory"`

The jamfapi binary handles the rest. 

> **Note:** This project is intended for use by Jamf admins writing scripts to run on their own computers, not for scripts that run on the Macs they manage. Secrets sent to client devices, no matter the delivery mechanism or obfuscation used, are discoverable by users or malware. Secrets for cloud applications and functions should be handled using a secret manager supported by your cloud platform. 


&nbsp;


# Installation and Configuration

## Quick Start

### 1. Installation

Please only download the jamfapi app from [GitHub Releases](https://github.com/Jamf-Concepts/jamfapi/releases/latest). The app is signed by JAMF Software (483DWKW443). Install the .app file in your Applications folder. 

### 2. Configure a target

Open the app and click the `Add` button to enter an API user for your Jamf server. Don't add more than one for now. 

### 3. Try it out

Open Terminal and enter a command:

*Jamf Pro example:*

```
/Applications/API\ Helper.app/Contents/MacOS/jamfapi --path "/JSSResource/categories"
```


*Jamf School example:*

```
/Applications/API\ Helper.app/Contents/MacOS/jamfapi --path "/api/locations"
```

The app will connect to your server and return the results. 


## SIMPLIFYING THE PATH TO THE COMMAND LINE EXECUTABLE


The command-line binary we'll be calling from Terminal or our shell scripts is buried inside the API Helper app. It's inside the bundle's `Contents/MacOS/` folder.  

![](images/binary.png)

If the API Helper app is in your Applications folder, you could call the command line utility like this: 

`/Applications/API\ Helper.app/Contents/MacOS/jamfapi  ...`

But that's a lot to type. We should create a shortcut so we can simply say `jamfapi  ...`

If you only need the shortcut for your own account, you can add an alias in your shell configuration file. You can do that by editing your ~/.zshrc file by hand, or with this command line:

```sh
sh -c "echo '\nalias jamfapi=\"/Applications/API\ Helper.app/Contents/MacOS/jamfapi\"' >> ~/.zshrc"
```

Any new terminal session will have the jamfapi alias available. If you want to update your current session, reload the shell configuration file:

```sh
source ~/.zshrc
```

If you use bash rather than z-shell, use these commands: 

```sh
sh -c "echo '\nalias jamfapi=\"/Applications/API\ Helper.app/Contents/MacOS/jamfapi\"' >> ~/.bash_profile"

source ~/.bash_profile
```

As an alternative, if you wanted to make the simplified command available to all users and shells, we can add a wrapper script to a directory that's already in macOS's default search path. 

```sh
sudo sh -c 'echo "#!/bin/sh\n/Applications/API\ Helper.app/Contents/MacOS/jamfapi \"\$@\"" > /usr/local/bin/jamfapi; chmod +x "/usr/local/bin/jamfapi"'
```




&nbsp;

# User's Guide

## Managing API Targets

"Targets" define the server URLs and authentications you want to use when making an API call. 

At least one API target must be created before using the command line utility to make API calls. Opening the app will show a list of any items that have been saved. 

<img src="images/env-list.png" width="600">

Initially, the list will be empty. Add API targets using the "Add" button. To update a target, highlight it and click the "Modify" button. As a security precaution, you will need to re-enter the authentication secret any time you modify a target. 


#### Configuring Targets

Target display names are used to refer to the configuration you want to use when making API calls from the command line so they should be unique and descriptive. 

> If you include a space in a name, you'll need to remember to double-quote it any time you reference it in a command. 

The "Require local authentication" option may be used to protect your saved credentials. When enabled, any attempt to access the associated target information via the API Helper app will require macOS user authentication. Touch ID makes it easy. For more information, please see "[How to keep a secret](secrets.md)". 

<img src="images/authenticate.png" width="900">

When entering a target, you'll have the option to "Require local authentication". Use of this feature is encouraged to help prevent mis-use of saved credentials. When enabled, any attempt to access the associated target information will require authentication. Touch ID makes it easy. For more information, please see "[How to keep a secret](secrets.md)". 

<img src="images/authenticate.png" width="900">

The padlock icon in the saved targets list screen indicates if user authentication is required to access the target. 

Configuration details for Jamf's APIs appears below.

#### Jamf Pro

For Jamf Pro credentials, you may use either a [Client ID and Secret](https://learn.jamf.com/en-US/bundle/jamf-pro-documentation-current/page/API_Roles_and_Clients.html), or a [Username and Password](https://learn.jamf.com/en-US/bundle/jamf-pro-documentation-current/page/Jamf_Pro_User_Accounts_and_Groups.html). 

> You can and should create different API targets for different applications to limit the API authorization to only those operations that are required by an app. For example, if you are writing a reporting script, you can limit the scripts's user or client to read-only access when creating the login in Jamf Pro. To learn about the permissions required for the Jamf Pro endpoints you use in your applications, please see the documentation for the [Jamf Pro](https://developer.jamf.com/jamf-pro/docs/privileges-and-deprecations) and [Classic](https://developer.jamf.com/jamf-pro/docs/classic-api-minimum-required-privileges-and-endpoint-mapping) APIs. 

<img src="images/addPro.png" width="600">

#### Jamf Protect

Jamf Protect's [graphQL API](https://learn.jamf.com/en-US/bundle/jamf-protect-documentation/page/Jamf_Protect_API.html) utilizes an API Client and Secret:

<img src="images/addProtect.png" width="600">

#### Jamf School

The Jamf School API uses a [Network ID and API key](https://school.jamfcloud.com/api/docs/) for authentication:

<img src="images/addSchool.png" width="600">
