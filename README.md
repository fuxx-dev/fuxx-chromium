# Chromium for fuxx

The plugin that puts [fuxx](https://github.com/fitzfitz/fuxx-cli)'s browser tabs on Chromium.

It needs a fuxx newer than 0.21.0, on a Mac with Apple Silicon or Intel.

## Install

Open a browser tab in fuxx and press **Enable Chromium**, or choose Chromium in Settings → Browser. fuxx downloads this plugin from the releases here.

## What it does

- It uses a browser you already have: Google Chrome, Chromium, Microsoft Edge or Brave, version 132 or newer.
- Without one, it downloads Chrome for Testing from Google, about 200 MB, into fuxx's own folder.
- It runs that browser without a window, with a profile of its own. Your everyday browser and its profile aren't touched.
- It lets a Playwright test connect to a tab you can watch: `fuxx browser cdp` prints the address.

The browser runs only while a Chromium tab is open. Uninstalling the plugin in Settings → Plugins removes it, the Chrome it downloaded, and its profile.

## Source

The helper is written in the fuxx repo, in [`crates/fuxx-chromium`](https://github.com/fitzfitz/fuxx-cli/tree/master/crates/fuxx-chromium), and packaged by [`scripts/bundle-chromium-plugin.sh`](https://github.com/fitzfitz/fuxx-cli/blob/master/scripts/bundle-chromium-plugin.sh). This repo holds its releases. A release has the version of the fuxx source it was built from.

The program is signed ad hoc, not with an Apple developer certificate.

## License

MIT or Apache-2.0, as you choose. Chrome and Chrome for Testing are Google's, under their own terms.
