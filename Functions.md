Main page Tower Functions

onload happens when game is loaded and adds events listers for keys being pressed and mouse click
onlaod also sets up canvas

# towergame.js
Mainloop calls every function every based on framerate and calls other function

## playermsg()
 sends messages to the player
## drawTrack();
 draws the entire track
## drawCircles(); 
calls circle array and ddraws each one also makes them move
## drawScore();
 draws score and tiem and round
## createCircles(); 
creats elvels
## drawTowers();  
 drwas all of the twers by calling the drawtwoer functi0on from Towers.js
## runTowers();
 these make towers get drawn and creat projetiles

# Towers.js
## draw()
this funciton draws towers and checks if they need changed and applies upgrades
# Cicles.js
## draw() 
draws each circle
## FOllowtrack()
mkaes each circle follow the track that is active until they reach end where it will delete them and change lifes
# Projectiles.js
## draw()
draws the projectiles
## move()
 moves projectile based of gradient and speed. 
## moveTest(n)
this is for predicting whewree the circles are going to go and does not acutaly move projectile n variable is how far it is predecting
## waterBounce()
 this makes water projectiles bounce and retarget based of water variables and upgrades on firbwatergirl tower
## newAngle() 
this finds that angle that the projectile will travel is called in waterbounce and runtower when creating ne projectiles
## hitCHeck() 
this is for when a projectile gets hit or deleted and it checks if that was the intdetd target of the projctile and if not will find the projectile that was inteded/targeted and change the variable('hit') whcih stroes how many projectiles are targeting hit so towers will target it more
## deleteProjcetile()
 This is called when projectile runs out of peirce and gets rid of projectile. If varibales has grenade effect will explosde
AnimateExplosion()drawing an animation for explosion so player can see range and know what is going on











