# Trouble Magia: English patch

An English fan patch for **Trouble Magia** (トラブル・マギア ～訳アリ少女は未来を勝ち取るために異国の魔法学校へ留学します～) on Nintendo Switch. It is made for the Japanese release v0, title id `01000BB01CB8A000`.

You need your own copy of the game.

## Playing

Download `TroubleMagiaEN-v….zip` from [Releases](https://github.com/Foxiary/Trouble-Magia-EN/releases). `INSTALL.txt` inside the zip has the steps for Ryujinx, Eden/yuzu and a real Switch. The zip holds a mod folder with only the files the patch replaces; nothing in your game is overwritten, and deleting the folder removes the patch.

## Walkthrough

[Which choices unlock all 16 endings](https://foxiary.github.io/Trouble-Magia-EN/) (page in Vietnamese; the button texts are the ones of this patch). The page is `docs/index.html`.

## What is in English

- **Story:** all dialogue and narration, speaker names, choices and the AFTERWORD chapters. Lines are wrapped to the real width of the game's font and stay clear of the waiting icon.
- **Dictionary:** the 153 entries, sorted A–Z, and the highlighted words linked to them.
- **Program text:** dialogs, chapter names, endings, music titles, key guides.
- **Pictures:** menus, options, gallery, save/load, chapter cards, the title logo, the start-up pages and the prologue's speech bubbles.

## State

- **Tested in Ryujinx 1.4.0 on Windows:** the opening, the common route and all 16 endings, mostly on fast skip, plus save/load, quick save, backlog and the SPECIAL menus. No freeze, no crash. Not tried in Eden/yuzu or on a real Switch.
- **The translation is not proofread end to end.** A sample of the lines was compared with the Japanese; names and terms were unified.
- **Still Japanese:** the opening and ending movies, with their lyrics and staff names.
- The quote shown on a save slot is cut at 20 characters; the save file has no room for more.
- Furigana is dropped.
- With a save made in the Japanese game, the "unlocked" and NEW marks of the dictionary can sit on the wrong entries, because the entries are in a new order.

If something is wrong, please open an issue with a screenshot.

## Building it yourself

The tool and the translation tables are in [Otome-Translator, `scripts/trouble-magia`](https://github.com/Foxiary/Otome-Translator/tree/main/scripts/trouble-magia). It builds the same files from your own `.nsp` with one command.
