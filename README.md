<p align="center"><img src="logo.png" width="128" alt="Fjord Sable logo"></p>

# Fjord Sable

A fast, private web browser for Windows that packs in as many useful features as possible without giving up performance. It runs on Microsoft Edge WebView2, so pages render exactly as they do in Edge and Chrome.

Fjord Sable was called OmniBrowse until version 0.4.0. If you have OmniBrowse installed, it updates itself to Fjord Sable and keeps your tabs, bookmarks, passwords and settings.

## Download

Get the latest version from **[Releases](https://github.com/IkkeElias1/FjordSable/releases)**:

- **`FjordSable_x.y.z_x64-setup.exe`**: installer (recommended). Keeps itself up to date and installs WebView2 if it is missing.
- **`FjordSable-x.y.z-portable.exe`**: a single file you can run from anywhere. Needs the WebView2 runtime, which Windows 10 and 11 already include.

Requires Windows 10 or 11 (64-bit).

## Privacy

- **Tracking protection**: blocks third-party cookies, removes tracking codes (`utm_`, `fbclid`, `gclid` and similar) from links, and tells every site not to sell or share your data (Global Privacy Control).
- **Cookie banners**: presses "Reject all" or "Only necessary" for you. It never accepts.
- **HTTPS-first**: opens sites over a secure connection and warns you before loading one that doesn't support it.
- **Secure DNS**: looks up sites through Cloudflare, Quad9 or Google over an encrypted connection instead of your internet provider, so its DNS blocks no longer apply.
- **Ad and tracker blocking** built in (EasyList, EasyPrivacy, EasyList Cookie List, Fanboy's Annoyance and Social lists), with a per-page list of what was blocked.
- **YouTube ad blocking**: removes ads from videos before they play, skips any that get through, and hides ad slots on YouTube pages. YouTube changes how it delivers ads often, so an ad can occasionally slip through until the next update.

Each of these can be turned off in Settings if a site stops working.

## Speed

- **Efficiency mode**: background tabs run in Windows efficiency mode and use less CPU and power; the tab you're looking at always runs at full speed.
- **Pinned and awake**: keep a pinned tab (music, chat, mail) running at full speed in the background, never paused or unloaded.
- **Preloading**: links start loading when you hover them, or, with "Connect only", the browser just connects ahead of time.
- **Hot tabs and limits**: see what every tab uses (memory, CPU), unload or close the busy ones, and cap memory, CPU and download speed.
- Hidden tabs pause and unload themselves to save memory; autoplaying video can be blocked.

## Features

- **Tabs your way**: smooth drag and drop, tab groups with names and colours, pinned tabs (optionally kept awake), and a speaker on tabs playing sound (click to mute).
- **Windows, split view and sessions**: drag a tab out into its own window or onto another window, show two to four tabs side by side, and pick up where you left off: windows, tabs, groups and pinned tabs come back on the next start.
- **Screenshots, reader view and pop-out video**: capture an area, the visible part or the whole page; read articles without clutter; float any video in a small window that stays on top.
- **Sign-in popups** ("Sign in with Google" and similar) open in a small window and close by themselves when you're done.
- **Bookmarks bar and folders**, a bookmark manager, and import of bookmarks and history from Chrome, Edge, Opera, Opera GX, Brave, Vivaldi and Firefox.
- **Password manager**: saves and fills sign-ins, encrypted with your Windows account. Import and export CSV.
- **Command palette** (`Ctrl+K`): jump to any tab, bookmark, history entry, app or command.
- **Site information panel**: certificate details, cookies, ad blocking and permissions per site.
- **Home page**: shortcuts, Quick Access folders, a file explorer, and apps (Windows programs and web apps running on your PC). Pick a wallpaper and an accent colour.
- **Search settings**: choose the search engine, hide AI answers (Google, DuckDuckGo, Brave) and set SafeSearch, right from the home page.
- **Extensions** from the Chrome Web Store and Edge Add-ons, with a button for each on the toolbar that opens its menu. Pin the ones you use; the rest are a click away under the puzzle piece.
- **Quick uploads**: when a site asks for a file, your newest downloads and whatever you've copied show up as thumbnails; click one to upload it.
- Private tabs, history, a download manager, and it can be your default browser.

## Shortcuts

| Action | Keys |
| --- | --- |
| New tab / window / private tab | `Ctrl+T` / `Ctrl+N` / `Ctrl+Shift+N` |
| Command palette | `Ctrl+K` |
| Screenshot | `Ctrl+Shift+S` |
| Reader view | `F9` |
| Reopen closed tab | `Ctrl+Shift+T` |
| History / downloads / bookmarks | `Ctrl+H` / `Ctrl+J` / `Ctrl+Shift+O` |
| Bookmark this page / bookmarks bar | `Ctrl+D` / `Ctrl+Shift+B` |
| Delete browsing data | `Ctrl+Shift+Del` |
| Address bar | `Ctrl+L` |
| Full screen | `F11` |

Type `about:` in the address bar to see every built-in page.

## Your data

Everything stays on your PC, in `%LocalAppData%\FjordSable` (the program itself is in `%LocalAppData%\Fjord Sable`). Data from OmniBrowse or Fjord Sable 0.4.0 is moved there on the first start. Screenshots you save go to Pictures › Fjord Sable. Fjord Sable has no account and sends no telemetry. Apart from the pages you open (and links it preloads while you hover them, which you can turn off in Settings › Performance), it only downloads the ad-blocking filter lists and checks GitHub for updates.
