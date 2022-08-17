There are three different types of health bars: after a player's name over his head, under the name, over mobs' heads.

# Health before and after the name

## After the name
### Bar mode
There are 6 styles for the players' health bars: you can set in the config a number between 1 and 6. Remember to set this in the config.yml:

```YAML
player-bars:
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
The health is displayed under the player's name. The text you set in config.yml will be after the health value and can't be unique per player (cannot be changed due to minecraft limitations). You can use formatting codes (&4, &l, &n, &k...) and a placeholder `<3` that will be replaced by a heart symbol (❤). Remember to set this in the config:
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
