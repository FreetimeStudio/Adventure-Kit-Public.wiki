# v1.3.2 Update
## New Features
* Updated to UE 4.12.3
* Added first person body mesh and head for shadow only.
* Added quick links to overview page for api documentation.

## Improvements
* Improved scary game and parkour first person mode with camera and animation modifications (reducing head bobbing).
* Updated setup guide and removed confusing wording.

## Bugfixes
* Fixed parkour camera sometimes clipping through the wall.
* Fixed AI bugs on the secret agent template. The enemies now behave as intended. 
* Fixed secret agent player still being able to hit crouch and change vision modes after death.
* Fixed tight space leave action preventing pawn to use control rotation.
* Fixed footstep sounds in secret agent template.
* Fixed secret agent player character being stuck in the ground in packaged game. 
* Fixed the action adventure character not spawning in packaged game.

# v1.3.1 Update
## New Features
* Released on Unreal Marketplace!

## Bugfixes
* Fixed collision channels for zone movement. Player got stuck sometimes.
* Fixed memory puzzle in demo map. Constructor apparently did not have access to buttons.

# v1.3
## New Features
* Updated to UE 4.12
* New Adventure Kit Side Scroller Game Template
* New core sandbox map akin to the demo map which can be used independently from other templates.

## Improvements
* Folder structure and assets are now in accordance with UE4 Marketplace guidelines.
* All meshes now have a correct scale and no longer need to be up-scaled to match character size.

## Bugfixes
* Wall walking character no longer walks slower when player is looking at the ground or up.
* Transition action debug log flag prevented return statement.
* Fixed toggle cursor method, game lost input focus when cursor was shown.
* Entering a tight space no longer makes the character snap at the end.

#v1.2.1
Hotfix

Project configs were wrong due to an error during the 4.10 merge. This update fixes that.
Downloads

# v1.2
Updated the kit to UE 4.11, removed deprecated code and updated assets and templates.


# v1.1
## New Features
* Character can now collide with world geometry while moving in zones.
* Dynamic moving zones are supported now.
* Custom context menu for zones to manage supported characters
* Custom editor tools for manual transition creation and configuration
* Transitions are now almost completely driven by AnimMontages: 
   * Animation correction now works with by using a native AnimNotifyState that automatically extracts root motion and adds compensation for transition offsets.
   * Transition correction alpha is now extracted from anim curves of the montage.
   * Transition correction can now override root motion completely instead of only adjusting it.
   * Created native AnimNotifys that can invoke character modifiers and apply the transition zone
   * Changing the play rate of a montage changes the speed of the transition. 

## Impovements
* Portals can now have a fixed orientation instead of always facing the player.
* Transition components now have a visualizer so they no longer use arrow components to show transitions.
* Transitions created by build modules are now as persistent as possible. If a transition is changed the component stays the same instead of removing it and creating a new component. The transitions life cycle is now handled natively to survive construction script calls.
* Dynamic transitions can be toggled active/inactive by a flag now.
* Grabbing a ledge from falling no longer snaps but is interpolated smoothly.
* Added configurable flags on a character to enable/disable entering zones automatically from hits or overlaps.
* Adding input vector no longer requires two function calls for local and global, now there is one to set both. This function is also no longer mandatory and the user can set the movement vector any way they want.
* Weapons can now be configured to make the character look at target locks or not.
* Added grapple pose for the character when using grappling hook to go to ledges.
* Removed a lot of transition actions while retaining all movement options due to the new AnimMontage system. 
* Setting a zone for a character no longer automatically snaps the character to it, this is now configurable by a parameter.
* Zone movement properties (like max ledge speed, offset, etc.) are now part of the movement component and no longer inside the movement capability struct making them easily adjustable by the user at runtime.

## Bugfixes
* Targeting camera mode is no longer stuck when quickly changing weapons.
* Secret Agent character can now die even when crouched.
* Action Adventure character no longer gets stuck on ledges.
* Character can now enter other zones after letting go of the zip line.
* FaceRotation no longer resets the character's rotation while doing a transition.
* AnimMontages with root motion now play correctly when using wall walking.

# v1.0 
First Release