## 1: Go to the Pixel Editor and load in Monster Graphics Tileset.  Create a new Monster Palette for the Monster colors.  Save the tileset over Monster_0_00.bmp.  
![image](https://user-images.githubusercontent.com/19954754/49196334-935fc980-f358-11e8-8f83-2eac42f001da.png)

## 2: Click on "Monster Graphic Banks...Graphics Bank 0...Monsters" to find your monster tileset and create your monster, the same way as created the player:
![image](https://user-images.githubusercontent.com/19954754/49196410-d883fb80-f358-11e8-99aa-d95ff5dc4d35.png)

## 3: You can animate the monster for different directions using the Frame menu and the "Manage Animations" button to add animations for each direction, the same way you animated the player
![image](https://user-images.githubusercontent.com/19954754/49350213-21e78a00-f67c-11e8-8094-f5feacab588b.png)
## 3.A: Edit the Monster Object Details as shown below:
## _Note: NESmaker seems to have a lot of bugs when editing that causes changes not to take.  Double check your changes as you go to ensure they actually get saved_
![image](https://user-images.githubusercontent.com/19954754/49350293-6ecb6080-f67c-11e8-8686-d5e4c8f377e4.png)
![image](https://user-images.githubusercontent.com/19954754/49350321-8b679880-f67c-11e8-9ac9-7c96f632a504.png)
![image](https://user-images.githubusercontent.com/19954754/49350341-9a4e4b00-f67c-11e8-8f97-c96224493092.png)
![image](https://user-images.githubusercontent.com/19954754/49350354-a9cd9400-f67c-11e8-9cea-2da6b7f7c738.png)

## 4: Create a new Monster Group:
![image](https://user-images.githubusercontent.com/19954754/49350480-23fe1880-f67d-11e8-9e71-c8b0febe260c.png)

## 5: Go to the Overworld section and load the screen you want to place the monsters.
Click on the "Screen Info" button and then the "Day Monsters" tab and select your monsters from the Day Tileset and Day Monster Group as shown
![image](https://user-images.githubusercontent.com/19954754/49350521-498b2200-f67d-11e8-8e74-19fbbb859d1b.png)

## 6: Right click on the screen and select "Place Monster 1...." and select your monster from the bottom of the menu.  Repeat for additional monsters using the 4 monster "Place Monster" slots.  
![image](https://user-images.githubusercontent.com/19954754/49350629-a1c22400-f67d-11e8-9278-2601daffc9f2.png)

## 7: Export and Test the monsters appear, move, and animate:
## _Note: if you try to get the weapon first, the monsters won't appear.  Continue to the next step to see why_
![image](https://user-images.githubusercontent.com/19954754/49350647-ba323e80-f67d-11e8-8fda-e20384d9e38a.png)

## 8: Return to the starting screen where the weapon is received.  Click on "Screen Info" and set the Screen Type to something other than "0".  
![image](https://user-images.githubusercontent.com/19954754/49350739-27de6a80-f67e-11e8-8cb8-dddcec5b7816.png)

_The reason that the monsters disappeared is because the screen types were all set to 0.  Receiving the sword is a "trigger" event that causes the all the screen types of that number to switch to the "Triggered" version of the screen, which does not have any monsters.  By changing the screen type, we trigger only the screens with that screen type.  It is a good idea to keep a notepad of which screens / screentypes as you go so you don't forget which screen type numbers have already been used and where._

## 8.A: By selecting "Day Triggered" you can see what the screen should look like after the triggered event.  Here it shows the NPC has gone away.  
![image](https://user-images.githubusercontent.com/19954754/49350847-a935fd00-f67e-11e8-82e1-6cbf2002ee1e.png)








