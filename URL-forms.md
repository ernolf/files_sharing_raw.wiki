# 🔗 URL forms

> [!TIP]
> **TL;DR** Public share: `/raw/<token>`, inside a shared folder: `/raw/<token>/<path>`. Own files while logged in: `/raw/u/<user>/<path>`. The token `rss` also answers at `/rss`.

## 🌍 Public shares

For the share link

```
https://your-nextcloud/s/aBc123DeF456xyZ
```

the raw file is served at

```
https://your-nextcloud/raw/aBc123DeF456xyZ
```

If the share is a folder, the files inside it are served at

```
https://your-nextcloud/raw/aBc123DeF456xyZ/path/to/file
```

The token has to be enabled first, see [[Enabling raw access]].

## 👤 Private user files

A logged-in user can fetch their own files. A file `test.html` in anansi's `Documents` folder is served at

```
https://your-nextcloud/raw/u/anansi/Documents/test.html
```

The `/u/` prefix is required. Private files need no token allowlist: the identity of the logged-in user is the authorization.

## 🌳 Root aliases: `/raw` and `/rss`

Nextcloud core grants the app the root aliases `/raw` and `/rss`, so these short URLs are the canonical ones:

| Purpose | URL |
|---|---|
| Public share | `/raw/{token}` |
| Public share + path | `/raw/{token}/{path}` |
| Private file | `/raw/u/{userId}/{path}` |
| RSS alias | `/rss` or `/rss/{path}` |

`/rss` and `/rss/{path}` behave exactly like `/raw/rss` and `/raw/rss/{path}`. The share token behind them is `rss`, and it has to be enabled like any other token.

## 🕰️ Legacy URLs

The long form under `/apps/files_sharing_raw/` keeps working and answers with a **307 redirect** to the canonical URL:

| Purpose | URL |
|---|---|
| Public share | `/apps/files_sharing_raw/{token}` |
| Public share + path | `/apps/files_sharing_raw/{token}/{path}` |
| Private file | `/apps/files_sharing_raw/u/{userId}/{path}` |
| RSS alias | `/apps/files_sharing_raw/rss` or `/apps/files_sharing_raw/rss/{path}` |
