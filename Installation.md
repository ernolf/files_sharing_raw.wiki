# 📦 Installation

> [!TIP]
> **TL;DR** Apps → category **Files** → **Raw Fileserver** → install, or `occ app:enable files_sharing_raw`. Updates come through the Apps page like for any other app.

## 🛒 From the App Store

The app is published in the [App Store](https://apps.nextcloud.com/apps/files_sharing_raw). Install it through [Nextcloud's app management](https://docs.nextcloud.com/server/latest/admin_manual/apps_management.html#managing-apps) (**Apps** → category **Files** on the left → **Raw Fileserver** → install), or enable it with occ:

```bash
occ app:enable files_sharing_raw
```

## 🔨 From source

The app is built with [ncmake](https://github.com/ernolf/ncmake). Release tarball, build from source, `make rsync` and `make cp` are described in the ncmake [installation guide](https://github.com/ernolf/ncmake/wiki/Installation).

## 🔁 Migrating from the `raw` app

See the [README of the 0.7 line](https://github.com/ernolf/files_sharing_raw/blob/stable0.7/README.md#migrating-from-the-raw-app).

## 🔄 Updating

Update from the Apps page in the admin UI, no manual steps needed. For source-based installations see the ncmake guide, section [Updating](https://github.com/ernolf/ncmake/wiki/Installation#-updating).

## ➡️ Next

[[Enabling raw access]] shows how to switch on the first raw link.
