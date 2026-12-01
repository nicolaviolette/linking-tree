# Linking Tree

A personal start page: Google search, a big clock and quick links, in front of a comic-style Hamburg skyline whose sky follows the real time of day and the current weather in Hamburg.

## Privacy and security

- A single static `index.html` with no build step, no external scripts and no tracking.
- No cookies and no local storage. Nothing about visitors is saved.
- The only external request is the current Hamburg weather from [Open-Meteo](https://open-meteo.com) (no API key, no personal data sent).
- The font (Fredoka, SIL Open Font License 1.1, see `OFL-Fredoka.txt`) is embedded in the page, so no font is loaded from Google.
- A strict Content Security Policy only allows the page's own inline script (pinned by hash) and the weather request.
- `no-referrer` policy: clicked links don't learn where you came from.
