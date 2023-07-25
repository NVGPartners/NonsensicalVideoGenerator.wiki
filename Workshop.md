This page illustrates how to submit custom video/audio effects to the [Steam Workshop](https://steamcommunity.com/workshop/browse/?appid=2516360).

For further Lua documentation, see [Lua Documentation](Lua-Documentation).

## Prerequisites

- [Nonsensical Video Generator](https://store.steampowered.com/app/2516360/Nonsensical_Video_Generator/) installed on Steam.
- [Visual Studio Code](https://code.visualstudio.com/)

## Creating an Effect

Effects can easily be created using a template from within the software.

To do so, open **Nonsensical Video Generator** and head to the **Effects** tab.

Then, click on the **Workshop Effect Management** button to start the process.

![Workshop Effect Management Button](https://i.imgur.com/1LBAHIO.png) ![Workshop Effect Management Subpage](https://i.imgur.com/l0hXspA.png)

### Interactables

The following interactable controls are available:

- **Effect Name** ![Text Entry](https://i.imgur.com/Wf9eeqF.png)
    - The name of the effect. This will be used as the title of the effect in the Steam Workshop.
    - The title on the Steam Workshop will be suffixed by `Effect`. This does not affect the name or file name.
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

### Editing the Effect

Once created, the effect can be edited by clicking on its name in the effect list.

This will open `code` on your computer, which is the application name for **Visual Studio Code**.

##### See [**Prerequisites**](#prerequisites) for more information.

Your **Visual Studio Code** window should look like this:

<img src="https://i.imgur.com/kBSULID.png" width="50%" height="50%">

The built-in documentation of the non-minimal template should be enough to get you started.

The effect created by the template will perform a speed up or slow down with either an increase in contrast or inverted colors.

### Effect Settings and Libraries

The effect template uses the following settings:

- **Chance Roll** ![Text Entry](https://i.imgur.com/Wf9eeqF.png)
    - Out of 100, chance for which effect to apply.
    - This is what determines whether to slow down or speed up the video.
    - Default: `50`

No libraries are used by default, but if you are using any, you should add them to the `libraries` table in the `Query` function.

##### See the built-in documentation for more information.

### Testing the Effect

To test the effect, head back to **Nonsensical Video Generator**, head to the **Effects** tab, click on the **Workshop Effect Management** button, and then finally click **Reload All** ![Button](https://i.imgur.com/t7CLmjK.png) to update the effect libraries.

This page will be kept open when you visit a different tab, such as the **Generate** tab.

To test the effect, make sure it's the only effect enabled and then visit the **Generate** tab.

You might want to increase the **Effect Chance** ![Text Entry](https://i.imgur.com/Wf9eeqF.png) to make it more likely to appear.

Once ready, click on **Start Rendering** ![Button](https://i.imgur.com/t7CLmjK.png) to start the rendering process.

### Debugging the Effect

To view debugging and other useful information, press `F5` to open the console.

![Console](https://i.imgur.com/G0FHiGJ.png)

You can also keep the temporary effect working directory after rendering by setting `HiddenKeepTemporaryJobFolders` to `true` in `Options.json`

This will let you see which files were output by your effect.

There is also the `HiddenVerbose` option which when set to `true`, will output FFmpeg and other commands to the in-app console.

## Selecting Workshop Tags

Once you're happy with the effect, you can publish it to the Steam Workshop.

To do so, head to the **Effects** tab, click on your effect's **Settings** button, and then click on **Publish** ![Button](https://i.imgur.com/t7CLmjK.png).

You will be prompted to select a few tags with toggle switches ![Toggle Switch (Off)](https://i.imgur.com/a0bzOmB.png) next to them.

![Workshop Tags Subpage](https://i.imgur.com/EPA2kaT.png)

By default, the effect template would use the following tags:

- **Video** ![Toggle Switch (On)](https://i.imgur.com/3lDUPB2.png)
    - This effect applies contrast and color changes to the video.
    - Therefore, it is a video effect.
- **Audio** ![Toggle Switch (On)](https://i.imgur.com/3lDUPB2.png)
    - This effect primarily slows down or speeds up the video and audio.
    - Because the audio is affected, this is an audio effect.

No libraries are used by default, but if you are using any, you should select the appropriate tags.

### Publishing the Effect

After selecting tags, click on **Submit** ![Button](https://i.imgur.com/t7CLmjK.png) to choose a thumbnail and publish the effect.

By default, the effect template would use the following thumbnail:

![Thumbnail](https://i.imgur.com/Emt7IZh.png)

You can change this by selecting a different image otherwise.

The recommended thumbnail size is **256x256** or a larger square image.

## Viewing the Workshop Page

Once published, you can view the effect's workshop page by clicking on **View Workshop** ![Button](https://i.imgur.com/t7CLmjK.png) in the effect's **Settings**.

While it's optional, you may edit the description of the effect to better describe it.

See the [Remix Effect](https://steamcommunity.com/sharedfiles/filedetails/?id=3007116303) listing on the Steam Workshop for an example.

```bbcode
Remix Effect
```

```bbcode
Applies a stutter loop to the beat.
Uses the Remix library.

[h2]Default Media[/h2]
Press "Click to Download Media" in the Remix library and copy below:
[code]https://cdn.discordapp.com/attachments/1131732482404913163/1131785721590599731/300_this_is_sparta.mp3
https://cdn.discordapp.com/attachments/1131732482404913163/1131785720198090922/300_this_is_sparta_alt.mp3
https://cdn.discordapp.com/attachments/1131732482404913163/1131785720525230150/trance_v4.mp3
https://cdn.discordapp.com/attachments/1131732482404913163/1131785721154371585/trance_v4_alt.mp3[/code]
Then paste in the software to download them.
```

Listing library types and recommended media is not performed by the template.

You will need to do this yourself.

## Updating the Effect

To update the effect at any time, head to the **Effects** tab, click on your effect's **Settings** button, and then click on **Publish** ![Button](https://i.imgur.com/t7CLmjK.png) again.

If you see **View Workshop** ![Button](https://i.imgur.com/t7CLmjK.png), then the effect can be updated without creating a listing.

