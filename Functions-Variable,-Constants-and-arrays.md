window.onload:

Defines canvas and important variables for game setup.

mainloop:

Runs 50 times a second, majority of functions will run through here.

gameSetup:

Sets start positions and game variables that are necessary for the game to run smoothly.

loadImages:

Stores all the images required for the game into an array which can be called upon later as a variable for simplicity.

drawMenu:

Displays the menu screen and related boxes for selection, also includes the hover feature for user consideration.

buttons:

Checks for each of the buttons if the user has clicked on it and then runs the name function.

nameRecorder:

This function is responsible for the user inputting their name by checking all the keyCodes including backspace and numbers and has been tested for unexpected entries.

healtBar:

Displays the player's current health on the canvas, allowing for clear system feedback.

nextLevel:

Is the function for progressing the game, will activate once the conditions for clearing a level are met.

mouseAction:

Returns the position of the mouse.

keyPressed(evt):

Detects when a key has been pressed and if the key codes are related to the actions for the game it will change the corresponding variable.

keyReleased(evt):

Detects when a key has been released and if the key codes are related to the actions for the game it will change the corresponding variable.

drawImage:

Setup function for drawing an image onto the canvas

drawLine:

Setup function for drawing a line object onto the canvas, a bit more complex than the image.

drawTriangle:

Setup function for drawing a triangle shape onto the canvas.

drawSquare:

Setup function for drawing a square object onto the canvas.

drawText:

Setup function for drawing text onto the canvas.

Enemies file
Knight:
constructor(x, y, w, h, c, xSpeed, ySpeed)

Stores the variables for defining the knight class

drawRect:

Sets up the variables to draw the knight

movement:

Has the limits of where the enemy can move to on the canvas but its AI movement path is decided randomly into three different functions.

randomLocation:

Chooses a random coordinate on the canvas and stores it into an array, then the knight will move towards that coordinate and wait for further instructions.

attackPlayer:

This function will make the enemy simply move in the shortest path to the player and attack them.

decoy:

The knights will move to the top and bottom of the screen, then moves across on the x-axis until parallel to the player, then runs the attackPlayer function.

xDistance:

Calculates the horizontal distance between the knight and player.

yDistance:

Calculates the vertical distance between the knight and player.

attack:

Checks if the player is inside the range of a certain zone which is called the attack range and then will 'attack' the player every 1.5 seconds if inside the attack range.

Archer:
constructor(x, y, w, h, c, xSpeed, ySpeed, maxArrows)

Stores the variables for defining the archer class.

drawRect:

Sets up the variables to draw the archer.

movement:

Movement for the archer, will move to the back of the canvas and shoot from range, changing y position every so often.

checkPast:

Checks if any tanks or knights are in the level and will wait for them to move out first, following in afterwards acting as the rear support.

shooting:

If the conditions are met and the cooldown is ready then the archer will push a projectile.

Tanks:
constructor(x, y, w, h, c, xSpeed, ySpeed)

Stores the variables for defining the tank class.

drawRect:

Sets up the variables to draw the tank.

movement:

Movement for tank, including the limits and pathing.

attackPlayer:

Will target the player and attack them if in range.

Mage:
constructor(x, y, w, h, c, xSpeed, ySpeed, maxProjectiles, maxInitialPs)

Stores the variables for defining the mage class.

drawRect:

Sets up the variables to draw the mage.

distance:

Calculates the distance in between player and mage.

movement:

Movement for the mage, if the distance between player and mage is less than 600 then it will move towards the player until it is in range.

shooting:

The mage will shoot an initial 'targeter' circle and then after a delay will spawn the actual projectile if the conditions are right.

Player file
Player:
constructor(x, y, w, h, c, xSpeed, ySpeed, maxArrows)

Stores the variables for defining the player class.

drawRect:

Sets up the variables to draw the player.

movement:

Movement for the player, for each the corresponding key presses the player will move in the direction of the input.

depth:

Shrinks and grows the player's height if moving along the canvas y-axis in order to create a 'depth' feel to the game.

attackRange:

Determines the range between the enemy and player and will return true if inside it.

attacking:

Runs through a for loop to determine which enemy is inside attackRange and then executes the attack, damaging the enemy.

shooting:

Function for pushing a projectile for player.

gameOver:

If the player's health is equal to zero then it will run the gameOver function, stopping the game and displaying the loss screen.

Projectile file
PlayerProjectile:
constructor(x, y, w, h, c, xSpeed, direction)

Stores the variables for defining the player class.

drawRect:

Sets up the variables to draw the player's projectile.

movement:

sets movement across canvas based on the player's direction (ie left or right).

outOfBounds:

returns true if the projectiles array has gone outside the canvas.

hitItem:

Checks if has hit item collision.

hitKnight, hitArcher, hitTank, hitMage:

Determines if that item is one of the enemies.

knightCollision, archerCollision, mageCollision, tankCollision:

Runs through the array of the enemy and finds which one it hit, minusing its health and if less than zero deleting it.

archerProjectile
constructor(x, y, w, h, c, xSpeed)

Stores the variables for defining the archer's projectile.

drawRect:

Sets up the variables to draw the archer's projectile.

movement:

sets movement across canvas based on the archer's direction (ie left or right).

outOfBounds:

returns true if the projectiles array has gone outside the canvas.

hitItem:

Checks if has hit item collision.

hitPlayer:

returns if the projectile has hit the player.

playerCollision

Takes off player's health from the hitPlayer function and will run the gameOver function if health is equal to zero.

mageInitial
constructor(x, y, r, c)

Stores the variables for defining the mage's inital projectile.

drawRect:

Sets up the variables to draw the mage's inital projectile.

mageProjectile
constructor(x, y, r, c)

Stores the variables for defining the mage's projectile.

hitItem:

Checks if has hit item collision.

hitPlayer:

returns if the projectile has hit the player.

playerCollision

Takes off player's health from the hitPlayer function and will run the gameOver function if health is equal to zero.

Level file
KnightPush:

function to push the knights into the level array.

archerPush:

function to push the archers into the level array.

tankPush:

function to push the tanks into the level array.

magePush:

function to push the mages into the level array.

Variables
var mouseX;
var mouseY;
var mouseDown = false;

var yWall;

var arrowCount;
var maxArcherArrows;
var maxPerArcher;

var maxArchers;
var maxKnights;
var maxTanks;
var maxMages;

var levelArcherCount;
var levelKnightCount;
var levelTankCount;
var levelMageCount;
var kRandomActionSelect;
var aRandomActionSelect;
var gameState = 'mainMenu';
var name = '';
var difficulty = '';
var difficultyPercentage;
var maxHealth;
var runOnce = true;

//movement

//player 1

var aKeyPressed = false;
var dKeyPressed = false;
var wKeyPressed = false;
var sKeyPressed = false;
var spacePressed = false;
var qKeyPressed = false;
var xKeyPressed = false;
var gravity;
var jumpForce;
var jumping = false;
var levelCounter;
var currentLevels;

//player 1
var pXpos;
var pYpos;
var pXspeed;
var pYspeed;

var player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'blue', pXspeed, pYspeed);

Constants
const A_KEY;
const D_KEY;
const W_KEY;
const S_KEY;
const SPACE_KEY;
const Q_KEY;
const X_KEY;
const P_SIZE;

Arrays
var knights = [];
var archers = [];
var tanks = [];
var mages = [];

//projectiles
var playerArrows = [];
var archerArrows = [];
var mageInitialPs = [];
var mageProjectiles = [];

imgs = [];
var randomLocation = [];
var levels = [];