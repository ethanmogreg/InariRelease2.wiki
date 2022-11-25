# Overview

Inari is a 2D hack-and-slash platformer created as a capstone project by students at Columbia College Chicago. The repo can be found [here.](https://github.com/karenspriggs/INARI) The game is also playable on [Itch](https://bentocat.itch.io/inari). My role for the project is game design and programming, and this release I worked on adding the player leveling system, inventory and making changes to the player's physics.

## Player Inventory

[![Video][1]][2]

[1]:https://user-images.githubusercontent.com/72125709/203905657-8dab9b20-6ab6-45e1-bf94-a332b547bffe.png

[2]:https://user-images.githubusercontent.com/72125709/203905429-f3335670-1ff0-4e04-a12b-650718960068.mp4

We intend to have shops in the game that the player can use to buy items, but before that the player needs an inventory to actually store items in the first place. In the video there's rice balls placed on the ground just to show how the inventory works. The player can now store food items for when they need to heal instead of hoping to come across some in the level, which doesn't work as well since if they're already full health, they're useless to the player. Here's a look at the main method in the PlayerInventory script, though there's multiple other scripts to have it working:

![image](https://user-images.githubusercontent.com/72125709/203908373-fbcb9341-ded8-4503-8d6e-b2bd67357379.png)

Currently the implementation is rather clunky since they have to navigate to their inventory menu to use the item, which takes the player out of the game whenever they need to heal. To fix this, my next step will be having it so they can select an item to a quick slot which can be seen in the game view, and they can use the item when they need with the press of a button without having to navigate to the inventory screen.
## Player Leveling System

[![Video][3]][4]

[3]:https://user-images.githubusercontent.com/72125709/203908250-f4d922db-bbbd-433c-a72c-edf2c327e01b.png

[4]:https://user-images.githubusercontent.com/72125709/203907990-70072948-88ff-4431-b313-2ae65fa6a2d2.mp4