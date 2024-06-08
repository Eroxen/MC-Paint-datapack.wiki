The Studio is a block which lets you create custom paintings. It can be created by throwing an Egg at a vanilla painting, which grants the "True Tempera Paint" advancement.

## Menu
You can open the Studio's menu by right-clicking with an empty hand. This gives you a Brush, which lets you interact with the menu by moving your cursor and right-clicking. The menu that opens is shown below.

<p align="center">
<img src="https://github.com/Eroxen/MC-Paint-datapack/blob/wiki_assets/img/studio_annotated.png?raw=true" alt="Studio Menu" width="600"/>
</p>

### File Menu
Right above the canvas where you can paint sits the file menu. This shows the name and size of your file, and holds the following buttons:
* Save: This saves your file. If you haven't named your file yet, it will open the "Save As" menu instead.
* Save As: This opens a menu where you can choose a name for your file. You can set the name by writing it in the first page of a Book and Quill, and clicking the "Set name from Book and Quill" button with your Brush. Filenames can be between 1 and 24 characters long and must not contain quotes, backslashes, or newlines.
* Load: This opens a menu where you can browse through all your files. You can load them into the studio to edit them again, and you can delete unwanted old files in this menu.
* New File: This opens a menu where you can create a new file. The arrows allow you to choose the size of the painting, up to 4x4 blocks. By default the resolution of the painting will be 16x the size in blocks, but you can change this as well. For example, you can have a painting that only has 1 pixel to create a lag-friendly flat coloured painting for your personal void room or green-screen.
* Export: This gives you a Custom Painting that links to the currently opened file. Make sure your file is saved, or the custom painting will still display the old data. If you are in survival mode, exporting will consume 1 vanilla painting item.
* Encode: This is still WIP!
* Undo: Undoes the last action. You can press the swap item with offhand key (F) while holding the Brush as a shortcut.
* Redo: Redoes the last undone action. This is the same shortcut as before, but while holding sneak.

### Colour Picker
Left to the canvas sits the colour picker. Here you can choose a colour in [HSV colour space](https://en.wikipedia.org/wiki/HSL_and_HSV) by dragging around the two darts on the Hue ring and the Saturation & Value square. There is a foreground and a background colour, so you can remember two different colours at the same time. You can also select the transparent colour, which functions as an eraser.

### Tools
To the right of the canvas sits the tools menu. Here you can select the tool that is applied when you click the canvas. The available tools are:
* Pen: Places pixels on the canvas. You can select the brush size on the right half of the tool menu.
* Eyedropper: This chooses the colour at the clicked pixel as the selected colour.