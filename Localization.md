Want to help translate Nonsensical Video Generator into your language?

This page is a reference for translators.

## Locale Format

The `en_us.json` file contains all base English strings used in the application.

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

| Field             | Description                                                               | Values                                |
| ----------------- | ------------------------------------------------------------------------- | ------------------------------------- |
| `Metadata`        | Contains metadata about the locale file.                                  |                                       |
| `LocalizedName`   | The native name of the language and region (if applicable).               | `English (United States)`             |
| `FontLarge`       | The font used for large text.                                             | `Munro`, `MunroSmall`, or `LanaPixel` |
| `FontSmall`       | The font used for small text.                                             | `Munro`, `MunroSmall`, or `LanaPixel` |
| `Version`         | An entry of the string tokens, versions may change for specific tokens.   | `Version0`, `Version1`, etc.          |

The name of the locale file should be in the format of `{language code}_{region code}.json`. For example, `en_us.json` is the English (United States) locale file.

Please refer to the [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) and [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) standards for language and region codes.

### Fonts

Normally, the `Munro` font is used for most text, while `MunroSmall` is used for smaller text.

Unfortunately, `Munro` does not support languages with non-Latin characters. In this case, `LanaPixel` should be used instead.

If a font does not support a specific character, it will be replaced with a `?`.

For technical reasons, the Unicode IDs from `20080` to `65533` are not supported by `LanaPixel`. This range includes many characters for Chinese and Korean languages. If popular demand arises, a new font will be added to support these characters.

### Tokens

Tokens are the keys used to reference strings in the application. They are case-sensitive and should not be changed.

The value of a token is the localized text that will be displayed in the application.

## Contributing

Before contributing a new locale, please check the [issues](https://github.com/KiwifruitDev/NonsensicalVideoGenerator/issues) and the [pull requests](https://github.com/KiwifruitDev/NonsensicalVideoGenerator/pulls) to see if someone else is already working on it.

1. Fork this repository.
1. Create a new branch under your fork named `locale_{language code}_{region code}`.
1. Copy the `en_us.json` file and rename it to `{language code}_{region code}.json`.
1. Update the `LocalizedName` field with the native name of the language and region.
1. Update the `FontLarge` and `FontSmall` fields if necessary.
1. Translate as many tokens as you can.
1. Test in NVG to ensure that the text fits in the UI. See [Testing](#testing) for more information.
1. Remove any tokens that are not translated, this will allow the application to fall back to English.
1. Submit a pull request to the `main` branch of this repository and describe the changes you made.

Please include your Discord name/tag in the pull request description if you would like to earn a special role in the [Nonsensical Video Generator Discord](https://discord.gg/8ppmspR6Wh).

Also, indicate if you would like to be credited in the application's credits.

## Testing

To test your locale, you can run NVG with `-locale {language code}_{region code}`.

You must place the locale file in the `locales` folder of NVG's installation directory.
