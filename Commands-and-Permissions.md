***
**[<- Creating Arenas](https://github.com/SugarCaney/CrystalQuest/wiki/Creating-Arenas) |
[Table of Contents](https://github.com/SugarCaney/CrystalQuest/wiki/CrystalQuest-Wiki) |
[Items ->](https://github.com/SugarCaney/CrystalQuest/wiki/Items)**
***
Down here you will find a list containing all permissions and all commands of the CrystalQuest plugin. The commands all are subcommands of the `/cq` command.
Arguments between `<` and `>` are obligatory, arguments between `[` and `]` are optional.

### Commands
All commands have tab completion.

* `/cq` general message about the plugin.
* `/cq help [setup]` shows an overview of all (arena-setup) commands.
* `/cq lobby` teleports you to the main lobby.
* `/cq quit` or `/cq leave` leave the game (lobby, in-game or end-game) you're in.
* `/cq enable <arenaname|arenaID>` enable the arena you want. (Staff+)
* `/cq disable <arenaname|arenaID>` disables the arena you want. (Staff+)
* `/cq forcestart <arenaname|arenaID>` forces the arena to start the countdown. (Staff+)
* `/cq kick <playername>` kicks a player from the arena he/she is in. (Staff+)
* `/cq reload` reloads the config.yml. This will also reset all arenas on the server. (Admin)
* `/cq setlobby` sets the main lobby to your current location. (Admin)
* `/cq createarena` creates a new arena. (Admin)
* `/cq setname <arenaID|arenaname>` (re)names an arena. (Admin)
* `/cq teamlobby <arenaname|arenaID> <teamID|teamname>`* sets the pre-game lobby of a certain team. (Admin)
* `/cq setteams <arenaname|arenaID>` sets the amount of teams an arena is played with. (Admin)
* `/cq minplayers <arenaname|arenaID>` sets the amount of players that is required to start a specific arena. (Admin)
* `/cq maxplayers <arenaname|arenaID>` sets the maximum amount of players an arena can contain. (Admin)
* `/cq spawn <arenaname|arenaID> [clear]` adds (or clears all) a playerspawn to the arena. (Admin)
* `/cq crystalspawn <arenaname|arenaID> [clear]` adds (or clears all) a crystalspawn to the arena. (Admin)
* `/cq itemspawn <arenaname|arenaID> [clear]` adds (or clears all) an itemspawn to the arena. (Admin)
* `/cq check <arenaname|arenaID>` shows you all data about an arena. Handy if you want to know if you didn't forget anything. (Admin)
* `/cq reset <arenaname|arenaID>` resets an arena. This will remove all players from the arena. (Admin)
* `/cq wand` gives you the wand to select positions. (Admin)
* `/cq pos <1|2>` sets position 1 or 2 to your current position. (Admin)
* `/cq teamspawn <arena> <team> [clear]`* set your current location as a team-specific spawn. (Admin)
* `/cq doublejump <arena>` toggles if double jumps are enabled in the arena.
* `/cq hardreset` Can only be used in the console! This will wipe all data! (Console)
* `/cq balance` Check your own balance.
* `/cq balance <player>` Check the current balance of a player.
* `/cq money <give|set> <player> <amount>` Give a player a certain amount of money or set the balance. (Admin)
* `/cq spectate <arena>` Set you in spectate-mode for an arena.
* `/cq class` Let players with the `crystalquest.changeclass` permission change their class in-game.
* `/cq join <arena>` Join the given areana. (`crystalquest.join` perm required)

\* For the team-ID you can use either the ID (1, 2, 3, 4, 5, 6, 7 or 8) or the Team-name
("green", "orange", "yellow", "red", "blue", "magenta", "white" or "black"). The team names are also available in the tab complete feature.

### Permissions
The permissions are honestly not that hard. **Normally** only these 3 nodes will be enough to manage all staff-tasks. The permissions for the arenas and kits are listed further down.
* `crystalquest.admin` Access to all commands/permissions including special perks.
* `crystalquest.staff` Access to all commands above suffixed with '(Staff)' including special perks.
* `crystalquest.join` Access to the /cq join command.

If you want to be a little **more specific** with your staff-permissions, you can use the permissions down below **instead** of the staff permission.
* `crystalquest.enable` Access to the `/cq enable` command.
* `crystalquest.disable` Access to the `/cq disable` command.
* `crystalquest.forcestart` Access to the `/cq forcestart` command.
* `crystalquest.kick` Access to the `/cq kick` command.
* `crystalquest.tp` Access to the `/cq tp` command.
* `crystalquest.bypasscommandblock` Player can use commands when in-game.

To give people permissions for special **kits** and certain **arenas**, you have to use the following nodes:
* `crystalquest.arena.<arena>` Give a player permission to join an arena. You can either use the arena-name (CAsE sEnSITiVe) or the arena-id
* `crystalquest.arena.*` Access to all arenas
* `crystalquest.kit.<technicalname>` Give a player permission to use a kit The name is the name of the section (**not** the 'name'-attribute!)
* `crystalquest.kit.*` Access to all kits

To give people some **special perks**, you can use this permission:
* `crystalquest.randomitem` Give the player a random item each time he/she respawns.
* `crystalquest.spectate` Give players permission to spectate! (please give this to anyone :))
* `crystalquest.doublecash` The player will get twice as many crystals (currency).
* `crystalquest.triplecash` The player will get thrice as many crystals (currency).
* `crystalquest.fireworkkill` Sets of a firework when you kill a player.
* `crystalquest.changeclass` Let people use `/cq class` to change their class in-game.

***