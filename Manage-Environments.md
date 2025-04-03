
Before we can make API calls, we'll need to save some login information. Opening the app will show a list of any items that have been saved. 

![](images/env-list.png)

Initially, the list inside the app will be blank. Add environments using the "Add" button. The environment name is used to describe the environment and differentiate it from other configured environments. Environment names cannot contain spaces. For Jamf Pro credentials, you may supply either a Client ID and Secret, or a Username and Password.  

![](images/addPro.png)

Jamf Protect utilizes an API Client and Secret:
![](images/addProtect.png)

Jamf School utilizes basic auth based on network ID and key:
![](images/addSchool.png)

Once at least one environment has been entered, you can start using the utility's command-line component. 