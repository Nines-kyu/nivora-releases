# Nivora Connect privacy policy

*Last updated: 2 December 2026*

Nivora Connect is a browser extension that hands downloads, video pages and magnet links from your browser to Nivora, a download manager that runs on your own computer. This policy covers the extension and the Nivora app it talks to.

## The short version

Everything stays on your PC. Nivora Connect collects nothing, has no analytics or tracking, and sends nothing to its developer or to anyone else.

## What the extension handles, and where it goes

To hand a download to Nivora, the extension reads the following when you download something, choose *Download with Nivora*, or send media from its popup:

- the link and the file name
- the page it came from (the referrer)
- your browser's user agent
- your browser's cookies for that link, so that downloads which need a login also work in Nivora

The extension sends these only to the Nivora app on the same computer, through one of two routes:

- the browser's native messaging (`nivora-host.exe`, installed with Nivora)
- a local connection to `127.0.0.1`, which never leaves the computer

Nivora then downloads the file directly from the site it came from, like your browser would have.

Two features read the page you are on, inside your browser only:

- **Media in the popup.** To list what a tab plays, the extension looks at the response headers of media the browser loads (their type and size). Nothing is blocked or changed. This list is kept in the browser's session storage and is forgotten when the tab navigates or closes.
- **The "Download with Nivora" button** on video players (off by default) checks the size of the video under your pointer.

## What is stored

- **In the browser:** the extension's options (port, minimum size, skip key, theme, and the sites you allowed or hid the button on). If you paired it with Nivora, it also stores a random token that Nivora gave it. These stay in your browser's extension storage.
- **On your PC:** Nivora keeps your downloads list and settings in `%APPDATA%\Nivora` (or in the portable build's `data` folder). Cookies sent with a download are kept only until that download finishes, encrypted with Windows' data protection for your account, and are then deleted. Nivora's log never records full links or cookies.

## What is never done

- No data is sold, shared, or transferred to third parties.
- No data is sent to the developer: there are no servers, accounts, analytics, crash reports or advertising.
- Nothing is used for any purpose other than downloading what you asked for.

## Updates

The Nivora app (not the extension) checks once a day for a new version of Nivora. It reads a small signed file from GitHub (`github.com/Nines-kyu/nivora-releases`), which sends nothing about you. You can turn this off in Nivora's Settings, under Updates. The browser updates the extension itself through its store.

## Contact

Questions about this policy: Navi Rosca, through the issues of `github.com/Nines-kyu/nivora-releases`.
