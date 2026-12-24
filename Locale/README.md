# Translating the mod

The mod text is written in Korean. Each folder here holds the translation for one language.

| Folder | Language |
|---|---|
| `zh-CN` | Simplified Chinese |
| `zh-TW` | Traditional Chinese |
| `ja` | Japanese |
| `en` | English |

## Files

- `Strings.csv`: all mod text, dialogue included. Columns are `key`, `translation`, `korean`.
  Fill in only the `translation` column. Do not change `key`. `korean` is the original for reference.
- `LuaText.csv`: names and a few short messages written directly in the story scripts. Columns are `korean`, `translation`.
  Some entries are a name and a title joined by a comma, such as `이령,금섬낭자`. Keep the comma in the translation.
- `ja/Ruby.csv`: furigana for names and terms. Columns are `word`, `reading`, `korean`.
  Write plain text in `Strings.csv`. When the Japanese patch shows furigana, the mod adds the readings by itself,
  first from this file, then from the reading list of the Japanese patch. So only words which that list does not have,
  or reads differently, need a row here. A reading of `-` leaves the word without furigana.
  If a word ends in kana, give the reading of the kanji only, such as `狼狽え` and `うろた`.
  The same rows give the readings under the speaker names.

An empty `translation` cell shows the Korean original, so a partial translation works.

## How to edit

1. Open the CSV in a spreadsheet program or a text editor.
2. Save as CSV in UTF-8. In Excel, choose "CSV UTF-8".
3. Start the game. The text changes while the game is running too, from the next line shown.

Do not start a translation with text in square brackets like `[note]`. The game removes it from dialogue.

## Which language is used

The `HRS.ModLocale` plugin picks the folder by itself:

- Japanese patch installed: `ja`
- English patch installed: `en`
- Otherwise the game language: Simplified Chinese `zh-CN`, Traditional Chinese `zh-TW`, Korean uses the original text.

To choose a folder yourself, open `BepInEx\config\hrs.modlocale.cfg` and set `Language`, for example `Language = ja`.
A new folder with any name, such as `ru`, also works this way.

## Updating the mod

Updating the mod replaces this folder. Keep a copy of your files, and send them to us as a
[pull request](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/pulls) so the next release includes them.
If a pull request is not an option, attach the CSV files to an [issue](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues).

For maintainers: after changing `StringTable.csv` or the story scripts, run `python -X utf8 tools/locale_sync.py`
to add new lines to every language. Existing translations are kept.
