# v2.0.0 Update Alpha 6

## New Features
- Updated to UE 4.15.0
- Batch installation scripts now work with custom installation paths of Unreal.
- Characters can now redirect montages so when using a child class of a character it is possible to configure a different montage to play instead of the one used in the parent class.

## Improvements
- Build Script no longer aborts completely when process cannot be executed.
- Added platforms to build template config.
- #139 Action Manager and Actions are now completely deprecated.
- #140 All deprecated methods now have deprecation warnings when used in Blueprints.
- Removed a lot of includes, thus improving compile times.
- Exposed transform methods of the OrientationComponent to Blueprints.

## Bugfixes
- Fixed #112 Portals now work with multiplayer characters.
- Fixed Anim BP transition rules being dependent on order of execution.
- Fixed PhysicsRotation not working when character is using PhysFlying movement mode.
- Fixed #113, #115, #118, #119 by introduced new experimental character Blueprint that does not use Anim BP transitions, but Anim Montages instead. That way "Using Root Motion from All" is no longer required. 
- Fixed icons missing in builds by reverting TAssetPtr back to direct texture references for Inventory icons and Weapon crosshairs. Added static methods to query both in blueprints from a class reference.


# v2.0.0 Update Alpha 5
## New Features
* Updated to UE 4.14.0
* Added Widget Interaction widget to character blueprints.

## Improvements
* Python build scripts now work without external dependencies (unless remote building with ssh) 
* Removed unnecessary cast nodes in Blueprints

# v2.0.0 Update Alpha 4
## New Features
* Updated to UE 4.13.1
* Example Content is now included in the plugin.
* Added installer scripts for Windows and Mac. [See updated setup instructions](https://github.com/FreetimeStudio/Adventure-Kit-Public/wiki/Setup#version-20-alpha-4-ue-413-and-later)

## Improvements
* Boomerang can now hit multiple target points on a single actor. 
* Updated plugin descriptor and added filter config.
* Can Equip Inventory is now callable from Blueprints.
* #130 Health and MaxHealth are now exposed on spawn.

## Bugfixes
* Constructors now use new SetupAttachment method, no longer throw warnings in pedantic builds.
* Added asset id loading to item widget. Icons no longer stay blank.
* Fixed "member access into incomplete type" errors for Mac builds.
* Fixed Secret Agent crosshair not displaying.
* #93 Editor module can now call runtime module BlueprintNative methods.
* #109 Character moves in the correct direction again when target locked.
* #131 Parkour Character only starts sliding if it has a certain minimum speed and no longer gets stuck inside vents.
* #132 Action Adventure character performs dodge around attack again.
* #133 Side Scroller character now turns correctly on ceilings.

# v2.0.0 Update Alpha 3
## New Features
* Updated to UE 4.13.0
* Weapons now work in Side Scroller template.
* Added respawning generic ammunition pickup for all demo map weapons.

## Improvements
* Added method for weapons to query the fire mode default object in Blueprints.
* Tracing weapon callbacks for hit and damage have been improved.
* Plugin source code structure now adheres to latest standard.
* Character no longer snaps at the last second when transitioning from walking to a zone.
* Item icons are now asset pointers, so they show up when querying class defaults
* Weapon crosshairs are now asset pointers, so they show up when querying class defaults
* Exposed Aim offset and aim direction methods to Blueprints.

## Bugfixes
* Character no longer faces controller rotation when in zones.
* Transition Correction now respects root motion translation scale.
* Wall walking character no longer ignores air control.
* Wall walking character no longer crashes when not having an orientation component.
* Ledge builder module now creates platform transitions for spline zones.
* Character can now transition between zones when wall walking.
* Root motion transitions are no longer replicated twice when lag is high (>500ms).

# v2.0.0 Update Alpha 2

## Improvements
* Core components are now a feature pack
* Character blueprint now has a method to set the root motion translation scale (wrapper for native unreal method)
* Added flag bCanBePickedUpByOverlap to pickups. Since all usables now need overlaps to be used this helps to create pickups that do not automatically get picked up when the user walks over them.
* Removed BaseTurnRate and BaseLookUpRate properties from AdvKitCharacter and updated Blueprints. That way they no longer collide when reparenting an already existing character blueprint.
* Character now has a delegate event for death.
* Sidescroller template now supports multiple characters.

## Bugfixes
* Having multiple characters do the exact same transition animation no longer causes flickering.
* Blueprint doors now replicate opening and closing.

# v2.0.0 Update Alpha
## New Features
* Multiplayer support for most native mechanics (game templates still need some work)
* Experimental spline zones for ledges, tight spaces and balancing beams
* Actions have been replaced by AnimNotifys and AnimNotifyStates (Actions still have legacy support):
  * Apply Transition Movement Mode
  * Orient To Zone
  * Set Item
  * Set Movement Mode
* Movement transitions are completely driven by AnimBlueprint
* Transition logic can be completely changed with blueprints now
* Support for custom zone physics by overriding events in the character blueprint.
* Camera system was moved into AdvKitCameraController component, is entirely overridable in blueprint.
* New Verbose and VeryVerbose log options and categories for easier debugging:
  * LogAdvKit
  * LogAdvKitZone
  * LogAdvKitItem
  * LogAdvKitSwitch
  * LogAdvKitWeapon
  * LogAdvKitAction
  * LogAdvKitCharacter
* When manually moving transition locations holding shift now snaps the locations to the zone

## Improvements
* Arrows can now stick to bones when hitting a skeletal mesh
* Using switches now requires for them to have a component overlapping the character. That way it no longer uses seemingly arbitrary switches.
* Transition correction now has configurable name fields to specify which anim curve to use
* Losing balance transition now has animations for falling off left and right
* Exposed a lot of zone methods to blueprint to make custom zone creation easier
* Exposed Drop method of inventory items to blueprints
* Zone location is no longer a custom class, but simply a vector
* Component visualizers for transitions now have a common base class
* Wall walking controller no longer needs the reset roll hotfix
* Wall walking character now aligns to orientation even if it does not use control rotation or orient to movement flag
* First person characters are now "True First Person" with an invisible but shadow casting head mesh

## Bugfixes
* Switching weapons while holding down the fire button no longer causes the weapon to fire indefinitely
* First person characters no longer slow down when looking at the floor
* Plugin now builds with the source version of the unreal engine which has more strict compile options set
* Character no longer aligns to controller rotation when in a zone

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