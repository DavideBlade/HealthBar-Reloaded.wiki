## Adding the API to your plugin
The API is published on CodeMC's Maven repository. With Maven:

```xml
<repositories>
    <repository>
        <id>codemc-repo</id>
        <url>https://repo.codemc.io/repository/maven-public/</url>
    </repository>
</repositories>
```

```xml
<dependencies>
    <dependency>
        <groupId>com.gmail.davideblade99.healthbar</groupId>
        <artifactId>healthbar-api</artifactId>
        <version>VERSION</version> <!-- the latest version on the Spigot page, e.g., 2.0.9 -->
        <scope>provided</scope>
    </dependency>
</dependencies>
```

Then add this line to your `plugin.yml`, so your plugin loads after HealthBar-Reloaded:
```yaml
softdepend: [HealthBar-Reloaded]
```

Javadoc: https://ci.codemc.io/job/DavideBlade/job/HealthBar-Reloaded/javadoc/
<br/><br/>


## Mob bars
`HealthBarAPI` has static methods for the bars over mobs:

```java
import com.gmail.davideblade99.healthbar.api.HealthBarAPI;

HealthBarAPI.hasBar(entity);      // true if the entity's health bar is shown
HealthBarAPI.mobRemoveBar(mob);   // removes the mob's bar and restores its custom name
HealthBarAPI.getMobName(mob);     // the mob's own name, even while the bar is shown (null if it has none)
```

`mobHideBar` is deprecated since 2.0.8 and will be removed: use `mobRemoveBar`.
<br/><br/>


## Player bars
When the bar after a player's name is hidden, HealthBar-Reloaded fires `BarHideEvent`: listen to it to restore your own name tag (e.g., a team prefix or suffix set by your plugin).

```java
import com.gmail.davideblade99.healthbar.api.BarHideEvent;

@EventHandler
public void onBarHide(BarHideEvent event) {
   OfflinePlayer player = event.getOfflinePlayer();
   // More stuff, like restoring the tag of your plugin
}
```
Full example of a plugin that uses the custom event: https://pastebin.com/nZ6Pwvnj
<br/><br/>


## Changing health from your plugin
No hook is needed. A bar is updated one tick after an entity is damaged or healed (`EntityDamageEvent`, `EntityRegainHealthEvent`), with the entity's health and maximum health at that moment. So:
- set the health with `setHealth(...)` and the maximum health with `setMaxHealth(...)` or with the attribute itself (`Attribute.MAX_HEALTH`, called `GENERIC_MAX_HEALTH` up to 1.21.1);
- changes made while your plugin handles the damage or the healing are shown right away;
- a change made at another time (e.g., by a command) is shown at the next damage or healing.