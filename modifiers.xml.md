#Changes of the enemy trough time (iterations)

##Tags description

* **<Modifier/>** [allows multiple] - Represents a modification to the enemy attributes in a given iteration.
  * **at** [integer] [mandatory] - [[Glossary#Iteration|Iteration]] at which the modification will be done.
  * **velocity** [integer] [default = do nothing] - Character's velocity.
  * **angle** [integer] [default = do nothing] - Character's angle.
  * **pattern_type** [string] [default = do nothing] - Pattern type name defined in [[patterns.xml]].
  * **angle_change** [integer] [default = do nothing] - Angle change in each iteration.
  * **iterator** [integer] [default = do nothing] - Current iteration number.
  * **repeat** [integer] [default = do nothing] - Amount of times that this modifier will be repeated.
  * **repeat_frequency** [integer] [default = 1] - The distance between each repetition.