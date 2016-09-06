**First of all, make a backup of your project prior to updating!**

**Currently the v2.0 version is still in alpha and unstable. Things might break that shouldn't!**

Changing out the plugin binaries should work without a problem, some Blueprints however have been modified a lot so be careful when overriding assets.

# Camera
Cameras are no longer referred to by tags, but instead by their names. Add an [AdvKitCameraController](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#camera-controller) component to your character Blueprint. In the details panel you can configure it's properties. Under configurations list you can add entries for each desired camera behavior. For the controller to take control of the camera, give it the name of the camera component to control.

# Character Sticking Arrows
Change the character mesh collision to 'Custom' and set Visibility to Block.

# Items / Switches
In order for the character to interact with a switch, the switch needs to have an component that overlaps the character.

# Transitions / Actions
In the previous version actions did a lot of stuff, for example handling how characters go from one zone to another. They should still work, if not please provide feedback they are not meant to break with the update. If you'd like to use the new system however: 

When a character wants to transition there is a property struct called PendingTransition where the target zone and transition component are set as well as a IsValid flag. Whenever the flag is set the character wants to transition to the set zone (even if null). You can now either call SetZone directly and clear the flag or you can play an animation with the SetTransitionZone AnimNotify which will do the same thing natively. 

More complex logic can be implemented as well. For example check if the target zone is left or right from the character and play a different animation depending on it. The animations both need the SetTransitionZone AnimNotify at the end. Now you have a character that can go left or right. Check the ABP_CH_AdvKitCharacter anim blueprint for the complete set of transitions.

# Transition Correction
If transition correction does no longer work with your actions, open the Anim Montage in question and either rename the anim curve "Transition Location Correction" to "Transition Correction" or change the respective property name of the Anim Notify match the anim curve name.

# Character
**Base Turn Rate** and **Base Look Up Rate** are no longer native properties, so be sure to create them in Blueprint.

<a href="images/Migration_RateVariables.png" targt="_blank"><img alt="Creating Variables" align="right" width="200px" src="images/Migration_RateVariables.png"></a>

In the Anim Blueprint ABP_CH_AdvKitCharacter go the Anim Graph, select the "Layered blend per bone" node in "Blend Upper Body Pose and Montages" and uncheck "Blend Root Motion Based on Root Bone".

**4.13 Only**: The icon property of inventory items and the reticule property of weapons have been replaced by TAssetPtrs. If you accessed them directly you need to add a "Resolve Asset Reference" call before using them.