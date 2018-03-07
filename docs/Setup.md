This tutorial goes over the steps to use the plugin, whether it was downloaded in a release form or checked out from GitHub.

Which version do you want to setup?

* [4.13 and up](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#latest)

* [pre 4.13](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#older-versions)

* [GitHub Source](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#github-source)

# Latest
**(UE 4.13 v2.0 Alpha 4 and later)**

1. If you installed the plugin from the marketplace, go to _UE_Install_Dir/4.XX/Engine/Plugins/Marketplace/AdvKitPlugin_. If you downloaded the kit from Sellfy, extract the AdvKitPlugin folder to _UE_Install_Dir/4.XX/Engine/Plugins/Marketplace/_ and open it.
6. Installing additional content:
  1. You can either use the install script:
    * **Windows**: Double click the **install.bat** and wait for it to finish. 
    * **Mac OS**: Open a terminal, navigate to the folder and execute the following commands: 
      * `chmod install.sh u+x`
      * `./install.sh`
  2. Or manually copy the folders:
    * Copy the content of the AdditionalContent/Templates folder to _UE_Install_Dir/4.XX/Templates/_
    * Copy the content of the AdditionalContent/FeaturePacks folder to _UE_Install_Dir/4.XX/FeaturePacks/_
7. After restarting the editor you can now create projects with the new game templates
8. You can also copy the example project in AdditionalContent/ExampleProject to your desktop or another folder and open it. The project contains all example content and game templates in one.

# Older Versions
**(Pre UE 4.13 v2.0 Alpha 4)**

* [Version 2.0](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#version-20)

* [UE4 Marketplace](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#ue4-marketplace)

* [Sellfy](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#sellfy)


## Version 2.0
1. Please forward the purchase receipt email to githubaccess@freetimestudio.net and include your GitHub username in the form "username: YourGitUserName" **(not your registered email)**.
2. You will then be invited to the repository.
3. Log in with your GitHub account.
4. Go to https://github.com/FreetimeStudio/Adventure-Kit/releases and download the latest AdvKitRelease_4XY_200alpha.zip
5. Extract the zip file.
6. Copy the AdvKitPlugin folder to _UE_Install_Dir/4.XX/Engine/Plugins/Marketplace/_
7. Copy the content of the Templates folder to _UE_Install_Dir/4.XX/Templates/_
8. Copy the content of the FeaturePacks folder to _UE_Install_Dir/4.XX/FeaturePacks/_
9. You can now create projects with the new game templates
10. You can also open the AdvKitExamples project with all content of the kit.

## UE4 Marketplace
The launcher already installed the plugin to _UE_Install_Dir/4.XX/Engine/Plugins/Marketplace/AdvKitPlugin_. Due to marketplace/launcher limitations it only installs the plugin and not any of the game templates. The following steps describe how to get the example content.

1. Please forward the purchase receipt email to githubaccess@freetimestudio.net and include your GitHub username in the form "username: YourGitUserName" **(not your registered email)**.
2. You will then be invited to the repository.
3. Log in with your GitHub account.
4. Download the latest release for the Unreal version you use:
   *  UE 4.13: https://github.com/FreetimeStudio/Adventure-Kit/releases/download/2.0.0-alpha.3/AdvKitRelease_413_200alpha3.zip
   *  UE 4.12: 
        * v1.3.2 https://github.com/FreetimeStudio/Adventure-Kit/releases/download/v1.3.2/AdvKitRelease_412_132.zip
        * v2.0 Please follow the [Version 2.0 Instructions](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#version-20)
   *  UE 4.11: https://github.com/FreetimeStudio/Adventure-Kit/releases/download/v1.2.1/AdvKitRelease411_v121.zip
5. Extract the zip file.
6. Copy the content of the Templates folder to _UE_Install_Dir/4.XX/Templates/_
7. You can now create projects with the new game templates
8. You can also open the AdvKitExamples project with all content of the kit.

## Sellfy
**Note**: You don't need GitHub access, but if you want to please forward the purchase receipt mail to githubaccess@freetimestudio.net and include your GitHub username in the form "username: YourGitUserName" **(not your registered email)**.

After the kit is unzipped the folder should look like this:
* **AdvKitPlugin** This is the plugin folder with the source code and binaries of the plugin.
* **Documentation** This folder contains a local copy of this wiki as well as the api documentation.
* **Examples** An example project that contains all template maps and a demo map that shows all features of the kit.
* **Templates** In this folder are all templates for new projects with the kit.
* **Readme.html** A quick overview on how to use the release.


### Installation
1. Copy the AdvKitPlugin folder to _UE_Install_Dir/4.XX/Engine/Plugins/Marketplace/_
2. Copy the content of the Templates folder to _UE_Install_Dir/4.XX/Templates/_


### Compiling
If you are using Windows or Mac you should be able to skip this step as the binaries for either are already included with the release.

In order to compile the plugin you need Visual Studio 2015/XCode installed and a C++ project. If you do not already have such a project you can create a new project with the launcher and choose "Basic Code". The project does not need the starter content. 

Next create a new folder called _Plugins_ in the same directory as the .uproject file and copy the _AdvKitPlugin_ folder into it. Right click the .uproject file and choose "Generate Visual Studio/XCode Project Files". After that open the VS/XCode project and compile it.

Further info:
* Windows & Mac: https://docs.unrealengine.com/latest/INT/Programming/Development/CompilingProjects/index.html
* Linux https://wiki.unrealengine.com/Building_On_Linux#Generating_project_files_for_your_project

# GitHub Source
# 4.14 and later
1. Check out latest version from GitHub.
2. Copy the config_template.json to config.json and edit all paths ("C:/etc") to fit paths on your system, e.g. to your unreal installation and project folder. (In case your checkout does not have one, use this: https://github.com/FreetimeStudio/Adventure-Kit/blob/4.14/config_template.json)
3. Prior to the commit of [Nov 25, 2016](https://github.com/FreetimeStudio/Adventure-Kit/commit/2bea57afa613b63ca8b1fe16c44965dd57fa20c7) you need to install [Doxygen](http://www.stack.nl/~dimitri/doxygen/), after that it is optional
4. Execute Scripts/deploy.py to compile the project, plugin, generate the game templates and feature packs (this is a [Python 3](https://www.python.org/download/releases/3.0/) script so you need to have python installed)
5. The process should produce a AdvKitRelease.zip in the main project folder. You can use this like you would a regular [release](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#latest)

# 4.13 and earlier

1. Check out latest version from GitHub.
2. Use UE4 to generate project files for AdvKitExamples/AdvKitExamples.uproject
3. Compile project
4. Execute Scripts/update_template_content.py to generate the game templates and feature packs (this is a [Python 3](https://www.python.org/download/releases/3.0/) script so you need to have python installed)
5. The first time the script runs it will create a config.ini file that you need to open up and change the first set of variables and run it again: 
```ini
[UE]
installdir = C:/Program Files/Epic Games
version = 4.12
``` 
6. Copy the AdvKitExamples/Plugins/AdvKitPlugin folder to _UE_Install_Dir/4.XX/Engine/Plugins/Marketplace/_
7. Copy the content of the Templates folder to _UE_Install_Dir/4.XX/Templates/_
8. Copy the content of the FeaturePacks folder to _UE_Install_Dir/4.XX/FeaturePacks/_

The code in the example project is necessary because UE4 will not compile plugins on their own. A minimun source is required to generate project files. The code is however not needed for anything else.
