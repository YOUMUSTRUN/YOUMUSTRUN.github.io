# Leaderboard and seals setup

Everything lives in `config.json`. Edit it on GitHub, commit, and the site updates.

## Daily board
1. Make a Google Form with three short-answer questions: Name, Score, Seed (optional fourth: God).
2. Form menu > Get pre-filled link, type any text in each question, click Get link. In the link, each answer appears as `entry.123456=...`. Copy those ids into `fields`.
3. `formUrl`: the pre-filled link up to the question mark, with `viewform` changed to `formResponse`.
4. In the form's Responses tab, link a Sheet. In the Sheet: File > Share > Publish to web > pick the responses sheet, format CSV. Paste that link into `sheetCsv`.
5. `cols` are the zero-based positions of timestamp, name and score in the sheet (usually 0, 1, 2).

## RGB names (GOD seal)
Players with the GOD seal can switch on an RGB interface in Settings. Their name only shows in rainbow on the board if it is in `godNames`. If you add a `god` field, GOD holders submit the word GOD in it, so you can check the sheet before adding names.

## Seals
Each seal in `seals` has a `name`, a `goal` number and `enabled`. Change the numbers or set `enabled` to false to retire one. GOD needs every enabled seal.

Seals count on Normal and Nightmare only (First Blood, Deep and Untouched: Normal only; Nightmare: Nightmare only). Humble counts hits taken in Bitch baby mode and nothing else does.
