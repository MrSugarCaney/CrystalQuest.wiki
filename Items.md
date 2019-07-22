***
**[<- Commands and Permissions](https://github.com/SugarCaney/CrystalQuest/wiki/Commands-and-Permissions) |
[Table of Contents](https://github.com/SugarCaney/CrystalQuest/wiki/CrystalQuest-Wiki) |
[Language Files ->](https://github.com/SugarCaney/CrystalQuest/wiki/Language-Files)**
***
The CrystalQuest-matches contain different kinds of Power-ups to boost up the Gameplay. Items wil randomly spawn at the given points at a configurable rate (see Configuration-page). Down below you'll find an overview of the official items in the Game. More Items can be added using the CrystalQuestAPI.

The technical name for the items that is used in the config.yml and used for giving items using `/cq item` is placed after the item name in the overview. _Since v1.4_

## Table of contents
* [Anvil](https://github.com/SugarCaney/CrystalQuest/wiki/Items#anvil-anvil)
* [Blood Bunny](https://github.com/SugarCaney/CrystalQuest/wiki/Items#blood-bunny-bunny)
* [Blooper](https://github.com/SugarCaney/CrystalQuest/wiki/Items#blooper-blooper)
* [Bomb](https://github.com/SugarCaney/CrystalQuest/wiki/Items#bomb-bomb)
* [Creeper Egg](https://github.com/SugarCaney/CrystalQuest/wiki/Items#creeper-egg-creeper-egg)
* [Crystal Shard](https://github.com/SugarCaney/CrystalQuest/wiki/Items#crystal-shard-crystal-shard)
* [Curse](https://github.com/SugarCaney/CrystalQuest/wiki/Items#curse-curse)
* [Fire Flower](https://github.com/SugarCaney/CrystalQuest/wiki/Items#fire-flower-flower)
* [Force Field](https://github.com/SugarCaney/CrystalQuest/wiki/Items#force-field-force-field)
* [Glue](https://github.com/SugarCaney/CrystalQuest/wiki/Items#glue-glue)
* [Golden Apple](https://github.com/SugarCaney/CrystalQuest/wiki/Items#golden-apple-apple)
* [Grenade](https://github.com/SugarCaney/CrystalQuest/wiki/Items#grenade-grenade)
* [Hammer](https://github.com/SugarCaney/CrystalQuest/wiki/Items#hammer-hammer)
* [Health Potion](https://github.com/SugarCaney/CrystalQuest/wiki/Items#health-potion-health)
* [Landmine](https://github.com/SugarCaney/CrystalQuest/wiki/Items#landmine-landmine)
* [Lightning Bolt](https://github.com/SugarCaney/CrystalQuest/wiki/Items#lightning-bolt-lightning-bolt)
* [Poison Dart](https://github.com/SugarCaney/CrystalQuest/wiki/Items#poison-dart-poison-dart)
* [Railgun](https://github.com/SugarCaney/CrystalQuest/wiki/Items#railgun-railgun)
* [Shield](https://github.com/SugarCaney/CrystalQuest/wiki/Items#shield-shield)
* [Shiny Crystal](https://github.com/SugarCaney/CrystalQuest/wiki/Items#shiny-crystal-shiny-crystal)
* [Small Crystal](https://github.com/SugarCaney/CrystalQuest/wiki/Items#small-crystal-small-crystal)
* [Smart-Bomb](https://github.com/SugarCaney/CrystalQuest/wiki/Items#smart-bomb-smart-bomb)
* [Speed Potion](https://github.com/SugarCaney/CrystalQuest/wiki/Items#speed-potion-speed)
* [Strength Potion](https://github.com/SugarCaney/CrystalQuest/wiki/Items#strength-potion-strength)
* [Sugar](https://github.com/SugarCaney/CrystalQuest/wiki/Items#sugar-sugar)
* [Telepearl](https://github.com/SugarCaney/CrystalQuest/wiki/Items#telepearl-telepearl)
* [TNT](https://github.com/SugarCaney/CrystalQuest/wiki/Items#tnt-tnt)
* [Totem of Undying](https://github.com/SugarCaney/CrystalQuest/wiki/Items#totem-of-undying-totem-of-undying)
* [Wither](https://github.com/SugarCaney/CrystalQuest/wiki/Items#wither-wither)

## Item Overview

### Crystal Shard `crystal-shard`
* Icon: Emerald
* Name-colour: Green
* Default rarity: 1

The Crystal Shard will count up 1 point to the player's team on pickup. Besides normal spawning, Creepers and Players drop Crystal Shards too. Creepers will drop 1 when dead and Players drop up to 6 Crystal Shards upon death.

### Small Crystal `small-crystal`
* Icon: Diamond
* Name-colour: Aqua
* Default rarity: 1.5

The Small Crystal will count up 2 points to the player's team on pickup.

### Shiny Crystal `shiny-crystal`
* Icon: Enchanted Diamond
* Name-colour: Aqua
* Default rarity: 2.5

The Shiny Crystal will count up 3 points to the player's team on pickup and is the most valuable crystal you can find as an item. It also got the same value as a normal Ender Crystal.

### Grenade `grenade`
* Icon: Egg
* Name-colour: Yellow
* Default rarity: 1

The Grenade is a throwable item which explodes where it hits. The egg makes an explosion with a power of 3.
Grenades will spawn in clusters of 1 to 3 pieces.

### Health Potion `health`
* Icon: Health Splash Potion
* Name-colour: Light purple
* Default rarity: 1

The Health Potion will restore a few hearts when splashed.

### Railgun `railgun`
* Icon: Iron Hoe
* Name-colour: Gray
* Default rarity: 1

The Railgun shoots a projectile at an enourmous velocity that will kill all enemies in one hit. Make sure you aim it right though! The railgun makes a trail of firework particles in the colour of your team. Hit players will explode with a creeper-head of their team's colour whilst mobs just have a white head.
Railguns spawn in clusters of 1 or 2 items.

### Speed Potion `speed`
* Icon: Speed Potion
* Name-colour: Aqua
* Duration: 20 seconds
* Default rarity: 1

The Speed Potion gives you a Speed II effect for 20 seconds.

### Blooper `blooper`
* Icon: Ink Sac
* Name-colour: Dark Gray
* Duration: 6 seconds
* Default rarity: 2.5

The Blooper will blind all Players from a random other team for 6 seconds. A 2nd effect (Speed) will prevent people from slowing down, however sprinting is not possible.

### Golden Apple `apple`
* Icon: Golden Apple
* Name-colour: Gold
* Default rarity: 1

Just like the vanilla golden apple, it will give you Regeneration 2 for 5 seconds and Absorption 1 for 2 minutes.

### Fire Flower `flower`
* Icon: Poppy
* Name-colour: Red and Gold
* Default rarity: 1

The Fire Flower will fire fireballs if you use them and will set the target on fire. Fire Flowers will spawn in clusters of 1 to 3 pieces.

### Strength Potion `strength`
* Icon: Strength Potion
* Name-colour: Dark Red
* Duration: 10 seconds
* Default rarity: 1

The Strength Potion will give you a short power boost (Strength 1) for **melee** damage. Use it wisely.

### Shield `shield`
* Icon: Chainmail Chestplate
* Name-colour: Gray
* Duration: 30 seconds
* Default rarity: 1

The Shield gives you a Resistance 1 effect for 30 seconds.

### Wither `wither`
* Icon: Wither Skull
* Name-colour: Dark Gray
* Duration: 6 seconds
* Default rarity: 2.5

The Wither will give all players of one random other team a Wither 2 effect lasting 6 seconds. This is just enough time to bring the other player's healthbar halfway down. This also make it impossible to jump and sprint.

### Creeper Egg `creeper-egg`
* Icon: Creeper Monster Egg
* Name-colour: Dark Green
* Default rarity: 1

The Creeper Egg will spawn a Creeper instantly at a location you point towards. There is a 12,5% chance of spawning a charged Creeper.

### Hammer `hammer`
* Icon: Enchanted Diamond Axe
* Name-colour: Dark Purple
* Default rarity: 1

The Hammer is an item mainly used to knock a player out from the arena (on an island-type map). Therefore, Hammers have a Knockback 10 enchantment. They also have a Sharpness 3 enchantment which gives it some more power. The Hammer has only 1 durability.

### Landmine `landmine`
* Icon: Stone Pressure Plate
* Name-colour: Gold
* Default rarity: 1

The Landmine is an item that after use will place a landmine (stone pressure plate) after 2 seconds at the location you used it. If a player steps on the landmine, it will explode and kill the player instantly. The explosion will also damage other players a little if they're close enough. The landmine will disappear when it has exploded.

### Wolfie ♥ `wolf`
* Icon: Bone
* Name-colour: White and Red
* Default rarity: 1

When used it will give you a pet dog with Strength I and 20 health. It will also get one of the pre-programmed names and the collar will be in your team's colour.

### Glue `glue`
* Icon: Slimeball
* Name-colour: Green
* Default rarity: 2.5

When used it will give a random team's players a slowness effect for 6 seconds. The effect completly disables the player's walking/sprinting abilities.

### Lightning Bolt `lightning-bolt`
* Icon: Feather
* Name-colour: Yellow
* Default rarity: 2.5

Strikes lightning at all players of a random team. The lightning will give all players a Nausea effect for 12 seconds.

### Anvil `anvil`
* Icon: Anvil
* Name-colour: Gray
* Default rarity: 1

Will spawn a lot of anvils randomly above your head in a certain radius.

### TNT `tnt`
* Icon: TNT
* Name-colour: Gold
* Default rarity: 1

Behaves like normal (kit-)TNT. Will explode in 2 seconds after you right clicked it.

### Telepearl `telepearl`
* Icon: Ender Pearl
* Name-colour: Dark purple & Blue
* Default rarity: 1

Teleports you (only within) an arena.

### Blood Bunny `bunny`
* Icon: Carrot
* Name-colour: Dark red & White
* Default rarity: 2

Spawns a buffed Killer Rabbit on a random opponent.

### Bomb `bomb`
* Icon: Splash potion of harming
* Name-colour: Dark red
* Default rarity: 1

A splash potion that will insta-kill enemies.

### Curse `curse`
* Icon: Skeleton skull
* Name-colour: Yellow with a Dark purple capital C.
* Default rarity: 2.5

Curses all members of a randomly chosen team (not your own team) for 8-13 seconds. When someone is cursed, the following will happen: Random change of POV AND/OR Random jump OR Random Explosion OR Randomly being set on fire OR Random movement.

### Poison Dart `poison-dart`
* Icon: Sugar Cane
* Name-colour: Dark green and light green
* Default rarity: 1

Instantly shoots a poisonous arrow. Has a lower velocity than a normal arrow and will poison the target with Poison II which lasts until they die.

### Force Field `force-field`
* Icon: Glass block
* Name-colour: Purple and aqua
* Default rarity: 1

Launches all living entities away from the users. The farther away the entity is, the lesser the impact. Also
 damages nearby players based on how close they are. Only affects entities within 15 blocks range.

### Sugar `sugar`
* Icon: Sugar
* Name-colour: White
* Duration: 7 seconds
* Default rarity: 1

Gives a short sugar rush for 7 seconds giving the player a Speed VI and Jump Boost IV effect. _Since v1.4_

### Smart-Bomb `smart-bomb`
* Icon: Clay ball
* Name-colour: Light Grey and Red
* Default rarity: 1

Summons a bomb (silverfish) that will track the closes player of another team. The bomb has a Speed III effect and will explode with power 4 on impact. This item is unaffected by explosive shop upgrades. _Since v1.4_

### Totem of Undying `totem-of-undying`
* Icon: Totem of Undying
* Name-colour: Yellow and Gold
* Default rarity: 4

Behaves like a vanilla Totem of Undying. Will automatically be equipped to your offhand, overwriting any item in your offhand. _Since v1.4_

***