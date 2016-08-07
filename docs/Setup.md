This tutorial goes over the steps to use the plugin, whether it was downloaded in a release form or checked out from GitHub.

Which version do you want to setup?

* [Version 2.0](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#version-20)

* [UE4 Marketplace](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#ue4-marketplace)

* [Sellfy](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#sellfy)

* [GitHub Source](/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#github-source)

#Version 2.0
1. Please forward the purchase receipt email to githubaccess@freetimestudio.net and include your GitHub username in the form "username: YourGitUserName" **(not your registered email)**.
2. You will then be invited to the repository.
3. Log in with your GitHub account.
4. Go to https://github.com/FreetimeStudio/Adventure-Kit/releases/latest and download the latest AdvKitRelease_AB_XY.zip
5. Extract the zip file.
6. Copy the AdvKitPlugin folder to _UE_Install_Dir/4.XX/Engine/Plugins/_
7. If you already installed an older version from the marketplace, delete _UE_Install_Dir/4.XX/Engine/Plugins/Marketplace/AdvKitPlugin_
8. Copy the content of the Templates folder to _UE_Install_Dir/4.XX/Templates/_
9. Copy the content of the FeaturePacks folder to _UE_Install_Dir/4.XX/FeaturePacks/_
10. You can now create projects with the new game templates
11. You can also open the AdvKitExamples project with all content of the kit.

# UE4 Marketplace
The launcher already installed the plugin to _UE_Install_Dir/4.XX/Engine/Plugins/AdvKitPlugin_. Due to marketplace/launcher limitations it only installs the plugin and not any of the game templates. The following steps describe how to get the example content.

1. Please forward the purchase receipt email to githubaccess@freetimestudio.net and include your GitHub username in the form "username: YourGitUserName" **(not your registered email)**.
2. You will then be invited to the repository.
3. Log in with your GitHub account.
4. Go to https://github.com/FreetimeStudio/Adventure-Kit/releases/latest and download the latest AdvKitRelease_AB_XY.zip
5. Extract the zip file.
6. Copy the content of the Templates folder to _UE_Install_Dir/4.XX/Templates/_
7. Copy the content of the FeaturePacks folder to _UE_Install_Dir/4.XX/FeaturePacks/_
8. You can now create projects with the new game templates
9. You can also open the AdvKitExamples project with all content of the kit.

# Sellfy
**Note**: You don't need GitHub access, but if you want to please forward the purchase receipt mail to githubaccess@freetimestudio.net and include your GitHub username in the form "username: YourGitUserName" **(not your registered email)**.

After the kit is unzipped the folder should look like this:
* **AdvKitPlugin** This is the plugin folder with the source code and binaries of the plugin.
* **Documentation** This folder contains a local copy of this wiki as well as the api documentation.
* **Examples** An example project that contains all template maps and a demo map that shows all features of the kit.
* **Templates** In this folder are all templates for new projects with the kit.
* **FeaturePacks** In this folder contains the core feature pack for new projects with the kit.
* **Readme.html** A quick overview on how to use the release.


## Installation
To use the plugin globally copy the _AdvKitPlugin_ folder either to _UE_Install_Dir/4.XX/Engine/Plugins/_ and enable it in the editor under Edit->Plugins->Adventure Kit. Copy the content of the Templates folder into _UE_Install_Dir/4.XX/Templates/_ You should now be able to create and run new projects using the templates and open the Example project.

You can also use the plugin on a per-project basis. To do that copy the _AdvKitPlugin_ folder to _YourProject/Plugins/_ and enable it in the editor under Edit->Plugins->Adventure Kit in your project.

## Compiling
If you are using Windows or Mac you should be able to skip this step as the binaries for either are already included with the release.

In order to compile the plugin you need Visual Studio 2015/XCode installed and a C++ project. If you do not already have such a project you can create a new project with the launcher and choose "Basic Code". The project does not need the starter content. 

Next create a new folder called _Plugins_ in the same directory as the .uproject file and copy the _AdvKitPlugin_ folder into it. Right click the .uproject file and choose "Generate Visual Studio/XCode Project Files". After that open the VS/XCode project and compile it.

Further info:
* Windows & Mac: https://docs.unrealengine.com/latest/INT/Programming/Development/CompilingProjects/index.html
* Linux https://wiki.unrealengine.com/Building_On_Linux#Generating_project_files_for_your_project

# GitHub Source
## Compiling
1. Check out latest version from GitHub.
2. Use UE4 to generate project files for AdvKitSamples.uproject
3. Compile project
6. Execute Scripts/update_template_content.py to generate the game templates and feature packs

The code in the example project is necessary because UE4 will not compile plugins on their own. A minimun source is required to generate project files. The code is however not needed for anything else.

## Installation
To use the plugin globally copy the folder _AdvKitExamples/Plugins/AdvKitPlugin_ either to _UE_Install_Dir/4.XX/Engine/Plugins/_ and enable it in the editor under Edit->Plugins->Adventure Kit. Copy the content of the Templates folder into _UE_Install_Dir/4.XX/Templates/_ and the content of the FeaturePacks folder into _UE_Install_Dir/4.XX/FeaturePacks/_. You should now be able to create and run new projects using the templates and open the Example project.

You can also use the plugin on a per-project basis. To do that copy the _AdvKitPlugin_ folder to _YourProject/Plugins/_ and enable it in the editor under Edit->Plugins->Adventure Kit in your project.

