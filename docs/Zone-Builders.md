Zone Builders are utility blueprints that derive from _AdvKitZoneLine_ or _AdvKitZoneRectangle_ and provide blueprint driven creation method to place zones in the map. Each builder blueprint creates all necessary meshes and transitions in their construction script.

# Ladder
The ladder builder can either work by allowing free movement up and down or restricting the movement to the configurable step size. It also comes with a transition builder implemented in Blueprint to create a transition for each step. The center piece of the ladder is an instanced mesh component that creates steps to fit the line of the zone which can be changed by dragging the start or end point up or down.

# Ledge
The ledge builder scales a box collision and cube mesh to fit the expand of the underlying line zone. It also has all ledge build modules pre-configured so ledges that align perpendicular will have create corner transitions and parallel ones will create jump transitions to each other. 

# Wall & Ceiling
This builder creates a rectangle mesh that fits the bounds given by the rectangle zone. If the character uses it as a wall or ceiling depends on the configured movement mode and how it can transition on whether or not the build modules are for ceiling or wall transitions. To create transitions between wall and ceiling both zones need to have the respective build module.

# Tight Space & Balance
A tight space zone and balance beam use the same builder, just with different movement mode and build modules. This builder creates a box collision along the zone line so the character will enter it when overlapped. It also has an exit transition at either side. The start location can be dragged to change the size of the zone.