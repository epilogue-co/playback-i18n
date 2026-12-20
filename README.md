# playback-i18n

[![Valid Translations](https://github.com/epilogue-co/playback-i18n/actions/workflows/validate-translations.yml/badge.svg)](https://github.com/epilogue-co/playback-i18n/actions/workflows/validate-translations.yml)

Translations for Playback and Playback OS, as Qt Linguist `.ts` files.

## Translation status

| Language               | Type          | Complete    | Missing Strings  |
| ---------------------- | ------------- | --------    | ---------------  |
| 🇳🇱 Dutch                 | 64% AI        | ✅           | 0                |
| 🇫🇷 French                | 64% AI        | ✅           | 0                |
| 🇩🇪 German                | 67% AI        | ✅           | 0                |
| 🇬🇷 Greek                 | 54% AI        | ✅           | 0                |
| 🇮🇹 Italian               | 67% AI        | ✅           | 0                |
| 🇯🇵 Japanese              | 65% AI        | ✅           | 0                |
| 🇰🇷 Korean                | 65% AI        | ✅           | 0                |
| 🇧🇷 Portuguese (Brazil)   | 65% AI        | ✅           | 0                |
| 🇵🇹 Portuguese (Portugal) | 83% AI        | ✅           | 0                |
| 🇷🇴 Romanian              | 64% AI        | ✅           | 0                |
| 🇨🇳 Simplified Chinese    | 66% AI        | ✅           | 0                |
| 🇪🇸 Spanish               | 66% AI        | ✅           | 0                |
| 🇸🇪 Swedish               | 52% AI        | ✅           | 0                |
| 🇹🇼 Traditional Chinese   | 80% AI        | ✅           | 0                |

## Contributing

1. Create a branch, for example `git checkout -b i18n/update-ja-translation`.
2. Edit `main_<language>.ts` in [Qt Linguist](https://download.qt.io/linguist_releases/) or a text editor.
3. Open a pull request.

In a text editor, fill in the `translation` element and remove `type="unfinished"`:

```xml
<message>
    <source>Unofficial cartridge</source>
    <translation>非公式カートリッジ</translation>
</message>
```

To check a file, run `lrelease main_ja.ts -qm /tmp/main_ja.qm`.

## Rules

- Follow desktop Playback for terms, tone and how the player is addressed. Playback OS uses the same catalogs.
- Keep product names unchanged: Playback, Playback OS, GB Operator, SN Operator, Link Cable.
- Keep `core` in Latin script, with local endings where natural (Romanian: `core-uri`).
- An in-game save and a save state are different things. So are Mastered and Hardcore.
- Keep Qt placeholders (`%1`, `%n`), plural forms and whitespace.
- `main_pt.ts` is Brazilian and `main_pt_PT.ts` is European Portuguese. `main_zh.ts` is Simplified and `main_zh_TW.ts` is Traditional Chinese for Taiwan, with Taiwan vocabulary.

## New strings

Run `cmake --build build --target playback_update_translations` in each app checkout. It writes `build/desktop.ts` or `build/playback-os.ts`. Add the missing messages to every `main_*.ts`, and check both apps before retiring an entry.
