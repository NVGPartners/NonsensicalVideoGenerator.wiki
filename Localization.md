This page is a reference for translators regarding the locale syntax.

Want to help translate Nonsensical Video Generator into your language? Check out [Contributing](#Contributing) for more information!

## Locale format

The `english.json` file contains all base English strings used in the application.

If a token does not exist in the user's chosen locale, the application will fall back to the English token.

```json
{
    "Metadata": {
        "LocalizedName": "Language (Region)",
        "FontLarge": "Munro",
        "FontSmall": "MunroSmall"
    },
    "Version0": {
        "Namespace:Token": "Localized text",
    }
}
```

The file is structured as follows:

| Field             | Description                                                             | Values                                              |
| ----------------- | ----------------------------------------------------------------------- | --------------------------------------------------- |
| `Metadata`        | Contains metadata about the locale file.                                |                                                     |
| `LocalizedName`   | The native name of the language and region (if applicable).             | `English (United States)`                           |
| `FontLarge`       | The font used for large text.                                           | `Munro`, `MunroSmall`, `LanaPixel`, `LanaPixelExtended`, `NotoSans`,  or `NotoSansExtended` |
| `FontSmall`       | The font used for small text.                                           | `Munro`, `MunroSmall`, `LanaPixel`, or `NotoSans`   |
| `Version`         | An entry of the string tokens, versions may change for specific tokens. | `Version0` is currently the only version supported. |

The name of the locale file should be in the format of `{API language code}.json`. For example, `english.json` is the English locale file.

Please refer to [Languages Supported on Steam](https://partner.steamgames.com/doc/store/localization/languages) to find the correct **API language code**.

If your language is not natively supported by Steam, please check the **Game Support Only** section of the Steamworks documentation as well. These languages won't allow NVG to apply the language automatically, but may be marked as supported in the Steam Store page.

Normally, NVG will apply your Steam language option as the default locale.

### Fonts

In English, French, and German, the `Munro` font is used for most text, while `MunroSmall` is used for smaller text.

Unfortunately, `Munro` does not support any other languages. In this case, `LanaPixel` should be used instead, with `NotoSans` available as a fallback if your language may be unreadable.

If a chosen font does not support a specific character, it will be replaced with a `?`.

> `LanaPixel` can be hard to read with non-Latin character sets, such as Chinese, Japanese, and Korean. Please consider using `NotoSans` if the text is too hard to read.

> For technical reasons, the Unicode IDs from `20080` to `65533` are not supported by `LanaPixel` and `NotoSans`. This includes many characters used in Chinese and Korean character sets. Use `LanaPixelExtended` or `NotoSansExtended` if your text appears as `?`.

### Tokens

Tokens are the keys used to reference strings in the application. They are case-sensitive and should not be changed.

The value of a token is the localized text that will be displayed in the application.

## Contributing

Before contributing a new locale, please check the [issues](https://github.com/KiwifruitDev/NonsensicalVideoGenerator/issues) and the [pull requests](https://github.com/KiwifruitDev/NonsensicalVideoGenerator/pulls) to see if someone else is already working on it.

Your Discord username will be used to grant you the **Translator** role in the [NVG Community Discord](https://discord.gg/8ppmspR6Wh), alongside being used to attribute you as a translator for your language in the credits for NVG.

### Creating a new locale

#### Creating the locale file and testing it
1. Open the `NonsensicalVideoGenerator` installation folder through Steam. This may be found at `C:\Program Files (x86)\Steam\steamapps\common\NonsensicalVideoGenerator`.
1. Navigate to the `locales` folder and select the `english.json` file. Copy and paste this file, then rename it to `{API language code}.json`.
1. Open the newly-created locale file with a text editor, such as Notepad, Notepad++, or [VS Code](https://code.visualstudio.com/).
1. Update the `LocalizedName` field with the native name of the language. Please refer to the Steamworks documentation for the native name, if available.
1. Translate as many tokens as you can, it's okay to leave out any tokens if desired.
1. Once translated, launch **Nonsensical Video Generator** through Steam and then open the **Options** tab. Click on the **Select Language** button.
1. Click on the button displaying the native name of your language. If this button does not appear, your locale file may contain [JSON errors](https://jsonformatter.org/json-parser).
1. Test to ensure your language is displaying in NVG properly. If any text characters are displaying as `?`, try changing the `FontLarge` and `FontSmall` fields as described in [Fonts](#fonts).
1. Once finished, remove any tokens that are not translated. This will allow NVG to fallback any untranslated text to English.

#### Submitting the locale file through GitHub
1. Visit the [KiwifruitDev/NonsensicalVideoGenerator](https://github.com/KiwifruitDev/NonsensicalVideoGenerator) GitHub repository.
1. Click on the **Fork** button in the top right corner of the repository page and then click **Create fork** on the next page.
1. Once forked, the new repository will open as `{YourGitHubUsername}/NonsensicalVideoGenerator`.
1. Navigate to the `locales` folder through GitHub and click **Add file** and then **Upload files**.
1. Drag and drop the `{API language code}.json` file to upload it. You can also choose it through the file picker.
1. Add a descriptive commit name, such as `Create French locale`.
1. Select the **Create a new branch for this commit and start a pull request.** option and type in a name for your branch. `kiwifruitdev-french-l10n` is a good example.
1. Click **Propose changes**, which will open the pull request composer. Once open, click on the **compare across forks** option.
1. For the base repository (left side), select `KiwifruitDev/NonsensicalVideoGenerator`. You should see `Able to merge` once selected.
1. Add a title and description. Please include your Discord username/tag in the pull request description.
1. Once finished, click **Create pull request** to submit your changes.

----------

### Updating an existing locale
1. Visit the [KiwifruitDev/NonsensicalVideoGenerator](https://github.com/KiwifruitDev/NonsensicalVideoGenerator) GitHub repository.
1. Click on the **Fork** button in the top right corner of the repository page and then click **Create fork** on the next page.
1. Once forked, the new repository will open as `{YourGitHubUsername}/NonsensicalVideoGenerator`.
1. Navigate to the `locales` folder through GitHub and open the `{API language code}.json` associated with the language you'd like to update.
1. Edit the file with any changes you'd like to make.
1. Add a descriptive commit name, such as `Update French locale to fix ...`.
1. Select the **Create a new branch for this commit and start a pull request.** option and type in a name for your branch. `kiwifruitdev-french-patch-1` is a good example.
1. Click **Propose changes**, which will open the pull request composer. Once open, click on the **compare across forks** option.
1. For the base repository (left side), select `KiwifruitDev/NonsensicalVideoGenerator`. You should see `Able to merge` once selected.
1. Add a title and description. Please include your Discord username/tag in the pull request description.
1. Once finished, click **Create pull request** to submit your changes.
