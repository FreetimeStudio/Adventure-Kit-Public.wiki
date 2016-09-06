This page describes how the default example character is set up. It is split into the [character blueprint](#character-blueprint) and the [anim blueprint](#anim-blueprint) the mesh uses. Both have a rather complex setup, the absolute minimum required for Adventure Kit characters can be seen in the [minimal example](Minimal).

# Character Blueprint
## Skeleton
<a href="images/AdvCharacter_Skeleton_Sockets.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Skeleton_Sockets.png"></a>
The mesh used by the default character is UE4's default mannequin. It has three extra sockets, two to attach items to and one for the first person camera. There is no restriction to the configuration of sockets. Items can be attached to any socket or bone configured in their _Attach Socket_ property. The head socket is used to start weapon traces from and restrict the first person view, but a different name can be configured in the character's _Head Socket_ property.

## Components
<a href="images/AdvCharacter_Components.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Components.png"></a>
The character is mostly based on UE4's template third person character, but has more components - mainly cameras. Each of the cameras (First Person, Third Person, Shoulder and Target Lock) is identified by a component tag. If no tagged camera is present the kit's camera system will be disabled. Both the shoulder and third person camera are attached to spring arm components, the first person camera is attached to the head socket of the character. The target lock camera is attached to a target lock component which will focus on the character's target if activated. 

Additionally the character has a [footstep component](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#footstep-component) which can be configured to do traces downwards an play a sound based on the physical material on the floor. The character movement component is natively set to the Adventure Kit version if the character's parent class is an AdvKitCharacter.

## Input
### Movement 
<a href="images/AdvCharacter_Input_Movement.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Input_Movement.png"></a>
Movement input is mostly the same as it is for the template third person character with the main difference being the _Add Conditional Movement Input_ method. This method will add a different acceleration to the character depending on the movement mode. In most cases the _World Direction_ will be used, but when climbing a wall for instance the _Local Direction_ will be uesed and transformed by the character's orientation. That way the character will climb upwards when using the forward input axis.

### Inventory 
<a href="images/AdvCharacter_Input_Inventory.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Input_Inventory.png"></a>
The inventory inputs are pretty much only direct function calls when a key is pressed. There is one to cycle to the previous or next item and one to find and use the closest usable (like a switch or pickup). Inventory cycling is bound to the scrollwheel and using to E by default.

### Weapons
<a href="images/AdvCharacter_Input_Weapons.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Input_Weapons.png"></a>
Like the inventory bindings this section converts key presses to weapon function calls. Pressing R makes the character reload, left mouse button fire the default fire mode and right mouse button the secondary one (if present). Releasing the mouse buttons will make the weapon stop firing. If no weapon item is equipped the methods won't do anything.

### Targeting
<a href="images/AdvCharacter_Input_Targeting.png" targt="_blank"><img alt="" align="left" width="200px" src="images/AdvCharacter_Input_Targeting.png"></a>
When toggling the target lock the target the character currently has is locked or unlocked. While the character has no locked target it will automatically choose the closest one as the current one.

### Cursor
<a href="images/AdvCharacter_Input_Cursor.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Input_Cursor.png"></a>
This toggle inverts the mouse cursor visibility. The _Set Mouse Cursor Enabled_ method of the character sets the flag in the player controller, but also guarantees focus of the game window. That way the cursor will not be stuck to the window borders when set invisible, which would lead to the view rotation being restricted. 

### Misc
<a href="images/AdvCharacter_Input_Misc.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Input_Misc.png"></a>
The last section takes care of cycling through the configured cameras with Tab and doing a dodge with Shift. Dodging internally starts a dodge action which is configured in the _Default Actions_ array of the character.

## Custom Physics
<a href="images/AdvCharacter_CustomPhysics.png" targt="_blank"><img alt="" align="left" width="200px" src="images/AdvCharacter_CustomPhysics.png"></a>
The zipline physics starts with an overlap, checks if the overlapped zone is a zipline and then sets the character physics and current zone to that. From that point on the character uses custom physics and the character's location in the zone is changed along the line until it is either at the end and stops moving or the player hits crouch which makes it let go of the zipline and start falling. The other custom movement mode is started by the grappling hook and delegates movement to the weapon blueprint.

**TODO** more documentation

##Actions
<a href="images/AdvCharacter_Properties_Actions.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_Properties_Actions.png"></a>

**NOTE: Since v2.0 actions are no longer recommended, everything is handled by the anim blueprint now, see the [[v2.0 Integration Tutorial]] for more explanation**

The example character has a set of actions configured by default. The most important one is the physics transition action which takes care of all the transitions involving zones. The sword actions are called upon by the sword weapon and the point and click action by pickup switches. Dodging is called internally by the event graph.

### Physics Transition
<a href="images/AdvCharacter_PhysicsTransition.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_PhysicsTransition.png"></a>
This action redirects to other actions depending on the transition between movement modes into, out of and between zones. Every movement mode change goes through this action. How to set up transition actions is shown [here](https://www.youtube.com/watch?v=mHeV1uwUjpQ&list=PLA03OHAaHgYrsh5HImQhWhO5s0nDPyj2g&index=6 ) and [here](https://www.youtube.com/watch?v=mBFEpQKVfAU&list=PLA03OHAaHgYrsh5HImQhWhO5s0nDPyj2g&index=7 ).

### Dodging
The dodge action makes the character move in a specified direction utilizing root motion and the walking movement mode. It also plays the dodge animation accordingly.

# Anim Blueprint
## Event Graph
### Update
<a href="images/AdvCharacter_AnimBP_EventGraph_Overview.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_Overview.png"></a>
The main update event first sets the variables of the owning character and movement component. In case one of them isn't an Adventure Kit class the rest of the methods are not going to be called. Otherwise it goes through different sections of methods to read variables of the character and save them for the anim graph.

### Speed and Velocity
<a href="images/AdvCharacter_AnimBP_EventGraph_Speed.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_Speed.png"></a>
This block is responsible for setting speed variables. First the character's velocity in world space is read and it's length saved in the Speed variable. Next the angle of the velocity is calculated relative to the character's rotation. Lastly the velocity is transformed into the character's local space and from that an angle for wall climing is calculated, regardless of whether or not the character is actually climbing at the moment.

### Adventure Kit Variables
<a href="images/AdvCharacter_AnimBP_EventGraph_AdvVars.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_AdvVars.png"></a>
This block takes care of buffering special adventure kit variables such as movement mode, balance and the custom physics of the current zone. It also sets the max speed and a relative speed for blend spaces.

### Inventory
<a href="images/AdvCharacter_AnimBP_EventGraph_Inventory.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_Inventory.png"></a>
This gets the characer's inventory manager and sets the current weapon type and in case the held item is a charging weapon the percent of the charge (e.g. for the bow). If the character is in the process of equipping another item the _Pending Inventory_ is used instead of the current. The weapon type is a blueprint enum called WeaponType where new entries can be added to if needed.

### Aim Offset
<a href="images/AdvCharacter_AnimBP_EventGraph_AimOffsetVars.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_AimOffsetVars.png"></a>
Aim offsets are the difference between the character's orientation and the view orientation. This block buffers it and sets a flag if the currently held item wants to use them (e.g. for targeting weapons).

### Footsteps
<a href="images/AdvCharacter_AnimBP_EventGraph_FootStepsAnimNotify.png" targt="_blank"><img alt="" align="left" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_FootStepsAnimNotify.png"></a>
<a href="images/AdvCharacter_AnimBP_EventGraph_FootStepsEvents.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_FootStepsEvents.png"></a>
Footsteps start with an AnimNotify on the running animation of the character. One notify is for the left foot and one for the right foot. When triggered the notifys call the corresponding event in the Anim Bluperint and are redirected to a _Play Footstep_ <a href="images/AdvCharacter_AnimBP_EventGraph_FootStepsFunction.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_EventGraph_FootStepsFunction.png"></a>
function. The function tries to get the [footstep component](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#footstep-component) from the owning character and calls the _Play Footstep_ method on it with the corresponding index for the left or right foot.

## Anim Graph
### State Machine
<a href="images/AdvCharacter_AnimBP_AnimGraph_StateMachine.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_AnimGraph_StateMachine.png"></a>
Like the rest, the state machine is based on the third person template character with the Idle/Run and Jump states working almost like the original. The big difference is the Center conduit: Almost all states can transition to all other states so the contuit is always open and transitions to one state if the character has right movement mode and back if the movement mode changes.

Each state holds a blend space or animation. Blend spaces are driven by the bufferd variables from the event graph.

### Item Pose
<a href="images/AdvCharacter_AnimBP_AnimGraph_Poses.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_AnimGraph_Poses.png"></a>
The character's upper body can have a different pose from the lower one if holding an item. This is done by blending a special pose upwards of the spine in case the weapon type is different from default. All poses are animations, but the bow pose is special in that it is an animation which is evaluated relative to the charge percent of the bow. 

### Aim Offset Blending
<a href="images/AdvCharacter_AnimBP_AnimGraph_PoseBlendAimOffset.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_AnimGraph_PoseBlendAimOffset.png"></a>
If an item sets the flag to use the aim offset the offest rotation is applied to a spine bone in the component space of the mesh component.

### Blend Hotfix
<a href="images/AdvCharacter_AnimBP_AnimGraph_BlendHotfix.png" targt="_blank"><img alt="" align="right" width="200px" src="images/AdvCharacter_AnimBP_AnimGraph_BlendHotfix.png"></a>
**Though it is not elegant for now this seems to be the only way at the time of writing.** Since the character can change its movement mode during full body anim montages the locomotion state machine needs to be ticked even when a montage is overriding the pose. To ensure this the full body pose is always blended in by the lowest amount possible so it keeps ticking but does not interfere with the visuals.