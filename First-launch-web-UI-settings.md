
![image](https://user-images.githubusercontent.com/120075289/227721719-7d3e364d-a854-4b55-bfc7-39151d618047.png)

Currently, there are two settings that would only take effect on a fresh launch of the colab.

- `webui_version`
- `extensions_version`

Changing those after you have run the cell won't do anything, you have to launch up a new colab session to try out the different options.

## `webui_version`

You can select 3 different versions of the web UI, `stable`, `latest`, and `ui-redesign`.

- `stable` uses a version I deem to be stable and will not cause any major annoyance/problems;

- `latest` is the version pulled straight out of the [main web UI repository](https://github.com/AUTOMATIC1111/stable-diffusion-webui), you will use the latest changes of the web UI, bugs/problems will have a greater chance of happening since you are literally on the cutting edge of development; and,

- `ui-redesign` is a [fork of the web UI](https://github.com/anapnoe/stable-diffusion-webui-ux) where the interface is overhauled and built from the ground up, the UI looks really nice but it might have some bugs since you are using the latest version of this one too. (maybe I will create a stable-ui-redesign, idk)

## `extensions_version`

It has also 3 options, `stable`, `latest`, `experimental`

- `stable` and `latest` same description as written above,

- `experimental` will have extensions not in the two above, and I will put here random extensions I find interesting and it might cause problems with the web UI, well it's an *experiment* afterall ;)