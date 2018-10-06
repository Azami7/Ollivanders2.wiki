![Holding A Potion](https://s3-us-west-2.amazonaws.com/pottercraft/Potions+Crop.png)
# Overview

Potions in Ollivanders2 work just as they do in the Harry Potter universe. Drinking a potion will alter the drinker in some way. These effects may be temporary or permanent. Brewing a potion poorly will have unexpected and possibly negative consequences for the drinker.

# Config

There are currently no plugin configurations for potions.

# Command

     /ollivanders2 potions

The server command for potions. Running this without arguments will display the usage message.

# Sub-Commands

## All

     /ollivanders2 potions all

Gives the server admin one of each potion. This may exceed inventory capacity.

## List

     /ollivanders2 potions list

Lists all the potions available in the game.

## Potion Name

     /ollivanders2 potions <potion name>

Gives the admin the potion with that name.

## Give

     /ollivanders2 potions give <player name> <potion>

Gives the specified player the potion with that name.

## Ingredients List (2.2.8 and later)

     /ollivanders2 potions ingredients list

Lists all available potions ingredients.

## Ingredients Name (2.2.8 and later)

     /ollivanders2 potions ingredients <ingredient name>

Gives the admin the potion ingredient with that name.

# Gameplay

## Ingredients (2.2.8 and later)

Potions require specialized ingredients such as mandrake leaves or chizpurfle fangs to brew successfully. These ingredients are based on default Minecraft items. Using the default item the ingredient is derived from will brew something, but it will not be the right potion.

### 2.2.8 Upgrade Notes

If your server uses potions, the change from basic MC items to specialized potion ingredients may break/disrupt gameplay. 

1. All potions ingredients are accessible to the server admin using the ingredients commands above. Each server admin needs to decide how to make them available to players.
2. Potions books have been updated to show the ingredient names in the potions recipes. Older versions of the books will show the wrong ingredients and need to be replaced.
3. Potion recipes have changed to match the canonical recipe from the HP universe.

## Learning Potions

Like spells, potions can be learned by reading the correct book. Potions books will explain the effects of a potion and the recipe for how to create the potion. 

## Brewing

Brewing a potion successfully requires careful reading and instruction following, as well as time and practice. The harder the potion, the more practice and experience it will take to consistently brew correctly.

All potion brewing requires:
* A cauldron
* A hot block (usually fire or lava)
* Water
* A glass bottle
* Your wand
* Potion ingredients in the exact amount

Steps for brewing a potion:

1. Place the cauldron over the hot block. It must be directly above the hot block.
2. Add water to the cauldron
3. While facing the cauldron, place each ingredient in your left (off) hand and crouch (sneak). This will place the item in your left hand in to the cauldron.
4. Once all ingredients have been added, place the glass in your left hand, hold your wand in your right (primary) hand, and right-click your wand.

Your potion will be placed in to your bottle. Be careful, using the wrong ingredients or the wrong amount will brew a potion, however the results may be unexpected.

# Notes

Every potion is contained in at least one book. Unlike the HP universe, potions brew instantly (at least for now).