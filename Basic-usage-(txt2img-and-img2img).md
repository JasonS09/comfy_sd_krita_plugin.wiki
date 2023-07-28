### Txt2img tab

![Screenshot 2023-07-27 190138](https://github.com/JasonS09/comfy_sd_krita_plugin/assets/47617351/f4854ff4-1b8d-45db-ba15-671be69851a5)

In the txt2img tab, you'll be able to set the positive prompt, negative prompt (required) and other generation paremeters as usual. Other options you will find:

* Enable custom workflow: to be explained in custom workflows section.
* Get workflow: to be explained in custom workflows section.
* Denoising strength (highres fix): this option will allow you to set the denoising strength of the second pass when the image gets automaticaly upscaled. 

To generate, select an area of the canvas then click the "Start txt2img" button at the bottom. In it's basic form, the plugin will run a basic txt2img workflow under the hood, with an additional second pass if base, max and upscaler has been set.

### Img2img tab

The img2img tab is the same as txt2img tab. The only difference is that it's going to take the current selection as input image. You can set the denoising strength to tweak how much you want that specific area to change. **The same denoise value will be used in the second pass if upscaling is enabled** unless denoise is 1, then it will automatically be set to `0.30`. It's recommended to use lower values for denoise.