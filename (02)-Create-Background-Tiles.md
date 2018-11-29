
**From Dirk at NesMaker forum:**
> To be able to create your game elements Player, Tiles, Monsters, ... you must first modify the tilesets, images (bmp) containing the graphics that will be used for your game elements (currently they are empty). To create / edit these tilesets, we will open the "Pixel Editor".
> In the tree view, select the "Pixel Editor". This is where we will draw the graphics.
> On the left we find our palettes (by default it automatically selects the first palette of the first group of palettes): the 4 (sub) palettes of colors of your "Main Palette" are displayed here. You can modify and assign other colors for your 4 sub-pallets from your main palette.
> Note that any color change made on your palettes is valid throughout the project, not just in the Pixel Editor.
> I choose colors for my sub-palettes with a right-click in each color box.  
>   ![image](https://user-images.githubusercontent.com/19954754/48982636-24ae1200-f0b3-11e8-9dd0-297742f56c48.png)  
> The tilesets for the NES are represented by 4 indexed colors (represented by black, red, green, blue, which I will call "RGB" throughout this tutorial), each character, monster, tree, stone, soil, ... must be registered with these 4 colors in the tileset BMP files, otherwise it will not work. We will have to draw/modify the colors of our images so that there are only these 4 colors.
> For ease of use, the Pixel Editor allows you to switch between "RGB color" and "color of the selected palette" by clicking the buttons on the toolbar.  


***


## 1: Click on Pixel Editor and Load the First Background Tiles for your project 
### _(Click Folder Icon on Pixel Editor Menu and select BckCHR_00.bmp)_
![image](https://user-images.githubusercontent.com/19954754/48982680-be75bf00-f0b3-11e8-84a8-b954d723c7a0.png)

### 1.A: Grids can be turned on using the icons on top.  In General, Grid 16 is used for tiles, Grid 8 is used for sprites, and the full pixel grid can also be turned on if needed.  
![image](https://user-images.githubusercontent.com/19954754/48982707-1b717500-f0b4-11e8-95a7-ec065db00883.png)
### 1.B: Use the icons shown below to switch between true RGB and your palette RGB.
![image](https://user-images.githubusercontent.com/19954754/48982747-8fac1880-f0b4-11e8-9c01-ef92418ee720.png)
### 1.C: To erase and restart on your tileset, use the menu (Pixel Editor...New BMP...) to start a clean tileset and save over the top of the previous one.

## 2: Draw your tileset using the Drawing Tools
### _Example shown uses rectangle tool to draw a green rectangle with settings shown circled below_
![image](https://user-images.githubusercontent.com/19954754/48982778-0ea15100-f0b5-11e8-86eb-709fbb665292.png)
### _Example shown below uses pencil tool to pattern the rectangle with settings circled_
![image](https://user-images.githubusercontent.com/19954754/48982806-617b0880-f0b5-11e8-868f-2c6a0e578b69.png)
### _Using the toolStrip button you can copy (Ctrl-C) and paste (Ctrl-V) tiles (based on which grid is selected).  Use "Ctrl-Shift-V" to paste the tile in whatever grid location you last clicked on_  
![image](https://user-images.githubusercontent.com/19954754/48982843-c8002680-f0b5-11e8-974f-4f9d50add7b4.png)

## 3: Importing Graphic Assets to create tiles
### 3.A: Click the Open Folder Icon on Pixel Editor and Navigate to the Graphic Asset .bmp
### _Example shown uses assets from BetaAssets folder_
![image](https://user-images.githubusercontent.com/19954754/48982975-28439800-f0b7-11e8-91a0-82e439de36f1.png)
### 3.B: Use the Selection tool or toolStrip button to copy the tile 
![image](https://user-images.githubusercontent.com/19954754/48982994-7d7fa980-f0b7-11e8-8004-af0cf2f35c58.png)
### 3.C: Use the Open Folder Icon to open your current Tileset back into the Pixel Editor
### _Example shown loads BckCHR_00.bmp_
### 3.D: Use Ctrl-V or Ctrl-Shift-V to paste the tile into the appropriate location:
![image](https://user-images.githubusercontent.com/19954754/48983034-f4b53d80-f0b7-11e8-9688-a7d3dd7afafa.png)

## 4: Re-Coloring imported graphics
### 4.A: Click on the RGB icon in Pixel Editor should show the imported graphic asset switch to Red Green Blue colors.  If not, then the image needs to be re-colored to RGB (Clicking on the Bad Pixels icon will also show this)
![image](https://user-images.githubusercontent.com/19954754/48983090-7e650b00-f0b8-11e8-8ad6-9ede964368a6.png)
### 4.B: Use the colors on the sub-palettes and the Global Color Change tool to re-color the asset to use one of the 4-color palettes on the left.  Use the "Show Bad Pixels" to confirm colors are valid (the tile should turn black if all colors are good)  
### _Example shown uses Sub 2 Palette and adds new colors to color the brick light and dark gray_
![image](https://user-images.githubusercontent.com/19954754/48983142-588c3600-f0b9-11e8-9338-98700d31f7f3.png)

## 5: Save changes using the disk icon.  The tileset BMP should be updated with your changes (in original RGB colors)

## 6: Taking your graphic assets from an existing NES game using FCUEX
### 6.A: Launch FCEUX and open the NES rom (Zelda used as an example below)
### 6.B: Select from Debugger Menu the "PPU Viewer" to show the tileset. Clicking on the tileset changes the Palette.
![image](https://user-images.githubusercontent.com/19954754/48983347-bde12680-f0bb-11e8-9d0d-cb4442d56cb1.png)
### 6.C: Using the Snipping Tool take a snip of the PPU Viewer screen and take a snip of the tileset.  It doesn't have to be exact as long as you get the full tileset.  You can use the Snipping Tool option to Snip window contents if you prefer. 
 We will open in Paint.exe next to precision cut the tileset for import into the Pixel Editor.  Save as PNG into your project GraphicAssets folder.
### 6.D: Open the new PNG in Paint.exe.  Zoom in to the edges of the snip and copy the exact tileset. 
![image](https://user-images.githubusercontent.com/19954754/48983710-51b4f180-f0c0-11e8-8a59-f8d2471048e4.png)  
### 6.E: Paste it into a new Paint file.  Select Resize and change the size in pixels from 256 to 128.  
### 6.F: Copy the newly shrunken image and create a new paint file (size of 5x5).  Paste it in it should auto-size to 128x128 pixels.  
### _Note: It is important not to save it during the process above.  Saving before Re-sizing will result in dis-coloring.  Do Steps 6.D & 6.E & 6.F all at once.
![image](https://user-images.githubusercontent.com/19954754/48983718-77da9180-f0c0-11e8-9549-b36d7f5704d6.png)

### 6.F: Save as 24-bit color BMP.  
![image](https://user-images.githubusercontent.com/19954754/48983603-d141c100-f0be-11e8-9f92-95fc43f6bae5.png)
### 6.E: Open the new BMP in the Pixel Editor in NESmaker.  Turn on the 16-pixel grid as shown. 
![image](https://user-images.githubusercontent.com/19954754/48983779-22eb4b00-f0c1-11e8-9bec-317acc1c3786.png)

## 7: Re-color the tiles with your own palette.
### 7.A: Copy and paste the tiles you want into your own tileset and re-color using your palettes.  Use the "Show Bad Pixels" to ensure all pixels are valid.
![image](https://user-images.githubusercontent.com/19954754/48983819-c3da0600-f0c1-11e8-8427-5f72e9db9f60.png)
![image](https://user-images.githubusercontent.com/19954754/48983843-f08e1d80-f0c1-11e8-956f-232c13773dfd.png)
### 7.B: Save over the existing Background Tileset BckCHR_00.bmp


















