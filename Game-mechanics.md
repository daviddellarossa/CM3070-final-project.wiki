# Objectives

There are three different game modes:
## Harvester mode: Make the highest possible score with one life

Game goes on until player dies.

Player is rewarded with time-bonus-score-multipliers at predefined time-checkpoints.

## Punisher mode: Defeat all enemies 

Here the constant is the number of enemies.

Enemies spawn in waves, triggered by the game status.

The number and composition of enemy waves is predefined for each level.

During gameplay, player can see the number of enemies left to defeat.

## Highlander mode: Stay alive until the time is over

Here, the constant is the time.

The number of enemy waves spawning is variable and depends on the game status.

If score/time is beyond a set threshold, more time can be given.
This is considered as normal match time, therefore, if the player dies during this phase, match is lost.

If score/time is beyond another set threshold, extra time can be given to reach an even higher score.
This is considered as extra time, and starts after the normal time is over and the player has won the match.
If the player dies during this phase, the match ends, but player is still the winner.

# Procedures
## Character control

### Movements
* W - moves forward
* A - moves left
* S - moves backward
* D - moves right

### Actions
* Button 1 - Fire weapon
* Button 2 - Fire alternative action/weapon
* Button 3 - Enable selection menu

## Selection procedure enabled by Button 3

When Button 3 is kept down, selection menu opens, time freezes.
Button 3 pressed remaps other buttons like follows:

* W - Change facing direction to upward (respect to the camera)
* A - Change facing direction to left
* S - Change facing direction to downward (respect to the camera)
* D - Change facing direction to right (respect to the camera)

* Button 1 - Select Weapon for Button 1
* Button 2 - Select action/weapon for Button 2
 
When Button 3 is released, or after a timeout expires, the selections are applied and time gets flowing again.

# Rules
### What are the rules of the game, both implicit and explicit

## Player interaction pattern
Single player versus game

## Player's fightship control

Movement buttons control player velocity. 

They do not apply forces to the fightship. 
No inertia is taken into account in movements.
This is to emphasize speed and snap movements.

# Physics
### How does the physical universe work?


# Economy
### What is the economy of the game. How does it work

# Objects
### How to pick them up and move them

# Actions
### Including whatever switches and buttons are used, interacting with objects, and what means of communication are used

# Combat
### If there is combat or even conflict, how is this specifically modeled

## Tactical approach to combat
### Describe the best tactics to adopt against certain enemies or in certain situations

# Screen flow
### How each screen is related to every other and a description of the purpose of each screen

# Game options
### What are the options and how do they affect game play

# Replaying and Saving