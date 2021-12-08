# Controllers
## playerController
Tells player what game object it is. Initiates everything that player can do and also what player has: movement, movement speed, creating and giving direction to move bullets when player shoots, Movement controls are defined here, player getting hit by enemy bullets is tracked, player health is tracked here and when player dies special canvas is called.
## enemyController
Defines enemy, enemy health, cooldown between shots and bullets shot by enemy, where they are being shot towards(Player). When enemy gets hit  it is tracked and when health reaches 0 enemy gameobject is destroyed and GetDead from DeadEnemies is called.
# Models
### enemies
Supposed to contain info about diffrent enemy types, right now empty - as of 08/12/21
### Score
Calculates score in background according to killed enemies, tracks current supplies(get more by killing enemies) and when player dies will add remaining supplies to that.
## Scripts