#Menu definition

Menus are desinged to be created and edited using the SVG format so you can use [Inkscape](http://inkscape.org/) as a GUI. Inside Inkscape just pres \<ctrl + shift + x> and you can add, delete and set SVG tags and attributes. However you can edit them whitout Inkscape because SVG works the same way as XML.

#Tags description

Bold represents the **Tags**.

Italic represents the **attributes**.

* **\<svg/>** - Standard that let us know that we're using SVG.
  * **\<g/>** - SVG standard that indicates where are the graphics components.
    * **\<image/> (no type) [allows multiple]** - Image displayed on the menu. Allows sonme effects as fade in or displacement.
      * ​*xlink:href* [string] [mandatory] - Image path, select a relative path so the game can work on multiple PCs.
      * *x* [integer] [default = 0] - Image position x on the screen.
      * *y* [integer] [default = 0] - Image position y on the screen.
      * *width* [integer] [default = 0] - Image width.
      * *height* [integer] [default = 0] - Image height.
      * *displacement_x* [integer] [default = 0]- Each iteration, this value will be added to the position in the x axis of the image.
      * *displacement_y* [integer] [default = 0] - Each iteration, this value will be added to the position in the y axis of the image.
      * *stop_displacement_x_at* [integer] [default = 0] - Stops the displacement_x at this iteration.
      * *stop_displacement_y_at* [integer] [default = 0] - Stops the displacement_y at this iteration.
      * *fade_in_initial* [integer] [default = no fade in] - Initial transparency value from 0 to 255.
      * *fade_in_speed* [integer] [default = 0] - Each iteration, this value will be added to the tranparency of the image.
    * **\<image/> (type="button")** - Button that send us to another menu.
      * ​*xlink:href* [string] [mandatory] - Button image path, select a relative path so the game can work on multiple PCs.
      * *action* [string] [default = none] - Action that will be executed when pressed. For now the only action available is "load" to load another menu.
      * *load_menu* [string] [default = none] - Menu to load path, select a relative path so the game can work on multiple PCs.
      * *x* [string] [default = 0] - Button position x on the screen.
      * *y* [string] [default = 0] - Button position y on the screen.
      * *width* [string] [default = 0] - Image's width.
      * *height* [string] [default = 0] - Image's height.
      * *text_x* [string] [default = x] - Text position x displayed in the menu, this is relative to the button position.
      * *text_y* [string] [default = y] - Text position y displayed in the menu, this is relative to the button position.
      * *text* [string] [default = none] - Text string displayed.
      * *image_selected* [string] [default = xlink:href] - Image displayed when the button is selected.
      * *text_x_selected* [string] [default = text_x] - Text position x when the button is selected, this is relative to the button position.
      * *text_y_selected* [string] [default = text_y] - Text position y when the button is selected, this is relative to the button position.
      * *text_selected* [string] [default = text] - Text displayed when the button is selected.
    * **\<rect/> (type="char_select")** - Character selector.
      * *x* [integer] [default = 0] - Character selector position x on the screen.
      * *y* [integer] [default = 0] - Character selector position y on the screen.
      * *size_x* [integer] [default = 3] - Amounts of columns of selectable characters.
      * *size_y* [integer] [default = 3] - Amounts of rows of selectable characters.
      * *box_size_x* [integer] [default = 100] - Box width.
      * *box_size_y* [integer] [default = 100] - Box height.
      * *box_separation_x* [integer] [default = 0] - Amounts of pixels that separate each box in the x axis.
      * *box_separation_y* [integer] [default = 0] - Amounts of pixels that separate each box in the y axis.
      * *chars_player1* [integer] [default = 1] - Amount of selectable characters for player 1.
      * *chars_player2* [integer] [default = 1] - Amount of selectable character for player 2.
      * *preview_player1_x* [integer] [default = 0] - Player 1 preview position x on the screen.
      * *preview_player1_y* [integer] [default = 0] - Player 1 preview position y on the screen.
      * *preview_player2_x* [integer] [default = 0] - Player 2 preview position x on the screen.
      * *preview_player2_y* [integer] [default = 0] - Player 2 preview position y on the screen.
      * *player_1_cursor_x* [integer] [default = 0] - Player 1 cursor's initial position x.
      * *player_1_cursor_y* [integer] [default = 0] - Player 1 cursor's initial position y.
      * *player_2_cursor_x* [integer] [default = 0] - Player 2 cursor's initial position x.
      * *player_2_cursor_y* [integer] [default = 0] - Player 2 cursor's initial position y.
    * **\<​rect/> (type="stage_select")** - Stage selector.
      * *x* [integer] [default = 0] - Stage selector position x on the screen.
      * *y* [integer] [default = 0] - Stage selector position y on the screen.
      * *arrow_left_x* [integer] [default = x] - Left arrow position x, relative to the stage select position.
      * *arrow_left_y* [integer] [default = y] - Left arrow position y, relative to the stage select position.
      * *path_left* [string] [default = none] - Left arrow image path.
      * *path_left_selected*  [string] [default = path_left] - Left arrow image path on selected.
      * *arrow_right_x* [integer] [default = x] - Right arrow position x, relative to the stage select position.
      * *arrow_right_y* [integer] [default = y] - Right arrow position y, relative to the stage select position.
      * *path_right* [string] [default = none] - Right arrow image path.
      * *path_right_selected* [string] [default = path_right] - Left arrow image path on selected.
      * *arrow_left_x_selected* [integer] [default = x] - Left arrow position x on selected, relative to the stage select position.
      * *arrow_left_y_selected* [integer] [default = y] - Left arrow position y on selected, relative to the stage select position.
      * *arrow_right_x_selected* [integer] [default = x] - Right arrow position x on selected, relative to the stage select position.
      * *arrow_right_y_selected* [integer] [default = y] - Right arrow position y on selected, relative to the stage select position.
    * **\<text/>** [allows multiple] - Text displayed in the menu
      * *x* [integer] [default = 0] - Text position in the screen's x axsis.
      * *y* [integer] [default = 0] - Text position in the screen's y axsis.
      * **\<tspan/>** [string] [default = none] - The \<tspan/> text (not the attributes, the text) represents the text displayed.