![](./images/jamfapiIcon.png)


## JAMF Pro Examples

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

#### Filtering, Sorting, and Pagination of Jamf Pro API results

To improve reliability, Jamf Pro API commands that return large numbers of records will return their results as a series of "pages" rather than attempting to return everything all at once. So a script that wants to process a large group of records typically requires some looping and logic to request multiple pages of data and concatenate the results. The jamfapi utility will take care of that for you, downloading all pages and returning them in a single response. However, if you want your script to process the chunks individually, you can include the pagination parameters in your URL. 

This command will returns all computers, though behind the scenes, the API Helper is handling the page calls and concatenation:

```sh
jamfapi --endpoint "/api/v1/computers-inventory"
```

There may be cases, especially if you have many thousands of devices, where you may prefer to receive paginated data so you can process records in batches. To do so, just include the pagination query parameters in your endpoint. You can also include parameters to filter results and/or request that the results be sorted on the server-side, or include a "section" parameter to limit the response to only the kinds of data you need. 

The [computers-inventory](https://developer.jamf.com/jamf-pro/reference/get_v1-computers-inventory) and its [mobile-devices-detail](https://developer.jamf.com/jamf-pro/reference/get_v2-mobile-devices-detail) sibling are places where these options may be useful. 

Returns all information for the first 100 computers: 

```sh
jamfapi --endpoint "/api/v1/computers-inventory?page=0&page-size=100"
```

Returns only the "General" section for the first 100 computers: 

```sh
jamfapi --endpoint "/api/v1/computers-inventory?section=GENERAL"
```

Returns Network and Hardware information for the first page of 100 mobile devices, sorted by room and device display name, and filtered to only return devices with model names beginning with "iPad":

```sh
ENDPOINT="/api/v2/mobile-devices/detail"
ENDPOINT+="?section=HARDWARE"
ENDPOINT+="?section=NETWORK"
ENDPOINT+="&page=1"
ENDPOINT+="&page-size=100"
ENDPOINT+="&sort=room%3Aasc"
ENDPOINT+="&sort=displayName%3Aasc"
ENDPOINT+="&filter=model%3D%3D%22iPad%2A%22'"

jamfapi --endpoint "${ENDPOINT}"
```
