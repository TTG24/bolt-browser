# Bolt

A small, fast Windows browser. Pages are rendered by Chromium, through the WebView2 runtime that
Windows 11 includes; everything around the page is native code.

- Same-site links start loading as you press the mouse button, and Back is instant for up to a minute.
- Background tabs give memory back within seconds and sleep after 5 minutes. Tabs playing audio stay awake.
- Common ads and trackers are blocked.
- Private windows, bookmarks, history, downloads, find in page and developer tools are built in.

## Install

Download **BoltSetup.exe** from the [latest release](https://github.com/TTG24/bolt-browser/releases/latest)
and run it. It needs 64-bit Windows with the WebView2 runtime.

- It installs just for you, with no administrator prompt.
- The installer is not code-signed, so Windows may warn that it is from an unknown publisher.
- To make Bolt your default browser, pick it in Windows Settings > Apps > Default apps.
- To remove it, use Windows Settings > Apps > Installed apps.

## Updates

Bolt checks this page for a new version shortly after it starts and every six hours. It downloads the
update in the background, checks it against its published SHA-256, and uses it the next time it starts.
You can also check from the menu. To turn off automatic checks, close Bolt and set `auto_update=0` in
`%LOCALAPPDATA%\Bolt Browser\settings.txt`.

## Known gaps compared with Chrome

- No Chrome Web Store extensions, Google account sync, or Payment Request API.
- Ads served from a site's own domain, such as YouTube's, are not blocked.
- Tabs cannot be dragged out into a new window.

Bolt is not open source. Licences of the open-source parts it uses are in [THIRD-PARTY.txt](THIRD-PARTY.txt).
