# Installation

## Firefox (temporary developer installation)
1. Extract the Firefox build ZIP.
2. Visit `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…**.
4. Select `manifest.json` inside the extracted directory.
5. A temporary add-on may need to be loaded again after Firefox restarts. A permanent installation requires a signed Firefox Add-ons release.

## Chrome (unpacked installation)
1. Extract the Chrome build ZIP.
2. Visit `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the extracted directory containing `manifest.json`.

## Configure
Open https://bitchord.in and use the extension popup/settings. Connect ListenBrainz and Last.fm from their settings panels. Add your own HQ add-on manifest URL in Quality addons settings; the maintainer-specific URL is not included in the public build.
