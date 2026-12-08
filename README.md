# Filimo Subtitle Font Size

A [Stylus](https://add0n.com/stylus.html) userstyle that increases the subtitle font size on [Filimo](https://www.filimo.com) video player, making subtitles easier to read while watching.

## Features

- Enlarges subtitle font to **36px** (customizable)
- Applies automatically to all subtitles, including newly added ones
- Lightweight — pure CSS, no JavaScript required
- Works with the [Stylus](https://add0n.com/stylus.html) browser extension

## Installation

1. Install the **Stylus** extension for your browser:
   - [Chrome / Edge / Brave](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne)
   - [Firefox](https://addons.mozilla.org/firefox/addon/styl-us/)
   - [Opera](https://addons.opera.com/extensions/details/stylus/)

2. Install the userstyle from the file in this repository:
   - **[`filimo-subtitle-font-size.user.css`](./filimo-subtitle-font-size.user.css)**

   You can either:
   - Open the file and copy its content into a new Stylus style, **or**
   - Click the raw link and let Stylus detect and install it automatically.

3. Visit [filimo.com](https://www.filimo.com) and play any video — subtitles will now appear larger.

## Customization

To change the subtitle font size, edit the `--filimo-subtitle-size` variable at the top of the CSS:

```css
:root {
    --filimo-subtitle-size: 36px; /* change this value */
}
