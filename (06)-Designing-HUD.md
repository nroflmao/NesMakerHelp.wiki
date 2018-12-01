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
## NOTE: "F5" seems to be hardcoded to expect a "Blank" character for the Text Box.  Ensure that the "F5" position in the tileset is Blank (it is incorrect in the image below)
![image](https://user-images.githubusercontent.com/19954754/49192452-23961280-f349-11e8-8f51-937c721197d9.png)

## 5: Add a static text HUD Asset for player health ("Life").  Click on the "Hud Assets" tab and add a new asset.  Set the Width and Height and use the tiles to create the asset as shown below.
![image](https://user-images.githubusercontent.com/19954754/49193780-627a9700-f34e-11e8-9b99-d672a350b93f.png)

## 6: Click on the "HUD Elements" Tab and select Element 1.  Select "Hud Asset" as type and "Life" for Hud Asset.  Use the X and Y boxes to position the asset in the HUD.
![image](https://user-images.githubusercontent.com/19954754/49193958-2c89e280-f34f-11e8-9399-fdf3c55bdb3d.png)
### 6.A: Export and Test to confirm the static HUD Asset is placed.

## 7: Add a variable HUD Asset for player health.  Click on the "User Variables" tab and note that "myHealth" is already set up (per the Adventure Module).  
![image](https://user-images.githubusercontent.com/19954754/49193857-cc933c00-f34e-11e8-9d78-17351ecfdc51.png)

### 7.A: Click on the "HUD Elements" tab and select Element 2.  Choose "Var Tiles" type and this element should be pre-set to myHealth. Set the Max Value and use the "Full Tile" and "Empty Tile" buttons to choose the tiles for full and empty health.  Use the X and Y to place the tile on the HUD diagram.
![image](https://user-images.githubusercontent.com/19954754/49194997-488f8300-f353-11e8-89df-4ec52e95636e.png)

## 8: Go back to the Hud Assets Tab and Create static Hud Assets for "Keys" and "Cash".
### _NOTE: The following steps can be buggy, and if something is not responding/moving/etc then save and reload the project and it should update / work._
![image](https://user-images.githubusercontent.com/19954754/49195065-8a202e00-f353-11e8-9430-cc39d83f74ae.png)
### 8.A: Click on the HUD Elements tab and make Element 3 a Hud Asset for Keys and place on HUD:
![image](https://user-images.githubusercontent.com/19954754/49195139-d4a1aa80-f353-11e8-9743-2294ec311c20.png)
### 8.B: Set Element 4 to the Number type, it should be hard-coded to myKeys and set place on the HUD:
![image](https://user-images.githubusercontent.com/19954754/49195178-00249500-f354-11e8-9824-4512331d2bf9.png)
### 8.C: Set Element 5 to the Number type, it is hardcoded to myMoney and place on the HUD:
![image](https://user-images.githubusercontent.com/19954754/49195202-16325580-f354-11e8-8c98-e16d1dfba31b.png)
### 8.D: Set Element 6 to the HUD Asset for Cash and place on the HUD:
![image](https://user-images.githubusercontent.com/19954754/49195219-2c401600-f354-11e8-953b-8b39739340ad.png)


## 9: Click to the User Variables tab and set the initial value for myHealth.
![image](https://user-images.githubusercontent.com/19954754/49195251-45e15d80-f354-11e8-9e9c-5bb05e2d9349.png)

## 10: Export and Test to check that everything looks good:
(I'm not sure yet why keys and cash show "111")
![image](https://user-images.githubusercontent.com/19954754/49195371-d28c1b80-f354-11e8-8a3f-9a0c18817808.png)

## 11: Adding the weapon / icon brackets 
![image](https://user-images.githubusercontent.com/19954754/49332174-1873fa00-f576-11e8-8279-59c64da0a976.png)

## 12: Add the Asset into the HUD Elements tab
## _Note: This part is still really buggy.  Click over to Overworld and back to confirm changes are taking.  Save.  Then reload the project if placement of the HUD Asset doesn't seem to be working.
![image](https://user-images.githubusercontent.com/19954754/49332228-4279ec00-f577-11e8-89bc-6f197a8df735.png)

## 13: Advanced HUD editing can be done by going into the Project Script Settings Pre-Draw ASM
![image](https://user-images.githubusercontent.com/19954754/49332403-92a67d80-f57a-11e8-8824-efa6e5b19ad7.png)
## 13.A: Add the following code to add sprites to the HUD.  The first two hex numbers circled in red are the X, Y location of the Sprite on the hud.  The third number is the tileset coordinate of the sprite (can be found by using PPU viewer in FCEUX). The fourth number is the palette to use.  
![image](https://user-images.githubusercontent.com/19954754/49332426-d26d6500-f57a-11e8-92a7-6bbb1ce30f9c.png)
## 13.B: In the example script above, the tile is being drawn in the HUD at the indicated location.  
![image](https://user-images.githubusercontent.com/19954754/49332485-866ef000-f57b-11e8-88ec-ec77e379f30a.png)

## 13.C: Below is an example from the NESMaker 4.0.6 tutorial showing how the weapon sprite is drawn in the HUD after receiving it in game.
![image](https://user-images.githubusercontent.com/19954754/49332736-7a396180-f580-11e8-8569-f5a01e30e4b9.png)







