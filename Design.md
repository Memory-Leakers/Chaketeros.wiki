# Page Content

- [Objective](#objective)
   * [Detailed Rules](#detailed-rules)  
- [Player](#player)
   * [Bomb](#bomb)
- [Extra Points](#extra-points)  
- [Environment](#environment)  
- [Power Ups](#power-ups)
   * [Items](#items)
   * [Louies](#louies)
- [Enemies](#enemies)
   * [Minions](#minions)
   * [Boss](#boss)
- [Level](#level)
  * [Stage 1](#stage-1)
  * [Stage 2](#stage-2)
  * [Stage 3](#stage-3)
- [Controller layout](#controller-layout)





------

# Objective

In order to complete the level, the player must destroy the number of [Core mechas](#Environment) indicated on the UI. To do this, the player will have to break through obstacles using his bomb. Once the Core Mechas are destroyed, the player has to go to the [Glass Capsule](#environment) to complete the level.


## Detailed rules

- When the time runs out, the player dies immediately

- Once you have destroyed all the Core mecha and the player has reached the [Glass Capsule](#environment), the enemies will die  (without giving you any points) and the [flowers](#Enviroument) will become [coins](#items), starting the [Extra Points Scenario](#extra-points). 

- When the player’s lives run out, the stage will restart and all the power ups will be lost.

- Once you have passed a stage, even if you play again, Core mecha will no longer appear.

- Everytime a stage is complete a piece of the emblem is placed inside the platform on the center of the Select Stage screen [*Select Stage Screen*](https://github.com/AdriaSeSa/Chaketeros/wiki/Art#stage-select-room)

- If the player dies on the Boss stage it will be returned to the beginning of the fight.

  

------

# Player 
![Bomberman](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Player/Bomberman.png)

- Can move around the map and place bombs.
- The player can catch power-ups (if you have a [kick](#-item)) with the bomb.
- The player has 3 lives.
- Fast moving speed.

## Bomb 
![Bomb](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Player/Bomb.png)

- The bombs explode after 3 seconds.
- If the explosion collides with another bomb, this one also explodes.
- The initial range of the bomb explosion area is of 2 tiles.


------

# Extra Points
The Extra Points scenario is a 15 seconds long part of the level where the player can collect as many [coins](#items) as he can. This scenario appears at the end of every level, except the boss battle. The coins will appear on the location of the [yellow flowers](#environment). If there are none, the Extra Points scenario will not trigger, and the level will be completed. Either if the 15 seconds countdown is over or there are no coins left, the Extra Points scenario will finish.

------

# Environment

|                            Sprite                            | Destructible |                         Description                          |
| :----------------------------------------------------------: | :----------: | :----------------------------------------------------------: |
| ![Core mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Core_Mecha.png)<br />Core mecha |     Yes      | -Destroy all of them to pass the level.<br />-When destroyed it will give 800 points. |
| ![Red flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Red%20Flower.png)<br />Red flower |     Yes      | -Positions are fixed in the level.<br />-When destroyed it will give 100 points. |
| ![Yellow flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Yellow%20Flower.png)<br />Yellow flower |     Yes      | -appears randomly.<br />-exist a probability to return a power up. |
| ![Stone](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Stone.png)<br />Stone |      No      |              -Positions are fixed in the level.              |
| ![Bridge](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Bridge.png)<br />Bridge |      No      | -Bombs can't affect bridges nor can be placed on them.<br />-When someone passes over, either player or enemy, the bridge will deform. |
| ![Glass Capsule](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Glass%20Capsule.png)<br />Glass Capsule |     Yes      | -Obtain the slate fragment to get to the next stage.<br />-Automatically breaks when you destroy all the Core mecha in the level. |







------

# Power-Ups

Can be destroyed by a bomb explosion.

Some power-ups are kept between stages until the player loses or runs out of lives.

## Items

|                            Sprite                            | Destructible |              Description               |
| :----------------------------------------------------------: | :----------: | :------------------------------------: |
| ![Bomb](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Bomba.png)<br />Bomb |     Yes      |     Allows the player to place one more bomb     |
| ![Flame](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Fire.png)<br />Flame |     Yes      | Augments the explosion tiles by 1  |
| ![Kick](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Pie.png)<br />Kick |     Yes      |    Allows the player to kick Bombs     |
| ![Vest](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Ropa.png)<br />Vest |     Yes      | Makes the player invincible to any damage for a short amount of time |
| ![Coins](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Coins.png)<br />Coins |     Yes      |        Gives 500 points       |



## Louies

Louie is a good kangaroo companion for the Bomberman, each one has a different ability and protects the player from one attack.

|                            Sprite                            |                 Hability                  |
| :----------------------------------------------------------: | :---------------------------------------: |
| ![Egg](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Egg.png)<br />Egg |           Randomly gets a Louie            |
| ![Blue](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Louie%20(blue).png)<br />Blue | Can kick a bomb (which can also go over obstacles) |
| ![Green](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Louie%20(green).png)<br />Green |                Can do a sprint                |
| ![Pink](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Louie%20(pink).png)<br />Pink |                Just dances!                 |
| ![Purple](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Louie%20(purple).png)<br />Purple |          Can jump over obstacles          |
| ![Yellow](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Louie%20(yellow).png)<br />Yellow |           Can kick soft blocks            |





------

# Enemies
All the enemies share a similar IA when it comes to random movement.

**Random movement:** Each time an enemy passes through a crossroad, it triggers the possibility of changing direction. When it collides with a wall, it has the possibility of either going backwards or changing directions.

## Minions

|                            Sprite                            | Life | Score | Speed  |                           Special                            |
| :----------------------------------------------------------: | :--: | :---: | :----: | :----------------------------------------------------------: |
| ![Pokapoka](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Pokapoka.png)<br />Pokapoka |  1   |  100  | Medium | -Random movement.<br />-If the player approaches two tiles horizontally, he stays still. |
| ![Snail](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Snail.png)<br />Snail |  1   |  100  |  Slow  |                      -Random movement.                     |
| ![Mouse](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Mouse.png)<br />Mouse |  1   |  200  |  Fast  |                      -Random movement.                       |
| ![Mover](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Core%20Mecha%20Walker(Mover).png)<br />Mover |  1   |  400  | Medium | -Tries to catch the Bomberman with the shortest possible path.<br /> |
| ![Mover & Core Mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Mover%26CoreMechanism%20.png)<br />Mover &<br /> Core Mecha |  1   |  500  | Medium | -Random movement.<br />-When the robot dies, the Core Mecha falls to the ground.<br />-The player gets damaged if it falls in the same tile where the player is. |

## Boss

|                            Sprite                            | Life | Score |       Speed       |                           Special                            |
| :----------------------------------------------------------: | :--: | :---: | :---------------: | :----------------------------------------------------------: |
| ![Saru](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Saru1.png)<br />Saru |  4   |   0   |       Fast        | -Controls Bananacher.<br />-Saru runs away from the player.<br />-The range of player detection is of 2 tiles, if the banana dies, the range becomes 1 tile.<br />-Saru runs away to the opposite direction besides the player, EXCEPT if the player comes from the top, the monkey will take a route towards the player. Top -> Left/Right -> Repeats it 2 tiles/down.<br />-Adds movement speed buffs to Bananacher from time to time. |
| ![Bananacher](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Bananacher1.png)<br />Bananacher |  8   |   0   | Medium (Variable) |           -If the monkey dies, Bananacha also dies           |



------

# Level

## Stage 1

![lv1](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/levels/lv1.png)

**Tile:** 11 x 13

**Enemies:** 2 x ![Pokapoka](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Pokapoka.png); 2 x  ![Mover](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Core%20Mecha%20Walker(Mover).png)

**Environment:** ? x ![Yellow flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Yellow%20Flower.png); 4 x ![Red flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Red%20Flower.png); 26 x![Stone](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Stone.png); 2 x ![Core mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Core_Mecha.png); 1 x ![Glass Capsule](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Glass%20Capsule.png)

**Power-ups:** 2 x ![Bomb](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Bomba.png); 2 x ![Flame](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Fire.png); 1 x ![Egg](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Egg.png)

## Stage 2

![lv2](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/levels/lv2.png)

**Tile:** 11 x 29

**Enemies:** 2 x ![Snail](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Snail.png); 1 x ![Mouse](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Mouse.png); 2 x  ![Mover](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Core%20Mecha%20Walker(Mover).png); 1 x ![Mover & Core Mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Mover%26CoreMechanism%20.png)

**Environment:** ? x ![Yellow flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Yellow%20Flower.png); 1 x ![Red flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Red%20Flower.png); 55 x ![Stone](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Stone.png); 1 x ![Bridge](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Bridge.png); 3 x ![Core mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Core_Mecha.png); 1 x ![Glass Capsule](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Glass%20Capsule.png)

**Power-ups:**  2 x ![Bomb](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Bomba.png); 2 x ![Flame](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Fire.png); 1 x ![Kick](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Pie.png)

## Stage 3

Stage 3 has 2 parts, the second part can be accessed when all Core Mecha are destroyed and the door on the first map opens. The time left is kept but a new spawn point is placed on the second map

![lv3](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/levels/lv3.png)

### <u>Part 1</u>

**Tile:** 11 x 13

**Enemies:** 2 x ![Mouse](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Mouse.png); 2 x  ![Mover](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Core%20Mecha%20Walker(Mover).png)

**Environment:** ? x ![Yellow flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Yellow%20Flower.png); 1 x ![Red flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Red%20Flower.png); 26 x ![Stone](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Stone.png); 2 x ![Core mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Core_Mecha.png);

**Power-ups:** 2 x ![Bomb](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Bomba.png); 2 x ![Flame](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Fire.png); 1 x ![Vest](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Ropa.png)

### <u>Part2</u>

**Tile:** 11 x 13

**Enemies:** 1 x ![Pokapoka](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Pokapoka.png); 1 x ![Snail](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Snail.png); 2 x ![Mouse](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Mouse.png) ;1 x  ![Mover](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Core%20Mecha%20Walker(Mover).png); 1 x ![Mover & Core Mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enemy/Mover%26CoreMechanism%20.png)

**Environment:** ? x ![Yellow flower](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Yellow%20Flower.png); 11 x ![Stone](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Stone.png); 1 x ![Bridge](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Bridge.png), 2 x ![Core mecha](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Core_Mecha.png); 1 x ![Glass Capsule](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/Enviroument/Glass%20Capsule.png);

**Power-ups:** 2 x ![Bomb](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Bomba.png); 2 x ![Flame](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Items/Fire.png); 1 x ![Egg](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/GameDesign/PowerUp/Louies/Egg.png)

------

# Controller layout

* Controller's Pad : for player movement.
* B button: Activates Louie's skill (kangaroo).
* C button: Place a bomb or Select Option.
* Start: Pause Game.

_The A button has no use._


![](https://github.com/AdriaSeSa/Chaketeros/blob/main/Game/MegaBomberman/Assets/Images/WikiImages/controller.jpg)