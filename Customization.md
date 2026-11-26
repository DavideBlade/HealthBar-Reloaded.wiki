There are three different types of health bars: after a player's name over his head, under the name, over mobs' heads.

# Health before and after the name

## After the name
### Bar mode
There are 7 styles for the players' health bars: you can set in the config a number between 1 and 7. Remember to set this in the `config.yml`:

```YAML
player-bars:
  enable: true
  after-name:
    enable: true
    text-mode: false
    display-style: (see below)
```

| Display-style | Example |
| --- | --- |
| display-style: 1 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/1_1_zpsf8220d34.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/1_2_zps0368fa72.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/1_3_zps47c3865a.png) |
| display-style: 2 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/2_1_zps4854285c.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/2_2_zps3c9bd04b.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/2_3_zpsda193701.png) |
| display-style: 3 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/3_1_zps80962c5b.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/3_2_zps1d938a77.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/3_3_zps0cb25d8f.png) |
| display-style: 4 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/4_1_zps78bd97bc.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/4_2_zpsc42f1050.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/4_3_zps5a9d7a94.png) |
| display-style: 5 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/5_1_zpscf891832.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/5_2_zps639a45d1.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/5_3_zpsafd670a9.png) |
| display-style: 6 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/6_1_zps60b5c55e.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/6_2_zps2ace5e8b.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/6_3_zpsa7cddacd.png) |
| display-style: 7 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/7_1_zpsc9e7656f.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/7_2_zpsf89208c8.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/7_3_zps75924c80.png) |

### Text mode
At the moment text mode is not configurable. It will show like this: <br/>
![good health](http://i1329.photobucket.com/albums/w547/filoghost/after/t_1_zps046af1b4.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/after/t_2_zps015fa7bb.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/after/t_3_zps0d476a08.png) <br/><br/>


## Under the name
The health is displayed under the player's name. The text you set in config.yml will be after the health value and can't be unique per player (cannot be changed due to minecraft limitations). You can use formatting codes (&4, &l, &n, &k...) and a placeholder `<3` that will be replaced by a heart symbol (`❤`). Remember to set this in the config:
```YAML
player-bars:
  enable: true
  below-name:
    enable: true
    text: (see examples below)
```
| Setting | Screenshot |
| --- | --- |
| text: '&c<3' | ![health bar example](http://i1329.photobucket.com/albums/w547/filoghost/redheart_zpsd1728c46.png) |
| text: '/ 20 &aHP' | ![health bar example](http://i1329.photobucket.com/albums/w547/filoghost/greenhp_zpsc87df753.png) |
| text: '&0&oHealth' | ![health bar example](http://i1329.photobucket.com/albums/w547/filoghost/italichealth_zpsa3058653.png) |

<br/><br/>

# On mobs
### Bars mode
At the moment there are 5 different styles. Remember to set this in the config.yml:

```YAML
mob-bars:
  enable: true
  display-style: (see below)
  text-mode: false
```

| Display-style | Example |
| --- | --- |
| display-style: 1 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-16_232604_zpsc7307963.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-16_232620_zps6476f047.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-16_232641_zpse2aed2d8.png) |
| display-style: 2 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-17_200206_zpsdbf28e5f.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-17_200211_zpsf0b202c9.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-17_200215_zps646f2a9f.png) |
| display-style: 3 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-17_200300_zps0a4a2bf1.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-17_200307_zps17d8050b.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/2013-04-17_200313_zps83b6a2e8.png) |
| display-style: 4 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/mobs/bar_4s1_zpsc1208eed.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/mobs/bar_4s2_zpsa3549488.png) |
| display-style: 5 | ![good health](http://i1329.photobucket.com/albums/w547/filoghost/mobs/bar_5s1_zps43740885.png) <br/> ![low health](http://i1329.photobucket.com/albums/w547/filoghost/mobs/bar_5s2_zps10939dc2.png) <br/> ![critical health](http://i1329.photobucket.com/albums/w547/filoghost/mobs/bar_5s3_zps24245935.png) |

### Text mode
The health is displayed as text, remember to set this in the config:
```YAML
mob-bars:
  enable: true
  text-mode: true
  custom-text-enable: false # Custom text mode is explained in the next paragraph
```
It will appear like this: ![Text mode health bar](http://i1329.photobucket.com/albums/w547/filoghost/mobs/t_def_zps48d735ac.png)

### Custom text mode
Here you can set the position of each element, set this in the config:
```YAML
mob-bars:
  enable: true
  text-mode: true
  custom-text-enable: true
  custom-text: (see below)
```

Placeholders:
| Placeholder | Replacement |
| --- | --- |
| {name} | The name of the mob, which will correspond to the first value found from the following: <ol><li>Custom name of the mob (e.g. the one set with a name tag)</li><li>The custom name set in the `locale.yml` file</li><li>The real (vanilla) name</li></ol> |
| {health} | the current health |
| {max} | the maximum health |
| <3 | `❤` |

Some examples:
| Setting | Screenshot |
| --- | --- |
| custom-text: '{name} &c{health} &4<3' | ![health bar example](http://i1329.photobucket.com/albums/w547/filoghost/t_c1_zps6a7d8206.png) |
| custom-text: '{health} &5&lHP' | ![health bar example](http://i1329.photobucket.com/albums/w547/filoghost/t_c3_zpsd68f4fa2.png) |
| custom-text: '{health}/{max}' | ![health bar example](http://i1329.photobucket.com/albums/w547/filoghost/t_c2_zpsc0bd8d3c.png) |
| custom-text: '&6{health}/{max} &f- {name}' | ![health bar example](http://i1329.photobucket.com/albums/w547/filoghost/mobs/t_c4_zpsfe7ef467.png) |

<br/><br/>

# Custom file
Here you can make your custom health bars! There are two similar files: one for players, and one for mobs. You have to set a bar for each stage, you can use color codes and formatting codes. There are some placeholders, because symbols cannot be stored in yaml files: <br/>
<3 = `❤` <br/>
[x] = `█` <br/>
[/] = `▌` <br/>
[*] = `★` <br/>
[p] = `●` <br/>
[+] = `♦` <br/>
[++] = `✦` <br/>

Note: you cannot use placeholders like {name} and {health} here! Use the custom-text instead. <br/>
The files are made of 10 (for mobs) and 20 (for players) lines, each one represent the state of the bar at a certain percentage of health.

**Example (mobs)**:
```YAML
5-percent-bar: '&c5% HP'
10-percent-bar: '&c10% HP'
...
```

**Example (players)**:
```YAML
10-percent:
  prefix: '&c'
  suffix: ' 10% HP'
20-percent:
  prefix: '&c'
  suffix: ' 20% HP'
...
```

Using the color codes as prefix, you'll be able to format the name of a player.