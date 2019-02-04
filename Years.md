![Hogwarts Library](https://s3-us-west-2.amazonaws.com/pottercraft/Hogwarts+Library+Crop.png)
# Overview

Ollivanders2 supports school years (1-7). When years are enabled, the game can enforce rules such as adjusting how successful a player will be at casting advanced magic or brewing advanced potions. Years can also be used by game owners to build more rich gameplay related to a player's progression in school.

# Config
Years are disabled by default. To enable years, make sure the following line is included in plugins/Ollivanders2/config.yml:

     years: true

# Command

     /ollivanders2 years

## Set

     /ollivanders2 years set <player name> <year>

Sets a player's year to the specified value (1-7).

## Promote

     /ollivanders2 years promote <player name>

Promote the specified player to the next year. This has no effect if the player is already year 7.

## Demote

     /ollivanders2 years demote <player name>

Demote the specified player to the previous year. This has no effect if the player is already year 1.