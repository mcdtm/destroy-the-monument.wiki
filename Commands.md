# Introduction

The plugin contains two main types of commands:
1. Required for proper functioning
2. Utility

Utility commands can be replaced by other external plugins.

## All commands

* /dtm
  * /dtm ability
    * /dtm ability renew
    * /dtm ability deplete
  * /dtm arena
    * /dtm arena add
    * /dtm arena create
    * /dtm arena list
    * /dtm arena map
      * /dtm arena map list
      * /dtm arena map monument
        * /dtm arena map monument add
        * /dtm arena map monument list
        * /dtm arena map monument remove
      * /dtm arena map revival
        * /dtm arena map revival list
        * /dtm arena map revival set
      * /dtm arena map set
    * /dtm arena remove
  * /dtm coins
    * /dtm coins add
    * /dtm coins multiplier
      * /dtm coins multiplier set
      * /dtm coins multiplier show
    * /dtm coins set
    * /dtm coins show
    * /dtm coins subtract
    * /dtm coins top
  * /dtm game
    * /dtm game create
    * /dtm game list
    * /dtm game remove
    * /dtm game start
    * /dtm game stop
  * /dtm help
  * /dtm join
  * /dtm kit
  * /dtm leave
  * /dtm position
  * /dtm team
    * /dtm team add
    * /dtm team create
    * /dtm team list
    * /dtm team remove
  * /dtm teleport
  * /dtm teleportBack
  * /dtm version
  * /dtm wand
* /globalChat

# Details
Below is a more detailed description of each command.

## Abilities
Commands that allow you to manage the special abilities of the professions.

### Renew
Instantly renews the profession's special ability.

Permission: `dtm.command.ability.renew`  
Usage: `/dtm ability renew`

Requirements:
* The player must be assigned to a local game.
* The player's profession must have a special ability.

### Deplete
Instantly cancels a profession's special ability or resets its cooldown progression.

Permission: `dtm.command.ability.deplete`  
Usage: `/dtm ability deplete`

Requirements:
* The player must be assigned to a local game.
* The player's profession must have a special ability.

## Arena management
Commands that allow you to manage arenas.

### Add
### Create
### List
### Remove

## Arena Map managment
Commands that allow you to manage arena maps.

### List

### Set

## Arena Map Monument managment
Commands that allow you to manage the positions of monuments on arena maps.

### Add
### List
### Remove

## Arena Map Revivals Managment
Commands that allow you to manage revival positions on arena maps.

### Set
### List

## Coins managment

### Add
### Set
### Show
### Subtract
### Top

## Coins Multiplier managment

### Set
### Show

## Game managment
Commands that allow you to manage games.

### Create
### List
### Remove
### Start
### Stop

## Help

## Join

## Kit

## Leave

## Position
A utility-type command that displays the player's current world coordinates and camera position.

Permission: `dtm.command.position`  
Aliases: `pos`, `location`, `loc`  
Usage: `/dtm position`

## Teams managment
Commands that allow you to manage teams.

### Add
### Create
### List
### Remove

## Teleport
A utility-type command that allows a player to teleport to another world.

Permission: `dtm.command.teleport`  
Aliases: `tp`  
Usage: `/dtm teleport <WORLD_NAME>`

NOTE: If the world to which the player wants to be teleported is not loaded by the server, it will be automatically loaded and remain in that state.

## Teleport Back
A utility-type command that allows a player to return to the world they were on before teleporting to another world using the “teleport" command.

Permission: `dtm.command.teleportBack`  
Aliases: `tpback`, `tpb`  
Usage: `/dtm teleportBack`

## Version
Displays the current version of the plugin.

Permission: `dtm.command.version`  
Aliases: `ver`, `v`  
Usage: `/dtm version`

## Wand

## Global Chat
A command that allows a player to communicate between other players who are assigned to teams and players who are on a different team than the player.

If a player wants to communicate with a player from the opposing team and does not use this command, the message he sends will be visible only to his teammates.

In the case that the local game has a running state and a player who is not assigned to any local team sends a message, this message will be visible only to other players who are also not assigned to any local team in the local game to which the player is assigned.

Permission: `dtm.command.globalChat`  
Aliases: `global`, `g`  
Usage: `/globalChat`

Requirements:
* The player must be assigned to a local game.
* The local game must be in running state.