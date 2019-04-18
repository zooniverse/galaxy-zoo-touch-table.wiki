The following bugs can commonly occur when updating the app after a new deploy. For silent crashes, refer to the Windows Event Viewer to diagnose errors.

## Deployment and application do not have matching security zones.

This is a common bug found when updating the app. To avoid this, it’s best to update the app by clicking the “setup” icon under the Touch Table file stream folder, which will automatically install the latest published version, as opposed to uninstalling the app before updating.

You can fix the error by clearing the OneClick cache:

1. Clear the following folder: C:\users\[username]\AppData\Local\Apps\2.0\
If doing this from the file explorer, you will have to make hidden folders visible: "_Control Panel -> Appearance and Personalization -> Show hidden files and folders_"
     * **Optional**: you may want to uninstall the app. I haven’t tested if this is necessary for the fix
2. Restart your computer after deleting the contents of the “_..\Apps\2.0_” folder
3. Try running “setup” again from the Touch Table file stream folder

If the problem persists, make sure you have done the following under the “properties” tab when publishing the app from Visual Studio:
* **Security**: This is a full trust application
* **Publish**: The application is available offline as well
* **Publish**: Increment the Publish Version
* **Signing**: Sign the ClickOnce manifests


Searching the internet for this error also returns a good bit of results; however, many of them deal with troubleshooting apps deployed to the web.

## Silent Failure - System.DllNotFoundException...System.Data.SQLite
There's currently an error where SQLite files are not copied to the x64 and x86 Application Files of a production build. This is an easy fix, and solutions are found [here](https://stackoverflow.com/questions/42715197/dllnotfoundexception-in-clickonce-application) and [here](https://stackoverflow.com/questions/52859128/c-sharp-wpf-sqlite-crash-after-publish).

Basically, with each deployment you will have to create an x64 and x86 folder at the root of the project and manually insert the `SQLite.Interop.dll` file found in the `bin/Debug/x64` and `bin/Debug/x86` folders (respectively) of a build. This is necessary for the SQLite functionality used by the app's local database.