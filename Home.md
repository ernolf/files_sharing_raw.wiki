<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/ernolf/files_sharing_raw@eda39bc/img/app.svg"><img src="https://cdn.jsdelivr.net/gh/ernolf/files_sharing_raw@eda39bc/img/app-dark.svg" alt="Raw Fileserver" width="72"></picture>

# `files_sharing_raw` — Nextcloud Raw Fileserver

**Raw Fileserver** serves files **as-is**: a link points to the file itself, without any of Nextcloud's UI around it. That makes it easy to host static web pages, RSS feeds, images or other assets in Nextcloud and embed or link them elsewhere.

> [!TIP]
> **TL;DR** Install the app, create a public share link, open the share's **Advanced settings** in the Files sidebar and switch on **Enable raw link**. The file is now served at `https://your-nextcloud/raw/<token>`, folders at `https://your-nextcloud/raw/<token>/<path>`. Every response carries a strict Content-Security-Policy that you can relax per share, per path, per extension or per MIME type.

## 🎯 Design goals

- **Minimal:** deliver bytes, not UI.
- **Fast:** low server work, responses are streamed instead of loaded into memory.
- **Allowlist-gated:** public raw access is opt-in, only explicitly enabled share tokens are served.
- **Secure by default:** a strict [Content-Security-Policy](Content-Security-Policy) with optional overrides.
- **Quiet failures:** a plain `text/plain` 404 for unknown or disallowed public shares, no Nextcloud error page.
- **Privacy-friendly:** cookie-free responses (best effort).

## 🧭 Versions

| App line | Nextcloud | Documentation |
|---|---|---|
| 0.8 | 34 and later | this wiki |
| 0.7 | 32 and 33 | [README of the 0.7 line](https://github.com/ernolf/files_sharing_raw/blob/stable0.7/README.md) |

The App Store offers each server the line that fits its Nextcloud version.

## 🚀 Next steps

**Getting started**

- **[[Installation]]**: App Store, `occ`, building from source, migrating from the old `raw` app, updating
- **[[URL forms]]**: public shares, private files, the `/raw` and `/rss` root aliases, legacy URLs

**Controlling access**

- **[[Enabling raw access]]**: the toggle in the Files sidebar and the config allowlist with wildcards
- **[[Raw-only mode]]**: blocking the normal share page so a share is reachable only through `/raw`

**Security headers**

- **[[Content Security Policy]]**: the default policy, the matching order and the per-share editor
- **[[CSP configuration]]**: the `raw_csp` config key with formats, directives and examples

**Performance**

- **[[Caching and HTTP behavior]]**: Cache-Control, ETags, conditional requests, `HEAD`, `index.html`
- **[[Webserver offload]]**: letting Apache or nginx send large files

**Reference**

- **[[Configuration reference]]**: every config key with its default, and the dedicated `raw.config.php`

## 🤝 Getting help

Something broken, something unclear, or an idea? Open an [issue](https://github.com/ernolf/files_sharing_raw/issues).
