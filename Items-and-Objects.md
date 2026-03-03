![Grimmauld Place](https://s3-us-west-2.amazonaws.com/pottercraft/Grimmauld+Place+Crop.png)
# Overview

There are many magical items and objects in the Ollivanders2 plugin. 

# Config

There is no global configuration for items. See each item type for configuration options.

# Command

     /ollivanders2 item <item name>

Gives the admin the named item. This command does not work for wands or floo powder. Use the /ollivanders2 wands command for wands. Use the /ollivanders floo command for floo powder.

Magical objects must be constructed in the game.

# Types of Items

     /ollivanders2 item list

## Wands

The creation of wands is a highly guarded secret, the information on which is stored in *The Secrets of Wandlore*. The wands in this plugin are represented by sticks with special lore. There are 16 different types of wands using 4 woods and 4 cores. Each player has a destined wand type. You can see if a wand is your destined type by right clicking while holding it. If it is your destined type, then you will hear the level-up sound and a particle effect will play. Casting spells using a wand not of your destined type will half the effectiveness of the spell.

The first time you cast a spell with a wand, the wand will ally itself to you. This can only be changed by losing your wand to a disarming spell.

### Creating Wands

#### Base wand

You can get a base wand either by getting it via command from the Items manager:

     /ollivanders2 item wand

Or by casting the spell Frange Linea at a stick.

#### Adding the core

A wand only works when the base wand is imbued with a magical core. This is done by placing the base wand and core material next to each other and casting the Ligatis Cor spell.

Default core materials:
- Spider Eye
- Gunpowder
- Rotten Flesh
- Bone

## Invisibility Cloak

     /ollivanders2 item cloak

When worn, the invisibility cloak will make you totally invisible.  Other players will not be able to see you and your name will not show up when they press tab or use the /list command.  Creatures can't see you either and will be unable to target you.

## Potion Ingredients

See [Potions Ingredients](https://github.com/Azami7/Ollivanders2/wiki/Potions#ingredients-228-and-later-1)

## Divination Items

See [Divination Items](https://github.com/Azami7/Ollivanders2/wiki/Divination#items) 

## Floo Powder

     /ollivanders2 item floo

Floo powder is needed for using the floo network.

## Brooms

One of the most popular forms of transportation for wizards, especially underage wizards, is by [broomstick](http://harrypotter.wikia.com/wiki/Broomstick).

A broomstick is made by creating or obtaining a base broomstick and then enchanting it to fly.  

### Creating a broomstick

#### Base broom

You can obtain a base broom with the Item manager

     /ollivanders2 item wand

Or you can create one using the broomstick recipe:

![Broomstick Recipe](https://pottercraft.s3.us-west-2.amazonaws.com/broomstick_recipe.png)

#### Enchanting a broom

The Volatus spell cast at a base broomstick will enchant it to fly.

# Types of Objects

Objects are complex, in-game, constructions that you can create.

## Vanishing Cabinets

[Vanishing cabinets](http://harrypotter.wikia.com/wiki/Vanishing_Cabinet) can be used to connect two locations in the wizarding world.  Unlike other forms of magical transportation, vanishing cabinets counter at least some defensive spells, such as the protections around Hogwarts against apparating.

A vanishing cabinet must be constructed very precisely. The diagram below must be followed at minimum. Any ornamentation can be built around the structure after you have constructed it, but at least this many blocks should be there in that configuration. A sign at feet level should be placed that has the world name one wants to travel to on the first line, the x on the second line, the y on the third line, and the z on the fourth line. The x, y, and z coordinates must be in whole numbers. It is recommended you get this by using the "block" coordinates you see in your F3 view (not the "XYZ" coordinates). A corresponding cabinet must be built at the exact location specified by the first's sign, and it's sign must specify the first's location.

    foot level
    - O -
    O S O
    - O -

    eye level
    - O -
    O a O
    - O -

    1 above head
    - - -
    - O -
    - - -

    key:
    O   - Non-air block
    a   - Air block
    S   - Sign
    -   - Does not matter

Once the two cabinets have been built, you can cast the vanishing cabinet repair spell at the sign in one of them. It is recommended that you stand inside of the door block when you cast the spell, to keep the door from interfering with the spell. If everything was successful, you will now be able to walk into the cabinet and arrive at the second location. Items and other entities can also be placed in the cabinet and arrive at the twin cabinet.  Any ornamentation can be built around the structure after you have constructed it.

## Portkeys

[Portkeys](http://harrypotter.wikia.com/wiki/Portkey) are a magical form of transportation which allows an inanimate object to be enchanted such that, when touched, it will bring the person to a specific location.

To create a portkey, cast the portkey creation spell and say the X, Y, Z coordinates of the location you want the portkey to teleport people to.  When this object is picked up, the holder and the entities around them will be transported to the destination.

## Floo Network

See [Floo Network](https://github.com/Azami7/Ollivanders2/wiki/Floo-Network)