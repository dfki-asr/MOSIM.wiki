# Installation of the MOSIM Framework

The MOSIM Framework requires two parts, an installation of the framework itself and a target engine project running the framework. This document contains instructions on how to install the framework. For more information on the integration in a target engine project, please consider the other articles in this Wiki. 

There are three ways to install the MOSIM framework:
1. Download the pre-compiled framework (Windows 10)
2. Compile the framework from source code
3. Deploy with docker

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

In order to compile the framework and compile all components (Launcher, MMUs, Adapters, Services) from scratch, we recommend cloning the MOSIM  [meta git](https://github.com/mateodelnorte/meta). Meta can be best installed using [node.js](https://nodejs.org/en/) using the command 
```Console
npm i -g meta
```

Afterwards, the repositories can be cloned using for example
```console
meta git clone git@github.com:dfki-asr/MOSIM.git
```

After cloning, it is recommended to set all paths in the `Deployment/DefaultVariables.bat` to the local system configuration and run the `Deployment/Initialize.bat` and `Deployment/git-submodules-update.bat` scripts, in order to set all variables properly and update all submodule dependencies throughout the framework. This will not only clone the main deploy functionality but all of the sub-repositories as well. For more information on the repository structure, please consider reading the Readme of this project. 

To ease development, the script `Deployment/set_local_unity_packages.bat` is recommended, which changes all Unity project dependencies to be within the filesystem rather than with additionally cloned repositories. This allows for proper debugging and development of the Unity packages, but the resulting changes to the manifests should not be pushed to the remote repository. 


To deploy the framework using the automated script, you need to provide information on your local installation of Visual Studio, Unity, and the folder, to which the MOSIM framework should be deployed. These environment variables are: 
* MOSIM_MSBUILD: the path to your local Visual Studio MSBuild executable
* MOSIM_UNITY: the path to your local Unity.exe 
* MOSIM_TARGET_PATH: the path to the folder, in which the framework should be deployed

To ease installation, you can adjust the paths in ```MOSIM/Deployment/DefaultVariables.bat``` and afterwards run ```MOSIM/Deployment/Initialize.bat```. 

Meta git does not consider submodules during cloning. The "Initialize" script already takes care of the update of submodules. If you do not utilize the Initialize script, you can run ```MOSIM/Deployment/git-submodules-update.bat``` instead. 

To deploy the MOSIM framework, please run ```MOSIM/Deployment/deploy.bat```. It is irrelevant from which folder you run the script. 

All of the deploy scripts require the CMD command prompt and do not work with Windows Powershell. 

**Due to a bug, the standalone Co-Simulation is preventing a correct startup when running in parallel with the Unity (internal) Co-Simulation. Hence, it is recommended to remove the CoSimulationStandalone in the Services Folder in the deployed environment.**


### Partial Deployment
There are several ways to deploy only parts of the project. By running the central `deploy.bat` script with a parameter ```-m [Language]```, individual sub-repositories can be deployed. In addition, each of the MOSIM repositories has its own deployment procedure with additional settings. 

## Deployment using Docker

Docker images for the MOSIM Framework are available at Docker Hub (https://hub.docker.com/) in repository "mosim01" (without quotes).

There you can find Docker images for all components of the MOSIM Framewok and for all services except the Unity IK service.

In the folders Docker/Dockerimages and Docker/Scripts you can find ReadMe.md files which give brief descriptions on how to create, use and manage the Docker images.

The Docker images were tested in a Windows and Linux environment.

For now the Docker images are started with scripts located in Docker/Scripts/Windows and Docker/Scripts/Linux, respectively.

# Integration in Target Engines

## Unity Target Engine Integration

In order to integrate MOSIM into a Unity environment, the core libraries have to be included and several annotations inside the scene have to be performed. In the following article, we describe, how to perform this integration in a clean Unity environment. To run the integration, you need to have access to an MMI-Environment, e.g. by downloading and executing the precompiled version as described in [section above](#installation-of-the-mosim-framework).

### Integration of the Core Framework

To integrate the MOSIM framework to a target engine project (a project in which you want to display the motion), please install the [MMIUnity Target Engine](https://github.com/dfki-asr/MMIUnity-TargetEngine) package. In the case of active development, we recommend first cloning the repository and then importing it to the unity project via a file path rather than directly including the package via git. This enables better debugging possibilities and the link to the git repository remains. For more information on [importing Unity packages from file sources](https://docs.unity3d.com/Manual/upm-ui-local.html) or [importing Unity packages from git repositories](https://docs.unity3d.com/Manual/upm-ui-giturl.html) please consider the respective Unity documentation. 

### Hierarchy Requirements

The MOSIM framework simulates humanoid avatars in a virtual environment. Hence, on the one hand, the Avatar has to be configured (see below). On the other hand, the scene has to be annotated in order for MMUs to interact with it. For this purpose, please add the `MMI Scene Object` Mono Behavior to every object, which should be visible in the MOSIM framework. 

![image](uploads/Integration/1.png)

In addition, all of the `MMI Scene Objects` should be attached to a central Scene component. Please create an empty object, name it `Scene` and move all objects, that should be visible for the MOSIM framework below this empty scene object. In the example below, the obstacle, table, avatar, and wrench are all tracked by the MOSIM framework. 

![image](uploads/Integration/2.png)

Last but not least, the unity scene has to be connected to the MOSIM framework. Please add the Mono Behaviors `Simulation Controller`, `Unity Scene Access`, and `MMI Settings` to the empty scene object previously created. In the MMI Settings, please enter your local settings of the MMI Environment. 

![image](uploads/Integration/3.png)

### Setting up the Avatar

The avatar has to have at least two Mono Behaviors attached to it. One is the `MMI Scene Object`, to be tracked as an object, the other is the `MMI Avatar`. Please set up the following parameters according to your specification. 

| Parameter | Description | Example |
| ------ | ------ | ------ |
| Root Transform | Unity Transform of the Avatar (not the root joint, but the object transform) | Avatar (transform) |
| Pelvis | First Joint of the Avatar (usually the pelvis) | pelvis (transform) |
| Use Skeleton Visualization | Display or hide the intermediate skeleton during the simulation | On / Off |
| Game Joint Prefab | Prefab used to display the intermediate skeleton. Not required if the intermediate skeleton is not displayed. | singleBone |
| Configurations File Path | Path to the retargeting configuration | configurations/avatar.mos |
| Use Remote Co-Simulation | Toggle to select whether to use an internal or remote co-simulator | On / Off |
| Allow Remote Co-Simulation Access | Toggle to select, whether external components (e.g. the behavior model) can access the internal co-simulator | On / Off |

![image](uploads/Integration/4.png)

In order for our retargeting solution to transfer the motions in real time to the target avatar, a configuration file is required. As the configuration process is not yet completely stable, we recommend to start with the example avatar under [Prefab folder](https://github.com/dfki-asr/MOSIM-Unity/tree/master/Demos/SimpleUnityDemo/Assets/MMI/Prefabs) and its [example configuration](https://github.com/dfki-asr/MOSIM-Unity/blob/master/Demos/SimpleUnityDemo/Assets/configurations/avatar.mos).

## Unreal Target Engine Integration
t.b.d.