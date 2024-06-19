> [!NOTE]
> This page describes unreleased features.

MC Paint allows you to share paintings between worlds by encoding the data in a [base64](https://en.wikipedia.org/wiki/Base64) text format that can be copied and shared freely. This feature was added in MC Paint v1.2.

## Encoding paintings into base64
<p align="center">
<img src="https://github.com/Eroxen/MC-Paint-datapack/blob/wiki_assets/img/encode_as_base64.png?raw=true" alt="Encoding" width="600"/>
<br>
<em>A progress bar showing after pressing the encode button.</em>
</p>

To encode your paintings as a base64 code, go to the Files menu in the [[Studio]] and press the Encode button. After the encoding has finished, a window will pop up that lets you copy the code to either the clipboard or a Book and Quill in your offhand.

## Decoding base64 into paintings
<p align="center">
<img src="https://github.com/Eroxen/MC-Paint-datapack/blob/wiki_assets/img/decode_base64.png?raw=true" alt="Decoding" width="600"/>
<br>
<em>A progress bar showing after pressing the decode button.</em>
</p>

To decode a base64 code into a painting, paste it into a Book and Quill and go to the Import Code menu in the [[Studio]]. Most codes do not fit on a single page of a Book and Quill, so you should paste the different parts of the code onto separate pages. After the decoding has finished, press the green checkmark to add the painting to your database.

## Uploading images
<p align="center">
<img src="https://github.com/Eroxen/MC-Paint-datapack/blob/wiki_assets/img/image_converter.png?raw=true" alt="Image Converter" width="600"/>
<br>
<em>The online MC Paint Image Converter.</em>
</p>

If you want to add images from your computer into Minecraft, you can do so using the [online image converter](https://eroxen.github.io/MC-paint-image-convert/). Here, you can upload images to generate the base64 code which you can paste into a Book and Quill. If you have cheats enabled and you are feeling too lazy to copy each of the pages individually, you can also get a `/give` command that gives you a book with all the pages filled.

## Admin settings
Since the importing feature can also be used to add distasteful images to the world, it can be disabled for all players in the server settings. These can be accessed using `/function mcpaint:_/server_settings`.
