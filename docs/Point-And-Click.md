<img alt="Header" src="images/ExampleHeader_PointAndClick.png">

Here the player does not directly control the character, but instead directs it via point and click. The example makes heavy use of the kit's inventory and item system.

# Player
## Character

The character blueprint does not do much besides holding items and executing use-actions. Most work is done by the player controller. It manages clicks of the player, traces what was clicked and makes the character move there and tries to interact with it.

## Controller
The player controller is the heart of this example. It takes the player input and traces what was hit under a mouse click and makes the character act accordingly. If a switch was clicked the character moves towards it and tries to use it with the currently equipped item. If a location was clicked the character moves there, unless it is changed by a [redirector](#target-redirector). The player controller also allows to change the active camera and can teleport the character. If an interaction fails the controller will use the hud to display a message.

# Items and Switches

Switches are anything the player can directly interact with. Each switch gives a location where the character has to stand in order to use it and when activated the character plays an animation driven by an action. Some switches give inventory items, others consume them.

## Lock & Key
<a href="images/PointAndClick_Lock.png" targt="_blank"><img alt="Lock and Key" align="right" width="100px" src="images/PointAndClick_Lock.png"></a>

The key found in the world is a child class of a switch that spawns inventory items and configured to create a key item. The switch mesh is then hidden and the spawned item given to the player. While activating the switch also makes the character execute a take action that plays an animation. 

The lock works similarly, however it can only be activated when used while the key item is equipped. It then plays an animation where the key is inserted and turned after which the lock springs open. The key item is removed from the character's inventory and destroyed.

## Door
<a href="images/PointAndClick_Door.png" targt="_blank"><img alt="Door" align="right" width="100px" src="images/PointAndClick_Door.png"></a>

The door is an actor made up out of two meshes: the frame and the door. The door is movable and it's angle is animated by a timeline. It is given a reference to a switch that is used to activate it and binds the activation event of it. When activated the timeline is played and the door opens.

## Rope
<a href="images/PointAndClick_Rope.png" targt="_blank"><img alt="Rope" align="right" width="100px" src="images/PointAndClick_Rope.png"></a>

Similar to the key the placed ropes are switches that spawn inventory items that are given to the player character. The rope inventory item is a child of the _simple combinable_ class which allows to specify a given other inventory class to create a new one. Two pieces of rope can be found in the level. When dragged on top of each other in the inventory bar they are combined and create the rope ladder.

## Rope Ladder
<a href="images/PointAndClick_RopeLadder.png" targt="_blank"><img alt="Rope Ladder" align="right" width="100px" src="images/PointAndClick_RopeLadder.png"></a>

To get the rope ladder two ropes need to be combined. The rope ladder item can be used with the rope ladder switch to activate it. Once it has been activated a rope mesh is made visible and further use of the switch will teleport the character up and down the ladder.

## Gem
<a href="images/PointAndClick_Gem.png" targt="_blank"><img alt="Gem" align="right" width="100px" src="images/PointAndClick_Gem.png"></a>

This is the "reward" for the player after completing the level. It is a simple switch like the rest and spawns an inventory item that is placed in the player character's inventory.

# UI
The hud is composed of one root widget that is composed of smaller widgets. It also contains a text field to display messages of the controller and an animated overlay to play the teleport fading effect.

## Inventory Bar
Inventory Bar Widget The inventory bar widget registers event listens to changes of the character's inventory manager and adds/removes widgets that display each item. The item widget takes the icon of the inventory item it was given and displays it on a button. When the displayed item becomes equipped by the character the background is highlighted. The widget also offers a tooltip that shows the items name and description.

### Drag and Drop
Each item also listens to drag and drop events which creates a drag and drop operation with a drag item widget that displays the icon of the currently dragged item. If a drop is detected on any of the slots the two items are combined and removed from the inventory if possible. The result of the combination is then added to the inventory.

## Mouse Cursor
The mouse cursor displays the icon of the equipped inventory item. This is done by two UMG bindings that set the widget's image visible or hidden and set the brush to be the icon of the currently equipped item.



# Helper Actors

Additionally to the visible actors the player can interact with the level contains a couple of invisible triggers and other helpers that drive the scene.

## Camera Trigger
<a href="images/PointAndClick_CameraTrigger.png" targt="_blank"><img alt="Camera Trigger" align="right" width="100px" src="images/PointAndClick_CameraTrigger.png"></a>

The camera trigger consists of a box collision which generates overlap events. If the character enters the collision the trigger calls the _Switch Camera_ method of the player controller, which changes the view target. Each trigger references a camera actor in the level that becomes the new viewport.

## Matinee Controller
<a href="images/PointAndClick_MatineeController.png" targt="_blank"><img alt="Matinee Controller" align="right" width="100px" src="images/PointAndClick_MatineeController.png"></a>

Some cameras have movement paths instead of being static. These are driven by matinees which in turn are driven by the controller actors. They set the current play position of the matinee by the relative location of the character inside the actor's volume.

## Target Redirector
<a href="images/PointAndClick_TargetRedirector.png" targt="_blank"><img alt="Target Redirector" align="right" width="100px" src="images/PointAndClick_TargetRedirector.png"></a>

Redirectors help move the character further than the player anticipates. Usually the character moves where the player clicks, but if the player clicks a redirector the character will move to where the redirector points instead. A special example of that can be seen when walking through the back door in the room behind the yellow door. Instead of simply stepping outside the character walks up the stairs and into the room above.