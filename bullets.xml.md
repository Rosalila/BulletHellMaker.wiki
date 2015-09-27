#Character's bullets definition

##Tags and attributes description

Bold represents the **Tags**.

Italic represents the **attributes**.
* **\<Bullet/>** [allows multiple] - Single bullet definition.
  * **name** [string] [mandatory] - Bullet's name will be used in the patterns.xml file.
  * **sound** [string] [default = no sound] - Sound file (OGG) that will be played each time the bulet is launched if is not already playing.
  * **sound_hit** [string] [default = no sound] - Sound file (OGG) that will be played when the bullet collides.
  * **damage** [integer] [default = 0] - Damage dealt by the bullet.
    * **\<Hitbox/>** [allows multiple] - Bullet's single hitbox, multiple \<Hitbox/> tags are allowed.
      * **x** [integer] [default = 0] - Hitbox x position relative to the character.
      * **y** [integer] [default = 0] - Hitbox y position relative to the character.
      * **width** [integer] [mandatory] - Hitbox width.
      * **height** [integer] [mandatory] - Hitbox height.
      * **angle** [integer] [default = 0] - Hitbox rotation by its own center.
    * **\<Sprite/>** [allows multiple] - Bullet's single animation frame.
      * **​path** [string] [mandatory] - Image file path.
      * **\<OnHit/>** - Animation triggered before disapear.
        * **\<Sprite/>** [allows multiple] - Single animation frame displayed before disapear.
          * **​path** [string] [mandatory] - Image file path.