## Plugins that changes player/mob health
No hook is needed: see [Changing health from your plugin](https://github.com/DavideBlade/HealthBar-Reloaded/wiki/API#changing-health-from-your-plugin) on the API page. <br/><br/>


## Plugins that change [Teams](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/scoreboard/Team.html) and their prefixes and suffixes
Listen to the custom event `BarHideEvent` to restore your tags: see [Player bars](https://github.com/DavideBlade/HealthBar-Reloaded/wiki/API#player-bars) on the API page. <br/><br/>


## Plugins that uses the [Scoreboard(s)](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/scoreboard/Scoreboard.html)
This plugin uses only the main scoreboard (the one that is saved to the disk) to display players' healths. If permissions are enable in the config.yml (`use-player-bar-permissions: true`), a fake (empty) scoreboard will be sent to the players without permissions. <br/>
Make sure to do your operations on the main scoreboard, and there won't be any problem.

But if you want to use other scoreboards? <br/>
Then you'll have to add a compatibility option to use only the main one.

Tell your users to disable permissions in HealthBar config.