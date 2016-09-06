<img alt="Header" src="images/ExampleHeader_SideScroller.png">

A 2.5D side scroller template where the player is fixed to the YZ plane.

# Character

The character blueprint is derived from the AdvKitCharacter class and is restricted to the YZ plane by the movement component's "Constrain To Plane" functionality. When moving the character rotates itself into the last chosen movement direction unless it is holding an item that modifies this behavior. In that case the on-screen angle between the character's head and the mouse cursor is calculated and the character looks up and down accordingly. If the cursor is on the left or right side of the character it turns in that direction. 

Other than that the behavior is much like the [[Default Character]]