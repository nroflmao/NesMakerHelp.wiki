## 1: Go into the "Scripts...Input Scripts" and navigate into UserScripts...AdventureGame_Base...InputScripts and add the Create Melee and create projectile scripts
![image](https://user-images.githubusercontent.com/19954754/49332786-6e9a6a80-f581-11e8-8ac0-5ce872ff3d6a.png)

## 2: Go to the Input Editor and add the input to the B button and attach to it the scribt to "create melee" as shown below:
![image](https://user-images.githubusercontent.com/19954754/49332843-7c9cbb00-f582-11e8-922c-a02895c1e986.png)

## 3: Go to the Game Objects...Melee tab.  Create new sprites and palettes if needed for the weapon using the Pixel Editor.    
![image](https://user-images.githubusercontent.com/19954754/49333032-a73c4300-f585-11e8-9cbc-4a16fca63c7a.png)

## 4: Click Manage Animations and create a sprite for the vertical attack sword.   Define the two animation directions up and down under the "Manage Animations" tab.   The "Frame Count" should be based on the same number of frames you have in the player attack animation.
![image](https://user-images.githubusercontent.com/19954754/49333120-69d8b500-f587-11e8-9c6a-98ffcd33686e.png)
## 4.A: On the Object Details dialog define set the animation types for each direction 
![image](https://user-images.githubusercontent.com/19954754/49333133-a4425200-f587-11e8-81d0-5c89c1fedc2a.png)
## 4.B: On the Details tab set the player weapon check box and "Destroy Me" as the Edge Reaction.
![image](https://user-images.githubusercontent.com/19954754/49333145-c3d97a80-f587-11e8-918a-21e4add32216.png)
## 4.C: on the Actions tab, set the animation speed (should match player animation speed for attack) and the end animation to "Destroy Me" 
![image](https://user-images.githubusercontent.com/19954754/49333155-e1a6df80-f587-11e8-9d0c-1b188c3131c9.png)
## 4.D: Set the bounding box then close the dialog and save the object.  
![image](https://user-images.githubusercontent.com/19954754/49333159-fa16fa00-f587-11e8-9072-15857b288a6c.png)

## 5: Use the next Game Object slot to define the Melee LeftRight.  Repeat similar steps as up/down only for left/right melee.
![image](https://user-images.githubusercontent.com/19954754/49333177-4bbf8480-f588-11e8-8714-19a8d6e7051e.png)

## 6: Be sure to utilize the highlighted dropdown to specify the sprite for each animation type.  Add additional duplicate frames to adjust the speed of the sprite if you like.  
![image](https://user-images.githubusercontent.com/19954754/49333332-e325d700-f58a-11e8-8a2c-036a795d3fbc.png)

## 7: Export and test, note that the weapon shows up in the wrong location:
![image](https://user-images.githubusercontent.com/19954754/49333391-19178b00-f58c-11e8-8f3a-e43057b85ea1.png)















