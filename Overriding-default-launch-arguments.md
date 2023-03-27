> This option is only visible for the "[Provide your own](https://colab.research.google.com/github/NUROISEA/anime-webui-colab/blob/main/notebooks/provide_your_own_models.ipynb)" notebook, but you can still do this [manually](#manual-override) on any notebooks.

![image](https://user-images.githubusercontent.com/120075289/227940950-402c4f35-6b8d-4083-9c46-93ccd2cd6aa1.png)

By default, all of the [colab notebooks](https://github.com/NUROISEA/anime-webui-colab#-notebooks) launches the web UI with the following arguments:

  - `--xformers`
  - `--lowram`
  - `--no-hashing`
  - `--enable-insecure-extension-access`
  - `--no-half-vae`
  - `--disable-safe-unpickle`
  - `--opt-channelslast`
  - `--gradio-queue`

But if you wish to not use any of those or want to have greater control to the web UI you can enter your own arguments of choice. Do note that there are some arguments you cannot remove/change to not break the colab (I blame myself), these are the ff:

 - `--ckpt <model path>`
 - `--vae-path <vae path>`
 - `--share` or `--ngrok <token>` or `--remotemoe` or `--localhostrun` or `--cloudflared`
 - `--ngrok_region <region>` (if you have ngrok enabled)

Leaving this blank will launch the web UI with my predefined arguments.

Go to the web UI's wiki about "[Command line arguments](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Command-Line-Arguments-and-Settings)" to see what available arguments you can use.

## Manual override

The rest of the notebooks do not have a textbox to easily change the arguments, you have to embrace your coding spirit to do so. Here are the steps to do so:

1. Click on "Show code"
<details><summary>Show code location</summary>

![image](https://user-images.githubusercontent.com/120075289/227943175-5031cbe7-e6ec-4619-8ad4-c15db89fd863.png)

</details>

2. Locate `arg_list = utility.arguments` (line numbers might be different)
<details><summary>Code location</summary>

![image](https://user-images.githubusercontent.com/120075289/227943491-65ab2a10-c6f7-428c-bc6d-943a141cd476.png)

</details>

3. Enter a new line and enter the following snippet of code:
```
default_override="",
```
<details><summary>Your code should look like this</summary>

**Remember to match the indentation!!**

![image](https://user-images.githubusercontent.com/120075289/227943876-7942383a-3203-44b1-abd0-885db383920d.png)

</details>

4. Enter your chosen arguments, and then run the cell