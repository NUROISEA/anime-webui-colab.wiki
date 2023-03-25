
![image](https://user-images.githubusercontent.com/120075289/227722746-cbc94712-13cd-409f-99b1-ecd94c55b5c5.png)


## Tunnel links
| Tunnel name | Tunnel link format | Example image | 
| --- | --- | :---: |
| gradio | `gradio.live` | ![image](https://user-images.githubusercontent.com/120075289/221405174-045d5c56-a52e-4f19-b65b-f65e392f47f4.png) |
| ngrok | `ngrok.io` | ![image](https://user-images.githubusercontent.com/120075289/221405503-868b1152-92ea-46cb-9864-a242699f1028.png) |
| cloudflared | `trycloudflare.com` | ![image](https://user-images.githubusercontent.com/120075289/221405072-8850b3cf-e130-449e-99cc-7ef613cdebd5.png) |
| localhostrun | `lhr.life` | ![image](https://user-images.githubusercontent.com/120075289/221404953-ec6a9ff9-3c2a-4907-8c70-66fcb3fafac6.png) |
| remotemoe | `remote.moe` | ![image](https://user-images.githubusercontent.com/120075289/221405122-ad8d08bd-d282-449b-a90c-48de74757286.png) |

## Why use a different tunnel?

Gradio has a limitation where the images would not show up if you used hires, since for some reason Gradio has trouble with images larger than 2MB. (this also causes your UI to "lock up", and not be able to do anything.)

Another uncommon occurrences is you would disconnect out of nowhere and it would render the entire UI frozen. You will need to refresh the page and/or restart the cell.

## Which tunnel is better?

---->> **ngrok** <<----

If you don't already have a ngrok token, you can follow [this guide](https://github.com/NUROISEA/anime-webui-colab/wiki/Using-ngrok).

If you cant be bothered to get an ngrok token, I recommend remotemoe. :)

The other two are okay, but sometimes they might be slow, depending on how far away is the Google Colab servers from your geographical location.

Gradio is fine if you are just doing some quick prompting experiments and don't use high resolutions as often.

`ngrok >> remotemoe >> cloudflared or localhostrun >> gradio`
