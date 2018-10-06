![Hogwarts Great Hall](https://s3-us-west-2.amazonaws.com/pottercraft/Great+Hall+Crop.png)
# Overview

As of version 2.2.3, Ollivanders2 supports houses and house points.  Houses, house members, and house points are saved in the /Ollivanders2 directory and will persist between restarts of your server.

# Config

Houses are disabled by default.  To enable houses, make sure the following line is included in plugins/Ollivanders2/config.yml:

    houses: true

**IMPORTANT:** Ollivanders2 houses will take over your server's main scoreboard and will unregister any previous objectives.  You should not enable houses if your server uses the main scoreboard for other purposes.

# Command

    /ollivanders2 house

## List

    /ollivanders2 house list
    /ollivanders2 house list Hufflepuff

List can be used to list all the houses Ollivanders2 supports or list the players in a specific house.  Houses are currently hard-coded to the Hogwarts houses of Hufflepuff, Gryffindor, Ravenclaw, and Slytherin.

## Sort

    /ollivanders2 house sort <player name> <house>

Sort is used to add player to one of the Ollivanders2 houses.  Ollivanders2 currently does not allow a player to be sorted more than once.

## Points

Points can be used to add, subtract, or directly set house points.

    /ollivanders2 house points add Ravenclaw 5

Adds house points.

    /ollivanders2 house points subtract Gryffindor 5

Subtracts house points.

    /ollivanders2 house points set Hufflepuff 20 

Set house points to a specific value.

    /ollivanders2 house points reset 

Reset all house points to 0.

## Notes

Although Ollivanders2 houses use the built-in Minecraft scoreboard to manage teams and points, it is not recommended that you use the /scoreboard commands to change the score or team membership directly.  Ollivanders2 will attempt to keep itself in sync with the scoreboard points but it will not keep team membership in sync with its house membership lists.