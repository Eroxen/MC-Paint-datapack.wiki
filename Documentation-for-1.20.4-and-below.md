$$\text{\textcolor{red}{\textbf{This page describes an outdated version. For up-to-date documentation, go back to the Home page.}}}$$

Welcome to the world of **MC Paint**!

MC Paint is a datapack that lets you create your own **custom paintings** in-game and place them anywhere in the world. No mods required, just a datapack and resource pack! The current version is for Minecraft 1.20, but you can also find several versions for 1.19.4 in the GitHub link.

Speaking of links, you should totally check this one out: https://discord.gg/p6jh5j2fY3. This is the Eroxen's Datapacks Discord, where you can discuss your opinions, give suggestions, and share your beautiful creations!

# Additions
## Studio
![Studio image](https://github.com/Eroxen/MC-Paint-legacy/blob/main/media/studio.jpg?raw=true)

The Studio is where the magic happens. In here, you can create your paintings. In order to get started on your artistic adventure, you first create a Studio by... throwing an Egg onto a Painting. You can enter painting mode by right-clicking the studio, and exit it by clicking below the canvas or simply walking away. In painting mode, you can both right-click and left-click to interact with the canvas and tools. Left-clicking only places a single pixel on the canvas, whereas right-clicking creates a longer brush stroke so that you can draw smoothly.

You can save your work by entering the title on the first page of a Book and Quill and using the 'Save as' function. Once saved, you can export your work to place it in the world.


## Custom Painting
![Custom Painting](https://github.com/Eroxen/MC-Paint-legacy/blob/main/media/custom_painting.jpg?raw=true)

The custom painting can be obtained using the 'export' option in either the Studio or Computer. It can be placed on walls, but also on the floor and ceiling. There are also settings you can change by right-clicking on it with an item: you can make your painting's ink glow by using a Glow Ink Sac, and remove the glow by using a regular Ink Sac. You can remove the default painting background by using Shears, and bring it back by using White Wool. Lastly, you can toggle whether or not your painting is visible from far away by using a Spyglass.

## Computer
![Computer](https://github.com/Eroxen/MC-Paint-legacy/blob/main/media/computer.jpg?raw=true)

The Computer is the latest and greatest in file management. You can obtain it by placing a custom painting on the face of an Observer.

In the Files tab, you can browse through all of your works and export them as a painting. You can also delete any of your works from the file system: any paintings that are already placed will be unaffected, but they cannot be placed again. There's also an option to export your works as a base64 encoded string: you can copy this string from the Book and Quill and send it to your friends, share it across worlds or just keep it as a backup of your work!

The Import tab is used to import these base64 codes into the file system again. You need to copy the whole code into a Book and Quill (this may take multiple pages, since books can't hold much text on one page) and click the checkered box. To change the name of the new painting, write it out on the first page of a Book and Quill and click the name bar. Once you're satisfied, click the blinking green button to save the painting to your storage.

There is now also a website to upload images and convert them to a MC Paint code! You can find it here: https://eroxen.github.io/MC-paint-image-convert/

## Pro Brush
![Pro Brush](https://github.com/Eroxen/MC-Paint-legacy/blob/main/media/pro_brush.jpg?raw=true)

The Pro Brush is a currently WIP item and is not obtainable in survival. If you want to test it out though, you can give it to yourself using /function mcpaint:give/pro_brush. The Pro Brush is meant to make painting easier, while not being required to get started.
Features:
Better right-click detection. It is secretly a retextured Shield, so that I can detect right-clicks every tick instead of every 4 ticks. This comes at the cost of not being able to detect left-clicks.
You can use f (swap item with offhand) as a shortcut to the undo and redo buttons.
You can use q (drop item) to cycle tools and sub-tools

# Settings
You can use `/trigger mcpaint.settings` to open the settings menu. In here, you can:
- Disable messages when throwing eggs (server-wide)
- Toggle using advancements to detect interactions (server-wide)
- Disable the resource pack message sent when joining the world (per player)

# Known Bugs
When you load into a server or singleplayer world without already having the resource pack enabled, the paintings can appear shifted to the side. You can use /trigger mcpaint.reload to update nearby paintings, but if you would like to help purge this issue forever you can vote for this bug on Mojang's official bug tracker: https://bugs.mojang.com/browse/MC-263109


# Incompatibilities

- Vanilla Tweaks' DarkUI, wavy leaves, and wavy water can cause the paining's text to render as only shades of red (thanks to Bagel Boy for testing this).
- The popular datapack 'WASD library' breaks left- and right-click detection because it removes data from all interaction entities. This is an issue even if you load the aforementioned pack after MC Paint.


# Credit
Thanks to the following people for creating translations for MC Paint:
- ZeroIceBear: Chinese translations
- Rignchen: French translations
- Thedzudzu, Kotyarendj, and ArtemMinecraftMaps: Russian translations