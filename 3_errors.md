![](./images/jamfapiIcon.png)


# Handling API Errors


This script reads a mobile device group, parses the device IDs from the returned JSON using jq, and prints out the number of devices in the group. 

After making the call to jamfapi, the script checks the value of the "$?" exit code shell variable. If the exit code is 0, jamfapi did not detect any errors. If it's 1, an error occurred. 


```sh
#!/bin/sh

# Makes a call to the JAMF Pro API to get a list of device IDs belonging to a group

# The Jamf Pro API returns object data in JSON format. 
# The JSON data is parsed using jq, a command line program that comes pre-installed with modern version of macOS. 
# The $? variable is checked to see if an API error occurred. 

TARGET="pro"
GROUP_NAME="students"

# url-encode the group name in case there's a space
GROUP_NAME_ENCODED=$(jq -rn --arg v "$GROUP_NAME" '$v|@uri')  

ENDPOINT="/JSSResource/mobiledevicegroups/name/${GROUP_NAME_ENCODED}"

# Make an API call
group_json=$(jamfapi --target "$TARGET" --endpoint "$ENDPOINT" 2>&1)

# Check for errors
if [[ $? -ne 0 ]]; then
  # Exit if there was an error.
  echo "❌ Error running jamfapi. The API returned:"
  echo "${group_json}"
  exit 1
fi

# If we're still running, then the API call worked. 

# Extract the device IDs from the JSON into an array
device_ids=($(jq '.mobile_device_group.mobile_devices[].id' <<< "$group_json"))
if [ ${#device_ids[@]} -eq 0 ]; then
  echo "⚠️ No devices found in group: $GROUP_NAME"
  exit 2
fi

echo "✅ Found ${#device_ids[@]} devices"

# Copyright 2025, Jamf Software LLC.
# THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS
# OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
# MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
# IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
# CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
# TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
# SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

```

If we have a group called "students" with two members, the script will output:

```sh
✅ Found 2 devices
```

But if we have a typo in the group name and it doesn't exist, or if the ENDPOINT path isn't valid, the script will return:

```sh
❌ Error running jamfapi. The API returned:
GET httpStatusCode: 404
```
