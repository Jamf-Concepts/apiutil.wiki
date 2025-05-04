
![](./images/jamfapiIcon.png)




&nbsp;

## Examples for Jamf School

### Fetching an API Auth string

Assuming our Jamf School entry in the API Helper GUI app is named "school"...

```sh
jamfapi --target "school"
```

That returns the encoded form of the configured username/password. You *could* use that in an API call if you wanted: 

```sh
URL='https://my-school.jamfcloud.com/api/apps/'
AUTH=$(jamfapi --target "school")

JSON=$(curl \
--silent \
--show-error \
--header "Authorization: Basic ${AUTH}" \
--url "${URL}")
```

### Even Easier


API Helper can handle the auth and API call in one step.

```sh
JSON=$(jamfapi --target school --endpoint "/api/devices")

DEVICE_COUNT=$(echo $JSON | tr -d '\n' | jq '.count')
echo "You have ${DEVICE_COUNT} devices in Jamf School"
```
