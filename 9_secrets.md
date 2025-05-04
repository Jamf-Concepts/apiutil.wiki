## Appendix: How to Keep a Secret

### Traditional Methods for API Secrets in Scripts 

Before we talk about the API Helper utility's approach to secret security, let's begin by acknowledging we have a problem.  

Almost every one of us has written more or less these exact same lines of code: 

```
#!/bin/sh
# Jamf Pro API Credentials
JAMF_URL="https://my_jamf_pro_url"
JAMF_USER="my-admin-username"
JAMF_PASSWORD="my-api-password"
...
```

Let's consider some of the security best practices we're violating here. 
 
**Principle of least access**
```
JAMF_USER="my-admin-username"
```

Many of us just have a full admin user and re-use it for everything and we've gotten away with it. So far, at least. But a full admin login is the keys to the kingdom. Think of what could happen if those leaked out. Most scripts only need to read a select set of data objects in an app, and often only need write access to an even smaller set of data. Take the extra few minutes to setup an API Role and API Credential that's limited to just the access your script. 

**Don't leave secrets in plain sight**

```
JAMF_USER="my-admin-username"
JAMF_PASSWORD="my-api-password"
```

It's so easy for malware installed at even our user level to read that, or for us to forget to redact the secrets before sharing the script. 

There are better methods. We could store the secrets in a hidden file in our user home directory and read them in from there, just like how things like curl can read their credentials from a .netrc file. Another approach with similar aims is to have the script fetch its secrets from environment variables. In both of these approaches, the secrets are still saved unencrypted at rest, but at least they're outside our project directory so it's a lot less likely we'll accidentally save it to GitHub or copy-paste them into a chat message along with some code. So in that respect, these strategies are better than putting the secrets in a script, but they're still not very secure. 

**Avoid supplying secrets via command line parameters**

To avoid having the secrets right in the script, or to allow a script to run against multiple servers, some scripts will do this instead: 

```
#!/bin/sh

# Jamf Pro API Credentials
JAMF_USER="$1"
JAMF_PASSWORD="$2"
...
```

Here, we're feeding in the secrets from the command line. Similarly, we might sometimes try a curl from the Terminal command line...

`curl --user "my-username:my-password" "https://my.jamfcloud.com/api/v1/auth/token"`

Both of these are bad practice because command line invocations that include secrets in their parameters can appear in the computer's process list and find their way into system log files. 

**Interactive entry is OK**

Still another practice is to prompt the user to enter the secrets interactively: 

```
#!/bin/bash

# Prompt the user for Jamf Pro API credentials
read -p "Jamf Pro URL (e.g., https://my.jamfcloud.com): " JAMF_URL

read -p "Enter your Jamf Pro API username: " JAMF_USER

read -s -p "Enter your Jamf Pro API password: " JAMF_PASSWORD
...

```

That's a good way to do it, in theory, at least, but it's a bit of a hassle since a password manager isn't going to supply that information like it would for a web browser login so it may lead to bad practices like using simple passwords that are vulnerable to brute-force attacks or a single password that's used for lots of logins which can lead to privilege escalations. 

A script can also retrieve secrets from a macOS keychain which has the significant advantage of encryption at rest. But once a keychain is unlocked, its secrets are available to any process that's permitted access. 


### Securing Credentials with the API Helper Utility

The jamfapi utility tries to promote good practices by making it easier for us to do the right thing. We can create lots of target configurations, each with the minimum required authorization required by our applications. You only have to enter a target's secrets once and thereafter you can call on them by name, making it easier to use complex passwords and switch from using username and password logins to role-based access controls and client credential authentication. 


### API Secrets in other Languages

Most MacAdmins write shell scripts to perform API interactions, but some advanced admins and integration developers use languages like Python, Ruby, or Swift. In theory, you could call the `jamfapi` utility from any language that permits shell calls and returns stdout as the result. It's unlikely that you'll want to do that, however, because modern languages often have native SDKs for interacting with Jamf APIs and standard approaches for maintaining secret security. 

Some popular SDKs are listed in the [Jamf Pro API Developer Resources](https://developer.jamf.com/jamf-pro/docs/jamf-pro-api-developer-resources) document on our Developer site and more information about Keychain security is available from [Apple Developer: Storing Keys in the Keychain](https://developer.apple.com/documentation/security/storing-keys-in-the-keychain)
