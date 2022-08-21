# Controllers(Folder)
## playerController
Tells player what game object it is. Initiates everything that player can do and also what player has: movement, movement speed, creating and giving direction to move bullets when player shoots, Movement controls are defined here, player getting hit by enemy bullets is tracked, player health is tracked here and when player dies special canvas is called.
### Dependences
* HealthBarHandler health
* PlayerBullet deals with bullets
## enemyController
Defines enemy, enemy health, cooldown between shots and bullets shot by enemy, where they are being shot towards(Player). When enemy gets hit  it is tracked and when health reaches 0 enemy gameobject is destroyed and GetDead from DeadEnemies is called.
Gives enemies random movement point every 4 seconds.
### Dependences
* Unity
* EnemyBullet
## SpawningController
Sets spawn points for enemies and disasters.
### Dependences
* Unity
* Spawner in Mainscene
# Models(Folder)
## enemies
Supposed to contain info about diffrent enemy types, right now empty - as of 08/12/21
## Score
Calculates score in background according to killed enemies, tracks current supplies(get more by killing enemies) and when player dies will add remaining supplies to that.
Depends on DeadEnemies
## Player
Sets some base values for player like health, shield and is responsible for keeping eye on supplies and xp
## Scripts(Folder)
### HealthBarHandler
Deals with showing health bar, making health bar smaller when health is lost and is basis for health in playerController
### DeadEnemies
When enemy is killed GetDead is called(in enemyController) and EnemiesKilled count is increased.
### enemyBehavoiur
At this moment nothing. Supposed to deal with diffrent enemy types different behaviours.
#### Requires to function
enemyController
### EnemyBullet
Deals with enemy bullet movement, direction where it moves and making bullet invisible when it hits player or is out of view screen.
### PlayerBullet
Deals with player bullet movement, direction where it moves and making bullet invisible when it hits player or is out of view screen.
### GameOver
Displays game over screen with score after players health reaches 0.
Restarts level after player has died and clicked start again.
### rotate
Deals with general rotation. right now not working
### LVLUp
Reponsible for keeping track of current number of skillpoints and upgrade level of damage, speed, health, shield.
### MenuManager
Responsible for changing of the menus when other requirements for that are met.
### Menu
Just a mandatory list of all the menus.
### Upgrades
Responsible for opening opening upgrade menu and it's functionality.
#### Dependencies
* MenuManager
### HUD
Responsible for displaying health on screen