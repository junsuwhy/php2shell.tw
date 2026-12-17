# Proposal

Owner：大哥

## Why

PHP 在 2026-12-17 14:00 UTC（台灣時間 22:00）發布 8.6.1、8.5.14、8.4.29、8.3.38、8.2.37，內含 15 項安全修補，其中 3 項為 CRITICAL（CVE-2026-151113、CVE-2026-150630、CVE-2026-150691）。PHP 官方在 12/16 的預告提到，CRITICAL 問題需要非預設設定或少見的部署才會碰到。全站共用的修補版號與各頁敘述還停在 11/19 版，讀者會看到過期的版號。

## What Changes

- 新增 `docs/news/2026-12-17-2200-php-net-security-release.md`（官方公告摘要）。
- `src/data/facts.yaml` 的修補版本改為 8.6.1、8.5.14、8.4.29、8.3.38、8.2.37，`updated_at` 改為 2026-12-17。
- 時間軸新增 `php-release-2026-12-17`。
- 首頁、`VersionMatrix`、`PendingFix`、懶人包、名詞表、`SafeVersions` 與 `dev` 的版本、是否受影響、行動清單頁同步更新。
- 平台頁只更新有查證過的部分：
  - Windows：官方 releases 目錄已上架 5 個版本。
  - Docker：截至 2026-12-17 23:10（台灣時間），Docker Hub `library/php` 尚未推送 12/17 版的正式 tag（只有 RC1，不可選用）。
  - 其他發行版與主機商：尚未針對 12/17 重新查證，維持 2026-11-20 的查證結果並明講。

## Capabilities

### New Capabilities

無（只改內容）。

### Modified Capabilities

無（只改內容）。

## Out of Scope

- 不寫攻擊方式、payload、主機資訊。
- `arch.html` 不動。
- 不重新查證 Windows 與 Docker 以外的平台廠商頁（另開變更處理）。

## Impact

- 檔案：`src/data/facts.yaml`、`src/data/timeline.yaml`、`src/data/glossary.yaml`、`src/components/**`、`src/pages/index.astro`、`src/pages/news/brief.astro`、`src/pages/dev/*.mdx`、`src/pages/dev/fix/docker.mdx`、`src/pages/dev/fix/windows.mdx`、`docs/news/`。
- 全站修補版本清單改為 12/17 版。
