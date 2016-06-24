To use wall walking you need to extend you classes from AdvKitGravityCharacter, AdvKitGravityCharacterMovementComponent and AdvKitGravityPlayerController. Wall walking is still highly experimental and does not work well with other systems.

Wall walking is controlled by the WorldOrientationComponent inside the character actor. It is basically a simple scene component and its orientation is taken as the world orientation for the character. To set a new orientation use UAdvKitOrientationComponent::RecalculateTransformation(const FVector Origin, const FVector UpNormal, bool bForce) where Origin is the world position to set the component to, UpNormal the orientation of the component (-gravity direction) and bForce to instantly set the new orientation, otherwise it will gradually interpolate towards it.

If there is no orientation component present the character will use global Z gravity.

While you can set the orientation to whatever you want, there are also simple flags on the movement component to let the kit change the orientation on its own:
* **bUpdateWorldOrientationByTracing** Sends down a trace from the character and orients itself towards any hit surface
* **bUpdateWorldOrientationByFloorResult** Walks up slopes and makes the slope the new world plane
* **bResetOrientationWhenFalling** Automatically resets orientation to global Z when falling / jumping