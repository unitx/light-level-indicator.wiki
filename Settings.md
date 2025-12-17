# In-game settings 
## Normal settings command
The in-game settings can be accessed in-game through a gui by any player who has operator using this command:
```
/lightlevelindicator:settings
``` 
## Normal Settings
### Horizontal scan distance
The horizontal distance that light levels are displayed.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot 2025-12-16 223437.png" width="400" />
&emsp;
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/horizontal_distance_8.png" width="400" />
  <br />
  <span style="display:inline-block; width:350px; text-align:center;">Horizontal distance=16</span>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<span style="display:inline-block; width:350px; text-align:center;">Horizontal distance=8</span>
</p>

### Vertical scan distance
The vertical distance that light levels are displayed.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot 2025-12-16 223437.png" width="400" />
&emsp;
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/vertical_distance4.png" width="400" />
  <br />
  <span style="display:inline-block; width:350px; text-align:center;">Vertical distance=8</span>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<span style="display:inline-block; width:350px; text-align:center;">Vertical distance=4</span>
</p>

### Update interval
The rate that the addon scans for light levels.

### Particle interval
The rate at which particles are refreshed.

### Style
Changes between a particle which faces the camera and a flat particle.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot 2025-12-16 223437.png" width="400" />
&emsp;
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/flat_style.png" width="400" />
  <br />
  <span style="display:inline-block; width:350px; text-align:center;">Style=regular</span>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<span style="display:inline-block; width:350px; text-align:center;">Style=flat</span>
</p>

### scale
A scale multiplayer to change the particle size.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/Screenshot 2025-12-16 223437.png" width="400" />
&emsp;
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/text_scale_2.png" width="400" />
  <br />
  <span style="display:inline-block; width:350px; text-align:center;">Scale=1</span>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<span style="display:inline-block; width:350px; text-align:center;">Scale=2</span>
</p>

### y offset
Moves particle up or down to prevent clipping with blocks.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/y_offset0_1.png" width="400" />
&emsp;
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/y_offset0_5.png" width="400" />
  <br />
  <span style="display:inline-block; width:350px; text-align:center;">Y offset=0.1</span>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<span style="display:inline-block; width:350px; text-align:center;">Y offset=0.5</span>
</p>

### render safe blocks/unsafe blocks/dangerous blocks
Disables rendering of certain particle states/colors.
<p align="center">
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/safe_blocks_off.png" width="350" />
&emsp;
  <img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/unsafe_blocks_off.png" width="350" />
&emsp;
<img src="https://github.com/unitx/addon-media/blob/main/Light%20level%20indicator/danger_blocks_off.png" width="350" />
  <br />
&emsp;&emsp;
  <span style="display:inline-block; width:450px; text-align:center;">Safe blocks=off</span>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<span style="display:inline-block; width:400px; text-align:center;">Unsafe blocks=off</span>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
<span style="display:inline-block; width:450px; text-align:center;">Dangerous blocks=off</span>
</p>

## Advanced settings command
More customizability of the addons settings can be displayed using the `advanced mode` sub-command argument 
```
/lightlevelindicator:settings true
``` 
## Advanced Settings

## Reset settings
To reset the addon to the default settings the second sub-command argument can be added, working with both the regular and advance settings. After run the gui will open with default settings which can be applied by click `submit`. 

```
/lightlevelindicator:settings <advancedMode: boolean> true
``` 

# Pack settings 