# Installation of the MOSIM Framework

The MOSIM Framework requires two parts, an installation of the framework itself and a target engine project running the framework. This document contains instructions on how to install the framework. For more information on the integration in a target engine project, please consider the other articles in this Wiki. 

There are three ways to install the MOSIM framework: (i) download of the pre-compiled framework (Windows 10), (ii) compilation of the framework from source code and (iii) using docker. 

## Installation of the pre-compiled Framework
In order to install the precompiled framework, please download the MMIEnvironment and extract the contents to a new folder (e.g. Environment). Inside the released framework, you will find the following structure:

* Environment/Launcher - contains the launcher
* Environment/Adapters - contains the C# and Unity Adapter
* Environment/MMUs - contains several basic MMUs from our open-source release
* Environment/Services - contains several services from our open-source release

To start the framework, please execute the Launcher. Upon first execution, it will ask for the location of the environment. Please provide the path to your environment folder (the folder containing adapters, mmus and services). Afterwards, the launcher will find and start all components automatically. During this process, several notifications from your firewall will appear and will require elevated rights to register the components with the firewall. This step is required for the different components to communicate. Afterwards, the MMILauncher should be started and display several Adapters, MMUs and Services, similar to the image below.

![image](https://user-images.githubusercontent.com/3863942/166486452-a69ce075-6d7b-4279-9226-823c5b3d826d.png)

## Manual Deployment from source code
In order to be able to deploy the framework, you need to have the following software installed on your machine:
* git
* meta git
* Microsoft Visual Studio
* Unity Version 2019.xx

The exact version of Unity should not matter, as long as the MMUs and Adapter are compiled using the same version. E.g. if the Adapter is compiled using 2019.24.1f but the MMUs are compiled with 2019.42.3f, the adapter would not be able to load the MMU. 

In order to compile the framework and compile all components (Launcher, MMUs, Adapters, Services) from scratch, we recommend cloning the MOSIM meta git using for example
```console
meta git clone git@github.com:dfki-asr/MOSIM.git
```
This will not only clone the main deploy functionality but all of the sub-repositories as well. For more information on the repository structure, please consider reading the Readme of this project. 

To deploy the framework using the automated script, you need to provide information on your local installation of Visual Studio, Unity, and the folder, to which the MOSIM framework should be deployed. These environment variables are: 
* MOSIM_MSBUILD: the path to your local Visual Studio MSBuild executable
* MOSIM_UNITY: the path to your local Unity.exe 
* MOSIM_TARGET_PATH: the path to the folder, in which the framework should be deployed

To ease installation, you can adjust the paths in ```MOSIM/Deployment/DefaultVariables.bat``` and afterwards run ```MOSIM/Deployment/Initialize.bat```. 

Meta git does not consider submodules during cloning. The "Initialize" script already takes care of the update of submodules. If you do not utilize the Initialize script, you can run ```MOSIM/Deployment/git-submodules-update.bat``` instead. 

To deploy the MOSIM framework, please run ```MOSIM/Deployment/deploy.bat```. 

All of the deploy scripts require the CMD command prompt and do not work with Windows Powershell. 

**Due to a bug, the standalone Co-Simulation is preventing a correct startup when running in parallel with the Unity (internal) Co-Simulation. Hence, it is recommended to remove the CoSimulationStandalone in the Services Folder in the deployed environment.**


### Partial Deployment
There are several ways to deploy only parts of the project. By running the central `deploy.bat` script with a parameter ```-m [Language]```, individual sub-repositories can be deployed. In addition, each of the MOSIM repositories has its own deployment procedure with additional settings. 

## Deployment using Docker
t.b.d.

# Integration in Target Engines

## Unity Target Engine Integration

## Unreal Target Engine Integration
t.b.d.