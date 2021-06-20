![Hogwarts Staircase](https://s3-us-west-2.amazonaws.com/pottercraft/Grand+Staircase+Crop.png)
# Overview

The Ollivanders2 configuration yml file can be found in the plugins/Ollivanders2 directory in your server's directory.  

_**Obligatory Warnings**_

1. Always make a backup of your server before changing the config. 
2. Read this wiki carefully before changing any value.
3. When in doubt, use the default values.

# Chat

## Chat Dropoff

    chatDropoff: 15

The distance, in blocks, that other players will see spells cast in chat. This must be greater than 0.

## Chat Color

    chatColor: 5

The color for all messages sent to players by Ollivanders2. See http://minecraft.tools/en/color-code.php

## Log In Message

    showLogInMessage: false

When set to true, shows a message on join that shows information about the player's progression in the game such as next milestone (find a wand, learn a spell) and house standing (if houses are enabled).

# Spell Casting

## Book Learning 

    bookLearning: true

When this is set to true, players will only be able to use spells or potions they have learned by reading in a book. This is useful if you want to make your game play more like the HP books where wizards cannot cast a spell or brew a potion just because they have see it done by someone else.

Every time a player reads a book, their experience for all spells and potions in that book increase by 1. This will increase spells up to 25 experience and potions up to 10 experience (or about 25% proficiency).

## Non-Verbal Spell Casting

    nonVerbalSpellCasting: false

Non-verbal spell casting allows users who have mastered a spell (100 or more casts) to cast mastered spells without needing to recite the incantation.

## Spell Journal

    spellJournal: true

Sets whether player's spell experience will be logged in a book in the player's inventory called Spell Journal. Players can always see their experience by typing "/olli summary".

## Hostile Mob Animagi

    hostileMobAnimagi: false

Allows players to become hostile mob types, such as spider or creeper, as their animagus form.

## Death Exp Loss 

    deathExpLoss: false

When this is set to true, players will lose their spell experience on death.  Setting this to true is not recommended if you server uses minigames, arenas, or other plugins that cause player death.

## Divination

    divinationMaxDays: 4

Sets the maximum number of Minecraft days a prophecy can be made for (1 day = 20 minutes). The default value is 4.

## Apparate Locations

    apparateLocations: false

When this is set to true, players will apparate by location name, not by coordinates. It is recommended to set this to true if you do not want players teleporting to random locations on your server.

## Max Spell Level

    maxSpellLevel: false

When this is set to true, all players will be able to use all spells at maximum strength and book learning (see above) will not be enforced. This setting does not affect allowed/disallowed spells set in zone config (see below). 

# Houses and Years

## Houses

    houses: false

Set whether Ollivanders2 houses are enabled.  

_**IMPORTANT:**_ Ollivanders2 houses will take over your server's main scoreboard and will unregister any previous objectives.  You should not enable houses if your server uses the main scoreboard for other purposes.

## House Names

    gryffindorName: "Gryffindor"
    hufflepuffName: "Hufflepuff"
    ravenclawName: "Ravenclaw"
    slytherinName: "Slytherin"

Sets the names of the 4 houses in the game. By default, the game will use the Hogwarts house names. You can override any house name by adding one or more of these values to the configuration.

## House Colors

    gryffindorColor: DARK_RED
    hufflepuffColor: GOLD
    ravenclawColor: BLUE
    slytherinColor: DARK_GREEN

Sets the color for player name tags and chat. By default, these will use the Hogwarts house colors. You can override any house color by adding one or more of these values to the configuration.

Options are: WHITE, GRAY, RED, GOLD, YELLOW, GREEN, AQUA, BLUE, LIGHT_PURPLE, DARK_GRAY, DARK_RED, DARK_AQUA, DARK_BLUE, DARK_PURPLE

## Years 

    years: false

Years can be used to track player's progress through their magical education. When enabled, years can affect what spells or potions can be used and how well a player can use them.

# Magical Items

## Floo Powder

    flooPowder: REDSTONE

The block type to be used for floo powder.

## Broomsticks

    broomstick: STICK

The object type to be user for broomsticks.

## Witch Wand Drop

    witchDrop: false

Set whether witches will drop a random wand on death. 

# Zones

Zones can be used to protect your world from the effects of certain spells.  We recommend you use [WorldGuard](https://dev.bukkit.org/projects/worldguard) if your server is public, but even without it, you can limit certain spells if needed.

By default, all spells are allowed on the server.

First, choose if you want to list all the spells that are allowed, or the ones that are not.  Usually you want to go with whichever list is shortest. You do not need to set both.

    allowed-spells:
      - INFORMOUS
      - APPARATE
      - POINT_ME

**allowed-spells** will create a whitelist of spells.  Only spells listed here will allowed on your server and spells not listed here will not work.

    disallowed-spells:
      - CRUCIO
      - INCENDIO
      - AVADA_KADAVRA    

**disallowed-spells** will create a blacklist of spells.  These spells will not work on your server but all spells not listed here will work.

## World Zones

    zones:
      default-world:
        type: World
        world: world
        allowed-spells:
          - 
        disallowed-spells:
          -

You can set the spell whitelist or blacklist by world to affect the entire world.

      default-cuboid:
        type: Cuboid
        world: world
        area: 0 0 0 0 0 0
        allowed-spells:
          - 
        disallowed-spells:
          - 

You can set spell whitelists and blacklists in specific cuboid areas.

    area: 0 0 0 50 25 100

Define the area using the x y z coordinates of two diagonal corners of the cuboid.  

# Experimental and Debug options

## Debug mode
Turns on debug output in your logs. This can also be toggled on and off in game by using the command /olli debug

     debug: false

## Override MC version check
Override version checks. This will force the plugin to load regardless of MC api version. Note, this only disables the plugin's internal version check, it cannot override spigot's API check.

**IMPORTANT**: Backup your plugins/Ollivanders2 directory before enabling this option - running unsupported versions may corrupt plugin data.

     overrideVersionCheck: false