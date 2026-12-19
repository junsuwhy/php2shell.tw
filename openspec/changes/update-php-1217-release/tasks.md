# Tasks

## 1. 查證

- [x] 1.1 2026-12-17 查 php.net 公告、12/16 預告、ChangeLog、GitHub Security Advisories
- [x] 1.2 查 Windows 官方 releases 目錄（5 個版本皆已上架）
- [x] 1.3 查 Docker Hub `library/php`（2026-12-17 23:10 台灣時間，正式 tag 尚未推送）
- [x] 1.4 2026-12-18 查證 Ubuntu、Debian、Alpine、RHEL、remi、Homebrew、cPanel、Plesk、DirectAdmin、ondrej PPA、Sury

## 2. 內容

- [x] 2.1 新增 `docs/news/2026-12-17-2200-php-net-security-release.md`
- [x] 2.2 `facts.yaml` 更新修補版本與 `updated_at`
- [x] 2.3 時間軸新增 `php-release-2026-12-17`
- [x] 2.4 更新名詞表、首頁、懶人包、`SafeVersions`、`VersionMatrix`、`PendingFix`
- [x] 2.5 更新 `versions`、`am-i-affected`、`checklist`
- [x] 2.6 更新 Docker 與 Windows 修補頁

## 3. 驗證

- [x] 3.1 `npm run build` 通過
- [ ] 3.2 預覽站抽查修補頁
- [x] 3.3 Docker Hub 已於 2026-12-18 台灣時間凌晨推送 12/17 正式 tag，Docker 頁已更新
- [ ] 3.4 大哥核准後合併

## 4. 廠商狀態後續更新（分支 content/vendor-1217）

- [x] 4.1 2026-12-18 重新查證各平台 12/17 版上架狀態
- [x] 4.2 更新 docker、ubuntu、debian、alpine、rhel、macos、panels 修補頁與 PendingFix、facts.yaml
- [x] 4.3 npm run build 通過
- [ ] 4.4 預覽站抽查修補頁
- [ ] 4.5 大哥核准後合併

## 5. 審查後修正（2026-12-19）

- [x] 5.1 改寫「暫時緩解」的說法：`session.upload_progress.enabled=0` 只針對 PHP2Shell 與 CVE-2026-115560，擋不住 12/17 的漏洞（PendingFix、mitigation、checklist、am-i-affected、eol 與各修補頁）
- [x] 5.2 Ubuntu：USN-9185-1 表格標明 22.04 以前對 CVE-2026-115560 為 not-affected；12/17 的 CVE 頁已建立（Needs evaluation），仍無 USN
- [x] 5.3 2026-12-19 重新查證：Alpine edge 全部、v3.25 php83、v3.24 php84 已有 12/17 版；RHEL 8／9／10 已有 12/17 勘誤，RHEL 7 只有 ELS
- [x] 5.4 小修：RHEL 7 的狀態、Plesk 本身版號、Debian／RHEL changelog 指令的 CVE、Docker 的 nts tag、Homebrew 表格格式
- [x] 5.5 npm run build 通過
