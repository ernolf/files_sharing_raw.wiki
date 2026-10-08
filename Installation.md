# 📦 Installation

> [!TIP]
> **TL;DR** Apps → search for **Raw Fileserver** → Install, or `occ app:enable files_sharing_raw`. Updates come through the Apps page like for any other app.

## 🧭 Requirements

| App line | Nextcloud | PHP |
|---|---|---|
| 0.8 | 34 and later | 8.2 and later |
| 0.7 | 32 and 33 | 8.1 and later |

The App Store offers each server the line that fits. The 0.7 line is documented in its [README](https://github.com/ernolf/files_sharing_raw/blob/stable0.7/README.md).

## 🛒 From the App Store

The app is published in the [App Store](https://apps.nextcloud.com/apps/files_sharing_raw). Install it through [Nextcloud's app management](https://docs.nextcloud.com/server/latest/admin_manual/apps_management.html#managing-apps) (**Apps** → search for **Raw Fileserver** → **Install**), or enable it with occ:

```bash
occ app:enable files_sharing_raw
```

## 🔨 From source

The app is built with [ncmake](https://github.com/ernolf/ncmake). Release tarball, build from source, `make rsync` and `make cp` are described in the ncmake [installation guide](https://github.com/ernolf/ncmake/wiki/Installation).

## 🔁 Migrating from the `raw` app

`files_sharing_raw` is the successor of [`ernolf/raw`](https://github.com/ernolf/raw), which stopped working with Nextcloud 32.

1. Disable the old app: `occ app:disable raw`
2. Install and enable `files_sharing_raw` as above.

All `raw_*` config keys (`allowed_raw_tokens`, `raw_csp` and the others) are read as before, no data migration is needed.

## 🔄 Updating

Update from the Apps page in the admin UI, no manual steps needed. For source-based installations see the ncmake guide, section [Updating](https://github.com/ernolf/ncmake/wiki/Installation#-updating).

## ➡️ Next

[[Enabling raw access]] shows how to switch on the first raw link.
