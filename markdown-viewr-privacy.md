# Privacy Policy — Markdown Viewer (JS-Utils)

*Last updated: December 18, 2026*

**Markdown Viewer — JS-Utils** does not collect, transmit, store, or share any personal or sensitive user data.

## What the extension reads

The extension reads the content of Markdown files you open — local files (`file://`), Markdown URLs you navigate to, or text you paste or drop into the popup/scratchpad. That content is parsed and rendered entirely within your browser and is never sent anywhere.

## What the extension stores

Your display preferences (theme, typeface, text size, content width, feature toggles, and site allow/block lists) are kept in Chrome's extension storage (`chrome.storage.sync` / `chrome.storage.local`). If you are signed into Chrome, Chrome may sync those settings across your own devices using your Google account; they are never sent to us or to any third party. Text you paste into the popup is held in session storage only long enough to open it in the viewer tab, and is discarded when the browser session ends.

## Network activity

The extension makes no network requests of its own. All rendering libraries (`markdown-it`, `DOMPurify`, `highlight.js`, `KaTeX`, and `Mermaid`) are bundled directly inside the extension package. The single exception is the **"Open link in Markdown Viewer"** action, which fetches the URL you explicitly chose, and only after you grant access to that site.

## Third parties

There are no analytics, no telemetry, no advertising, and no third-party services of any kind.

## Contact

- Email: `jhoonjhar@gmail.com`
- Repository: https://github.com/toolsbyjs/Markdown-viewer
