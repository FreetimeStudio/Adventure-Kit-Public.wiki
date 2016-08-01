**First of all, make a backup of your project prior to updating!**

**Currently the v2.0 version is still in alpha and unstable. Things might break that shouldn't!**

Changing out the plugin binaries should work without a problem, some Blueprints however have been modified a lot so be careful when overriding assets.

# Camera
Cameras are no longer referred to by tags, but instead by their names. Add an [AdvKitCameraController](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#camera-controller) component to your character Blueprint. In the details panel you can configure it's properties. Under configurations list you can add entries for each desired camera behavior. For the controller to take control of the camera, give it the name of the camera component to control.

# Character Sticking Arrows
Change the character mesh collision to 'Custom' and set Visibility to Block.

# Transition Correction
If transition correction does no longer work with your actions, open the Anim Montage in question and either rename the anim curve "Transition Location Correction" to "Transition Correction" or change the respective property name of the Anim Notify match the anim curve name.

# Items / Switches
In order for the character to interact with a switch, the switch needs to have an component that overlaps the character.

