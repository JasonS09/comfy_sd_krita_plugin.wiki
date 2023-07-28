### Controlnet tab

![Screenshot 2023-07-27 200848](https://github.com/JasonS09/comfy_sd_krita_plugin/assets/47617351/31065974-1365-4bc6-a447-1bd6b7959880)

This plugin supports multi-controlnet and image preprocessing. In this tab, select the unit you'd like to work on from the dropdown list at the top. There is a layout for each different unit and a maximum of 10 controlnet units to work with. To enable this unit for the next generation, simply check the _Enable Controlnet {unit}_ at the top. You'll be able to select the preprocessor, model, guidance start, guidance end of each unit. Preprocessor options come straight from each node data in [Fannovel16's ComfyUI controlnet preprocessors](https://github.com/Fannovel16/comfy_controlnet_preprocessors).

Regarding the images, users have three options: 

* Import an image to preprocess (or use as annotator if no preprocessor is selected).
* Paste an image from clipboard (useful if you want part of an image in another Krita document).
* If no image is imported or pasted, the current selection will be used as input.

The refresh button refresh the options from the server (**it's not done automatically!**)

If you hit preview annotator, ComfyUI will return the annotator preview. Users will also be able to copy that result to clipboard an paste to the canvas for composition.

To run controlnet, simply run txt2img, img2img or inpainting as normal with at least one unit enabled. All the nodes for each controlnet unit will be added and chained in the workflow.