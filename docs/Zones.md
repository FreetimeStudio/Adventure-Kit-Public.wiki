# Zones

<a href="images/Zones_Ledge.jpg" targt="_blank"><img alt="Zone Example" align="right" width="200px" src="images/Zones_Ledge.jpg"></a>

Zones are special actors that define a clear movement for the character. Currently implemented zone types are Line and Rectangle. In line zones characters can move along a specified path in two directions, while a rectangle allows 2D sliding within the specified area. 

How a character traverses a zone is defined by the movement mode in the zone. For example, ledges and tight space zones are both line zones that have different movement modes defined (ClimbingLedge and WalkingTightspace).

## Collision in Zones
By default a character that enters a zone ignores all collision with the zone actor. It can also ignore other collision channels which can be configured in the character's properties. The default collision channel for a character to not collide with in zones is ZoneCollision, a custom channel configured in the project preferences.

## Moving Zones
Zones can be dynamic and move (e.g. by using a Matinee), but in order to make the character move with the zone it needs a primitive root component like a box or mesh component with the movability set to movable. Otherwise the zone cannot be set as a physics base for the character. Transitions on moving zones need to be de-/activated manually by setting the bDynamicTransitionActive flag on the respective transition component.

# Transitions

In order to change from one zone to the next each zone can have transitions that define fixed points or areas to do so. With the exception of letting go of zones (like ladders, walls and ceilings) a character can only change from a zone when a transition exists. Entering zones from walking or falling depends on overlaps or collision. If a character does either it will attempt to enter the zone using a special physics action.

## Build Modules

<a href="images/Zones_Properties.jpg" target="_blank"><img alt="Build Modules Properties" align="right" width="200px" src="images/Zones_Properties.jpg"></a>

In order to automatically create transitions each zone has an array of transition builders that check for surrounding zones and attempt to create transitions to them if the _GenerateTransitions_ method of the zone is called. Each module has specific configurable properties as well as an array of supported character classes. While building transitions the modules will take the set character classes to get default values for the character's size and movement capabilities. Created transitions will only be usable by a character that has the given class or is derived from it. That way different characters can use zones in a different way. E.g. an unfit character might not be able to make jumps across ledges that a fit character can make. See: [Transition Build Modules](Transition-Build-Modules)

## Editor Tools
<a href="images/Zones_ContextMenu.png" target="_blank"><img alt="Zone Context Tool" align="right" width="200px" src="images/Zones_ContextMenu.png"></a>
While all build modules can be configured in the zone's properties there also exists a context menu that can add or remove supported characters to and from all modules of a zone. The changes are applied to all selected zones. It is also possible to add manual transition points or areas to a zone with this menu.

<a href="images/Zone_TransitionVisualizer.png" target="_blank"><img alt="Transition Visualizer" align="right" width="200px" src="images/Zone_TransitionVisualizer.png"></a>
Each transition can be selected and in case it has been manually created the transition points can be moved. The transition direction is also displayed in world space as a grey arrow.

# Builder Blueprints
In order to allow for easy creation of zones a few have been implemented in Blueprints that can be placed in a level and configured accordingly.
See: [Zone Builders](Zone-Builders)