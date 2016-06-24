## Zones 
![Zones Header](images/Demo_Zones.png)

[[Zones]] are a core feature of the kit. They are special actors that define a restricted movement for the character.

|  Example 	| What is Demonstrated |
|---|---|
| 1.1 [Ladder](/FreetimeStudio/Adventure-Kit-Public/wiki/Zone-Builders#ladder) | A line zone that can be climbed up and down. The ladder is created by a custom blueprint that inherits from the AdvKitLineZone class and restricts the player's location to the steps. The character climbs up and down using transitions inside the zone. |
| 1.2 [Ledge](/FreetimeStudio/Adventure-Kit-Public/wiki/Zone-Builders#ledge) | The ledge is a line zone on which the character can move left and right, let go of or climb up. |
| 1.3 [Wall](/FreetimeStudio/Adventure-Kit-Public/wiki/Zone-Builders#wall--ceiling) | The zone used by the wall builder is a rectangle that the character can move along. It can let go or climb up like with the ledge. |
| 1.4 [Tight Space](/FreetimeStudio/Adventure-Kit-Public/wiki/Zone-Builders#tight-space--balance) | This line zone is simple: The character can enter and exit the zone, moving forward and back while inside. |
| 1.5 [Balance](/FreetimeStudio/Adventure-Kit-Public/wiki/Zone-Builders#tight-space--balance) | Balance zones use the same builder as the tight space zone, but uses the balance physics mode. The character has to steer left and right to prevent falling off. |
| 1.6 [Ceiling](/FreetimeStudio/Adventure-Kit-Public/wiki/Zone-Builders#wall--ceiling) | Another rectangle zone using the wall builder but with ceiling physics. |
|1.7 [Zipline](/FreetimeStudio/Adventure-Kit-Public/wiki/Parkour#zip-line) | The zip line is a  custom line zone Blueprint using custom physics to make the character slide down the line. |

## Transitions
![Transitions Header](images/Demo_Transitions.png)

[Transitions](/FreetimeStudio/Adventure-Kit-Public/wiki/Zones#transitions) manage the change of zones. Usually transitions are created by [Transition Build Modules](/FreetimeStudio/Adventure-Kit-Public/wiki/Zones#build-modules) but can be added manually.

|  Example 	| What is Demonstrated |
|---|---|
| 2.1 Ledges | Depending on the movement direction when reaching the end of a ledge the character can change to another ledge. It can also jump up and down as well as sideways to reach other ledges. |
| 2.2 Explicit Jumps | Sideways transitions for ledges can be configured to need a jump input from the player to be used. |
| 2.3 Walls & Ceiling | The character can transition between walls and ceiling by reaching the end of the current zone. |
| 2.4 Ledges & Tight Space | Instead of climbing up onto a platform the character can also climb up to a tight space above the ledge. |
| 2.5 Ladders | It is possible to jump between ladders |
| 2.6 Ladders & Ledges | A character can also jump between ledges and ladders. |

## Weapons
![Weapons Header](images/Demo_Weapons.png)

[[Weapons]] are special [[Items]] that deal damage and can be aimed by the player.

| Example 	| What is Demonstrated |
|---|---|
| 3.1 [Pistol](/FreetimeStudio/Adventure-Kit-Public/wiki/Shooter#pistol) | A weapon that does a line trace and applies damage to the hit actor. |
| 3.2 [Machine Gun](/FreetimeStudio/Adventure-Kit-Public/wiki/Secret-Agent#machine-gun) | Basically the same as the pistol, but with a higher firing rate and magazine size. |
| 3.3 [Minigun](/FreetimeStudio/Adventure-Kit-Public/wiki/Shooter#mini-gun) | This weapon blueprint has a warm up and cool down time. When the weapon is fired it delays until the barrel has spin up, before it starts firing. |
| 3.4 [Bow](/FreetimeStudio/Adventure-Kit-Public/wiki/Action-Adventure#bow) | The bow needs to be drawn to be fired. The speed of the fired arrow depends on how long it is drawn. It can be used as a base for charging weapons. |
| 3.5 [Sword](FreetimeStudio/Adventure-Kit/wiki/Action-Adventure#swords) | A melee weapon that traces along the path it takes and damages actors it intersects. |
| 3.6 [Boomerang](/FreetimeStudio/Adventure-Kit-Public/wiki/Action-Adventure#boomerang) | As long as the player holds the fire button the boomerang stores hit actors in a list and once the fire button is released it fires a projectile that hits all stored targets. |
| 3.7 [Heat Gun](/FreetimeStudio/Adventure-Kit-Public/wiki/Shooter#heat-gun) | Firing this weapon accumulates heat with each shot and locks when overheated. It then has to cool down before it can be used again. |
| 3.8 [Grappling Hook](/FreetimeStudio/Adventure-Kit-Public/wiki/Action-Adventure#grappling-hook) | Though it can do damage the primary function of the grappling hook is to indicate target locations on ledges and make the player reel towards them. |

## Switches
![Switches Header](images/Demo_Switches.png)
The code base of [[Switches]] is rather rudimentary, but its callbacks allow for a variety of implementations.

| Example 	| What is Demonstrated |
|---|---|
| 4.1 Lever | This switch has an on and off state and can be toggled by the player. Whenever it is de-/activated it fires of an event that triggers a door animation. |
| 4.2 Keycard | This switch can only be activated when used with a keycard. The player needs to equip it and use the switch. It can only be activated once. |
| 4.3 Lock | Same as the keycard panel, but the switch destroys the item after use. |
| 4.4 Puzzle | This switch is composed out of multiple buttons that need to be used in a given order to open the door. |

## Components
![Components Header](images/Demo_Components.png)

The kit comes with a few custom component helpers.

| Example 	| What is Demonstrated |
|---|---|
| 5.1 [Footstep Component](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#footstep-component) | This component fires traces down from the character's feet and plays a sound depending on the physical material it hits. |
| 5.2 [Trace Component](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#trace-component) | Wraps most trace functions in an easily configurable manner. The trace is always done along the component's X-Axis with a configurable length. |
| 5.3 [Orientation Component](/Adventure-Kit/wiki/Components#orientation-component) | The orientation component works in conjunction with the arbitrary gravity system and provides functionality to convert between world space and the space given by the components orientation. |
| 5.4 [Target Lock Component](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#target-lock-component) | Works like a spring arm component but it moves the camera between character and its target to keep both in view. |

## Gravity
![Gravity Header](images/Demo_Gravity.png)

In order to use arbitrary gravity the player character needs to be a AdvKitGravityCharacter with an [Orientation Component](/FreetimeStudio/Adventure-Kit-Public/wiki/Components#orientation-component) and AdvKitPlayerController. Gravity only changes the character's orientation and does not affect the world.

| Example 	| What is Demonstrated |
|---|---|
| 6.1 Arbitrary Gravity | A set of special trigger zones changes the orientation component's transform and thus the character's orientation. |
| 6.2 Gravity Trace | The character does a downward trace each tick and automatically updates the orientation component's orietnation. |
| 6.3 Floor Result | When the character moves the current ground it is standing on becomes the new orientation of gravity. |