# Procedures
## Character control

### Movements
* **W** - moves forward
* **A** - moves left
* **S** - moves backward
* **D** - moves right

### Actions
* **Button 1** - Fire weapon
* **Button 2** - Fire alternative action/weapon
* **Button 3** - Enable selection menu

## Selection procedure enabled by Button 3

When Button 3 is kept down, selection menu opens, time freezes.
Button 3 pressed remaps other buttons like follows:

* **W** - Change facing direction to upward (respect to the camera)
* **A** - Change facing direction to left
* **S** - Change facing direction to downward (respect to the camera)
* **D** - Change facing direction to right (respect to the camera)

* **Button 1** - Select weapon for Button 1
* **Button 2** - Select action/weapon for Button 2
 
When Button 3 is released, or after a timeout expires, the selections are applied and time gets flowing again.

# Rules
### What are the rules of the game, both implicit and explicit

## Player interaction pattern
Single player versus game


# Physics
## Player's fightship control

Movement buttons control player velocity. 

They do not apply forces to the fightship. 
No inertia is taken into account in movements.
This is to emphasize speed and snap movements.


# Characters

_(For each character: Back story, Personality Appearance, Abilities, Relevance in the story, Relationship to other characters, AI)_

Strength: how tough the enemy is to kill. Low, medium, high.

Speed: how fast it moves. Low, medium, high.

Weapon: which weapon is equipped with

Power-up: which power-up the enemy leaves behind when destroyed

## Enemy type 1: Pawn
Spawn in high numbers and head to the player's fightship, with the intent of colliding with it and destroy it.

They can be dangerous as they move in high number towards the player from different directions with the intent of surrounding it.

A variant of type 1 is able to scatter around when shot by the player, trying to dodge player's shots.

* Strength: low
* Speed: high
* Weapon: none
* Power-up: multiplier, energy

## Enemy type 2: Infantry
Spawn in moderate numbers and stand where they are, floating around and shooting at the player's.

Not to dangerous per-se. They can become insidious when the player is dealing with other enemies, as they keep shooting

* Strength: low
* Speed: low
* Weapon: low-rate cannon
* Power-up: multiplier, energy

## Enemy type 3: Shielder
Spawn in small groups. They are equipped with a protective shield and are able to proceed like a roman testudo formation, protecting other enemies behind them, while moving towards the player.

If the formation is damaged, they rearrange closing ranks.

If alone, they proceed towards the player with kamikaze intent. Other enemies can follow along, protected by their shield.

* Strength: high front-side, low back-side
* Speed: medium
* Weapon: protective shield
* Power-up: multiplier, protective shield

## Enemy type 4: Turret
Equipped by a short range plasma-beam weapon which can damage the player and slow it down in its movements, if it comes too close. 

They float around in the arena. If two turrets come in short range, they can form an energy wall where the player cannot pass through and which stop player's bullets. Destroying one turret would destroy the wall.

* Strength: high
* Speed: low
* Weapon: Plasma-beam. Cripple player's ability to move, dragging away its energy, until player is destroyed. Form an energy wall that can stop player's shots.
* Power-up: multiplier, plasma-beam charger

# Power-ups
_(Describe all power-ups, in which context they are spawned and what effects they have on player)_

## Score multiplier
The initial score multiplier for the player's score is 1.
Each score multiplier powerup increases the total score multiplier, applied to the score gained from each enemy destroyed, by a certain factor.

### M+1
Increases the total score multiplier by 1%

### M+10
Increases the total score multiplier by 10%

### M+100
Increases the total score multiplier by 100%

## Energy charger

The maximum level of Energy owned by the player is x (x is set level by level).

### E/100
Increases the total energy by x/100, up to a maximum of x.

### E/10
Increases the total energy by x/10, up to a maximum of x.

### E/1
Increases the total energy by x/1, up to a maximum of x.

## Fire-flow charger

The maximum level of Fire-cells owned by the player is x (x is set level by level).

### FF/100
Increases the total Fire-cells by x/100, up to a maximum of x.

### FF/10
Increases the total Fire-cells by x/10, up to a maximum of x.

### FF/1
Increases the total Fire-cells by x/1, up to a maximum of x.

## Plasma-Beam charger

The maximum level of Plasma-cells owned by the player is x (x is set level by level).

### PB/100
Increases the total Plasma-cellsby x/100, up to a maximum of x.

### PB/10
Increases the total Plasma-cells by x/10, up to a maximum of x.

### PB/1
Increases the total Plasma-cells by x/1, up to a maximum of x.

## Protective shield charger

The maximum level of Protective shield cells owned by the player is x (seconds of continuous use) (x is set level by level).

### PS/5
Increases the Protective shield by x/5, up to a maximum of x.

### PS/1
Increases the Protective shield by x, up to a maximum of x.

## Rocket Ammunition

The maximum number of rockets owned by the player is x (x is set level by level)

### RL1
Increases the number of rockets by 1, up to a maximum or x.

### RL5
Increases the number of rockets by 5, up to a maximum of x.

## Serious bomb
The maximum number of rockets carried over by the player is x.
Additional extra bombs can be spawned occasionally in certain levels and can be collected by the player

### SB1
Increases the number of Serious bombs owned by the player by 1.

# Weapons and enhancements

_(Describe all weapons available for the player, how to obtain them, how to manage them through the HUD)_

Player starts with only one/two weapons, plus a limited quantity of Serious bomb and Protective shield, but can acquire more during the gameplay.
Ammunitions and energy are left in the arena by some enemies on destruction, but in each arena there is an area where the player can go and have certain weapons and energy recharged.

## Multi-cannon
Fires a continuous stream of energy bullets. The shape of the stream and the number of bullets fired in the unit of time changes based on the power-ups collected. 
Player starts with a double multi-cannon (two streams of bullets).

Ammunitions are provided collecting Energy charger power-ups


## Fire-flow
Fires a continuous fire beam. If the fire-flow hits certain objects or certain types of enemies, it keeps flowing all around those objects.

Ammunitions are provided collecting Rocket Launcher Ammunition power-ups.


## Rocket-launcher
Pressing the fire button, launches one single rocket; releasing the fire button the rocket explodes, damaging all enemies around. This is useful to destroy certain types of enemies provided with a protective shield.

Ammunitions are provided collecting Rocket Launcher Ammunition power-ups.

## Plasma-wiper
Pressing the fire button, this weapon fires at the closes enemy to the player and from there it spreads to other enemies around. After a short time, all the enemies touched by the plasma-beam explode in a blast that can damage other enemies around even though they were not touched by the plasma-wiper's beam. During the plasma-beam action, all enemies touched by it are slowed down.

Ammunitions are provided collecting Plasma-Beam charger power-ups.

Short-medium-range weapon

## Serious bomb
This weapon is capable of completely clearing up the screen from all enemies.

Occasionally extra Serious bomb ammunition power-ups are spawn in certain levels.

## Protective shield
Enables a protective shield all around the player's fightship that stops enemy weapons and pushes enemies away on contact.
There is a maximum amount of seconds per level allowed for the Protective shield. This varies from level to level.

The shield Protective shield can be replenished collecting Protective shield charger power-ups.

# Actions
_(Including whatever switches and buttons are used, interacting with objects, and what means of communication are used)_

# Combat
_(If there is combat or even conflict, how is this specifically modeled)_

## Tactical approach to combat
_(Describe the best tactics to adopt against certain enemies or in certain situations)_

|Weapon |Ammo power-up |More Effective on |Less effective on |
|-|-|-|-|
| Multi-cannon| Energy charger| Pawns|Shielders |
|Fire-flow|Fire-flow charger|Infantry|Pawns|
|Plasma-wiper|Plasma charger|Shielders|Turrets|
|Rocket launcher|Rocket|Turrets|Infantry|
|Serious bomb|Serious bomb ammo|All||
|Protective shield|Protective shield charger|Pawns|Shielders|


# Game options
_(What are the options and how do they affect game play)_

# Replaying and Saving