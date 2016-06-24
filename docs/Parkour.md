<img alt="Header" src="images/ExampleHeader_Parkour.png">

A first person parkour game template in the style of Mirror's Edge

# Character

## Camera

The camera of the character is attached to the head socket of the mesh and tagged _First Person_ so the Adventure kit knows what purpose the camera component has. While walking the control rotation yaw of the character and the camera align, but the pitch of the camera is free. However when the character does a special movement action, like vaulting or sliding, the camera's yaw can move somewhat independent so the player can look around. Changing how the camera behaves is done by a [modifier](/FreetimeStudio/Adventure-Kit-Public/wiki/Action-System#modify-controller-yaw-usage) of the actions.

## Slide
<a href="images/Parkour_Sliding.png" targt="_blank"><img alt="" align="right" width="200px" src="images/Parkour_Sliding.png"></a>

Crouching while walking causes the character to slide forward. This is done via an action that modifies the root motion of the character while walking. In order to modify the collision size of the character the action calls crouch on start and uncrouch when stopped. The AnimBlueprint takes care of the pose while sliding.

## Falling Roll

If the character lands and the player holds crouch an action will be started that restricts the camera orientation to the character's head and plays a rolling montage. After the montage has finished the camera behavior is changed back to normal.

# Zones
## Vaulting & Fence Jump
<a href="images/Parkour_Fence.png" targt="_blank"><img alt="Fence" align="right" width="200px" src="images/Parkour_Fence.png"></a>

When pressing the jump key the character blueprint checks all overlapping actors. If one of them happens to be a fence or vault-able vent it starts the corresponding action to execute the animation. If there is no zone the character jumps as it would regularly. During the animation character is driven by root motion from the animation which overrides player inputs.


## Flag Pole
<a href="images/Parkour_Flag.png" targt="_blank"><img alt="" align="right" width="200px" src="images/Parkour_Flag.png"></a>

If the character hits a flag pole actor it executes a swing action forward. The action then sets the movement mode to falling and applies some velocity.

## Zip Line
<a href="images/Parkour_ZipLine.png" targt="_blank"><img alt="" align="right" width="200px" src="images/Parkour_ZipLine.png"></a>

The zip line zone sets the character to use a custom physics mode. The character blueprint uses _Update Custom Movement_ to zip along the line given by the zone. It moves down the zone and lets go once it is at the end or when the player hits crouch.

## Others

The other zones are [[Zone Builders]] which have been configured to use the parkour character class and a red color. How they work is described on their respective page.