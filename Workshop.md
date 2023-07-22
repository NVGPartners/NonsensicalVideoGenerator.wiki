This page illustrates how to submit custom video/audio effects to the [Steam Workshop](https://steamcommunity.com/workshop/browse/?appid=2516360).

## Prerequisites

* [Nonsensical Video Generator](https://store.steampowered.com/app/2516360/Nonsensical_Video_Generator/) installed on Steam.

## Creating an Effect

Effects can easily be created using a template from within the software.

To do so, open **Nonsensical Video Generator** and head to the **Effects** tab.

Then, click on the **Workshop Effect Management** button to start the process.

![Workshop Effect Management Button](https://i.imgur.com/1LBAHIO.png) ![Workshop Effect Management Subpage](https://i.imgur.com/l0hXspA.png)

### Interactables

The following interactable controls are available:

- **Effect Name** ![Text Entry](https://i.imgur.com/Wf9eeqF.png)
    - The name of the effect. This will be used as the title of the effect in the Steam Workshop and will be suffixed by "Effect".
    - Default: `My Effect`
- **Effect File Name** ![Text Entry](https://i.imgur.com/Wf9eeqF.png)
    - The internal name of the effect. This will be used as the name of the effect's folder and file under a `.lua` extension.
    - Default: `myeffect`
- **Minimal Template** ![Toggle Switch (Off)](https://i.imgur.com/a0bzOmB.png)
    - Toggles whether to use the minimal template or not.
    - Default: `Off`
- **Back** ![Button](https://i.imgur.com/t7CLmjK.png)
    - Returns to the **Effects** tab.
- **Reload All** ![Button](https://i.imgur.com/t7CLmjK.png)
    - Removes all effect libraries, updates Steam Workshop subscriptions, and re-queries Lua scripts.
    - This should be pressed after updating the effect script as they are only run once otherwise.
- **Create** ![Button](https://i.imgur.com/t7CLmjK.png)
    - Creates the effect using the specified parameters and returns to the **Effects** tab.

