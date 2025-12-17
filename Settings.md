# In-game settings 

<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot%202025-12-16%20223437.png" width="700"><br>
</p>

## Settings command
The in-game settings can be accessed in-game through a gui by any player who has operator using this command:
```
/lightlevelindicator:settings
``` 
## Normal Settings
### Horizontal scan distance
The horizontal distance that light levels are displayed.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/horizontal_distance_8.png" width="700"><br>
  Horizontal distance=8
</p>










### Vertical scan distance
The vertical distance that light levels are displayed.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/vertical_distance4.png" width="700"><br>
  Vertical distance=4
</p>

### Update interval
The rate that the addon scans for light levels.

### Particle interval
The rate at which particles are spawned.

### Style
Changes between a particle which faces the camera and a flat particle.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/flat_style.png" width="700"><br>
  Style=flat
</p>

### scale
A scale multiplayer to change the particle size.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/text_scale_2.png" width="700"><br>
  Scale=2
</p>

### y offset
Moves particle up or down to prevent clipping with blocks.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/y_offset0_5.png" width="700"><br>
  Y offset=0.5
</p>

### render safe blocks/unsafe blocks/dangerous blocks
Disables rendering of certain particle states/colors.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/safe_blocks_off.png" width="400"><br>
  Safe spots=off
</p>
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/unsafe_blocks_off.png" width="400"><br>
  Unsafe spots=off
</p>
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/danger_blocks_off.png" width="400"><br>
  Dangerous spots=off
</p>

## Advanced settings command
More customizability of the addons settings can be displayed using the `advanced mode` sub-command argument 
```
/lightlevelindicator:settings true
``` 
## Advanced Settings
### Emitter Calculations
Due to limitations in addons determining if a block can be spawned on, requires a special calculations, however these calculations are very cpu demanding. These calculations only run in the over-world when there is sky light, but can be turned off.

### Emitter Extended Length
Emitter calculations require an huge area ~32 blocks, as such the emitter scan range can be shrunk to reduce the processing load.

### Particle lifetime
Determines how long each particle last in the world.

### Emitter update interval
The rate at which the resource intensive emitter scans are complete. 

### Dangerous, unsafe, and safe text colors
This changes the colors of the text which displays the light data, and can be changed to any rgb value. 
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/colors.png" width="700"><br>
</p>

## Reset settings
To reset the addon to the default settings the second sub-command argument can be added, working with both the regular and advance settings. After run the gui will open with default settings which can be applied by click `submit`. 

```
/lightlevelindicator:settings <advancedSettings: boolean> true
``` 

# .js file settings 
For even more advanced players inside of the addon folder if you navigate to `scripts/settings.js` this folder contains a few extra options for editing.

### defaultSettings 
These are the default settings that the addon uses all of which can be changed in-game with the gui.

### lightEmittingBlocks
This list all lighting blocks in-game and their light levels.

### transparentBlocks
These are the blocks which the game treats as transparent, and as such will not be considered for light calculations. 