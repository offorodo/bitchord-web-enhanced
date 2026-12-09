# BitChord Web Enhanced

An unofficial enhancement bundle for the BitChord web player.

**Web player:** https://bitchord-8bw.pages.dev/home

**Upstream project:** https://github.com/kushagrasinghx/BitChord

## Features

- ListenBrainz and Last.fm scrobbling, with separate account settings.
- Local listening history and configurable play threshold (including the four-minute cap).
- CSV export in BitChord and Last.fm bulk-import formats.
- Primary-artist-only option and optional ampersand separator.
- Submit listening history to ListenBrainz.
- HQ audio add-on manager: add, remove, test, enable/disable, and reorder add-ons.
- Now Playing quality line with codec, bitrate, HQ status, and file size (exact when supplied, otherwise estimated).

## Installation

### Firefox
1. Extract the Firefox build ZIP.
2. Open `about:debugging#/runtime/this-firefox`.
3. Select **Load Temporary Add-on…** and choose `manifest.json` from the extracted folder.

### Chrome
1. Extract the Chrome build ZIP.
2. Open `chrome://extensions` and enable **Developer mode**.
3. Select **Load unpacked** and choose the extracted folder containing `manifest.json`.

## Configure

Open the extension settings from its popup. Connect ListenBrainz using your own user token and connect Last.fm through its account flow. To use HQ audio add-ons, add your own add-on manifest URL in **Quality addons** settings.

## Privacy

The maintainer-specific HQ add-on URL has been removed from both cleaned builds, including its required host permission and BitChord page match entries. The HQ add-on manager remains available; each user configures their own URL locally. No personal ListenBrainz access token is included in the cleaned builds. Never commit browser profile data, tokens, session keys, or private add-on URLs.

The cleaned archives were checked for the removed maintainer domain and for embedded ListenBrainz personal tokens. The extension has not been fully interactively tested in Firefox or Chrome.

## Publication status

This repository currently contains project documentation. The cleaned Firefox and Chrome ZIP archives have been prepared, but binary release assets are not yet attached to this GitHub repository.

## Credits and license

This is a modified, unofficial distribution of BitChord. Preserve upstream attribution and applicable license notices. See the upstream project for its license and third-party notices.
