<img alt="Weapons Header" src="images/Demo_Weapons.png">

## Weapon

<a href="images/Weapons_Properties.png" targt="_blank"><img alt="Weapon Properties" align="right" width="200px" src="images/Weapons_Properties.png"></a>
Weapons are [[items]] that usually inflict damage on another actor. Each weapon has an amount of ammunition, a way to reload ammunition and a crosshair texture that is displayed as the target reticule. Furthermore a weapon has an array of fire modes that govern the specifics of how it fires.

## Fire Mode

<a href="images/Weapons_FireMode.png" targt="_blank"><img alt="Fire Mode Properties" align="left" width="200px" src="images/Weapons_FireMode.png"></a>
A fire mode specifies how a weapon fires, e.g. single shots or repetitive fire and how much ammunition is needed. Depending on the fire type a weapon can fire projectiles or do traces for instant hits. It is also possible to set the mode to custom for your own implementations. Fire On Stop means that the weapon will fire once the trigger is released. Each fire mode can also make the character play a different animation.