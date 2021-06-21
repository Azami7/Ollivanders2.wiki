![Hogwarts Castle](https://s3-us-west-2.amazonaws.com/pottercraft/Hogwarts+Castle+Crop.png)
# Overview

Spells are cast by first speaking the spell incantation in normal chat with a wand in your hand. These spell incantations do not take capitalization into account. If you turn book learning off, you do not have to be taught the spell or have read a spellbook with the incantation in it to cast the spell. After speaking the incantation, left clicking with the wand still in your hand will cast the spell, which takes the form of a rapidly moving ball of particle effects. Hitting living entities requires aiming for their eyes.

The more times you have cast a spell, the more powerful it will become. If you have over 100 casts of a spell, then the spell is saved in your memory for nonverbal casting. Simply left click again and you can cast the spell as many times as you want. You can scroll forward and backwards through the spells you have mastered nonverbally by holding your wand in your left (off) hand and right- or left-clicking. Once you've selected the spell, you can cast it with your wand in your right (primary) hand as normal without saying the incantation.

Also possible is wandless spellcasting, although its results are fickle at best. By speaking a spell incantation and left clicking, you have a small chance to cast the spell you desire. This chance scales up with your previous successful uses of the spell. Even when you successfully cast the spell, your wandless casting will render the spell with 1/10 it's normal power.

Most spells will fire off a spell projectile, which moves forward along the player’s line of sight. If a spell is cast while the player is looking almost all the way down at their feet, it will be cast on themselves.

Certain spells will spawn a stationary spell object. These objects have a radius of effect. Shield spells are an example of this type of behavior.

# Apparition 

Apparition is one of the fastest ways to get around. If there are entities near you when you apparate, they will be taken with you by side-along apparition.

## Apparating by coordinate

By default, the apparate spell takes coordinates in form "apparate x y z" where x, y, z is the coordinates of your intended destination. The accuracy of your apparition is determined by how far you’re trying to go and your experience with the spell, so be careful when you’re first starting out.

Apparating by coordinate has one main advantage in that it allows players to move anyplace in the world.

## Apparating by location name

When ```aparateLocations = true``` is set in your plugin config, apparating is done by named locations in form "apparate hogsmeade". Location names are set by the game admin via the /ollivanders apparateLoc command. When apparateLocations is enabled, players cannot appararte by coordinates.

Apparating by location name has two advantages. First, it is easier for players since they won't need to write down or memorize coordinates to locations. Second, it gives server admins the ability to control where players can apparate to rather than allowing players to choose any arbitrary coordinates.

### Adding locations

/ollivanders apparareLoc add <location name> x y z

Example: /ollivanders apparateLoc add hogsmeade 100 75 450

**Important Notes:**

* Location name must be a single word. You can use hypens or underscores to make multi-word locations such as "kings-cross".

### Updating a location

/ollivanders apparateLoc update hogsmeade 110 75 450

You can use the update command to update the coordinates of an existing location. This cannot be used to update the name. To change the name, you will need to remove the location and add a new one.

### Removing locations

/ollivanders apparareLoc remove <location name>

### Listing all apparate locations

/ollivanders apparareLoc list

This will list all the apparate locations and their coordinates.

## Apparating by line-of-sight  

You can apparate across spaces within line-of-sight up to 160 blocks away by simply saying "apparate" and looking to the place you want to move to. 