[[File:Bullets_xml.png|thumb|bullets.xml mind map description.]] 
<span style="line-height:20px;">Character's bullets definition.</span>

##Tags description

Bold represents the **Tags**.

Italic represents the **attributes**.
* **\<Bullet/>** [allows multiple] - Single bullet definition.
  * **name** [string] - Bullet's name will be used in the patterns.xml file.
  * **sound** [string] - Sound file (OGG) that will be played each time the bulet is launched if is not already playing.
  * **sound_hit** [string] - Sound file (OGG) that will be played when the bullet collides.
  * **damage** [integer] - Damage deald by the bullet.
    * **\<Hitbox/>** - Bullet's single hitbox, multiple \<Hitbox/> tags are allowed.
      * **x** - Hitbox x position relative to the character.
      * **y** - Hitbox y position relative to the character.
      * **width** - Hitbox width.
      * **height** - Hitbox height.
      * **angle** - Hitbox rotation by its own center.
    * **\<Sprite/>** - Bullet's single animation frame.
      * **​path** - Image file path.
      * **\<OnHit/>** - Animation triggered before disapear.
        * **\<Sprite/>** - Single animation frame displayed before disapear.
          * **​path** - Image file path.

##Cookbook

You can find quick XML recipes examples in the [[Cookbook#Player_and_enemy_bullets|Cookbook]].