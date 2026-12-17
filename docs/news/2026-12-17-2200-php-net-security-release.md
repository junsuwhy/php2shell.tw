---
title: "PHP 8.2.37, PHP 8.3.38, PHP 8.4.29, PHP 8.5.14, and PHP 8.6.1 Released!"
title_zh: "PHP 發布 8.6.1、8.5.14、8.4.29、8.3.38、8.2.37 安全更新（2026-12-17）"
source: PHP.net
source_type: 官方公告
url: https://www.php.net/archive/2026.php#2026-12-17-1
author: PHP Development Team
published_at: "2026-12-17T14:00:00+00:00"
published_at_taipei: "2026-12-17T22:00:00+08:00"
time_precision: exact
language: en
fetched_at: "2026-12-17"
tags: [官方, 修補]
audience: [developer, non-technical]
---

## 摘要（翻譯）

PHP 在 2026-12-17 14:00 UTC（台灣時間 22:00）發布 8.6.1、8.5.14、8.4.29、8.3.38、8.2.37。五個分支合計含 15 項安全修補，涵蓋 Apache、Core、Date、FPM、MySQLnd、OPcache/JIT、PDO_Firebird、Session、SOAP、Standard 等元件，其中 5 項為 CRITICAL（另含 3 項 High、7 項 Medium）。

## 重點

- **新版本**：8.6.1、8.5.14、8.4.29、8.3.38、8.2.37。前一次（2026-11-19）為 8.6.0、8.5.13、8.4.28、8.3.37、8.2.36（修補 CVE-2026-115560）；再前一次（2026-10-21，PHP2Shell）為 8.5.12、8.4.27、8.3.36、8.2.35。
- **5 項 CRITICAL CVE**（另含 3 項 High、7 項 Medium）：
  - CVE-2026-151113（GHSA-6mvj-rw88-vq2q）：PHP Apache 模組在內部重新導向時的 use-after-free。
  - CVE-2026-150630（GHSA-q3c8-9r63-7m6r）：PHP Apache 模組在被引入的腳本中止後造成記憶體損壞。
  - CVE-2026-150691（GHSA-72xx-jh52-448m）：JIT 在編譯過程中行程被終止後造成記憶體損壞。
  - CVE-2026-151070（GHSA-2pc2-jj6q-5rph）：MySQLnd 使用 gb18030 字元集時的字串跳脫繞過，可能導致 SQL 注入。
  - CVE-2026-128988（GHSA-8w5p-3fr7-83xp）：舊式字元集的 shell 跳脫繞過，可能導致指令注入。
- **12/16 預告**：PHP 官方在 2026-12-16 發出「Upcoming Critical PHP Security Release」預告（https://www.php.net/archive/2026.php#2026-12-16-1），說明最高嚴重度為 CRITICAL，且這些 CRITICAL 問題需要非預設設定或少見的部署才會碰到。
- **PHP 8.2 EOL**：8.2 分支的安全支援到 2026-12-31 為止，8.2.37 之後要規劃離開這個分支。
- **建議**：停在 10/21 或 11/19 版的環境，請升級到這些版本；升級完成前仍建議維持 `session.upload_progress.enabled=0`。
- **發行版與主機商**：本站尚未針對 12/17 新版重新查證各發行版套件與主機商的狀態，請看各自公告。Windows 官方 binary 已上架。
- 各版變更見 [PHP ChangeLog](https://www.php.net/ChangeLog-8.php)。
