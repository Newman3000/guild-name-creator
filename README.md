# Guild Name Forge

**Use it now:** https://newman3000.github.io/guild-name-forge/

A single-page tool for spelling English words in Guild Wars guild tags and character names using Korean (Hangul) syllables and numbers that look like Latin letters, e.g. `대347` → CHEAT, `트둥` → ECTO, `쓰esmer` → Mesmer.

## Use

Open the site above, or `index.html` from this folder, in a browser. Type a word, choose **Guild tag** (2–4 characters), **Character name** (max 19) or **Guild name** (max 31, including spaces), and pick from the ranked suggestions.

- **Look-alikes**: single letters (트 = E), pairs (대 = CH, 시 = AI/AL), stacked syllables read top to bottom (둥 = C/T/O) and numbers (3 = E, 7 = T).
- **Library**: mark each look-alike as working or not in game, and add your own. Marks are kept in the browser's local storage.

## Guild Wars rules this follows

- Korean names must use complete syllables, not single jamo (ㅇ, ㅣ).
- Numbers are only allowed alongside Hangul.
- English letters after the first letter of a word are lowercase in character and guild names.
- Guild names are up to 31 characters including spaces; guild mode also suggests a matching tag from the initials (or a tag you type).

## Versions

- `index.html`: the full tool (guild tags, character names and guild names).
- `guild-names.html`: guild-only version with just the guild name and guild tag modes.

## Languages

Pick the language of the Guild Wars account that will make the name. Each language has its own look-alikes and rules, and they can't be mixed.

| | Korean | Japanese | Traditional Chinese (Taiwan) |
|---|---|---|---|
| Look-alikes | Hangul syllables (대 = CH) | Kana and kanji (ロ = O, 工 = I) | Han characters (口 = O, 乂 = X) |
| Numbers | Allowed with a Korean character | Not allowed | Not allowed |
| Character names | Up to 19 | 4–16, Japanese characters count as 2, no spaces | 3–16, Chinese characters count as 2, no spaces |
| Guild names / tags | 31 / 2–4 | 31 / 2–4, each character counts as 1 | 31 / 2–4, each character counts as 1 (assumed, as Japanese) |

Japanese and Chinese look-alikes come from a shape scan of every kana and every Han character in the Japanese (Shift-JIS) and Taiwan (Big5) character sets, checked by eye. Characters outside an account's standard set are kept but marked ⚠, since the game may refuse them.

Japanese and Taiwan character-name rules are from the Guild Wars Wiki's character creation guide. Guild name and tag rules for those languages aren't published. A real Japanese guild tag, [アuma], fits 4 places, which shows Japanese characters count as 1 in tags; the finder assumes the same for guild names and for Taiwan.

## Confirmed in game

Real names that show these look-alikes working:

- `Kamadan 1 P 트 R 드 트 N T [K슈쓰슈]`: 트 = E, 드 = C, 쓰 = M, 슈 = A, numbers on a Korean account.
- `F스st트r Th스n Goku [T트스M]`: 스 = A and 트 = E on a Korean account.
- `[アuma]`, `[アiメ]`, `[チame]`: Japanese tags; ア = P, メ = X, チ = F, and each Japanese character counts as 1 in a tag.

These are marked "✓ Seen in game" in the library. Japanese and Chinese accounts can't use real numbers, so the finder swaps typed numbers for look-alikes (〇 = 0, 丨 = 1, フ = 7).

## Hosting

The site is plain HTML with no build step or server. GitHub Pages publishes it from the `main` branch, so pushing to `main` updates https://newman3000.github.io/guild-name-forge/. The guild-only version is at https://newman3000.github.io/guild-name-forge/guild-names.html.

Library marks and additions are saved per browser and per site address, so they don't follow you between devices or addresses.
