<div style="text-align: center;">
  <figure style="display: inline-block; text-align: center;">
    <img src="https://github.com/unitx/addon-media/tree/main/Light%20level%20indicator/Cover.png" width="150" height="150" />
  </figure>
</div>

Welcome to the Light level indicator addon wiki!

This wiki lists the relevant information about this addon and it's settings, which can be found on the listed pages or below. The change logs can be found here [Change log](https://github.com/unitx/light-level-indacator/wiki/Change-logs).

[Settings](https://github.com/unitx/light-level-indacator/wiki/Settings)

[Installation](https://github.com/unitx/light-level-indacator/wiki/Installation)

# Light level indicator
This addon adds lightlevelindicator toggle command; the command will toggle the light level indicator display displaying information about light levels. The command can be run in survival and be ran by any player. 
```
/lightlevelindicator:toggle
``` 
The lightlevelindicator sub-command can be ran to see information about the sky light levels. Running both commands will display a combined information about the block light level and sky light level.
```
/lightlevelindicator:toggle true
```


### Text displays light levels
  * Text display light level of blocks and of sky (1-15).
  * Block light level displays the total light level of block (artificial light+sky light).
  * Sky light level display sky light of block (sky light).
### Colors displays risk factor of block.
  * ✅ The green color means that a mob cannot spawn on the block. (Block is lit, mobs cannot spawn) 
  * ⚠️ The yellow color means that a mob can only spawn on the block during night. (Block is not lit, mobs can spawn during night)
  * ❌ The red color means that a mob can always spawn on the block. (Block is not lit and there is no natural light, mobs can always spawn) 
### Dimension spawn rules. 
  * Overworld
    * Mobs can always spawn when **light level=0**, color: (red ❌)
    * Mobs can spawn during night when **light level=0** and **sky light level<=7**, color: (yellow ⚠️)
    * Mobs cannot spawn **light light level>0**, color: (green ✅)
  * Nether and End
    * Mobs can always spawn when **light level=0**, color: (red ❌)
    * Mobs cannot spawn **light light level>0**, color: (green ✅)