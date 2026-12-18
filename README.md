# playback-i18n

[![Valid Translations](https://github.com/epilogue-co/playback-i18n/actions/workflows/validate-translations.yml/badge.svg)](https://github.com/epilogue-co/playback-i18n/actions/workflows/validate-translations.yml)

## Translation status

| Language               | Type          | Complete    | Missing Strings  |
| ---------------------- | ------------- | --------    | ---------------  |
| 🇳🇱 Dutch                 | AI            | ✅           | 0                |
| 🇫🇷 French                | AI            | ✅           | 0                |
| 🇩🇪 German                | AI            | ✅           | 0                |
| 🇬🇷 Greek                 | AI            | ✅           | 0                |
| 🇮🇹 Italian               | AI            | ✅           | 0                |
| 🇯🇵 Japanese              | AI            | ✅           | 0                |
| 🇰🇷 Korean                | AI            | ✅           | 0                |
| 🇧🇷 Portuguese (Brazil)   | AI            | ✅           | 0                |
| 🇷🇴 Romanian              | AI            | ✅           | 0                |
| 🇨🇳 Simplified Chinese    | AI            | ✅           | 0                |
| 🇪🇸 Spanish               | AI            | ✅           | 0                |
| 🇸🇪 Swedish               | AI            | ✅           | 0                |

## Translation files (i18n)

All translation modifications need to be created on a separate branch by running the following commands:

```Bash
git checkout -b i18n/update-ja-translation
```

You will need to change the name of the branch accordingly. Once your work is done you need to run `git push` and create a PR out of the changes.

### Shared terminology

Playback and Playback OS use these catalogs. Follow desktop Playback for terminology, tone and how you address the player. When the same control appears in both apps, start with the desktop label. Adjust grammar and length for the screen. Use the actual label when referring to a control in help or an error message.

- Keep product names such as Playback, Playback OS, GB Operator, SN Operator and Link Cable unchanged.
- Keep the emulator term `core` in Latin script. Use natural local plurals and endings. For example, Romanian uses `core-uri` and calls a cartridge a `casetă`.
- Distinguish an in-game save from an emulator save state. Keep the achievement milestone Mastered distinct from Hardcore mode.
- Preserve Qt placeholders, plural forms and intentional whitespace. Check short labels in their controls.

A scan of one app can mark the other app’s messages as vanished. Check both source trees before removing a translation.

### 🖼️ Updating translation files with a GUI

Download and install QtLinguist, use it to edit the translation files.

You can download it from [here](https://download.qt.io/linguist_releases/) for Windows. For other OSes you'll need to download Qt6 via a package manager or the online installer Qt provides.

### 📝 Updating translation files with a code editor

> [!Tip]
> Use XML Syntax highlighting for a great visual feedback.

In order to translate an `unfinished` entry:

```XML
<message>
    <location filename="../src/CartDetailsWidget.cpp" line="27"/>
    <source>Unofficial cartridge</source>
    <translation type="unfinished"></translation>
</message>
```

You need to update the `translation` XML property by removing the `unfinished` value:

```XML
<message>
    <location filename="../src/CartDetailsWidget.cpp" line="27" />
    <source>Unofficial cartridge</source>
    <translation>非公式カートリッジ</translation>
</message>
```

If you're correcting a translation, you can simply update the contents inside the `translation` XML tag.

### ⚙️ Optional compilation

Once you're done updating all entries you need to recompile the translation file and generate a `qm` file by running the command:

```Bash
lrelease i18n/main_ja.ts i18n/main_ja.qm
```
