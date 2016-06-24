<img alt="Aciton Adventure Header" src="images/ExampleHeader_ActionAdventure.png">

This example shows classical mechanics and items like those used in games like Zelda or Darksiders.

# Level

The objective of the level is to defeat the "boss" which is to the right when spawning. To do that the player needs the sword at the top of the tower. The tower is made up out of ledges, tight space [[zones]], a [chained bridge](#chained-bridge) and a bridge guarded by [sentries](#sentries). The last ledge cannot be reached by jumping so the player needs to get the [boomerang](#boomerang) to cut the chains, get the [bow](#bow) and shoot the sentries. When both are dead a second bridge will be extended so the player can get the [grappling hook](#grappling-hook) and reel up to the highest ledge. With the [sword](#swords) in hand the player can defeat the boss by doing a counter attack and destroying its armor.

The player can also collect [gems](#gems) by destroying [bushes](#bushes) or [pots](#pots). The gems don't do anything but it can be used as a base for currency in a game.

# Weapons

## Boomerang
<a href="images/ActionAdventure_Boomerang.png" targt="_blank"><img alt="Boomerang" align="right" width="200px" src="images/ActionAdventure_Boomerang.png"></a>

With the boomerang the player can select a number of targets and when released the projectile will hit them all in order before returning to the character that fired it. The boomerang's fire mode is configured to fire a projectile once the trigger is released, so when starting to fire the weapon starts collecting targets until the projectile is spawned. When collecting targets each tick the weapon does a trace to find actors that contain a _AdvKit Target Point_ which is then added to the list of targets.

When the projectile is fired the weapon mesh is hidden, so it looks like the character let go of the weapon entirely. The projectile is given the acquired list of targets and the array of the weapon is cleared. The projectile then sets the first entry of the list as a homing target of the movement component. Once reached it does damage to the actor, removes the target from the list and continues with the next target. When all targets are hit the projectile returns to the weapon and gets destroyed once it has reached its destination. The weapon mesh is set visible again.

## Bow
<a href="images/ActionAdventure_Bow.png" targt="_blank"><img alt="Bow" align="right" width="200px" src="images/ActionAdventure_Bow.png"></a>

The bow is a charging weapon and its shot projectile has a different initial speed depending on how much the bow has been drawn prior to firing. When the player starts firing the event sets a charging flag, then each time the actor ticks the charge percent is increased until the player stops holding the trigger and the _Stop Fire_ event resets the flag. The bow's fire mode spawns a projectile when the trigger is released and in the _Fire Projectile_ method and initializes it with a interpolation of the projectile's initial and max speed depending on the charge. 

To show the charge the bow's animation blueprint evaluates the draw animation depending on the percent charged and the player character's AnimBlueprint does the same for its respective animation. Additionally the bow actor has a dummy arrow mesh to show and attach to the character's hand so it looks like the character actually draws the arrow that is being fired. However once the projectile is spawned the dummy arrow gets hidden until the bow reloads after firing.

The arrow projectile itself has a projectile movement component that applies gravity to the actor and thus makes it fly in a curve. The projectile's collision sphere is very small so that it's hits vaguely represent the arrow head. Once the arrow hits a target it spanws a pickup at the hit location. This way it looks as though the arrow sticks in the target but can be picked up when walking up to it. The pickup itself merely adds one to the bow's ammunition.

## Grappling Hook
<a href="images/ActionAdventure_GrapplingHook.png" targt="_blank"><img alt="Grappling Hook" align="right" width="200px" src="images/ActionAdventure_GrapplingHook.png"></a>

With the grappling hook the character can deal damage and pull physical objects, but most importantly the hook will attach itself to ledges and reel the character towards them so they can grab the ledge. If equipped the weapon traces each tick to check if a ledge was hit. If it was it will display a rotating reticule widget on the closest ledge position.

When firing the grappling hook the MeshComponent showing the hook is set hidden and a projectile hook is spawned. The projectile has a particle system which renders the rope between weapon and projectile. If the hook hits anything it will attach itself to the hit actor until the weapon fires again. When a hook projectile is created the weapon stores a reference to it and calls the _Start Return Trip_ method on it when fired again. The projectile then returns to the weapon and gets destroyed once it reaches it. To make it look like the hook is back in place the MeshComponent on the weapon is made visible again.

In case the grappling hook targets a ledge the projectile will move straight towards it and instead of telling the projectile to return the weapon will set its owning character physics to _Custom_. The action adventure character are configured to give physics control to the grappling hook if in custom physics, so the weapon moves the character along a straight line towards the ledge. When character and weapon reach the hook the character is attached to the ledge, the projectile is destroyed and the fake hook made visible.

## Swords
<a href="images/ActionAdventure_Swords.png" targt="_blank"><img alt="Swords" align="right" width="200px" src="images/ActionAdventure_Swords.png"></a>

Though at first glance there are two different kinds of swords the underlying blueprint is the same. Each sword variation is merely a child blueprint with a different mesh. The sword is a tracing weapon, which means that it has a trace component which will do damage to anything it hits. 

When firing the weapon the sword does not activate immediately but instead starts the _Sword ComboEntry_ action on the character. For now the action simply delegates to a swing action which starts the character swing montage and tracing on the sword. When the swing animation is done the action stops the sword from tracing. (In the future the combo entry might be used for different attacks depending on timing and current action.) 

The sword also has a secondary firing mode which starts blocking. If an owning character is about to take damage the sword can block the damage and start the deflected action on the attacking character. The deflection action can interrupt all swing actions and stops sword tracing.


# Gems
<a href="images/ActionAdventure_Gems.png" targt="_blank"><img alt="Gems" align="right" width="200px" src="images/ActionAdventure_Gems.png"></a>

With the sword the player can cut down [bushes](#bushes) or destroy [pots](#pots) to spawn and collect gems. Each gem has a movement component that makes it bounce once spawned and a time line that moves the mesh component up and down to create a floating impression. The gem's value is defined by an enumeration (EGemValue) and each gem's mesh component gets assigned a corresponding material in its construction script.

The most important components however are two sphere colliders: a small one and a big one. If a character overlaps the big one the gem sets it as its target to be attracted to. The attraction is executed once the movement component has stopped bouncing and works by slowly increasing an alpha value which is used to blend between the actor location and the target location.

If a character overlaps the small collider it gets "picked up" by the character. Depending on the configured Value of the gem a specific amount is added to the character's gems variable and the gem actor is destroyed. 

## Gem Spawners
Gems are created by actors deriving from a gem spawner class. It's _Spawn Gems_ method will create new gem actors depending on the entries of the _Gem Configuration_ array. Each entry has a type, which corresponds to the value of the gem, an amount of spawned gems of that type and a chance that the spawn will happen (where 1 means 100%). Spawned gems are given a random direction that is spread in a cone defined by _Spawn Spread Angle_ around _Spawn Direction_.

### Bushes
<a href="images/ActionAdventure_Bush.png" targt="_blank"><img alt="Bush" align="right" width="200px" src="images/ActionAdventure_Bush.png"></a>

The plant actor has a capsule collider that triggers an event whenever it takes damage. In case the plant is not already destroyed it swaps out the bush mesh with the cut version and spawns it's gems.

To quickly create a lot of bush instances without placing them manually the _Plant Field_ actor can be used. It randomly places a set amount of bushes in a circle or square. Since it uses a random stream the distribution is seeded at the beginning so bushes will be placed in the same place each time (unless the seed is changed). Each created bush instance is the result of an added child actor component. Everything the actor does is done in the construction script.


### Pots
<a href="images/ActionAdventure_Pot.png" targt="_blank"><img alt="Pot" align="right" width="200px" src="images/ActionAdventure_Pot.png"></a>

Each pot has a destructable mesh component that triggers the gem spawning if fractured. How much the mesh is destroyed does not matter, the event simply fires on the first physX induced destruction. Since it only fires on the first hit that activates the destruction there are no additional checks.



# Characters


## Player
<a href="images/ActionAdventure_Player.png" targt="_blank"><img alt="Player" align="right" width="200px" src="images/ActionAdventure_Player.png"></a>
The player character blueprint handles input from the player and has a set of movement actions. The biggest difference from a default AdvKitCharacter is that it allows the grappling hook to override its physics movement and how dodging is handled.

When the player controller gets called because of incoming damage while the character is holding a sword it activates the slomo component to give the player time to react. If the player dodges in time the character will dodge around the instigator of the incoming damage and does a counter attack with the sword. Each dodge event tries to start the _Dodge Around Enemy_ action which can only be started when the aforementioned requirements are fulfilled. If the action fails to start the default dodge is executed.

_Dodge Around Enemy_ is the action that executes the counter attack. It moves the character around a given enemy, equips the sword and starts an upward swing action to attack. While dodging the character is invincible so it does not take damage itself.


## Sentries

The two enemies on the tower are not doing anything, but the level blueprint monitors their health and when they are both dead triggers a matinee that extends the bridge to the other side so the player can get the grappling hook. The sentries both hold swords, but have no AI so they can't use it.

## Boss
<a href="images/ActionAdventure_Boss.png" targt="_blank"><img alt="Boss" align="right" width="200px" src="images/ActionAdventure_Boss.png"></a>

The boss has a special skeletal mesh displaying armor. Unless the armor is hit from behind the boss takes no damage. When hit right the armor falls down and the boss is no longer protected. This is done by the _Block Point Damage_ event of the character which checks where the damage came from. 

It also has a sword and tries to attack the player. A small Behavior Tree governs the bosses AI: It tries to find a player pawn but when none is found it walks around randomly on the navigation mesh. Once the boss has found and reached a player the boss will swing its sword to hit the player.

# UI

The whole UI is done in UMG and displays different values of the owning character (the player pawn). It is realized as a single root widget that is spawned by the hud. All UI elements are nested widgets of this main one.

## Healthbar

<a href="images/ActionAdventure_UI_HealthBar.png" targt="_blank"><img alt="Healthbar Widget" align="right" width="200px" src="images/ActionAdventure_UI_HealthBar.png"></a>

The healthbar is a composite of six health container widgets where each widget has three states: Full, Half and Empty. These states are defined by an enumeration and each health container's icon has a bound method that returns a brush made from a texture which is different depending on the state. The healthbar itself checks the player's health and sets the container's state accordingly.

## Gem Counter
<a href="images/ActionAdventure_UI_GemsCounter.png" targt="_blank"><img alt="Gem Counter Widget" align="right" width="200px" src="images/ActionAdventure_UI_GemsCounter.png"></a>

The gem counter simply displays the value of the _Gems_ variable of the owning character. The rotating gem icon is via a material using flip book texture of pre-rendered frames that loop.

## Dodge Indicator
<a href="images/ActionAdventure_UI_DodgeIndicator.png" targt="_blank"><img alt="Dodge Indicator Widget" align="right" src="images/ActionAdventure_UI_DodgeIndicator.png"></a>

The dodge indicator has an animation that makes it flash up and fade out. This animation is triggered by the player controller if there is incoming damage that can be countered (in this example only the sword swing can be countered if the player character itself has a sword). The controller calls the _Trigger Dodge Indicator_ method on the hud widget which then delegates it to the _Trigger_ method of the indicator widget.

## Inventory Bar
<a href="images/ActionAdventure_UI_InventoryBar.png" targt="_blank"><img alt="Inventory Bar Widget" align="right" width="200px" src="images/ActionAdventure_UI_InventoryBar.png"></a>
The inventory bar widget registers event listens to changes of the character's inventory manager and adds/removes widgets that display each item. The item widget takes the icon of the inventory item it was given and displays it on a button. When the displayed item becomes equipped by the character the background is highlighted. The widget also offers a tooltip that shows the items name and description.


## Crosshair
<a href="images/ActionAdventure_UI_Reticule.png" targt="_blank"><img alt="Crosshair Widget" align="right" src="images/ActionAdventure_UI_Reticule.png"></a>

The crosshair is realized by just having an image widget that has bindings for visibility and brush. In case the character has a weapon equipped the bindings will check if the weapon has a target reticule texture and set it as the new brush. If there is no texture or weapon the image widget will be set invisible.

## Target Markers
<a href="images/ActionAdventure_UI_TargetMarker.png" targt="_blank"><img alt="Target Marker" align="right" width="200px" src="images/ActionAdventure_UI_TargetMarker.png"></a>
This widget goes through the array of targets of its owning character and creates a widget for each one. Each marker widget keeps track of its assigned target actor and updates its screen position accordingly. If targets are no longer in range of the character their widgets are removed. The active target is also highlighted while other targets are greyed out. If a target is part of a selection by a target collecting weapon it gets a special reticule texture.



# Miscellaneous

## Chained Bridge
<a href="images/ActionAdventure_Chain.png" targt="_blank"><img alt="Chain" align="right" width="200px" src="images/ActionAdventure_Chain.png"></a>
The chained bridge is a rigid body constrained by a hinge and attached to two chains holding it in place. Each chain is a ragdoll skeletal mesh with a child actor component holding a AdvKit target point. The boomerang can target the point and once it does damage to a chain it breaks. When both chains are broken the bridge rigid body is free to fall down.


## Slomo Component
A small helper component that sets the world time dilation and slowly fades it back to the normal value to create a bullet time like effect. This is used to give the player time to dodge incoming damage.

## Foliage
<a href="images/ActionAdventure_Foliage.png" targt="_blank"><img alt="Foliage" align="right" width="200px" src="images/ActionAdventure_Foliage.png"></a>
The foliage is nothing special, just two mesh variations painted with the foliage tool so they have a variety of sizes and orientations.