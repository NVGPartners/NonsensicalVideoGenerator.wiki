This page contains the documentation for the Lua effect API.

For instructions on how to create an effect and submit it to the Steam Workshop, see [Workshop](Workshop).

## Querying and Libraries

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
        ["value"] = "A test toggle switch.",
        ["type"] = "bool"
    }
}
```

The setting `Display Name` will be shown to the user in the root **Effects** tab and will not show in the settings menu. Do not append `Effect` to the end of the display name, as this will be done automatically when uploading to the [Steam Workshop](Workshop).

`Description` and other `label` type settings will be used as the default description when uploading the effect to the Steam Workshop, alongside showing in the settings menu.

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

## Global Functions

All effects must implement the following global functions:

### Query

This function is called when the effect is first loaded.

#### Return Value: `table`

### StartGeneration

This function is called when the effect is started.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `options` | `table` | The options table passed to the effect. |
| `pluginSettings` | `table` | The plugin settings table passed to the effect. |
| `functions` | `table` | The global functions table. |

#### Return Value: `boolean`

### PostCommand

This function is called after each `run` command.

Because FFmpeg and other command-line tools are run asynchronously, this function is called after each command is finished.

You must use the `commandIndex` parameter to continue processing your effect.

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
| `options` | `table` | The options table passed to the effect. |
| `pluginSettings` | `table` | The plugin settings table passed to the effect. |
| `functions` | `table` | The global functions table. |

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
| `workingDirectory` | `string` | **Deprecated.** This will be removed in a future version. |

### pluginSettings

This table contains user-configurable settings for the plugin.

All settings are keyed by their name with their value returned as a `string`.

See: [Querying and Libraries](#querying-and-libraries)

### functions

This table contains helper functions for the effect.

All inputs are sanitized to only work inside of the effect's working directory.

| Key | Return Type | Description |
| --- | ----------- | ----------- |
| `runFFmpeg` | `nil` | Runs FFmpeg with the given arguments. |
| `runFFprobe` | `nil` | Runs FFprobe with the given arguments. |
| `runMagick` | `nil` | Runs ImageMagick with the given arguments. |
| `runYtDlp` | `nil` | **Deprecated.** This will be removed in a future version. |
| `randomDouble` | `double` | Returns a random double between the given values. |
| `randomInt` | `int` | Returns a random integer between the given values. |
| `randomBool` | `bool` | Returns a random boolean. |
| `folderCreate` | `nil` | Creates a folder at the given path. |
| `fileCopy` | `nil` | Copies a file from the first path to the second path. |
| `fileDelete` | `nil` | Deletes a file at the given path. |
| `fileMove` | `nil` | Moves a file from the first path to the second path. |
| `fileExists` | `bool` | Returns whether or not a file exists at the given path. |
| `fileWrite` | `nil` | Writes the given text to a file at the given path. |
| `folderExists` | `bool` | Returns whether or not a folder exists at the given path. |
| `enumerateFiles` | `function` | Iterator; returns a list of files in the given folder. |
| `getRandomLibraryFile` | `string` | Returns a random file from the given folder. |
| `ffmpegInstalled` | `bool` | Returns whether or not FFmpeg is installed. |
| `ffprobeInstalled` | `bool` | Returns whether or not FFprobe is installed. |
| `magickInstalled` | `bool` | Returns whether or not ImageMagick is installed. |
| `ytdlpInstalled` | `bool` | **Deprecated.** This will be removed in a future version. |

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
