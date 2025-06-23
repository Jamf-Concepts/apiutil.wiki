## Running from launchd

The API Utility app can be configured to run through a launch daemon to perform a scheduled task.  

Launch the app with elevated privileges.

```sudo /Applications/API\ Utility.app/Contents/MacOS/apiutil```

The following prompt may occur, if so provide the credentials of a local admin.<br>
![](./images/root-allowAccess.png)

Add the desired target(s). <br>
![](./images/rootApp.png)


Once added you can verify the required credentials exist in the System keychain <br>
![](./images/systemKeychain.png)

We're now able to utilize API Utility.app from a launch daemon. As an example let's use one of the example scripts to export all computer extension attributes and run it nightly at 1:00 am.<br>

Create a directory to store scripts used by API Utility:<br>
`sudo mkdir -p /usr/local/bin/apiutilScripts`<br>

Save the script to:<br>
 `/usr/local/bin/apiutilScripts/exportComputerEAs.sh`<br>

Set permissions on the script:<br>
`sudo chmod 744 /usr/local/bin/apiutilScripts/exportComputerEAs.sh`<br>

Create the launch daemon:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>apiutil.exportComputerEAs</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/apiutilScripts/exportComputerEAs.sh</string> 
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>1</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>RunAtLoad</key>
    <false/>
    <key>StandardOutPath</key>
    <string>/var/log/exportComputerEAs_out.log</string>
    <key>StandardErrorPath</key>
    <string>/var/log/exportComputerEAs_err.log</string> 
</dict>
</plist>
```

Save the launch daemon, say to the Desktop, as `apiutil.exportComputerEAs.plist`, Note the filename matches (less the .plist) the label in the launch daemon.<br>

Move the file:<br>
`sudo mv ~/Desktop/apiutil.exportComputerEAs.plist /Library/LaunchDaemons/`<br>

Ensure we have the proper owner and group set on the file:<br>
`sudo chown root:wheel /Library/LaunchDaemons/apiutil.exportComputerEAs.plist`<br>

Set permissions on the file:<br>
`sudo chmod 644 /Library/LaunchDaemons/apiutil.exportComputerEAs.plist`

Load the launch daemon:<br>
`sudo launchctl bootstrap system /Library/LaunchDaemons/apiutil.exportComputerEAs.plist`

The export script is now set to run at 1:00 am

For quick testing we can set the script to run when the launch daemon is loaded, in addition to its scheduled time. Simply change the value for the key RunAtLoad from false to true:
```
<key>RunAtLoad</key>
    <true/>
```

Unload the launch daemon:<br>
`sudo launchctl bootout system /Library/LaunchDaemons/apiutil.exportComputerEAs.plist`<br>

Load the launch daemon, as we did above. You check the results of the script by viewing the logs:<br>
`/var/log/exportComputerEAs_out.log`<br>
And for potential errors:<br>
`/var/log/exportComputerEAs_err.log`


Revert the changes if you don't want to run the script whenever the launch daemon is loaded, like after a reboot.