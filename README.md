# BitChord Web Enhanced

<table>
  <tr>
    <td><img src="assets/screenshots/now-playing.png" alt="Now playing and sound source options" width="100%"></td>
    <td><img src="assets/screenshots/history-export.png" alt="Listening history and CSV export" width="100%"></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/quality-addons.png" alt="Quality add-on manager" width="100%"></td>
    <td><img src="assets/screenshots/scrobbling-settings.png" alt="ListenBrainz and Last.fm settings" width="100%"></td>
  </tr>
</table>

An unofficial browser-extension enhancement for the [BitChord](https://github.com/kushagrasinghx/BitChord) music player.

This project adds listening-history tools, music scrobbling integrations, and controls for managing HQ audio add-ons. It is intended for people who already use BitChord and want a few extra features without changing the BitChord application itself.

**BitChord web player:** https://bitchord-8bw.pages.dev/home

## What this project does

### Listening history and scrobbling
- Connects to **ListenBrainz** and **Last.fm** using separate account settings.
- Keeps a local listening history.
- Lets you configure the play threshold used to count a track as listened to, including the four-minute cap.
- Can submit listening history to ListenBrainz.
- Exports listening history as CSV, including formats intended for BitChord and Last.fm bulk import.
- Offers an option to use only the primary artist and an optional ampersand separator when formatting artist names.

### HQ audio add-on manager
- Add an add-on by entering its manifest URL.
- Test an add-on before using it.
- Enable, disable, remove, and reorder configured add-ons.

### Now Playing information
- Displays audio information such as codec, bitrate, HQ status, and file size.
- File size is exact when the add-on supplies it; otherwise, the displayed value may be an estimate.

## Installation

Choose the package that matches your browser. The extension is loaded locally; it is not installed from the Chrome Web Store or Firefox Add-ons.

### Firefox

1. Download and extract the Firefox ZIP package.
2. Open `about:debugging#/runtime/this-firefox` in Firefox.
3. Click **Load Temporary Add-on…**.
4. Select the `manifest.json` file inside the extracted extension folder.
5. Open BitChord and check the extension's popup/settings.

**Note:** Firefox's temporary add-on loading is temporary. You may need to load it again after restarting the browser unless you use a suitable signed or developer distribution.

### Chrome and Chromium-based browsers

1. Download and extract the Chrome ZIP package.
2. Open `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked**.
5. Select the extracted folder containing `manifest.json`.

Keep the extracted folder in place. Chrome loads the extension from that folder.

## First-time setup

1. Load the extension in your browser.
2. Open its popup or settings page.
3. If you use ListenBrainz, connect it with your own ListenBrainz user token.
4. If you use Last.fm, complete the Last.fm account connection flow.
5. To use additional HQ audio sources, open **Quality addons** and enter the manifest URL supplied by the add-on provider.
6. Test the add-on, then enable it and adjust its order if you have multiple add-ons.

You do not need to connect either scrobbling service if you do not use it.

## Privacy and security

- Your ListenBrainz token belongs to your account. Do not share it or commit it to a repository.
- Do not commit browser profile folders, session data, cookies, access tokens, or private add-on URLs.
- The cleaned extension builds have the maintainer-specific HQ add-on URL removed, along with its related host permission and BitChord page-match entries.
- The HQ add-on manager remains available. Each user can configure their own add-on URL locally.
- No personal ListenBrainz access token is included in the cleaned builds.

The cleaned archives were checked for the removed maintainer domain and embedded personal ListenBrainz tokens. This is a source/documentation project, not a claim that every browser workflow has been fully tested.

## Project and release status

This repository currently contains this project documentation. The cleaned Firefox and Chrome ZIP packages have been prepared, but binary release assets are not attached to this repository yet. Do not assume that cloning this repository alone installs the extension.

## Troubleshooting

**The extension does not appear after loading**
- Confirm that you selected the correct folder or its `manifest.json` file.
- In Chrome, use **Load unpacked** and select the extracted folder.
- In Firefox, use **Load Temporary Add-on…** and select `manifest.json`.

**An HQ add-on does not return results**
- Check that the manifest URL is correct and reachable.
- Use the add-on's **Test** option.
- Confirm that the add-on service is online and that its own access key or configuration is correct.

**Scrobbling does not work**
- Recheck the relevant ListenBrainz or Last.fm connection.
- Make sure you connected the correct service; their account settings are separate.

## Credits and license

This is an unofficial modified companion for BitChord. BitChord and its upstream contributors retain their original attribution. Keep applicable upstream license notices and third-party notices when redistributing modified builds. Refer to the [upstream BitChord repository](https://github.com/kushagrasinghx/BitChord) for its license and project information.
