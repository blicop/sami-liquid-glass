# SAMI Liquid Glass

A liquid-glass theme for **SAMI**, Fairleigh Dickinson University's TOPdesk operator portal (`sami.fdu.edu`). It uses FDU navy and maroon with earth-tone accents and comes in Dark and Light modes.

It's a [Stylus](https://add0n.com/stylus.html) user style. It only changes how SAMI looks, only on `sami.fdu.edu`, and only in your own browser.

## Install

1. Install the Stylus extension for Chrome, Edge or Firefox.
2. Open the style on UserStyles.world and click **Install**: https://userstyles.world/style/31808/sami-liquid-glass
3. In SAMI, open **My settings** > **Accessibility**, tick **Support custom colours**, save, and reload.

**Install opens a plain file?** Open your browser's extensions page, open Stylus **Details**, set **Site access** to **On all sites**, and click **Install** again.

Updates arrive through Stylus (**Manage** > **Check for updates**).

## Settings

Click the Stylus toolbar icon, then the gear next to SAMI Liquid Glass.

| Setting | Options |
|---|---|
| Mode | Dark (default), Light |
| Switch to Light when Windows or the browser is in light mode | Off (default), On |
| Text size | Smaller (default), Smallest, TOPdesk default |
| Text size in ticket lists | Compact (default), Smaller, TOPdesk default |
| Left sidebar width | Fit shortcut names (default, 280px), Wide (220px), TOPdesk default (170px) |
| Colours | Every palette colour can be changed |

## Found a page that looks wrong?

[Open an issue](../../issues/new/choose) and include the page, your browser, the mode you use, and a screenshot.

> **Cover personal information before you post a screenshot.** SAMI shows names, email addresses, ID numbers and ticket details, and student records are protected by FERPA. Blur or box out anything that identifies a person, and leave out ticket numbers.

Want to fix it yourself? See [CONTRIBUTING.md](CONTRIBUTING.md).

## How the file is organized

`sami-liquid-glass.user.css` is one self-contained UserCSS file:

1. **Header**: name, version and the `@var` settings.
2. **Base layer**: [TOPdesk Operator Recoloring](https://github.com/TOPdesk/operator-recoloring) "Default Dark", limited to `sami.fdu.edu`. Its colours come from the settings above.
3. **Liquid Glass layer**: wallpaper, glass panels, buttons, the light/dark switch, text sizes, sidebar width, and fixes for specific SAMI pages. Each fix has a comment saying what it's for.

## Credits and license

MIT. See [LICENSE](LICENSE). Built on TOPdesk Operator Recoloring (MIT, Copyright TOPdesk); see [NOTICE](NOTICE).

This is an unofficial, personal customization. It isn't made, supported or endorsed by TOPdesk or by FDU.
