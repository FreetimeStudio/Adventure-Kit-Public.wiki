Each zone can have [build modules](/FreetimeStudio/Adventure-Kit-Public/wiki/Zones#build-modules) that take care of creating transitions. This list describes what each module does, however most modules' names are already fairly self-explanatory.

# Ladder Enter And Exit
This builder creates entry and exit transitions at the top and bottom of a ladder.

# Ladder Step Builder
A special module, because it is implemented in blueprints. It takes care of creating transitions inside a ladder to allow the character to go up and down steps, in case the ladder zone restricts it that way.

# Balance Enter And Exit
This builder creates entry and exit transitions at the start and end of a balance zone.

# Ledge Enter, Exit, Corners and Jumps
The build module creates transitions so the character can let go of a ledge, climb up, around corners and jump between ledges.

# Transitions between Ledge and Tight Space
This builder can be placed on ledge zones as well as on tight space zones and creates transitions between them.

# Tight Space Enter and Exit
This builder creates entry and exit transitions at the start and end of a tight space zone.

# Wall Enter, Exit and Corners
The build module creates transitions so the character can climb up onto the platform on top of the wall or around corners to other walls.

# Transitions between Wall and Ceiling
Makes it possible for the character to transition between walls and ceiling in case they align perpendicularly.