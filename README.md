# Nivora

Nivora is a fast download manager for Windows. It splits each file into segments and downloads them over several connections at once. It resumes after a crash or a lost connection, and it sits quietly in the tray when nothing is downloading.

**[Download the latest release](https://github.com/Nines-kyu/nivora-releases/releases/latest)**

> This repository only hosts Nivora's releases: the installer, the portable build, the update feed and Nivora Connect's privacy policy. Nivora's source code is private.

## What it does

- **Fast, resumable downloads.**
  - Several connections per file, more added while that helps.
  - Dynamic segments, so a fast connection takes over the work of a slow one.
  - Crash-safe resume.
  - Per-download and global speed limits.
  - Checksum checks.
  - Download links that expire are refreshed.
- **Video and audio.** Paste a page from a video site, and Nivora lists its formats, qualities, audio tracks and subtitles. It uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) to read pages, and *Update now* in Settings keeps yt-dlp current.
  - Every resolution a page offers is listed, not just the common ones.
  - Playlists and channels are added as a batch.
  - HLS and DASH streams are downloaded by Nivora's own engine, and live streams can be recorded.
  - The *Most compatible (H.264 + AAC)* format makes an MP4 that plays in messaging apps, on phones and on TVs. It re-encodes only when it has to.
  - [ffmpeg](https://ffmpeg.org) merges and converts the streams; Nivora installs it for you when needed.
- **Share links.** Paste a public link from Google Drive, Dropbox, OneDrive (personal), MediaFire or Pixeldrain, and Nivora downloads it like any other file, with pause, resume and full speed.
  - A shared folder opens a file picker: choose the files you want, and they keep their folders. Dropbox folders arrive as one .zip.
  - A link that needs a sign-in, a captcha or a wait for a download limit shows *Open in browser* instead of failing.
  - MEGA files and folders work too.
- **Packages and archives.** Downloads that belong together show as one package: links you send together, cloud and MEGA folders, and multi-part archives.
  - When a package finishes, Nivora extracts it for you: ZIP, 7z, RAR and multi-part archives, with the 7-Zip that comes with Nivora.
  - Password-protected archives try your saved passwords first. If none works, Nivora asks you once.
  - A damaged or missing part is named, and you can download it again.
  - Extracted files get the same safety checks as downloads. Settings → Archives chooses how extraction works.
- **Torrents.** Magnet links and .torrent files, with seeding limits. Nivora can open them from your browser and from Explorer.
- **Link resolvers** (experimental). Real-Debrid, AllDebrid, Premiumize and TorBox turn file-host links into direct links Nivora downloads.
- **Nivora Connect**, a browser extension for Chrome, Edge and Firefox:
  - Downloads you start in the browser go to Nivora, with the cookies a login needs.
  - The popup lists the videos on the page.
  - Magnet links open in Nivora.
  - The right-click menu downloads every link on a page.
- **Saved site logins.** Save a site's login once, and Nivora uses it for that site's links.
  - Save one from the right-click menu in Nivora Connect, or in Settings → Site logins → **Add…**.
  - Logins are stored encrypted on this PC and never leave it.
  - They are used for links added through remote access, or typed or pasted into Nivora.
  - Save several logins for one site, and Nivora asks which one to use.
  - When a login stops working, Nivora warns you instead of failing quietly.
- **Remote access** (off by default). A small web page to add and manage downloads on this PC from your phone, at home or over Tailscale, behind a password.
- **Safe by default.**
  - Finished files get Windows' Mark of the Web and are scanned by your antivirus.
  - A program disguised as a document is flagged.
  - Risky file types ask before they open.
  - An optional blocklist refuses known malware sites.
- **Light when idle.** In the tray Nivora uses about 2 MB in Task Manager and no CPU. It doesn't poll: nothing runs until there is something to do. The installed Nivora's browser helper for Nivora Connect, which runs while your browser is open, uses under 1 MB too.
- **Dark and light themes,** with an accent color of your choice.

## Screenshots

| Dark (default) | Light |
| --- | --- |
| ![Nivora's main window, dark theme](images/main-dark.png) | ![Nivora's main window, light theme](images/main-light.png) |

| Nivora Connect | Download all links | Remote access |
| --- | --- | --- |
| ![The Nivora Connect popup, connected](images/nivora-connect-popup.png) | ![Picking links to send to Nivora](images/nivora-connect-links.png) | ![Remote access on a phone](images/remote-access.png) |

## System requirements

- Windows 10 or 11, 64-bit.
- About 160 MB of disk space for Nivora itself.
- For Nivora Connect: a current Chrome or Edge, or Firefox 140 or later.
- Optional: ffmpeg, for videos that need merging or converting. Settings → Media installs it with one click.

## Install

1. Download `Nivora-Setup-<version>.exe` from the [latest release](https://github.com/Nines-kyu/nivora-releases/releases/latest).
2. Run it. **For me only** is the default: it installs to `%LOCALAPPDATA%\Programs\Nivora` and needs no administrator rights. **For all users** installs to `Program Files` and asks for them.
3. Choose any of the optional tasks: a desktop shortcut, *Start Nivora with Windows* (straight into the tray), and *Open magnet links and .torrent files with Nivora*.
4. The last page offers **Launch Nivora** and a link to the steps for adding Nivora Connect to your browser.

**SmartScreen.** The installer isn't code-signed yet, so Windows may say *Windows protected your PC* the first time. Click **More info**, then **Run anyway**. Do this only for a file you downloaded from this page, and check it first (see [Verify a download](#verify-a-download)).

The installer also registers Nivora Connect's helper for Chrome, Edge and Firefox, so the extension connects to the installed Nivora without pairing.

## Portable version

`Nivora-<version>-portable.zip` needs no installation. Unzip it anywhere you can write to, such as a folder or a USB stick, and run `Nivora.exe` in the `Nivora` folder.

- Settings, the downloads list, logs, ffmpeg and yt-dlp updates are kept in a `data` folder next to `Nivora.exe`.
- It changes nothing in Windows' registry: no Start Menu entry, no file associations, no browser registration.
- Nivora Connect pairs with it once: click **Pair with Nivora** in the extension's popup, then approve the request in Nivora.
- It doesn't update itself: it tells you when a new version is out and links to this page.

Only one Nivora runs at a time, portable or installed.

## Verify a download

Each release has a `SHA256SUMS.txt` with the SHA-256 of every file. Put it in the same folder as your download, open PowerShell there and run:

```powershell
Get-Content .\SHA256SUMS.txt | ForEach-Object { $hash, $file = $_ -split '  ', 2; if (Test-Path $file) { "{0}  {1}" -f $(if ((Get-FileHash $file -Algorithm SHA256).Hash -eq $hash) { "OK " } else { "BAD" }), $file } }
```

Every file you downloaded should say `OK`. If one says `BAD`, delete it and download it again from this page.

## Nivora Connect (browser extension)

Nivora Connect hands what you download in the browser to Nivora. Until it is in the browsers' stores, add it from Nivora's folder. In Nivora, **Settings → Browser** has two buttons:

- *Add Nivora Connect to your browser…* opens these steps.
- *Open extension folder* shows the folder to choose.

**Chrome or Edge**

1. Open `chrome://extensions` (Edge: `edge://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and choose the `extension` folder in Nivora's folder.

**Firefox 140 or later**

- **With the signed add-on:** if the release, or Nivora's folder, has `Nivora Connect for Firefox.xpi` (signed by Mozilla), open `about:addons`, click the gear icon, choose **Install Add-on From File…** and pick it. It stays installed. After an update of Nivora, install the new file again to get the new version.
- **Otherwise:** open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…** and choose `manifest.json` in the `extension` folder. Firefox removes a temporary add-on when it closes.
- **Either way,** click **Allow access to sites** in the extension's popup, so it can send your cookies with downloads that need a login.

With the installed Nivora running, the popup says *Connected through the installed Nivora (native messaging): no pairing needed.* With the portable Nivora, click **Pair with Nivora** once.

Nivora Connect talks only to Nivora on the same PC and collects nothing: see the [privacy policy](PRIVACY.md).

## Updates

The installed Nivora (0.2.0 and later) keeps itself up to date.

- **When.** It checks about a minute after it starts, then once a day. **Settings → Updates** has *Check now*, the time of the last check, and two options:
  - **Check for updates automatically** (on by default);
  - **Download updates automatically** (off by default).
- **What it reads.** A small file, `nivora-update.json`, attached to the latest release here. Nothing about you is sent.
- **Signature-checked.** That file is signed, and Nivora trusts it only if the signature matches the key built into Nivora. It then downloads the new installer and installs it only if its size and SHA-256 match the signed file. It never installs the same or an older version.
- **Never without asking.** When an update is ready, Nivora asks: **Install now**, **Install when downloads finish** (while downloads are running), or **Later**.
- **How it installs.** Nivora closes, the installer runs silently with the folder and options you chose before, and Nivora starts again.
- **Portable.** The portable version only tells you that a new version exists and links to this page.

To update by hand, run the newer installer over the installed Nivora. A running Nivora is closed first. Your downloads list and settings are kept, and unfinished downloads come back paused, or resume if you turned that on in Settings.

Nivora 0.1.0 has no updater: install 0.2.0 over it once by hand.

## Uninstall

Settings → Apps → Installed apps → Nivora → **Uninstall**. The uninstaller:

- closes a running Nivora;
- removes its shortcuts, *Start with Windows*, the browser registration, and the magnet and .torrent registration;
- asks whether to keep your downloads list and settings (`%APPDATA%\Nivora`) for a later install. Choose **No** to delete them.

Your downloaded files are never deleted.

The portable version: delete its folder.

## Privacy

Nivora has no accounts, analytics or tracking. Downloads go straight from the site to your PC. Apart from your downloads, Nivora goes online only for:

- the daily update check on GitHub, which you can turn off;
- yt-dlp and ffmpeg updates, when you click them;
- the malware blocklist, if you turn it on.

Nivora Connect talks only to Nivora on the same PC. Details: [PRIVACY.md](PRIVACY.md).
