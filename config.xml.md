#Game settings definition

##Tags description

* **\<Fullscreen/>** - Determines if the fullscreen mode is enabled.
  * *enabled* - Type "yes" or "no" to enable/disable the fullscreen mode.
* **\<Resolution/>** - Determines the game resolution.
  * *​x* - Defines the resolution width.
  * *​y* - Defines the resolution height.
* **\<​ScreenSize/>** - Determines the screen size.
  * *x* - Screen width.
  * *y* - Screen height.
* **\<YouLose/>** - Animation displayed when the player lost.
  * *sprite* - Single animation frame.
  * *path* - The image's path.
  * **\<YouWin/>** - Animation displayed when the player wins.
  * *sprite* - Single animation frame.
  * *​path* - The image path.
* **\<Font/>** - Font file used for menu and HUD messages.
  * *red* - Red color value from 0 to 255.
  * *green* - Green color value from 0 to 255.
  * *blue* - Blue color value from 0 to 255.
  * *size* - Font size.
* **\<Chars/>** - Playable characters that the engine will look for.
  * *\<char/>* - Represents a single playable character.
  * *name* - The characters name, this name has to match with the folder name under chars/.
* **\<Stages/>** - Stages that the engine will look for.
  * *\<stage/>* - Represent a single stage.
  * *​name* - The stage name, this name has to match with folder name under stages/.