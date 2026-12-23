# YouTube Desktop Premium Logo

Before

<img src="https://github.com/peteramir/YouTube-Desktop-Premium-Logo/blob/main/Before.png" alt="Before">

After

<img src="https://github.com/peteramir/YouTube-Desktop-Premium-Logo/blob/main/After.png" alt="After">

Replace the YouTube logo in the desktop header with a Premium-style logo. It adapts to light and dark themes and hides the country code next to the logo.

This is a visual change only. Your subscription and playback features stay the same.

## How it works

Both versions apply a few CSS rules to the YouTube header. The userscript adds them with `GM_addStyle`, and the extension loads the same CSS directly.

The CSS hides the original logo and country code, then draws the replacement using two embedded SVGs. One draws the red play button. The other acts as a mask for the word “Premium” so the lettering follows YouTube’s theme color.

**Displaying the logo makes no additional network requests.** Both SVGs are embedded in the CSS as data URLs. Your userscript manager may separately check for updates.

## Installation

Choose **one** option, then refresh any open YouTube tabs. Both versions give you the same look.

### Option 1 · Userscript (recommended)

[**Install the userscript from Greasy Fork**](https://update.greasyfork.org/scripts/612079/YouTube%20Desktop%20Premium%20Logo.user.js)

You'll need a userscript manager such as [Tampermonkey](https://www.tampermonkey.net/). Open the link above and confirm the installation.

**Automatic updates** let you receive fixes when YouTube changes its layout. Make sure your userscript manager is set to check for and install updates automatically.

### Option 2 · Chrome extension (Manifest V3)

[**Download the extension and view installation instructions**](https://github.com/peteramir/YouTube-Desktop-Premium-Logo/releases/tag/Release)

Choose this version if you prefer to skip the userscript manager. The extension uses only CSS and runs no background scripts.

**Manual updates are required.** If the logo stops appearing after a YouTube redesign, check the release page for a newer version.

## 📺 Watch YouTube on a Samsung TV?

The Premium logo option started in [**my TizenTube fork for Samsung TVs**](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0). I liked it enough to bring it to desktop.

On the TV, you can also watch videos without ads and use your remote to skip 10 seconds with a single press, pick up where you left off after an accidental exit, and follow English captions word by word.

I tested the TV project on **Samsung Tizen 4.0**. It works with YouTube’s TV interface (Leanback), which the desktop versions above don’t cover.

[**Explore the TV features and installation guide →**](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0)

## My other repos

- [An alternative Youtube app for Samsung TVs Ad-free](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0)

- [Youtube Desktop Playlist Grid](https://github.com/peteramir/YouTube-Desktop-Playlist-Grid)

- [YouTube Desktop Original Video Titles](https://github.com/peteramir/YouTube-Desktop-Original-Video-Titles)

- [YouTube Desktop Word by Word Subtitles](https://github.com/peteramir/YouTube-Desktop-Word-by-Word-Subtitles)

## ⚠️ Disclaimer

This unofficial, open-source project is independent of Google and YouTube. Neither company sponsors or endorses it.

This project changes only the appearance of the YouTube header. It does not unlock any YouTube Premium features.

All trademarks and logos belong to their respective owners.

## License

The original source code is licensed under the [MIT License](https://opensource.org/license/mit).
