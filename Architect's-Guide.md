## Creating the Theme
Bring up the Architect's Menu like you do when creating a new build, the default keybind is [**G**].
Under [**M**]anage Themes, you can now enter the Theme Editor for any of your custom Themes.  
Create a new Theme, give it a name and you'll be able to choose which types and layers you would like to support with your set of designs. If you aren't sure whether you will add components later on, you can always come back to this menu in the edit perspective.  
<**!**> Note: As of TMA 0.2.0, you can create and manage created Themes in Singleplayer only.

## Components of a Theme
![Theme Editor](https://i.imgur.com/gIhdURd.png)

### Styles
If you have used the Architect's Magic before, you saw that you could choose between different styles when editing a room in the composer. In the Medieval theme, there are separate Designs for "Foundation", "Regular" and the "Open Arcs" Layer. You can decide for yourself which of the styles you'd like to divide your designs into.   
Any wall, corner, facade or tower you design can only belong to one style unless you scan it twice.  

* If present, the **Foundation** style gets assigned to the lowest room in a stack to begin with.   
* Otherwise, the **Regular** style is used.
* The **Open Arcs** style is meant for rooms, that do not have solid walls. (Archways, Roofed Terraces, ...)   
Therefore rooms and cylinders in the Open Arcs style will not clear out walls cutting into them, in order to avoid unwanted holes in a building. Furthermore, they do not create a ceiling.
* The **Special** style is made available for any custom uses of this design grouping. Designs of other styles will not mix with these. Check out the Modern theme for its use of this 
* Roof designs get their own Style group. In the exporter tool they will be listed under **Roofing**.

### Shapes and Roof Types
Next to the classic rectangular rooms there are cylindrical towers, requiring their own sets of designs for every style including roofing. You do not have to provide towers, but they add amazing possibilities for users to enhance their builds.   
I suggest you allow at least one type of roof for a shape, otherwise the top floor will be just an open room. The major technical difference between gable roofs, flat roofs and the cylindrical types will be explained in the section on Design types below.  

### The Default Palette
In the editing perspective you just now entered, hit [**G**] again to show your options, there will be a few.   
Every Theme comes with a default palette, specifying the 16 different materials used for the designs. For yours, feel free to use the existing default palettes to record your builds. You can however create your own palette for your theme by making one in the palette editor.   
As of now, in order to create a new palette, you have to exit the editor and make a quick build with any existing theme to get to the palette picker, but don't worry - your theme saves and will wait patiently for your return.   

<**!**> Important Notes:
* When building your walls, roofs, towers, etc.. do NOT use any other blocks than those in your default palette. When your theme is saved, it is not saved with actual blocks, but with the 16 entries a material palette can have. That's how users will be able to substitute blocks with their palette while still using your theme.   
To make things easier for you: Use the [**G**] + [**1** to **4**] keybinds to put the available Blocks into your hotbar.
* When choosing the Default Palette for your theme, make sure none of the entries have the same block assigned to them. While it is totally feasible for a palette to have that, it will cause ambiguity when scanning the designs. Even most of the included palettes have duplicates, the default Medieval and Modern palettes are safe, though.

## Exporting Designs
Hitting [**G**] + [**1**] in the Edit Perspective will grant you a handy selection of gadgets for creating designs for your theme.   
* The **Design Anchor** marks the first position of a design, right-clicking it with the Design Exporter will initiate an export
* The **Design Layer Marker** denotes the second position, together with the anchor it creates the space that fully encloses the design to export. In addition, this marker block gets stacked up for as high as the design reaches. Within this stack of marker special traits can be assigned to the design's layers to make it suitable for more than just one vertical size.
-> Try placing an Anchor and a Layer Marker to create a virtual rectangle with their little indicators.
![Markers](https://i.imgur.com/UlrlZ82.png)
The white rectangle will not appear in the game. It merely marks where the design will be read from. You usually place these blocks after you have created a design.   

### Showcase of the design scanning workflow: (A Foundation Wall)     
Click on this image to see a short video on the exporter:

[![Video](https://img.youtube.com/vi/_PwxiFO6yXU/0.jpg)](https://www.youtube.com/watch?v=_PwxiFO6yXU)

Some more notes on exporting Designs:
* Make sure every block you want as part of the saved structure is within the boundaries (white outline). Trapdoors especially like to be missed just outside of it. After you started the selection hologram you can still move the anchors again to fix the boundaries. 
* After exporting a design, a sign will appear on top of the anchor. This is both for you and the architect to keep track of its file index. If you notice the design acting weirdly, just re-scan it with the same sign on top and it will be overwritten. Or just delete it from `./themes/<themeName>/<style>/<type>/design_<index>.json`.

## All Design Types
Due to the different nature of design types, the positioning for your design inside the selection varies a little depending on it. Before exporting a design, always make sure the correct style and type is selected in the Design Exporter. Open it's GUI by right-clicking anywhere.

### Walls
![Wall](https://i.imgur.com/u9ZA2fr.png)

Walls are pretty straight-forward, they cover one face of a room they can fit on. By making certain layers of it repeatable or optional, you can achieve a higher coverage for each wall. On top of that, walls can have a horizontal repetition defined in the Design Exporter:

![WallExpands](https://i.imgur.com/NXeaO4U.png)

The repetition goes on indefinitely, that means that this 3m wide Wall will, with Merged Repetition, span 3, 5, 7, 9 meters and so on.

### Facades
A facade is basically a Wall without horizontal repetition, but with a priority:   
For the two shorter faces of a room - the facades - the Architect will first look through all available facades for a design that fits, before it starts going through all the remaining Walls.   
Facades are completely optional, but come in handy if you want your house fronts to look different from the walls on the side.

### Corners
![Corner](https://i.imgur.com/tLH9D47.png)

4 Corners surround a room, connecting the walls. A corner design has one solid column at the back-west and anything else expanding out from there. The blue hologram again marks the solid part just like it did with the walls.

### Towers
![Tower](https://i.imgur.com/zHBF213.png)
Working on it!

### Gable Roofs 
![Gable Roofs](https://i.imgur.com/5smh0Ls.png)
Working on it!

### Flat Roofs
Working on it!

### Flat Tower & Conical Tower Roofs
Working on it!





