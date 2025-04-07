Application logs will provide details about actions being taken.  Helping track what actions have been performed as well as why an action might have failed. To access the logging, before using jamfapi.app, open Terminal and run the following:<br>
`log stream --info --predicate 'subsystem == "org.jamfie.jamfapi"'`

In another Terminal tab or window, run a command such as:<br>
`/Applications/jamfapi.app/Contents/MacOS/jamfapi --target Prod-api --endpoint api/v1/buildings`

Where `Prod-api` is an environment saved in the app.  The log stream should yield output similar to:<br>
```
2025-03-27 21:34:24.932839-0400 0xa3a571   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:runSilently] Running silently with arguments: --env Prod-api --endpoint api/v1/buildings
2025-03-27 21:34:24.935184-0400 0xa3a571   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:runSilently] fetching password...
2025-03-27 21:34:24.935259-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:teamId] Resolving team ID...
2025-03-27 21:34:24.936537-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:teamId] found team ID: 483DWKW443
2025-03-27 21:34:24.936548-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:teamId] access group: 483DWKW443.jamfie.SharedJSK
2025-03-27 21:34:24.936556-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:teamId] sharedPrefix: JSK
2025-03-27 21:34:24.936593-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:retrieveCredentials] fetch credentials for service: jamfapi-environments, account: environments
2025-03-27 21:34:24.936617-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:retrieveCredentials] useApiClient: false
2025-03-27 21:34:24.936627-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:retrieveCredentials] keychainItemName: JSK-jamfapi-environments
2025-03-27 21:34:24.939260-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:credentialsLookup] keychain item count: 1 for JSK-jamfapi-environments
2025-03-27 21:34:30.953799-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:retrieveCredentials] fetch credentials for service: https://<your>.jamfcloud.com, account: b83ee0e3-ef4b-r549-91a5-485ae08508f0
2025-03-27 21:34:30.953860-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:retrieveCredentials] useApiClient: true
2025-03-27 21:34:30.953880-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:retrieveCredentials] keychainItemName: JSK-apiClient-<your>.jamfcloud.com
2025-03-27 21:34:30.956685-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:credentialsLookup] keychain item count: 2 for JSK-apiClient-<your>.jamfcloud.com
2025-03-27 21:34:30.956737-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:retrieveCredentials] found password/secret for: b83ee0e3-ef4b-r549-91a5-485ae08508f0
2025-03-27 21:34:30.956834-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:credentials] Found credential for b83ee0e3-ef4b-r549-91a5-485ae08508f0
2025-03-27 21:34:30.957274-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] get token - credentials
2025-03-27 21:34:30.957327-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]           type: Jamf Pro
2025-03-27 21:34:30.957347-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]   useApiClient: true
2025-03-27 21:34:30.957360-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]       username: b83ee0e3-ef4b-r549-91a5-485ae08508f0
2025-03-27 21:34:30.957372-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken]  JamfProServer: https://<your>.jamfcloud.com
2025-03-27 21:34:30.975854-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] https://<your>.jamfcloud.com is using API client / secret for authentication
2025-03-27 21:34:30.975889-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] Attempting to retrieve token from https://<your>.jamfcloud.com/api/oauth/token
2025-03-27 21:34:31.267755-0400 0xa3a571   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] new token created for https://<your>.jamfcloud.com
2025-03-27 21:34:31.267832-0400 0xa3a571   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] https://<your>.jamfcloud.com will be renewed: false
2025-03-27 21:34:31.497020-0400 0xa3a56f   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getVersion] Token retrieved from https://<your>.jamfcloud.com/uapi/v1/jamf-pro-version
2025-03-27 21:34:31.497112-0400 0xa3a571   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getToken] https://<your>.jamfcloud.com Jamf Pro Version: 11.14.1-t1740408745756
2025-03-27 21:34:31.497376-0400 0xa3a571   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:tokenDelegate_getVersion] https://<your>.jamfcloud.com set to use Bearer
2025-03-27 21:34:31.497513-0400 0xa3a571   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:runSilently] Jamf Pro GET api/v1/buildings
2025-03-27 21:34:31.753908-0400 0xa3a572   Info        0x0                  66389  0    jamfapi: [org.jamfie.jamfapi:jpapiService_getPage] api/v1/buildings found on page 0: 7
```

To get more details from the log use `--debug` rather than `--info`.<br>

Consider the following command, where we've typed 'building' rather than 'buildings':<br>
```jamfapi --target Prod-api --endpoint api/v1/building```

We'll see in the log stream:<br>
```
2025-04-07 13:33:19.908960-0400 0x403f84   Info        0x0                  16378  0    jamfapi: (jamfapi.debug.dylib) [org.jamfie.jamfapi:runSilently] Jamf Pro GET api/v1/building
2025-04-07 13:33:20.039938-0400 0x403f87   Info        0x0                  16378  0    jamfapi: (jamfapi.debug.dylib) [org.jamfie.jamfapi:jpapiService_getPage] page 0 status code: 404
```

```Status code: 404``` should help us realize the endpoint we specified, ```api/v1/building```, doesn't exist.