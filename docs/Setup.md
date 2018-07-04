This tutorial goes over the steps to use the plugin, downloaded in a release form. If you want to setup versions OLDER than 4.13 or compile from source, look [HERE](/FreetimeStudio/Adventure-Kit-Public/wiki/Older-Setup-&-Source)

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