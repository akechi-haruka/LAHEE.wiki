# Adding achievements (from real site)

1. Open `LAHEE.json`.
2. Set "WebApiKey" to the Web API Key found on https://retroachievements.org/settings, as well as "Username" and
   "Password" to your real RetroAchievements account.
3. Restart LAHEE.

then to add achievements you can choose one or more of the following options:

## add via LAHEE console

In the LAHEE console, type `fetch XXXX` where XXXX is the game ID you want to get achievements for. This ID can be found in the URL of the achievements page (ex. for FFCC: https://retroachievements.org/game/3885, this would be 3885).

## add via Browser

This requires a userscript manager addon such as [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) (Firefox) or [Tampermonkey](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) (Chromium derivates).

Install this userscript: https://raw.githubusercontent.com/akechi-haruka/LAHEE/refs/heads/master/Web/lahee.user.js

Afterwards, you will have a button on the game specific page to copy the set to LAHEE.
![https://github.com/akechi-haruka/LAHEE/blob/master/Readme/screenshot_userscript.png](https://github.com/akechi-haruka/LAHEE/blob/master/Readme/screenshot_userscript.png)

# add custom achievements via RAIntegration

From LAHEE 1.11 and above, you can use RAIntegration / "RetroAchievements Development" to create and modify achievements
directly in LAHEE via the Upload/Promote/Demote buttons.

Make sure you have [patched RA_Integration.dll](https://github.com/akechi-haruka/LAHEE/wiki/Emulator-Setup#ra_integrationdll).

# edit via Browser

From LAHEE 2.6 and above, you can edit achievements directly on the Web Viewer (http://localhost:8000/Web/), by selecting an achievement, clicking "View Code" and then "Edit".

![https://github.com/akechi-haruka/LAHEE/blob/master/Readme/screenshot5.png](https://github.com/akechi-haruka/LAHEE/blob/master/Readme/screenshot5.png)

# add achievements (externally / manually / custom)

Achievement definitions must be placed in `<root>\<Data>\<gameid>-<optional_label>.<extension>`

- The optional label is simply for file organization convenience
  (ex. `3885-FFCCSubsetRareItems.json`)
- For core sets, simply copy the `####.json` file from `RAIntegration\Data`.
- For user sets, simply copy the `####-User.txt` file from `RAIntegration\Data`.
    - Latest supported RAIntegration version: 1.4.0.
- For combined sets (v3), simply copy the `####.set.json` from your source.
- Achievement images must be placed in `<root>\Badge\<badgeid>.png`
- Game hash definitions must be placed in `<root>\Data\<gameid>-<optional_label>.hash.txt`
    - Every line should depict one valid hash for this game+achievement set combo
    - All `.hash.txt` files of the same ID are merged.

Note that the Game ID from the file name itself will override the Game ID that is stored inside the .json itself. This allows you to easily merge sets.

For example, to merge the core FFCC set (ID 3885) and the "Rare Drops" subset (ID 28855), name both files simply a variation of `3885-FFCC Core.json` and `3885-FFCC Rare Drops.json`, and both will be combined into one set and no longer requires patching your game hash.