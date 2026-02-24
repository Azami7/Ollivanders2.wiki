![Hogwarts Staircase](https://s3-us-west-2.amazonaws.com/pottercraft/Grand+Staircase+Crop.png)
# Overview

The Ollivanders2 config.yml file can be found in the plugins/Ollivanders2 directory in your server's directory.  

_**Obligatory Warnings**_

1. Always make a backup of your server before changing the config. 
2. Read this wiki carefully before changing any value.
3. When in doubt, use the default values.

# Default Config File

The default config file will be written by the plugin at the first disable (usually when the server is turned off). 

You can also [download the default config here](https://pottercraft.s3.us-west-2.amazonaws.com/Ollivanders2/config.yml ).

# Chat

## Chat Dropoff

    chatDropoff: 15

The distance, in blocks, that other players will see spells cast in chat. This must be greater than 0.

## Chat Color

    chatColor: 5

The color for all messages sent to players by Ollivanders2. See http://minecraft.tools/en/color-code.php

## Log In Message

    showLogInMessage: false

When set to true, sends the player a message on join that shows information about the player's progression in the game such as next milestone (find a wand, learn a spell) and house standing (if houses are enabled).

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

## Animagus Transformation Rules

    useStrictAnimagusConditions: true

Should the plugin follow HP canon rules about the time/weather conditions for becoming an animagus.

## Death Exp Loss 

    deathExpLoss: false

When this is set to true, players will lose their spell experience on death.  Setting this to true is not recommended if you server uses minigames, arenas, or other plugins that cause player death.

## Apparate Locations

    apparateLocations: false

When this is set to true, players will apparate by location name, not by coordinates. It is recommended to set this to true if you do not want players teleporting to random locations on your server.

## Max Spell Level

    maxSpellLevel: false

When this is set to true, all players will be able to use all spells at maximum strength and book learning (see above) will not be enforced. This setting does not affect allowed/disallowed spells set in zone config (see below). 

## Max Apparate Distance

    maxApparateDistance: 10000

The maximum distance a player can apparate at a time. Higher numbers can crash your server.

## Lycanthropy

    enableLycanthropy: true

When enabled, if a player is attacked by an angry wolf, there is a chance they will become a werewolf.

## Fast Spells

    fastSpells: false

This increases the speed spell projectiles are created. Set to false by default as this can cause performance issues for less powerful servers.

# Houses and Years

## Houses

    houses: false

Set whether Ollivanders2 houses are enabled.  

_**IMPORTANT:**_ Ollivanders2 houses will take over your server's main scoreboard and will unregister any previous objectives. You should not enable houses if your server uses the main scoreboard for other purposes. 

## Sorting Announcements

    displayMessageOnSort: false

Whether to display sorting announcements to all players via banner announcements.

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

## Broomsticks

    broomstick: STICK

The object type to be user for broomsticks.

## Witch Wand Drop

    witchDrop: false

Set whether witches will drop a random wand on death. 

## Broomstick

    broomstick: STICK

Set the item to use for broomsticks.

# Divination

## Divination

    divinationMaxDays: 4

Sets the maximum number of Minecraft days a prophecy can be made for (1 day = 20 minutes). The default value is 4.

# Save Config

## Hourly Backup

    hourlyBackup: true

When this is enabled, the server will save all plugin data once an hour. This is recommended to be turned on to minimize data loss in the case of a server crash.

## Archive Previous Backup

    archivePreviousBackup: true

When enabled, the server will move the last backup to the ```/plugins/Ollivanders2/archive``` directory before saving. It is recommended this be turned on to prevent data loss in the case of plugin data corruption.

# Floo Network

## Floo Powder

    flooPowder: REDSTONE

The block type to be used for floo powder.

## Active floo fireplace effect

    soulFireFlooEffect: false

Whether to use soulfire or the legacy mob spawner flames to indicate an active floo fireplace

# Zones

By default, all spells are allowed on the server. Zones can be used to protect your world from the effects of certain spells. We recommend you use [WorldGuard](https://dev.bukkit.org/projects/worldguard) if your server is public, but even without it, you can limit certain spells if needed.

## Allow versus Disallow

Allow lists guarantee a spell can be used either globally or within a defined region. The allow list must contain every spell you want to allow. Any spell not on the list will be implicitly not allowed. Allow lists take precedence over disallow lists.

Disallow lists guarantee a spell cannot be used either globally or within a defined region. The disallow list must contain every spell you want to disallow. Any spell not on the list will be implicitly allowed. Disallow lists are disabled when an allow list for the same zone exists.

### Which do I use?

For any zone, choose either an allow or disallow list. Setting both will have no impact, only one or the other will be used. In general, pick the one that will be the least number of spells. For example, if you only want to prevent players damaging each other in a zone, set up a disallow list and include spells like AVADA_KEDAVRA, CRUCIO, and OBLIVIATE

### How to write spell names

Single word spells like LUMOS or NOX can be written as is. For spells which are multiple words, replace spaces with "_". For example, MUCAS_AD_NAUSEAM.

## Global Allow and Disallow 

    global:
      allowed-spells:
        - 
      disallowed-spells:
        - AVADA_KEDAVRA

For the global zone, you can set an allow or disallow list. The global zone has the highest priority.

## Worlds

    example-world:
      type: World
      world: nether
      allowed-spells:
        -
      disallowed-spells:
        - APPARATE

You can enable and disable spells by world. World-level zones have second-highest priority after global settings.

## WorldGuard zones

    example-wg-region:
      type: World_Guard
      allowed-spells:
        - LUMOS
        - NOX
        - INFORMOUS
      disallowed-spells:
        - 

You can use WorldGuard regions as zones where the name of the zone is the name of the region. In the example code above, replace "example-wg-region" with the name of your WorldGuard region. WorldGuard zones have the next highest priority after World zones.

## Cuboid

    example-cuboid:
      type: Cuboid
      world: world
      area: 100 0 300 400 100 700
      allowed-spells:
        -
      disallowed-spells:
        - VOLATUS

You can specify arbitrary rectangular areas, called Cuboids. To specify a Cuboid region, you need to define the "area" value with the coordinates of two opposite corners of the Cuboid. Cuboids have the lowest priority.

# Experimental and Debug options

## Debug mode
Turns on debug output in your logs. This can also be toggled on and off in game by using the command /olli debug

     debug: false

## Override MC version check
Override version checks. This will force the plugin to load regardless of MC api version. Note, this only disables the plugin's internal version check, it cannot override spigot's API check.

**IMPORTANT**: Backup your plugins/Ollivanders2 directory before enabling this option - running unsupported versions may corrupt plugin data.

     overrideVersionCheck: false

# Permission

Permissions can be give users access to Ollivanders2 commands. 

## Setting permisions

Permissions are set via commands on your server. We recommend using a permissions manager such as [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) for managing permissions.

If you are new to plugin permissions, [read this tutorial before starting](https://bukkit.fandom.com/wiki/Plugin_Tutorial_(Eclipse)#Permissions).

    Ollivanders2.admin

The only permissions level supported is admin. Granting permissions will give users a lot of power, so be careful who you give access.