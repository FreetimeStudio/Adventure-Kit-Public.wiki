![Components Header](images/Demo_Components.png)
The kit has a couple of utility components that can be added to actors.

## Footstep Component
This component fires traces down from the character's feet and plays a sound depending on the physical material it hits. It contains a configuration array where the socket or bone names of the character's feet can be added and a second array that is used to assign [sound cues](https://docs.unrealengine.com/latest/INT/Engine/Audio/SoundCues/Editor/index.html) to [surfaces types](https://docs.unrealengine.com/latest/INT/Engine/Physics/PhysicalMaterials/PhysMatUserGuide/index.html#surfacetype). To execute the footstep code call _Play Footstep_ on the component with an index telling the method which foot to use.

## Trace Component
Wraps most trace functions in an easily configurable manner. The trace is always done along the component's X-Axis with a configurable length.

## Orientation Component
The orientation component works in conjunction with the arbitrary [gravity system](/FreetimeStudio/Adventure-Kit-Public/wiki/Wall-Walking) and provides functionality to convert between world space and the space given by the components orientation. It can however also be used independently to convert between transform spaces.

## Target Lock Component
Works like a spring arm component but it moves the camera between character and its target to keep both in view. 

## Camera Controller
As of v2.0.0 this component can be used to manage multiple cameras and camera behaviors on a single character. It has a list of camera configurations that determine how a camera affects the character. To cycle through the configurations Next-/PreviousCamera can be called, but configs can also be set by index or name.