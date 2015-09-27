#Game settings definition

##Tags description

* **\<Fullscreen/>** - Determines if the fullscreen mode is enabled.
  * *enabled* [yes/no] [mandatory] - Type "yes" or "no" to enable/disable the fullscreen mode.
* **\<Resolution/>** - Determines the game resolution.
  * *​x* [integer] [mandatory] - Defines the resolution width.
  * *​y* [integer] [mandatory] - Defines the resolution height.
* **\<​ScreenSize/>** - Determines the screen size.
  * *x* [integer] [mandatory] - Screen width.
  * *y* [integer] [mandatory] - Screen height.
* **\<YouLose/>** - Animation displayed when the player lost.
  * **\<sprite/>** [allows multiple] - Single animation frame.
    * *​path* [string] [mandatory] - The image path.
* **\<YouWin/>** - Animation displayed when the player wins.
  * **\<sprite/>** [allows multiple] - Single animation frame.
    * *​path* [string] [mandatory] - The image path.
* **\<Font/>** - Font file used for menu and HUD messages.
  * *red* [integer] [default=0] - Red color value from 0 to 255.
  * *green* [integer] [default=0] - Green color value from 0 to 255.
  * *blue* [integer] [default=0] - Blue color value from 0 to 255.
  * *size* [integer] [default=0] - Font size.
* **\<Chars/>** - Playable characters that the engine will look for.
  * **\<char/>** [allows multiple] - Represents a single playable character.
    * *name* [string] [mandatory]- The characters name, this name has to match with the folder name under chars/.
* **\<Stages/>** - Stages that the engine will look for.
  * **\<stage/>** [allows multiple] - Represent a single stage.
    * *​name* [string] [mandatory] - The stage name, this name has to match with folder name under stages/.