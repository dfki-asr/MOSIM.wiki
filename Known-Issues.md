# Known-Issues
## Deployment 
### Error NETSDK1004 during deployment of MMUs
The .netstandard was not found during package restore. Please check the sources in your visual-studio NuGet package sources contains `https://api.nuget.org/v3/index.json` 

![image](https://user-images.githubusercontent.com/3863942/167171258-1852a3e0-4cb4-44ed-bce8-07214a5bf93a.png)

### Error - no remote access using the initialize.bat
The error occurs, when the public ssh key is password protected and results in Fatal Errors when cloning submodules. It is recommended to use unprotected ssh keys.
