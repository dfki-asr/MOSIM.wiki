# Known-Issues
## Deployment 
### Error NETSDK1004 during deployment of MMUs
The .netstandard was not found during package restore. Please check the sources in your visual-studio NuGet package sources contains `https://api.nuget.org/v3/index.json` 

![image](https://user-images.githubusercontent.com/3863942/167171258-1852a3e0-4cb4-44ed-bce8-07214a5bf93a.png)

### Error - no remote access using the initialize.bat
The error occurs, when the public ssh key is password protected and results in Fatal Errors when cloning submodules. It is recommended to use unprotected ssh keys.


### When building with VisualStudio 2019, the installed .NET SDK version may not be compatible with MSBuild (.Net SDK 5.0 is required)
``` console
error : Version 7.0.203 of the .NET SDK requires at least version 17.4.0 of MSBuild. The current available version of MSBuild is 16.11.2.50704. Change the .NET SDK specified in global.json to an older version that requires the MSBuild version currently available.
```
To resolve this issue, install the **_.NET SDK(out of support)_**, which contains .NET SDK 5.0, via VisualStudio Installer
