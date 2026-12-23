# Bolt

A small, fast Windows browser. Pages are rendered by Chromium, through the WebView2 runtime that
Windows 11 includes; everything around the page is native code.

- Back is instant for up to a minute.
- Background tabs give memory back within seconds and sleep after 5 minutes. Tabs playing audio stay awake.
- [uBlock Origin](https://github.com/gorhill/uBlock) is built in and on from the start. The shield button opens it.
- Private windows, bookmarks, history, downloads, find in page and developer tools are built in.

## Install

Download **BoltSetup.exe** from the [latest release](https://github.com/TTG24/bolt-browser/releases/latest)
and run it. It needs 64-bit Windows with the WebView2 runtime.

- It installs just for you, with no administrator prompt.
- The installer is not code-signed, so Windows may warn that it is from an unknown publisher.
- To make Bolt your default browser, pick it in Windows Settings > Apps > Default apps.
- To remove it, use Windows Settings > Apps > Installed apps.

## Ad blocking

Bolt includes the real uBlock Origin, unmodified. Click the shield button to see what was blocked, turn
it off for a site, remove an element, or open its dashboard. Its filter lists update themselves; uBlock
itself is updated with Bolt.

- It uses roughly 100 MB of memory. To save that, untick **Block ads with uBlock Origin** in the menu.
  Bolt then blocks no ads.
- Bolt turns uBlock's "Disable pre-fetching" setting off, so links can start loading as you press the mouse
  button. This can connect to a site slightly before you visit it. To put it back, tick it in the dashboard
  under Settings > Privacy.
- uBlock needs about a second to start. A page that opens with Bolt may reload once when it is ready. The
  very first time you run Bolt, a page opened in the first few seconds can still show ads.
- Private windows do not run uBlock. They use Chromium's strict tracking prevention.

## Updates

Bolt checks this page for a new version shortly after it starts and every six hours. It downloads the
update in the background, checks it against its published SHA-256, and uses it the next time it starts.
You can also check from the menu. To turn off automatic checks, close Bolt and set `auto_update=0` in
`%LOCALAPPDATA%\Bolt Browser\settings.txt`.

## Known gaps compared with Chrome

- No Chrome Web Store extensions, Google account sync, or Payment Request API.
- Tabs cannot be dragged out into a new window.

Bolt is not open source. uBlock Origin is a separate program under the GPL v3. Its licence, a link to its source,
and the licences of the other open-source parts are in [THIRD-PARTY.txt](THIRD-PARTY.txt).
