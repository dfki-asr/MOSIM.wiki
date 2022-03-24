The deployment is not yet finally updated!

The following steps are tested on Windows 10 using Visual Studio 2019 and Unity 2019.4. The script assumes two environment variables to be set:
1. MOSIM_MSBUILD: The path to your Visual Studio MSBUILD script
2. MOSIM_UNITY: The path to your Unity 2019.4 executable

If you do not want to deploy Unity, run the individual deploy scripts in Repos/MOSIM-CSharp and Repos/MOSIM-Python. 

To Setup the complete set of repositories on your local machine and to deploy the MOSIM framework, please follow the steps below: 

1. Ensure prerequisites (including Meta)
2. Clone meta-repository. ssh is recommended, but https should work as well. 
```Console
meta git clone git@github.com:dfki-asr/MOSIM.git
```
3. Checkout branch, if required, e.g. feature/InitialSetup
```Console
meta git checkout feature/InitialSetup
```
4. Update Submodules, e.g. using the git-submodules-update script
```Console
Deployment\git-submodules-update.bat
``` 
5. Deploy Framework from cmd
```Console
REM Deployment\deploy.bat <path_to_deployment_folder>
REM for example: 
Deployment\deploy.bat ..\Build
```

Afterwards, the script will generate a new Environment and setup all required folders. 

You can partially deploy the framework, either from the meta-git repository with the following examples
```Console
REM Only CSharp
Deployment\deploy.bat ..\Build -m CSharp 

REM Only Unity
Deployment\deploy.bat ..\Build -m Unity 

REM Only Python
Deployment\deploy.bat ..\Build -m Python

REM Copy packages for distribution
Deployment\deploy.bat ..\Build -m Packages 
```

In addition, each MOSIM-* repository has its own deploy script. In these scripts, using the -m toggle you can select individual components, e.g. to only deploy the C#-Adapter
```Console 
Repos\MOSIM-CSharp\Deployment\deploy.bat ..\Build -m Adapter
```
