#Character's main attributes definition

##Tags description

* **\<LifeBar/>** - Character's life or health bar and the PNG image that contains the bar.
  * *x* [integer] [default = 0] - Life bar position x.
  * *y* [integer] [default = 0] - Life bar position y.
  * *color_r* [integer] [default = 0] - Red color value from 0 to 255.
  * ​*color_g* [integer] [default = 0] - Green color value from 0 to 255.
  * *color_b* [integer] [default = 0] - Blue color value from 0 to 255.
  * ​*color_a* [integer] [default = 0] - Alpha color value from 0 to 255.
  * *rect_offset_x* [integer] [default = 0] - Rectangle's x position relative to the image.
  * *rect_offset_y* [integer] [default = 0] - Rectangle's y position relative to the image.
  * *rect_width* [integer] [default = 0] - Rectagle bar width when is full.
  * *rect_height* [integer] [default = 0] - Rectangle bar height.
* **\<Attributes/>** - Main attributes of the character.
  * ​*velocity* [integer] [default = 5] - Amounts of pixels the character moves in each iteration.
  * *animation_velocity* [integer] [default = 5] - Amounts of 
  * *hp* [integer] [default = 100] - Character hit points.
  * *initial_x* [integer] [default = 100] - Position x of the character at the beginning of the stage.
  * *initial_y* [integer] [default = 100] - Position y of the character at the beginning of the stage.
* **\<Shield/>** - Passive ability: Proration shield.
  * ​*max_shield* [integer] [default = 0] - The shield value set on hit.
  * ​*shield_fade* [integer] [default = 0] - The shield's decreasing value per frame.
  * ​*proration* [integer] [default = 100] - Percentage of that will be taken on hit. This percentange of damage stacks with the percentage of the shield active. This will only be aplied if the shield is activated.
* **\<Parry/>** - Press the shoot button to parry the enemy bullets.
  * ​*duration* [integer] [default = 0] - The parry window in term of frames.
* **\<Charge/>** - Throw a bomb when charged.
  * ​*max_charge* [integer] [default = 0] - The the charge value when it'ready to throw the bomb.
  * ​*charge_velocity* [integer] [default = 0] - The shield's increasing value per frame.
  * ​*x* [integer] [default = 0] - The shield's offset position x.
  * ​*y* [integer] [default = 0] - The shield's offset position y.
  * ​*sprite* [string] [default = none] - Shield's image path.
* **\<Sprites/>** - Character's animations depending on the state.
  * *orientation* [string] [mandatory] - The state of the character. ("idle", "up","down","left", "right", "destroyed for the player) ("idle", "destroyed" for the enemy).
  * *sound* [string] [default = no sound] - The sound played at the beginning of the state change. This sound is not looped.
    * ​**\<Sprite/>** - Single character's animation frame.
      * ​*path* [string] [mandatory] - Image file path.

* **\<FlatShadow/>** - Flat Shadow with alpha channel gradient.
  * **\<CaseRight/>** - List of points when the sprite is in the right side of the light source.
      * **\<Point/>** [allows multiple] - List of points that adjust the shadow to the sprite.
        * *x* [integer] [mandatory] - X position.
        * *x* [integer] [mandatory] - Y position.
        * **\<Inbetween/>** - List of points when the sprite is in the right side of the light source.
          * **\<Point/>** [allows multiple] - Aditional points to adjust complex sprites.
            * *x* [integer] [mandatory] - X position.
            * *x* [integer] [mandatory] - Y position.
  * **\<CaseLeft/>** - List of points when the sprite is in the left side of the light source.
      * **\<Point/>** [allows multiple] - List of points that adjust the shadow to the sprite.
        * *x* [integer] [mandatory] - X position.
        * *x* [integer] [mandatory] - Y position.
        * **\<Inbetween/>** - List of points when the sprite is in the right side of the light source.
          * **\<Point/>** [allows multiple] - Aditional points to adjust complex sprites.
            * *x* [integer] [mandatory] - X position.
            * *x* [integer] [mandatory] - Y position.
  * **\<CaseTop/>** - List of points when the sprite is below the light source.
      * **\<Point/>** [allows multiple] - List of points that adjust the shadow to the sprite.
        * *x* [integer] [mandatory] - X position.
        * *x* [integer] [mandatory] - Y position.
        * **\<Inbetween/>** - List of points when the sprite is in the right side of the light source.
          * **\<Point/>** [allows multiple] - Aditional points to adjust complex sprites.
            * *x* [integer] [mandatory] - X position.
            * *x* [integer] [mandatory] - Y position.