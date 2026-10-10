# 🙈 Raw-only mode

> [!TIP]
> **TL;DR** Blocks the share page `/s/<token>`, so the share is reachable only through `/raw/<token>`.

For a **shared folder** this matters most: without raw-only, anyone with the share link can open the folder in Nextcloud's UI, browse the tree and discover every file. With raw-only there is no browsing at all, only requests for known file paths under `/raw/` succeed.

> [!IMPORTANT]
> Raw-only does **not** grant `/raw/` access. The token must also be enabled, through **Enable raw link** or the config allowlist (see [[Enabling raw access]]). Raw-only only decides whether `/s/<token>` is blocked in addition.

## 🖱️ In the Files sidebar

With **Enable raw link** active, open the **⋯** (three dots) menu in the raw link row and tick **Raw only**. From then on `/s/<token>` returns 404 for that share.

A share with a password is never served raw, so raw-only leaves its `/s/<token>` page reachable.

## ⚙️ In the config

| Key | Content |
|---|---|
| `raw_only_tokens` | exact share tokens, same format as `allowed_raw_tokens` |
| `raw_only_token_wildcards` | patterns with `*`, same syntax as `allowed_raw_token_wildcards` |

```php
<?php
$CONFIG = array (
  // Grant /raw/ access to these tokens:
  'allowed_raw_tokens' =>
  array (
    0 => 'html',
    1 => 'platform',
  ),
  'allowed_raw_token_wildcards' =>
  array (
    0 => 'nc-*',
  ),

  // Additionally block /s/ for these tokens (raw-only):
  'raw_only_tokens' =>
  array (
    0 => 'html',
    1 => 'platform',
  ),
  'raw_only_token_wildcards' =>
  array (
    0 => 'nc-*',
  ),
);
```

Here `html`, `platform` and every `nc-*` token are served under `/raw/`, while `/s/html`, `/s/platform`, `/s/nc-assets` and so on return 404.

> [!NOTE]
> A token may be listed in `raw_only_tokens` without being in `allowed_raw_tokens`. Then both `/s/<token>` and `/raw/<token>` return 404, unless the token is enabled through the toggle in the Files sidebar. That is a valid setup for shares managed in the UI while raw-only is enforced from the config.

## ➡️ Next

[[Content Security Policy]]
