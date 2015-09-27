#Character's patterns definition.

##Tags description

* **\<Type/>** - Group of patterns. For the players, this represent the change of patterns that can be inovoked pressint the 1-9 keys. For the enemies, this represents the change of patterns that are invoked from [[modifiers.xml]].
  * *name* [string] [mandatory] - Type, or group of patterns names. For the players, the names must to be "1", "2", ... "9" so they can be invoked using the 1-9 keys. For the enemies, you can put any name and then call ir from [[modifiers.xml]].
  * **\<Pattern/>** [allow multiple] - A pattern applied to a single bullet. Multiple definition of <Pattern/> are allowed.
    * ​*bullet* [string] [mandatory] - Bullet name defined in [[bullets.xml]].
    * *velocity* [integer] [default = 0] - Initial velocity.
    * *max_velocity* [integer] [default = 9999999] - Maximum velocity.
    * *acceleration* [integer] [default = 0] - Each iteration (depending on a_frequency) this amount is added to the velocity.
    * *a_frequency* [integer] [default = 0] - Frequency in wich the acceleration will take effect.
    * *angle* [integer] [default = 0] - Initial angle.
    * *angle_change* [integer] [default = 0] - Each iteration (depending on ac_frequency and stop_ac_at) this amount is added to the angle.
    * *stop_ac_at* [integer] [default = never] - Stops the angle change at this iteration.
    * *ac_frequency* [integer] [default = 0] - Frequency in wich the angle change frequency will take effect.
    * *animation_velocity* [integer] [default = ] - Frequency that the bullet animation will advance a frame.
    * *offset_x* [integer] [default = 0] - Initial position x of the bullet relative to the character.
    * *offset_y* [integer] [default = 0] - Initial position y of the bullet relative to the character.
    * *startup* [integer] [default = 0] - Amount of iteration that the pattern will wait to initiate.
    * *cooldown* [integer] [default = 0] - Amount of iterations that the bullet will wait to be launched again.
    * *duration* [integer] [default = forever] - After this amount of iterations, the bullet will disapear.
    * *random_angle* [integer] [default = no] - Adds a random angle at startup from 0 to this value.
    * *aim_player* [yes/no] [default = no] - Determines if the bullet will aim the player at startup.
    * *independent_br* [yes/no] [default = 0] - Determines if the bullet rotation is independent to the *angle*.
    * *bullet_rotation* [integer] [default = 0] - Initial bullet rotation.
    * *br_change* [integer] [default = 0] - Each iteration this amount is added to the *bullet_rotation*.
    * **\<Modifier/>** - Modifies the character variables in a given iteration.
      * *at* [integer] [mandatory] - Iteration to modify the values.
      * *VARIABLE_NAME* [integer, string or yes/no] [allowed multiple] - To modify a value of the character just add a attribute like this <variable name>="<new value>" (example: angle="45"). Please notice that not all the variables are modifiable. Take a look at the Non modifiable variables.

##Non modifiable variables
The following variables are not modifiable under **\<Modifier/>**.

* *bullet*
* *startup*
* *cooldown*