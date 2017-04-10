***
**[<- Installation](https://github.com/MrSugarCaney/CrystalQuest/wiki/Installation) |
[Table of Contents](https://github.com/MrSugarCaney/CrystalQuest/wiki/CrystalQuest-Wiki) |
[Creating Arenas ->](https://github.com/MrSugarCaney/CrystalQuest/wiki/Creating-Arenas)**
***
After you have installed the CrystalQuest plugin, 2 files should be generated in your `plugins/CrystalQuest` folder. With the `data.yml` file **you should not mess** about, unless you know exactly what you're doing. However, with the `config.yml` we **can** mess about. Open the `config.yml` with your favourite text editor and start hacking onto it! Make sure you only use spaces instead of tabs!

###Contents
* [Updates](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#updates)
* [Arena](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#arena)
* [Wand](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#wand)
* [Shop](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#shop)
* [Kit](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#kit)
* [Abilities](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#abilities)
* [Item Handling](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#item-handling)
* [Formatting Codes](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#formatting-codes)
* [Example Config](https://github.com/MrSugarCaney/CrystalQuest/wiki/Configuration-and-Classes#example-config)

###Updates
* `check-for-update` (boolean) Enables/Disables checking for updates. Default `true`.
* `show-admin` (boolean) Enables/Disables an update message that shows up by admins if there is one avaiable. Default `true`.

###Arena
* `countdown` (integer) The time you have to wait before the game starts in seconds. Default `30`.
* `game-length` (integer) The time a game will last in seconds. Default `600`.
* `after-count` (integer) The time in seconds the game will wait before resetting the arena after the game has ended. Default `15`.
* `crystal-spawn-chance` (integer) A crystal will approximately spawn on a spawnpoint every X seconds. Default: `18`.
* `item-spawn-chance` (integer) An item will approximately spawn on a spawnpoint every X seconds. Default `120`.
* `team-colour-prefix` (boolean) Enable/Disable the use of coloured chat messages in-game (team-colour).
* `force-even-teams` (boolean) If true, the game forces players to make even teams.
* `banned-items` (StringList) Exact names of items you don't want to have spawned (Creeper Egg crash in Spigot #1190). The names can be found at the wiki-page.
* `blood` (boolean) True if you want to enable blood. False if you want to disable blood. (in-game)
* `blood-material` (String) The material name of which the blood particles are from.
* `chat-silence` (boolean) Whether the chat should be silenced or not (default false).

###Wand
* `regen-fire` (int) Time in seconds it takes to fully recharge a firewand.
* `regen-teleport` (int) Time in seconds it takes to fully recharge an enderwand.
* `regen-healing` (int) Time in seconds it takes to fully recharge a healingwand.
* `regen-ice` (int) Time in seconds it takes to fully recharge an icewand.
* `regen-wither` (int) Time in seconds it takes to fully recharge a witherwand.

###Shop
* `start-price` (int) The price the first upgrade costs.
* `multiplier` (double) How much the price increases each level (exponential).
* `crystal-multiplier` (int) Double, triple the crystals if you like. Suitable for special events.
* `crystal-message` (String) The message that shows up when someone receives crystals. Leave blank if you do not want to have a message. %teamcoulor% = teamcolour. %amount% = received amount. 

###Kit
To make a new kit, you have to make a new section under the `kit` node. The section's name will be called 'technical name' on this wiki. It will be used to define the permissions. Under the technical name's section you can define several properties of the kit.
* `name` (String) The name that'll show up in the class-menu.Make sure to put single quoutes around the String if you use colours.
* `icon` (String) The name of the item (see the item-handling section down below).
* `lore` (String) Extra text that will show up. You can use colour codes. Use `%nl%` to go to a new line.
* `ability` (StringList) See the section below.
* `price` (int) The amount of crystals this class costs in the shop. Remove this or set it to -1 to not make the class buyable. If you make a class buyable, **do not give them the permission for the class** or the shop-perm will be overwritten.
* `arenas` (StringList) _Optional, remove when not wanted_ A list of all arenas (names) the class will be avaiable in. If you delete this node, the class will be avaiable in all arenas. If you want to exclude a class from an arena you use the `-` prefix (f.e. `-Park`).
* `items` (string-list) A list of all items of the class. Armour will be auto-equipped. (see the item-handling section down below)

### Abilities
You can give certain classes certain abilities. To give a class abilities, make a StringList under the keyword `ability`. Every ability listed in that list will be given to a player when he/she chooses the class. The possible keywords are:

* `doublejump_boost` Let the player have a slightly higher double jump.
* `agility` Gives the player a permanent Speed I effect.
* `super_speed` Gives the player a permanent Speed II effect.
* `strength` Gives the player a permanent Strength I effect.
* `poison` Poisons hit targets for a few seconds.
* `explosive_arrows` All fired arrows will create a small explosion when theey hit.
* `resistance` Gives the player a permanent Resistance I effect.
* `jump_boost` Gives the player a permanent Jump Boost II effect.
* `health_boost` Gives the player 2 more hearts.
* `last_revenge` When a player dies, a random team will be hit by lightning.
* `less_death_crystals` Lowers the amount of crystals a player drops when he dies.
* `return_arrow` When a player hit a target, he will get his arrow back.
* `drain` Each hit will give the player +0.5 heart.
* `slowness` Gives the player a permanent Slowness I effect.
* `weakness` Gives the player a permanent Weakness I effect.
* `water_healing` Lets the player heal when he is in the water.
* `corroding` Damagess the player when he is in the water.
* `magical_aura` Makes wands regenerate 2 times faster.
* `power_loss` Makes wands regenerate 2 times slower.

Abilities are not required.

###Item Handling
The plugin can handle different kinds of lengths of formats. `<itemname>` should be replaced with the itemname you want to have (a list can be found [here](https://github.com/MrSugarCaney/CrystalQuest/wiki/Item-Names)) and `<enchantment>` should be replaced with the actual enchantment-name without spaces and capitals.
Please mind that armour will automaticly be equipped.
* `<itemname>` This stands for 1 piece of the given item.
* `<itemname>,<amount>` This stands for an X amount of items.
* `<itemname>,<amount>,<datavalue>` This will add a data value to the item (f.e. 35,3,1 will give you 3 orange wool).
* `<itemname>,<amount>,<datavalue>,<enchantment>,<level>` This will add an enchantment to the item.
* `<itemname>,<amount>,<datavalue>,<enchantment1>,<level1>,<enchantment2>,<level2> etc.` This will add multiple enchantments (up to 5) to the item.

####Team Armour
To get Leather Armour dyed in the colour of the player's team you use the following item-names: `team_helmet`, `team_chestplate`, `team_leggings` and `team_boots`. For example if a player is in team Red (4) and chose a kit where `team_chestplate` is mentioned, he/she will get a Red Leather Chestplate. Of course you can also add enchantments to the team-armour. If you do, make sure you won't forget the amount and datavalue.

####Custom item names
If you want to give an item a custom display name (colour supported), you suffix the itemname by `;Display Name Text`. A bone called "club" will be gained by using `- bone;&6Club,1,0,sharpness,2,knockback,3`.

####Wands
If you want to bring in some magic, you can use special wands to enlarge people's powers. All wands can be used by right-clicking and will recharge +/- every 12 seconds. To add a wand to a class simply use `wand_<wandtype>` as the itemname (do NOT give them a custom display name. This can be accessed using the lang.yml).

#####Fire Wand
* Itemname: `wand_fire`
* Item: Golden Hoe
* Use: The firewand will set all players in a radius of 6 on fire and will shoot a fireball.

#####Ender Wand
* Itemname: `wand_ender`
* Item: Stone Hoe
* Use: The enderwand will teleport you to a certain location withing a range of 40 meter.

#####Healing Wand
* Itemname: `wand_healing`
* Item: Wooden Hoe
* Use: The healingwand will heal all players in your team by 4 hearts.

#####Ice Wand
* Itemname: `wand_ice`
* Item: Diamond Hoe
* Use: The icewand will freeze (slowness) all players within a radius of 10 for 7,5 second.

#####Wither Wand
* Itemname: `wand_wither`
* Item: Stone Axe
* Use: The witherwand will shoot out a wither skull (is able to break crystals for points!) and will wither all players within a range of 5 blocks.

###Formatting Codes
You can use the following formatting codes to spice up your names and lores:
* `&0` Black
* `&1` Dark Blue
* `&2` Dark Green
* `&3` Dark Aqua
* `&4` Dark Red
* `&5` Dark Purple
* `&6` Gold
* `&7` Gray
* `&8` Dark Gray
* `&9` Blue
* `&a` Green
* `&b` Aqua
* `&c` Red
* `&d` Light Purple
* `&e` Yellow
* `&f` White
* `&k` Magic
* `&l` Bold
* `&m` Strikethrough
* `&n` Underline
* `&o` Italic
* `&r` Reset all formatting.
* `%nl%` Newline, only used in lores.

###Example Config
You can find an example config (default) [here](http://notepad.cc/share/50BavbaIEi).

***