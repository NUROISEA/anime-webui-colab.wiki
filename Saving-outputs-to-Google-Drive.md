It saves your generations to Google Drive directly. 

A QoL toggle so you don't have to run the next cell to zip the images and then be copied to Google Drive.

## `output_drive_folder`

By default it would be saved to `AI/Generated` folder in your drive, which looks like so:

![image](https://user-images.githubusercontent.com/120075289/222421096-75ef49d1-c81e-4468-9f8f-e37043e8cf29.png)

Inside that, there would be an `outputs` folder containing every generation you have done. It mirrors the file structure of the WebUI, and it is the same layout of the `.zip` files you have downloaded using the 💾 `Saving images` cell on the colab.

## The 💾 `Saving images` cell

If you have this enabled, this would be rendered useless (as of 2023-03-02) since you already have it in your drive.

If you wish to download them as a `.zip` you can go to your Drive, go to the `outputs` folder and enter any of the following folders:

![image](https://user-images.githubusercontent.com/120075289/222422813-c78e6576-d41c-411a-838a-fd5d865d1bca.png)


- `txt2img-images` would contain your generations one by one
- `txt2img-grids` would contain the grids of images if you use batch count/size
- `saved` would contain the images that you clicked saved on
- `img2img-images` would contain your image to image generations one by one
- `img2img-grids` would contain the grids of image to image generations if you use batch count/size
- `extras-images` would contain images that you upscaled/cropped using the extras tab of the web ui

Upon entering you would see a folder which is the date, right click on it and download as zip. 


=https://user-images.githubusercontent.com/120075289/222424263-e299df67-e8a0-4566-a1ae-bf295b482960.mp4


