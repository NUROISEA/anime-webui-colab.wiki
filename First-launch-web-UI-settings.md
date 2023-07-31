
![image](https://user-images.githubusercontent.com/120075289/227721719-7d3e364d-a854-4b55-bfc7-39151d618047.png)

Currently, there are two settings that would only take effect on a fresh launch of the colab.

- `webui_version`
- `extensions_version`

Changing those after you have run the cell won't do anything, you have to launch up a new colab session to try out the different options.

## `webui_version`

You can select 5 different versions of the web UI, `fallback`, `stable`, `latest`, `latest-dev`, and `ui-redesign`.

- `fallback` is the older version of `stable` which predates the first named version of the web UI
  - you can take a peek of the code in [my fork of the web UI](https://github.com/anime-webui-colab/stable-diffusion-webui/tree/23.03.14)
  - some extensions *might not work* in the future if choosing this version

- `stable` uses a version I deem to be stable and will not cause any major annoyance/problems;

- `latest` is the version pulled straight out of the [main web UI repository](https://github.com/AUTOMATIC1111/stable-diffusion-webui), you will use the latest changes of the web UI,

- `latest-dev` same as above, but is pulled directly from the [dev branch](https://github.com/AUTOMATIC1111/stable-diffusion-webui/tree/dev) of the web UI, bugs/problems will have a greater chance of happening since you are literally on the cutting edge of development; and,

- `ui-redesign` is a [fork of the web UI](https://github.com/anapnoe/stable-diffusion-webui-ux) where the interface is overhauled and built from the ground up, the UI looks really nice but it might have some bugs since you are using the latest version of this one too. (maybe I will create a stable-ui-redesign, idk)

## `extensions_version`

It has 5 options, `none`, `lite`, `stable`, `latest`, and `experimental`

- `none` installs, well, no extensions
    - using `none` will break the [tunnels](https://github.com/NUROISEA/anime-webui-colab/wiki/Using-different-tunnels) option
    - use `gradio` (will get fixed, soon™)

- `lite` only installs extensions that doesn't add fancy features, currently these are the only extensions installed with `lite`:
    - [batchlinks](https://github.com/etherealxx/batchlinks-webui),
    - [image browser](https://github.com/AlUlkesh/stable-diffusion-webui-images-browser),
    - [tagcomplete](https://github.com/DominikDoom/a1111-sd-webui-tagcomplete), and
    - [tunnels](https://github.com/camenduru/sd-webui-tunnels)

- `stable` installs extensions that doesn't have any major bugs (that I saw anyway) that does along with the stable version of the web UI
   - you can find the installed extensions [here](https://github.com/NUROISEA/anime-webui-colab#extensions)
   - installs from my fork of the extensions
   - you can see all of my extension forks in this [GitHub organization](https://github.com/orgs/anime-webui-colab/repositories?q=ext&type=all&language=&sort=name)

- `latest` installs the same extensions in `stable` but instead of pulling from my fork it fetches the latest possible version
   - higher chance of bugs
   - two exceptions:
       - [aspect-ratio-preset](https://github.com/alemelis/sd-webui-ar): updating will lose my presets
       - [tunnels](https://github.com/camenduru/sd-webui-tunnels): the [latest version](https://github.com/Bing-su/sd-webui-tunnels) uses python 3.11 syntax and the [fork](https://github.com/camenduru/sd-webui-tunnels) is optimized on their [colabs](https://github.com/camenduru/stable-diffusion-webui-colab)

- `experimental` will install everything in the `latest` plus other extensions that I find interesting
    - ***things will break!*** do not shout at me when things caught in fire lol
    - extensions here are not permanent, will change in random times
    - testing ground on if i can add more extensions to the `stable` group