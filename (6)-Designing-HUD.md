## 1: Click on "HUD & Boxes" on the left hand pane.  
### 1.A: Put in the coordinates of your first screen in the "Demo Screen X/Y" inputs.
### 1.B: Drag rectangles for the sizes of your HUD, Playable Area, Textbox area, and Monster Spawn Area.
### _Note: Refer to [Issue #1](https://github.com/nroflmao/NesMakerHelp/issues/1) for caution regarding setting up your textbox area to avoid strange coloring effects._
![image](https://user-images.githubusercontent.com/19954754/48984600-66e34d80-f0cb-11e8-8eeb-be2b342cadd1.png)

## 2: Return to Overworld to see HUD Overlay:
![image](https://user-images.githubusercontent.com/19954754/48984624-f38e0b80-f0cb-11e8-95cc-a671d452e2a1.png)

## 3: Load HUD graphics into the Pixel Editor and color using one of the Background Sub-Palettes.
![image](https://user-images.githubusercontent.com/19954754/49192220-23e1de00-f348-11e8-8432-380e3aa2b71c.png)

### 3.A: Save graphics and overwrite the "HudTiles.bmp" tile in the GraphicAssets.

## 4: Click on the "HUD & Boxes" in the left pane and then the "Tiles" tab.  Assign the HUD characters to the appropriate sprite in the tile.
![image](https://user-images.githubusercontent.com/19954754/49192452-23961280-f349-11e8-8f51-937c721197d9.png)

## 5: Add a static text HUD Asset for player health ("Life").  Click on the "Hud Assets" tab and add a new asset.  Set the Width and Height and use the tiles to create the asset as shown below.
![image](https://user-images.githubusercontent.com/19954754/49193780-627a9700-f34e-11e8-9b99-d672a350b93f.png)

## 6: Click on the "HUD Elements" Tab and select Element 1.  Select "Hud Asset" as type and "Life" for Hud Asset.  Use the X and Y boxes to position the asset in the HUD.
![image](https://user-images.githubusercontent.com/19954754/49193958-2c89e280-f34f-11e8-9399-fdf3c55bdb3d.png)
### 6.A: Export and Test to confirm the static HUD Asset is placed.

## 7: Add a variable HUD Asset for player health.  Click on the "User Variables" tab and note that "myHealth" is already set up (per the Adventure Module).  
![image](https://user-images.githubusercontent.com/19954754/49193857-cc933c00-f34e-11e8-9d78-17351ecfdc51.png)



