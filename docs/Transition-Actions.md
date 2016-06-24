Whenever the character wants to enter or exit a zone a transition action has to handle it. First the physics transition action is called to determine which action handles the transition and that action then handles character movement, animation etc.

# Physics Transition
The physics transition's purpose is to redirect to another action depending on which movement mode the character transitions from and to. E.g. ledge climbing to ladder will start a different action than ledge climbing to walking. 

# Zone Transition
A zone transition is an action that handles how the character changes from zone to zone. The most common way is by playing an animation (e.g. jumping) that moves the character towards the new zone.

## Anim Montages
<a href="images/TransitionAction_Montage.png" targt="_blank"><img alt="Transition Action Montage" align="right" width="200px" src="images/TransitionAction_Montage.png"></a>


### Modify Character
Applies a configurable list of [modifiers](/FreetimeStudio/Adventure-Kit-Public/wiki/Actions#modifiers) to the character that is playing the montage.

### Set Transition Zone
Set the zone the character is transitioning as the character's current zone. It has a flag to make the character snap to the new zone or only set the zone as the character's new movement base.

### Transition Correction
Ideally an animation would always match the exact translation and rotation of a target zone, however, especially when moving zones are used, it can happen that the root motion makes the character end up somewhere else. 

In order to compensate for these offsets the "Transition Correction" notify state can be added to the montage. This state will adjust the character's movements during the animation so it matches the intended transformation.

The state relies on up to three animation curves:
- **Transition Location Correction**:
     Alpha value of where the character should be relative between the two zones.
- **Transition Rotation Correction**:
     Alpha value of what rotation the character should have relative to the two zones.
- **Transition Correction Enforcement**:
     Instead of adding an offset the state can also completely override the character's transformation. In that case this curve drives how much the character's orientation is replaced with the interpolated one.
	
## Single Animation
This action is the rudimentary transition which has only one animation that determines said transition.

## Directional
<a href="images/TransitionAction_Directional.png" targt="_blank"><img alt="Transition Action Directional Properties" align="right" width="200px" src="images/TransitionAction_Directional.png"></a>
The directional transition action can play different animations depending on which direction a transition is going relative to the character. For example if the transition direction is up the character does a jump or if it is down the character lets go. 

## No Anim
<a href="images/TransitionAction_NoAnim.png" targt="_blank"><img alt="Transition No Anim Properties" align="right" width="200px" src="images/TransitionAction_NoAnim.png"></a>
In case there is no animation for a transition this action can be used. It provides all properties necessary for a smooth interpolation like the [Transition Correction](#Transition Correction) inside of a montage.