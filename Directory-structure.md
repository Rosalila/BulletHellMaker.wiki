Here you will find the all the folder and files you can edit or create to make a game. Click on the image to expand it and see all the directory structure of the engine.

/
-

Root directory of the game.
* STG - The binary (STG.exe in windows) double click this to run the game. 
* config.xml - Definition of game settings.
* log - Log of the last game run, you can find here the errors in the XML. If you want to report a bug please send this file right after the game crashed. 

chars/
------

Under this directory you can create as playable characters as you want separated by folders. Always remember to add the new characters to config.xml with the same name as the folder so the engine recognizes it. 
* sounds/ - You can place all the character's sound effects here. 
* sprites/ - You can place all the character's sprites here. 
* bullets.xml - Definition of the character's bullets.
* main.xml - Definition of characters specific attributes such as the hitboxes, velocity and sprites.
* patterns.xml - Definition of the bullet's patterns. 
* preview.png - Preview of the player on the character select menu
* thumbnail.png - Thumbnail of the player on the character select menu. 
* life_bar.png - Life bar container. 

stages/
-------



