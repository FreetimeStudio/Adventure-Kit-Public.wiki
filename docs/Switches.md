<img alt="Switches Header" src="images/Demo_Switches.png">

# Usable
A usable is the base class for actors a character can interact with.

| Method | Description |
| --- | --- |
| UsedBy| Called when usable is used |
| CanBeUsedBy| Called to check whether or not the usable can be used by a character with an item |
| OnUsedBy | Callback delegate if the usable was successfully used |


# Simple Switch
Switches are a basic implementation of the Usable class. They can be used by a character with or without [[items]] specified by the Key Class property. If used a switch will be activated or deactivated depending on its current state and whether or not it is configured to do either of these things. It can also be configured that the character has to execute a specific action while de-/activating a switch, e.g. to synch animations. 

Blueprints can implement and override the following methods and events:

| Method | Description |
| --- | --- |
| OnActivated | Called when the switch was used and activated by a character |
| OnDeactivated | Called when the switch was used and deactivated by a character |

## 