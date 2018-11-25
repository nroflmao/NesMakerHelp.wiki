## 1: Click on "Game Objects...Player" in the left hand pane to get the view below:
![image](https://user-images.githubusercontent.com/19954754/48984950-2e923e00-f0d0-11e8-82e9-9234d46ae8d1.png)

## 2: Use the Pixel Editor to load in your graphic assets (Refer to creating Background Tiles for info).  Instead of saving the assets to the BckCHR_000.bmp save them to the GameObjectTiles.bmp.  

## 3: In the Pixel Editor after loading your graphic assets, click on the "Background Palette" button to change it to "Monster Palette".  Rename "MonsterPalette 0" to "player" to make it the player palette.  
![image](https://user-images.githubusercontent.com/19954754/48984994-0fe07700-f0d1-11e8-95d1-1f031c19b971.png)

## 4: Load the GameObjectTiles.bmp and copy/paste your player asset tiles in.  (Refer to creating Background Tiles for info).  
![image](https://user-images.githubusercontent.com/19954754/48985049-b75da980-f0d1-11e8-9ef1-8bbff4dda753.png)

## 5: Re-color your player asset tiles and change your player palette to make everything compatible.  
![image](https://user-images.githubusercontent.com/19954754/48985074-ff7ccc00-f0d1-11e8-8d5a-6f5d7ea30862.png)

## 6: Click the "Player" title under "Game Objects" in the left pane.  Click "Manage Animations" and add idle Animations for Down, Up, Right, Left as shown:
![image](https://user-images.githubusercontent.com/19954754/48985113-731ed900-f0d2-11e8-8633-2df5ee596dae.png)

## 7: Select the "IdleDown" from the pull-down menu and make your player look like the IdleDown position.  Use the Width and Height to make the player size bigger.  
![image](https://user-images.githubusercontent.com/19954754/48985161-ec1e3080-f0d2-11e8-85ec-85ceb3db9965.png)

## 8: Repeat for other Idle positions.  Utilize the Copy Frame, Paste Frame, and Flip Frame to cover mirror image frames (i.e. left and right idle).
![image](https://user-images.githubusercontent.com/19954754/48985220-546d1200-f0d3-11e8-9303-b91d40b7b162.png)

## 9: Repeat for Walk, Attack, and Victory.  Add additional frames to cover animations.
![image](https://user-images.githubusercontent.com/19954754/48985416-43250500-f0d5-11e8-888b-4d11c25f11d4.png)

## 10: Click on "Object Details" and edit the "Monster Animation Info" Dialog to create and assign animation types for each of the defined animations.  
![image](https://user-images.githubusercontent.com/19954754/48985465-cf372c80-f0d5-11e8-93f5-c8b68c7da983.png)
### 10.1: Begin editing the other tabs as shown below. Note that there seems to be a bug that doesn't remember changes made across tabs, you need to close the dialog after each tab change, then save, then re-open.  
### 10.2: Edit the Details tab as shown:
![image](https://user-images.githubusercontent.com/19954754/48985518-51bfec00-f0d6-11e8-8155-3822b42cf910.png)
### 10.3: Edit the Actions tab as shown for each Action Step.  Note these are specific to the Adventure Module so must be followed exactly:
![image](https://user-images.githubusercontent.com/19954754/48985557-ad8a7500-f0d6-11e8-99d1-19bb1de57406.png)
![image](https://user-images.githubusercontent.com/19954754/48985580-df9bd700-f0d6-11e8-943f-fe44e2f65f98.png)
![image](https://user-images.githubusercontent.com/19954754/48985589-fb06e200-f0d6-11e8-940c-6d017a3e6b90.png)
![image](https://user-images.githubusercontent.com/19954754/48985592-0b1ec180-f0d7-11e8-82aa-c2058ffae52f.png)
### 10.4: Edit the Bounding Box tab as shown (drag in sprite area to create the bounding box)
![image](https://user-images.githubusercontent.com/19954754/48985607-3a353300-f0d7-11e8-8904-d8b1357edb04.png)

## 11: Selecting "Export & Test" should generate the Player (can't move) in the overworld:
![image](https://user-images.githubusercontent.com/19954754/48985688-18887b80-f0d8-11e8-9e65-164361e760c3.png)



