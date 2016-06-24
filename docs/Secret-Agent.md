<img alt="Header" src="images/ExampleHeader_SecretAgent.png">

Stealth game example where the player has to sneak around enemies and can hide in the shadows. The player can also perform non-lethal take downs.

# Characters
Each character has a _State_ variable to define whether it is Calm, Alerted, Unconscious or Dead. If a character is dead its heat value will gradually decrease and dim the emission of their heat material so they start to look colder in [heat vision](#heat) mode. It will however not reach zero to simulate "room temperature". 

## Player
<a href="images/SecretAgent_Player.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_Player.png"></a>

The player character is equipped with a pistol and night vision goggles. It can crouch to move around more silently and perform take downs when standing behind enemies. Take downs are driven by actions and render the enemy unconscious, as opposed to killing them with the pistol.

### Take downs
When the player wants to perform a take down a trace is done forward from the character to test if another character is in front of them. If it is and the character is not already down and has its back towards the player it will start a take down action and give the victim as a reference to the action. The _take down instigator_ action first starts the _take down victim_ action on the target and both actions play the respective [AnimMontage](https://docs.unrealengine.com/latest/INT/Engine/Animation/AnimMontage/index.html) so the two characters act in sync. In case the player character does not align correctly with the target the action will gradually move it into position during each tick. When the victim is down the action sets its state to _Unconscious_


### Silent Crouching
The character has a special foot step component that sets a variable flag on the spawned sound depending on whether or not the owner is crouched and only calls _Make Noise_ when uncrouched. The flag is used by a branch in the audio cue of the footstep. If it is set the sound will be much more muffled. (Of course the component could also play two different sounds depending on the crouched state, but this demonstrates how to use a [sound cue parameter](https://docs.unrealengine.com/latest/INT/Engine/Audio/SoundCues/NodeReference/index.html#branchnode) )

## Enemy
<a href="images/SecretAgent_Enemy.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_Enemy.png"></a>

Enemies are patrolling along paths defined by target actors and shoot if they sense the player character. They can only see the player character when it is standing in the light or bumps into them. If their state is _Dead_ or _Unconscious_ the behavior tree goes into a state where it does not do anything. When shooting the AI also checks if another enemy blocks the path to the player so they don't accidentally shoot each other.

# UI
## Health Bar
<a href="images/SecretAgent_Healthbar.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_Healthbar.png"></a>
The health bar is realized as a styled _Progress Bar_ widget that has a binding for its progress which is the owner character's _Health_ divided by its _Max Health_.

## Light Indicator
<a href="images/SecretAgent_LightBar.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_LightBar.png"></a>
The light indicator is a slider widget that displays the value of the light sum <a href="images/SecretAgent_LightIndicator.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_LightIndicator.png"></a> variable of the player character. The indicator on the player character's back works in a similar fashion, only that it interpolates colors depending on the value.


## Crosshair
<a href="images/SecretAgent_Crosshair.png" targt="_blank"><img align="right" src="images/SecretAgent_Crosshair.png"></a>
The crosshair is realized by just having an image widget that has bindings for visibility and brush. In case the character has a weapon equipped the bindings will check if the weapon has a target reticule texture and set it as the new brush. If there is no texture or weapon the image widget will be set invisible.

# Vision Modes

The vision modes are a combination of post processing and swapping materials of actors in the scene. Each actor that changes appearance has to implement the BPI_VisionInterface that has a callback method for when the mode changes. Most static mesh actors have been replaced by a custom implementation that uses the interface.

## Goggles
<a href="images/SecretAgent_Goggles.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_Goggles.png"></a>
The goggles main function is to set predefined post processing parameter and call the _Set Vision Mode_ interface method of all actors that implement it. The central configuration of the goggles is an array of post processing settings called _Vision Modes_. Each entry is a struct that holds the _EVisionMode_ it is for and a post processing setting that is set to all volumes in the level once activated. 


## Night
<a href="images/SecretAgent_NightVision.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_NightVision.png"></a>
Night vision uses a simple post processing material that blends the (shadeless) diffuse color with the lit pass. Additionally the post process settings are changed to increase noise grain and exposure. All actors keep their regular materials.

## Heat
<a href="images/SecretAgent_HeatVision.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_HeatVision.png"></a>
In heat vision mode lights are turned off and actor materials are replaced by a emissive fresnel material that renders a white to black gradient. The post process effect plugs this gradient into a look up texture to produce the desired heat colors. The whiter the material output the hotter an object appears. The post processing settings also blur the scene and increase noise grain. Being able to sense heat through walls has been achieved by making actors semi-transparent with a translucent grey material, thus "dimming" the heat that comes through them.

## Electro
<a href="images/SecretAgent_ElectroVision.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_ElectroVision.png"></a>
Very similar to heat, but with a different look up table for the color gradient and more noise. Some wall actors are made completely see through to allow for the cables to be visible.

# Lights
<a href="images/SecretAgent_Light.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_Light.png"></a>

All lights in the scene are actors that have a spot light component as well as two sphere overlaps. The spheres' radii are the size of the spot light's inner and outer cone where they hit the floor. When a character overlaps the spheres it can be approximated how much light hits it depending on its position inside the cones. 

How big the two spheres are is calculated in the construction script of the actor. First a trace is done in the direction the light shines to get the distance towards the floor. Then the spot light's cone angles and distance are used to calculate how big the radius of the light is when hitting the floor and the sphere components' radii are set accordingly. 
> Note: This method only works when the spot lights hit the floor perpendicular and only approximates the light's intensity

If a character overlaps the bigger sphere the light is added to the character's _Overlapping Lights_ array and each tick the character adds up the values of _Get Overlap Intensity_ of each light in the array. The method returns how much character's capsule radius intersects the spheres or zero in case the lights are turned off. 

## Light Switch
<a href="images/SecretAgent_LightSwitch.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_LightSwitch.png"></a>
The light switch holds references to all light actors and if it is used or takes damage it will turn off all lights. 


# Weapons

## Pistol
<a href="images/SecretAgent_SilencedPistol.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_SilencedPistol.png"></a>
The pistol is a fairly basic implementation of a weapon actor. Its firemode is configured to do a trace to check what has been hit and apply damage. Two events for _Fire Shot_ and _Weapon Empty_ have been implemented to play sounds accordingly. Other than that only weapon configuration values have been set.

## Machine Gun
<a href="images/SecretAgent_MachineGun.png" targt="_blank"><img align="right" width="200px" src="images/SecretAgent_MachineGun.png"></a>
Works pretty much like the pistol, but with a high refire rate.