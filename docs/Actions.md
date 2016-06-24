**If you are familiar with Action-Controllers from web development frameworks, this is a very similar concept.**

Character actions are a big core system of the kit. Their basic idea is to provide an extendable way to add movement options to a character without the need to use the anim state machine of UE. The most common type of action plays an AnimMontage on the character and transitions from one physics mode to another.

However the action system is much more powerful. Each action can be started, ended or be interrupted. Take melee combat for example: Swinging a sword is an action. When the player starts the action the swing animation will start to play and the action will stop once the animation has finished. If the player gets hit during the swing the action might be interrupted and another action playing the hit reaction might start.

To enable interrupts each action has two methods called _CanInterrupt_ and _CanBeInterruptedBy_, both taking another action as a parameter. While it might seem redundant that the system checks both and interrupts if one of the two returns true, this makes it possible to add new actions later without having to edit already existing ones.

Each action has a list of settings for both starting and stopping that get applied onto the character. These include physics mode, collision, equipped item and others. In case the action is playing animations there will be settings for those as well as others depending on the type of action.

The last feature which gives the action system its flexibility is the possibility for redirects: When started, an action can choose to instead redirect to a different action. An example of this is the combo system of the sword. When the weapon is fired it executes the BP_Sword_ComboEntry action which in turn checks what the sword is currently doing. If it is not currently swinging the first swing action is executed, if it is and the action has reached a certain point it will execute the follow up spin action. If the player is currently in the air the slam action will be executed.

For an entry action to be available in a character you need to add it to the _DefaultActions_ array. It will then be instanced on the character upon spawn and further all actions returned by the instanced one when _GetAdditionalRequiredActions_ is called.

# Modifiers

Each action can change aspects of the character when it is starts or stops. This is done by going through a configurable array of modifiers and calling a method to apply the modification to the owning character or movement component.

## Modify Movement Mode
Changes the charcter's movement mode and custom movement mode.

## Apply Transition Movement Mode
Automatically sets the character's movement mode to the target of a transition. For example when entering a tight space zone the movement mode is set to _Walking Tight Space_

## Modify Controller Yaw Usage
Whether or not the character should align its Yaw rotation to the control rotation (view rotation). Useful when the camera should be able to look around independently of the character, e.g. when climbing ledges.

## Modify Collision
Enables or disables the collision of the character actor.

## Modify Item
Changes the active item the character holds depending on the given class. If class is _None_ any active item will be unequipped. The change can also be instant, if for example the character needs to dodge or interact with something but should not wait before unequipping the current item.
