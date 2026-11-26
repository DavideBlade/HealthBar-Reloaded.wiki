**Q: Does this work with [ScoreboardStatsX](http://dev.bukkit.org/bukkit-plugins/scoreboardstats) or NametagEdit?** <br/>
A: The standard API does not promote compatibility between plugins. They use their own system and this could lead to players crashing and overwriting the main board (saved on disk) used by HealthBar. It seems, however, that ScoreboardStats is compatible with HealthBar.

**Q: Could you add health bars under the player's name?** <br/>
A: I cannot set an individual text for each player, like on mobs. I can change only the number, and I cannot change the position or the color of that number.

**Q: Is it possible to remove the health bar of [Citizens](https://www.spigotmc.org/resources/13811/) NPCs?** <br/>
A: If the NPCs are mobs (e.g. horse, mule, skeleton...) the plugin automatically does not set the health bar. <br/>
In the same way if they are players the bar **after** the name is not shown. <br/>
If they are players and the health bar under the name is enabled (and always shown) then it will be shown. However, you can try changing the worlds where HealthBar is disabled, disabling the bar below the name or not making it always visible.

**Q: Is it possible to remove the health bar from [MythicMobs](https://www.spigotmc.org/resources/5702/) mobs?** <br/>
A: Yes, just set `MythicMobs: true` in the hooks section (in the `config.yml`).

**Q: Is it possible to remove the HealthBar bar from [LevelledMobs](https://www.spigotmc.org/resources/74304/) mobs?** <br/>
A: Yes, just set `LevelledMobs: LevelledMobs` in the hooks section (in the `config.yml`).

**Q: Can I set the bar configured in HealthBar also on [LevelledMobs](https://www.spigotmc.org/resources/74304/) mobs?** <br/>
A: Yes, just set `LevelledMobs: HealthBar` in the hooks section (in the `config.yml`).

**Q: Is it possible to remove the health bar from [AuraMobs](https://www.spigotmc.org/resources/94168/) mobs?** <br/>
A: Yes, just set `AuraMobs: true` in the hooks section (in the `config.yml`).

**Q: Is it possible to remove the health bar from mobs stacked by [WildStacker](https://www.spigotmc.org/resources/87404/)?** <br/>
A: Yes, just set `WildStacker: true` in the hooks section (in the `config.yml`).

**Q: Is it possible to remove the health bar from [EliteMobs](https://www.spigotmc.org/resources/elitemobs.40090/) mobs?** <br/>
A: Yes, just set `EliteMobs: true` in the hooks section (in the `config.yml`).

**Q: Is it possible to add support for versions lower than Java 17?** <br/>
A: Unfortunately, no. To hook into MythicMobs (which requires Java 16) and LevelledMobs (which requires Java 17), HealthBar must also be compiled with Java 17. On Minecraft 1.17 this means 1.17.1, the first version that runs on Java 17.

**Q: Could you set a range to see the health?** <br/>
A: I'm limited by minecraft client, so I cannot change this, nor the position of the bar. You can use the option to see the bar of the mob only looking directly at him, and even this is limited. <br/><br/>


**What this plugin cannot do:**
* Add more lines to mobs
* Set individual text below the players' name
* Set a color before the number of the health below
* Display the health below only for some players, while others have it hidden
* Change the range from which you can see the health below
* Use options on mobs, like range, height, width, etc.. of the health bar