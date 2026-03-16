# iOS 上架自動化測試專案

驗證 Fastlane + GitHub Actions macOS Runner 基礎設施。

## 狀態

| 項目 | 狀態 |
|---|---|
| macOS Runner | ✅ |
| Fastlane 安裝 | ✅ |
| Dry Run 流程 | ✅ |
| Apple Developer 帳號 | ⏳ 待申請 |

## Lanes

- `verify_environment` — 驗證工具鏈
- `dry_run` — 模擬完整 CI 流程（不需要 Apple 帳號）
