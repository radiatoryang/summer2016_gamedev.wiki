In this lab, make a simple zombie survival game...
- use WASD to move and Mouse to look and aim
- click to shoot bullets and kill zombies
- zombies move toward the player slowly, touching a zombie kills you
- don't do graphics, just prototype everything with colored circles and squares

***
### 1. Code, implement, and test: a simple Player Controller: use WASD to move around, and use Mouse to look around (it looks at your cursor)
- the player should be a gray square sprite, with a small black sprite parented to the "front" side of square (the top side of the square) so we know which way it's facing
- we've coded movement before... see PlayerController.cs https://github.com/radiatoryang/summer2016_gamedev/tree/master/week03/Assets/scripts (and remember, you will need to change the "Gravity" and "Sensitivity" values in the Input Manager https://docs.unity3d.com/Manual/class-InputManager.html as well as configure the rigidbody with Collision Detection: Continuous, and Constraints: Freeze Rotation Z)
- STOP AND TEST YOUR PLAYER MOVEMENT
- to make the player look at the cursor, set the player's up direction... e.g:
<code><pre>player.transform.up = cursorPositionInWorld - player.transform.position;</pre></code>
- tag your player gameobject with a "Player" tag (for more on tags, see https://docs.unity3d.com/Manual/Tags.html // https://unity3d.com/learn/tutorials/topics/interface-essentials/tags )
- make sure the moveSpeed is a public variable, so you can tune it in Unity
- when you're done, test it in play mode

#### if you still need help with getting something to look at the mouse cursor, look here https://github.com/radiatoryang/summer2016_gamedev/blob/master/week4a/Assets/scripts/LookAtCursor2D.cs

***

### 2. Code, implement, and test: a green circle "zombie" that moves toward the player
- we already coded how similar "make ThingA move toward ThingB" in class today
- tag your zombie gameobject with a "Zombie" tag
- when you're done, test it in play mode

### 3. Code, implement, and test: a purple circle "zombie spawner" that instantiates a zombie every X seconds
- to do something every X seconds, look up InvokeRepeating() https://docs.unity3d.com/ScriptReference/MonoBehaviour.InvokeRepeating.html
- to tell instantiated zombies how to find the player, have zombies use GameObject.FindWithTag() in their Start()... LOOK IT UP: https://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html
- make sure the zombie moveSpeed is a public variable, so you can tune it in Unity
- when you're done, test it in play mode

### 4. Code, implement, and test: if a zombie touches the player, then destroy the player
- you'll want to put a circle-collider-trigger "DeathTrigger" around the zombie... see the DeathTrigger.cs code from last week (https://github.com/radiatoryang/summer2016_gamedev/tree/master/week03/Assets/scripts)
- you'll want to modify the DeathTrigger to only Destroy objects tagged "Player"
- make the player's circle collider half of size of their sprite (why would we do this?)
- when you're done, test it in play mode

### 5. Code, implement, and test: Let us press [R] to restart the game when we die
- we coded a restart button last week: https://github.com/radiatoryang/summer2016_gamedev/tree/master/week03/Assets/scripts
- in order for it to work, remember to add the scene to the build list

### 6. Code, implement, and test: if the player shoots a yellow circle "bullet" at the zombie, then destroy the zombie and bullet
- in your player script, instantiate a bullet when the player left-clicks... USEFUL PAGE: https://docs.unity3d.com/Manual/InstantiatingPrefabs.html // VIDEO: https://unity3d.com/learn/tutorials/topics/scripting/instantiate
- in the bullet's script, the bullet should move (fast) in the direction the player is looking (how do you know which direction the player is looking?)
- in the bullet's script, if the bullet's trigger touches a zombie, then destroy the zombie and the bullet (player can be killed by their own bullet? up to you)
- what happens if the bullet never touches a zombie? what should the bullet do?
- when you're done, test it in play mode

# when you're done, turn in this homework on the main github wiki page!

***

## OPTIONAL tasks if you feel like it:
- add a Trail Renderer to the bullet
- give the player 1 point per second, display their current score
- add an ammo system / ammo pickups
- add a health system for player and zombie