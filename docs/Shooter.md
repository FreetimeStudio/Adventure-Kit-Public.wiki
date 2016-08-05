<img alt="Header" src="images/ExampleHeader_Shooter.png">

This example is currently unfinished. So far it shows off a few weapons and gravity mechanics like those used in Prey. It is planned to make this sample work in multiplayer.

# Character

The character blueprint is derived from the gravity character class and contains a gravity movement component as well as an orientation component and is controlled by a gravity player controller. The character's orientation can be modified by gravity zones and walk way meshes.

#Gravity 
## Walkway
<a href="images/Shooter_Walkway.png" targt="_blank"><img alt="Walk Way" align="right" width="200px" src="images/Shooter_Walkway.png"></a>

The walkway has a special physical material that the character traces for. If the character is on a walk way the normal of the ground overrides the orientation of the character. The floor trace is functionality provided by the gravity character, however the blueprint overrides the _Can Wall Walk On_ method to check if a hit can actually be considered to be a new floor. This is where the physical material is checked.

## Gravity Zones
<a href="images/Shooter_Planetoid.png" targt="_blank"><img alt="Gravity Planetoid" align="right" width="200px" src="images/Shooter_Planetoid.png"></a>

Entering a gravity zone changes the orientation of the character as well as the strength of gravity. There are two types of zones: Straight and Spherical. The straight zone simply modifies the orientation to be a specific direction, while the spherical zones enforce planetoid like centered gravitation. A gravity zone calls the _Set Gravity_ method on the character blueprint which in turn uses the given vector to set its new orientation and gravity scale (provided the character is not currently on a walk way).

# Portals
<a href="images/Shooter_Portal.png" targt="_blank"><img alt="Open Portal" align="right" width="200px" src="images/Shooter_Portal.png"></a>

Each portal can be connected to one other to form a bi-directional travel route. Once the character overlaps with a portal it will be transported to the other. Portals also use a [scene capture component](https://docs.unrealengine.com/latest/INT/Resources/ContentExamples/Reflections/1_7/index.html) to display the viewport at the connected portal. 

To teleport anything that enters the portal the transformation of the object needs to be converted from the source to the end point. This is done by the methods _Get Location Mapped To Target_ and _Get Rotation Mapped To Target_ which first transform a given location/rotation into the portal's local space and then transform the local coordinates to the target portal's world space.

<a href="images/Shooter_PortalBlueprint.png" targt="_blank"><img alt="Open Portal" align="right" width="200px" src="images/Shooter_PortalBlueprint.png"></a>

In order to make it look as if the portal was a hole in space a capture component is placed at the target portal's location and its output texture is displayed on the portal material. To actually mimic the correct respective location the capture component's orientation matches the characters eye orientation transformed by the aforementioned mapping methods. Since the target portal should not be rendered into the texture it is marked as hidden for the capture component. Lastly the portal's tick group is set to _Pre Physics_ so that the location update is done before any rendering takes place, otherwise the projected image would lag one frame behind the actual position.

More detailed documentation can be found inside the portal blueprint itself.

# Weapons
## Pistol
<a href="images/Shooter_Pistol.png" targt="_blank"><img alt="Pistol" align="right" width="200px" src="images/Shooter_Pistol.png"></a>
The pistol is a fairly basic implementation of a weapon actor. Its firemode is configured to do a trace to check what has been hit and apply damage. Two events for _Fire Shot_ and _Weapon Empty_ have been implemented to play sounds accordingly. Other than that only weapon configuration values have been set.

## Heat Gun
<a href="images/Shooter_HeatGun.png" targt="_blank"><img alt="Heat Gun" align="right" width="200px" src="images/Shooter_HeatGun.png"></a>
Though it looks similar to the pistol the heat gun is more complex: Each shot generates a certain amount of heat and the gun can overheat if the time between firing rounds is to short. The weapon fires projectiles that bounce around and do damage to anything they hit.

Like the pistol the _Fire Shot_ event is implemented in order to play a sound, but it also increases the heat variable. In case the heat value goes above _MaxHeat_ a sound and particle effect plays. Once the weapon is overheated the overriden _Can Fire_ method returns false so no further shots will be fired. Each tick some heat is vented, so the heat value decreases over time and if it reaches zero the overheat flag is unset so the weapon can fire again.

## Mini Gun
<a href="images/Shooter_MiniGun.png" targt="_blank"><img alt="Mini Gun" align="right" width="200px" src="images/Shooter_MiniGun.png"></a>
This weapon needs to warm up before it can start firing projectiles. When the code calls the fire projectile method it does not spawn anything unless the weapon has warmed up (the barrel has full spin). Every tick the actor checks whether or not the weapon is firing and increases or decreases the _Spin_ value. If the value is above a certain level the _Warmed Up_ flag is set and thus the lock released.

Animation of the weapon is handled by a single [AnimMontage](https://docs.unrealengine.com/latest/INT/Engine/Animation/AnimMontage/index.html) that has sections for the barrel starting to spin, spinning and stopping. The weapon blueprint plays the montage and jumps to the needed section.