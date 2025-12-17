<p align="center">
    <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Cover.png" width="900" />
<p>

Welcome to the Light level indicator addon wiki. This wiki lists the relevant information about this addon and it's included addon settings. Below the general addon specifications are listed alongside the links to the wiki change-logs, installation, and settings page. 

[Settings](https://github.com/unitx/light-level-indacator/wiki/Settings)

[Installation](https://github.com/unitx/light-level-indacator/wiki/Installation)

[Change logs](https://github.com/unitx/light-level-indacator/wiki/Change-logs)

# Light level indicator
This addon adds lightlevelindicator toggle command; the command will toggle the light level indicator display displaying information about light levels. The command can be run in survival and be ran by any player to enable the light level indicator for themselves. 
```
/lightlevelindicator:toggle
``` 
<p align="center">
    <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot 2025-12-16 223437.png" width="700" />
<p>
The lightlevelindicator sub-command can be ran to see information about the sky light levels. Running both commands will display combined information about the block light level and sky light level.

```
/lightlevelindicator:toggle true
```
<p align="center">
<img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot 2025-12-16 223520.png" width="400" />
<img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot 2025-12-16 223500.png" width="400" />
<p>


### Text displays light levels
  * Text display light level of blocks and of sky (1-15).
  * Block light level displays the total light level of block (artificial light+sky light).
  * Sky light level displays sky light of block (sky light).
### Colors displays risk factor of block.
  * ✅ The green color means that a mob cannot spawn on the block. (Block is lit, mobs cannot spawn) 
  * ⚠️ The yellow color means that a mob can only spawn on the block during night. (Block is not lit, mobs can spawn during night)
  * ❌ The red color means that a mob can always spawn on the block. (Block is not lit and there is no natural light, mobs can always spawn) 
### Dimension spawn rules. 
  * Overworld
    * Mobs can always spawn when **light level=0**, color: (red ❌)
    * Mobs can spawn during night when **light level=0** and **sky light level<=7**, color: (yellow ⚠️)
    * Mobs cannot spawn **light light level>0**, color: (green ✅)
  * Nether
    * Mobs can always spawn when **light level<=11**, color: (red ❌)
    * Mobs cannot spawn **light light level>11**, color: (green ✅)
  * End
    * Mobs can always spawn when **light level=0**, color: (red ❌)
    * Mobs cannot spawn **light light level>0**, color: (green ✅)

# Usage rules
This pack may be used in videos and servers without credit, and modified for personal use. Any links should link directly to the official github, curse forge, or mcpdel. For indirect use/distribution of the pack, as long as you follow the [MIT license](https://github.com/unitx/light-level-indicator/blob/main/LICENSE) you can do whatever you see fit. 