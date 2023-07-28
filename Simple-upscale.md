### Upscale tab

![Screenshot 2023-07-27 194519](https://github.com/JasonS09/comfy_sd_krita_plugin/assets/47617351/93d2df04-0379-4763-9bca-8d825f5a1e08)

With the upscale tab, you'll be able to apply a latent or a upscale with the selected model/mode. The canvas will be resized to the new image size. Whether its a latent upscale or not depends on if you select a mode or a model. Upscaling with a model will run an upscale first, then the image will be downsized to the corresponding scale factor like in [this example.](https://raw.githubusercontent.com/comfyanonymous/ComfyUI_examples/master/2_pass_txt2img/hiresfix_esrgan_workflow.png).

**Note:** for a successful upscale, make sure there is no selection acive. Otherwise the upscaled image will be downsized to fit the selection.