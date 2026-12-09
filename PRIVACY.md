# Privacy and secrets

- The maintainer-specific HQ add-on URL has been removed from the cleaned Firefox and Chrome builds, including its required host permission and site match entries.
- HQ add-on functionality remains available. Each user can add their own manifest URL locally in the extension's Quality addons settings.
- No personal ListenBrainz access token is included in the cleaned builds. Users enter their own token in local extension settings; keep it out of source control.
- Last.fm account/session data is handled through the extension's account flow. Do not publish browser storage exports or profile folders.
- Review network requests and browser permissions before relying on the extension for sensitive use.
