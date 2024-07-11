This page contains the documentation for the Lua effect API.

For instructions on how to create an effect and submit it to the Steam Workshop, see [Workshop](Workshop).

By default, the Lua templates are set up to use localization. See [Localization](Localization) for more information.

## Querying

The Lua effect API allows your effect to define its own custom settings that can be configured by the user.

Alongside settings, libraries are available. These are media directories that can be accessed directly from the software's UI.

### Settings

When writing the `Query()` function, you can define your own settings by adding them to the `settings` table.

```lua
["settings"] = {
    {
        ["name"] = "Display Name",
        ["value"] = "Example",
        ["type"] = "label"
    },
    {
        ["name"] = "Description",
        ["value"] = "An example effect.",
        ["type"] = "label"
    },
    {
        ["name"] = "Test Setting",
        ["tooltip"] = "A test toggle switch.",
        ["value"] = "0",
        ["type"] = "bool"
    }
}
```

The setting `Display Name` will be shown to the user in the root **Effects** tab and will not show in the settings menu. Do not append `Effect` to the end of the display name, as this will be done automatically when uploading to the [Steam Workshop](Workshop).

`Description` and other `label` type settings will be used as the default description when uploading the effect to the Steam Workshop, alongside showing in the settings menu.

The `tooltip` key appears when hovering over the setting.

`Test Setting` will be shown as a toggle switch in the settings menu.

#### Setting Types

| Type | Description |
| ---- | ----------- |
| `int` `integer` `number` | A text entry box ![Text Entry](https://i.imgur.com/Wf9eeqF.png) that only accepts numbers. |
| `float` `double` `decimal` | A text entry box ![Text Entry](https://i.imgur.com/Wf9eeqF.png) that only accepts decimals. |
| `alphabetic` `alphabetical` `alphabet` | A text entry box ![Text Entry](https://i.imgur.com/Wf9eeqF.png) that only accepts letters. |
| `alphanumeric` `alphanumeral` `alphanumerical` | A text entry box ![Text Entry](https://i.imgur.com/Wf9eeqF.png) that only accepts letters and numbers. |
| `string` `text` | A text entry box ![Text Entry](https://i.imgur.com/Wf9eeqF.png) that only accepts letters, numbers, and spaces. |
| `bool` `boolean` `switch` | A toggle switch ![Toggle Switch (On)](https://i.imgur.com/3lDUPB2.png) ![Toggle Switch (Off)](https://i.imgur.com/a0bzOmB.png)  with only two states, `0` and `1`. |
| `label` | A label that cannot be changed by the user. |
| `any` | A text entry box ![Text Entry](https://i.imgur.com/Wf9eeqF.png) that accepts any character. |

### Libraries

Libraries are media directories that let the user easily import media for use in the effect.

When writing the `Query()` function, you can define your own libraries by adding them to the `libraries` table.

```lua
["libraries"] = {
{
    ["name"] = "Example",
    ["tooltip"] = "Example video clips",
    ["path"] = "example",
    ["type"] = "video"
}
```

`name` is the name of the library that will be shown to the user in the **Library** tab.
`tooltip` is the tooltip that will be shown to the user when hovering over the library.
`path` is the internal file folder name that will be used to store the library.
`type` is the type of media that the library will contain. This can be `video` or `audio`.

#### Usage

Libraries can be accessed from the `functions` table.

```lua
local music = functions.getRandomLibraryFile("audio", "music")
```

This will return a placeholder value, not the direct file path.

Running commands with this placeholder value will internally use the correct file path.

### User Consent

For privileged functions, you must specify intents that the user must consent to before the effect can be used.

When writing the `Query()` function, you can define your own intents by adding them to the `intents` table.

```lua
["userconsent"] = {
    ["consents"] = {
        {
            ["flag"] = "ExecutePrograms",
            ["params"] = {
                "yt-dlp"
            }
        },
        {
            ["flag"] = "DownloadFiles",
            ["params"] = {
                "http://example.com/example.mp4",
            }
        },
        {
            ["flag"] = "AddToLibrary",
            ["params"] = {
                "rickastley_nevergonnagiveyouup.mp3"
            }
        },
    }
}
```

`consents` is a list of intents shown to the user when the effect is first loaded.

Updating this table at any time will require users to re-consent to the effect.

#### Intents

| Intent | Description |
| ------ | ----------- |
| `ExecutePrograms` | Allows the effect to execute programs on the user's computer. |
| `DownloadFiles` | Allows the effect to download files from the internet. |
| `AddToLibrary` | Allows the effect to add files to the user's library. |

You must specify a list of parameters for each intent.

These are either file paths or URLs and are shown to the user when the effect needs consent.

**Note: Do not use `cdn.discordapp.com` as a download URL. Discord links expire after a short period of time.**

#### Usage

Here is an example of how to use download a video from YouTube and an audio file from a URL, adding them to the user's library.

```lua
if not functions.libraryHasFile("audio", "music", "rickastley_nevergonnagiveyouup.mp3") then
    functions.executeProgram("yt-dlp", "https://www.youtube.com/watch?v=dQw4w9WgXcQ --extract-audio --audio-format mp3 --audio-quality 0 --output \"rickastley_nevergonnagiveyouup.%(ext)s\"")
    functions.addToLibrary("audio", "music", "rickastley_nevergonnagiveyouup.mp3")
end
if not functions.libraryHasFile("audio", "sfx", "sample-3s.wav") then
    functions.downloadFile("https://download.samplelib.com/wav/sample-3s.wav", "audio", "sfx")
end
```

## Global Functions

All effects must implement the following global functions:

### Query

This function is called when the effect is first loaded.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `localeName` | `string` | The current locale name. See [Localization](Localization). |
| `localizationTokens` | `table` | The localization tokens for the current locale. See [Localization](Localization). |

#### Return Value: `table`

### StartGeneration

This function is called when the effect is started.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `table` | The options table passed to the effect. See [options](#options). |
| `pluginSettings` | `table` | The plugin settings table passed to the effect. See [pluginSettings](#pluginSettings). |
| `functions` | `table` | The global functions table. See [functions](#functions). |

#### Return Value: `boolean`

### PostCommand

This function is called after each asynchronous command is run.

Usually this is used to run command-line programs such as FFmpeg or ImageMagick.

You must use the `commandIndex` parameter to continue processing your effect after using a command.

```lua
if commandindex == 1 then
    functions.runFFmpeg("-i \"" .. temp .. "\" -vf negate -preset veryfast -y \"" .. temp2 .. "\"")
elseif commandindex == 2 then
    functions.runFFmpeg("-i \"" .. temp2 .. "\" -vf hue=s=0 -preset veryfast -y \"" .. options.outputVideo .. "\"")
end
```

The above example shows how to run two commands in sequence.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `commandIndex` | `number` | The index of the command that was run. |
| `outputResult` | `string` | The output of the command. |
| `errorResult` | `string` | The error output of the command. |
| `options` | `table` | The options table passed to the effect. See [options](#options). |
| `pluginSettings` | `table` | The plugin settings table passed to the effect. See [pluginSettings](#pluginSettings). |
| `functions` | `table` | The global functions table. See [functions](#functions). |

#### Return Value: `nil`

### StopGeneration

This function is called after all commands have been processed.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `table` | The options table passed to the effect. |
| `pluginSettings` | `table` | The plugin settings table passed to the effect. |
| `functions` | `table` | The global functions table. |

#### Return Value: `boolean`

## Parameters

These parameters are passed to each function.

### options

Contains global options for the video generator.

| Key | Type | Description |
| --- | ---- | ----------- |
| `width` | `number` | The width of the image. |
| `height` | `number` | The height of the image. |
| `inputVideo` | `string` | The path to the input video. |
| `outputVideo` | `string` | The path to the output video. |
| `localeName` | `string` | The current locale name. See [Localization](Localization). |
| `localizationTokens` | `table` | The localization tokens for the current locale. See [Localization](Localization). |

### pluginSettings

This table contains user-configurable settings for the plugin.

All settings are keyed by their name with their value returned as a `string`.

See: [Querying](#querying-and-libraries)

### functions

This table contains helper functions for the effect.

All inputs are sanitized to only work inside of the effect's working directory.

| Key | Return Type | Description | Arguments | Privilege |
| --- | ----------- | ----------- | --------- | --------- |
| `runFFmpeg` | `nil` | Runs FFmpeg with the given arguments. | `string`: The arguments to pass to FFmpeg. This command uses `PostCommand`. | N/A |
| `runFFprobe` | `nil` | Runs FFprobe with the given arguments. | `string`: The arguments to pass to FFprobe. This command uses `PostCommand`. | N/A |
| `runMagick` | `nil` | Runs ImageMagick with the given arguments. | `string`: The arguments to pass to ImageMagick. This command uses `PostCommand`. | N/A |
| `randomDouble` | `double` | Returns a random double between the given values. | `number`: The minimum value. `number`: The maximum value. | N/A |
| `randomInt` | `int` | Returns a random integer between the given values. | `number`: The minimum value. `number`: The maximum value. | N/A |
| `randomBool` | `bool` | Returns a random boolean. | `nil` | N/A |
| `folderCreate` | `nil` | Creates a folder at the given path. | `string`: The folder's name. | N/A |
| `fileCopy` | `nil` | Copies a file from the first path to the second path. | `string`: The source file's name. `string`: The destination file's name. | N/A |
| `fileDelete` | `nil` | Deletes a file at the given path. | `string`: The file's name. | N/A |
| `fileMove` | `nil` | Moves a file from the first path to the second path. | `string`: The source file's name. `string`: The destination file's name. | N/A |
| `fileExists` | `bool` | Returns whether or not a file exists at the given path. | `string`: The file's name. | N/A |
| `fileWrite` | `nil` | Writes the given text to a file at the given path. | `string`: The file's name. `string`: The text to write. | N/A |
| `folderExists` | `bool` | Returns whether or not a folder exists at the given path. | `string`: The folder's name. | N/A |
| `enumerateFiles` | `function` | Iterator; returns a list of files in the given folder. | `string`: The folder's name. | N/A |
| `getRandomLibraryFile` | `string` | Returns a random file from the given library. | `string`: The library's root type. `string`: The library's internal folder name. | N/A |
| `ffmpegInstalled` | `bool` | Returns whether or not FFmpeg is installed. | `nil` | N/A |
| `ffprobeInstalled` | `bool` | Returns whether or not FFprobe is installed. | `nil` | N/A |
| `magickInstalled` | `bool` | Returns whether or not ImageMagick is installed. | `nil` | N/A |
| `libraryHasFile` | `bool` | Returns whether or not the given file exists in the library. | `string`: The library's root type. `string`: The library's internal folder name. `string`: The file's name. | N/A |
| `addToLibrary` | `nil` | Adds the given file to the library. | `string`: The library's root type. `string`: The library's internal folder name. `string`: The file's name. | `AddToLibrary` |
| `downloadFile` | `nil` | Downloads the given file from a URL. This command uses `PostCommand`. | `string`: The URL to download from. `string`: Optional, the library root type. `string`: Optional, the library internal folder name. | `DownloadFiles` (`AddToLibrary` if library is specified) |
| `executeProgram` | `nil` | Executes the given program with the given arguments. | `string`: The program's name. `string`: The arguments to pass to the program. | `ExecutePrograms` |


## Debugging

Using the `print` function will output to the **Console** section in the software.

This can be accessed by pressing F5 at any time.

### Color

By default, Lua printouts are blue.

You can override this by prefixing your string with a color code.

```lua
print("<[255,0,0]>This is red text!")
print("<[0,255,0]>This is green text!")
print("<[0,0,255]>This is blue text!")
```

Each color code is in the format of `[red,green,blue]`.
