#Character's patterns definition.

##Tags description

* **\<Type/>** - Group of patterns. For the players, this represent the change of patterns that can be inovoked pressint the 1-9 keys. For the enemies, this represents the change of patterns that are invoked from [[modifiers.xml]].
  * *name* [string] [mandatory] - Type, or group of patterns names. For the players, the names must to be "1", "2", ... "9" so they can be invoked using the 1-9 keys. For the enemies, you can put any name and then call ir from [[modifiers.xml]].
  * **\<Pattern/>** [allow multiple] - A pattern applied to a single bullet. Multiple definition of <Pattern/> are allowed.
    * ​*bullet* [string] [mandatory] - Bullet name defined in [[bullets.xml]].
    * *velocity* [integer] [default = 0] - Initial velocity.
    * *max_velocity* [integer] [default = 9999999] - Maximum velocity.
    * *acceleration* [integer] [default = 0] - Each frame (depending on a_frequency) this amount is added to the velocity.
    * *a_frequency* [integer] [default = 0] - Frequency in wich the acceleration will take effect.
    * *angle* [integer] [default = 0] - Initial angle.
    * *angle_change* [integer] [default = 0] - Each frame (depending on ac_frequency and stop_ac_at) this amount is added to the angle.
    * *stop_ac_at* [integer] [default = never] - Stops the angle change at this frame.
    * *ac_frequency* [integer] [default = 0] - Frequency in wich the angle change frequency will take effect.
    * *animation_velocity* [integer] [default = ] - Frequency that the bullet animation will advance a frame.
    * *offset_x* [integer] [default = 0] - Initial position x of the bullet relative to the character.
    * *offset_y* [integer] [default = 0] - Initial position y of the bullet relative to the character.
    * *startup* [integer] [default = 0] - Amount of frame that the pattern will wait to initiate.
    * *cooldown* [integer] [default = 0] - Amount of frame that the bullet will wait to be launched again.
    * *duration* [integer] [default = forever] - After this amount of frame, the bullet will disapear.
    * *random_angle* [integer] [default = no] - Adds a random angle at startup from 0 to this value.
    * *aim_player* [yes/no] [default = no] - Determines if the bullet will aim the player at startup.
    * *independent_br* [yes/no] [default = 0] - Determines if the bullet rotation is independent to the *angle*.
    * *bullet_rotation* [integer] [default = 0] - Initial bullet rotation.
    * *br_change* [integer] [default = 0] - Each frame this amount is added to the *bullet_rotation*.
    * *undestructable* [yes/no] [default = no] - The pattern won't be destroyed on hit.
    * *collides_bullets* [yes/no] [default = no] - The pattern collides and destroys opponents bullets.
    * *collides_opponent* [yes/no] [default = yes] - The pattern collides and hits the opponent.
    * **\<Modifier/>** - Modifies the character variables in a given frame.
      * *at* [integer] [mandatory] - Frame where the values are going to be modified.
      * *VARIABLE_NAME* [integer, string or yes/no] [allowed multiple] - To modify a value of the character just add a attribute like this <variable name>="<new value>" (example: angle="45"). Please notice that not all the variables are modifiable. Take a look at the Non modifiable variables.
  * **\<Repeat/>** [allow multiple] - Add multiple patterns with few code lines.
    * *amount* [integer] [mandatory] - Amount of times that the pattern will be reproduced.
    * *VARIABLE_NAME* [integer, string or yes/no] [allowed multiple] - Reproduced pattern's attributes that will be modified. To do so write the attribute's name and value like this <variable name>="<value>" (example: angle="45"). Each repetition the value defied will be added to the pattern reproduced. Only integer attributes can be changed.
    * **\<Pattern/>** [allow multiple] - Base pattern that will be reproduced. This is same tag previously defined.

##Non modifiable variables
The following variables are not modifiable under **\<Modifier/>**.

* *bullet*
* *startup*
* *cooldown*