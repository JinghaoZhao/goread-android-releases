# GoRead for Android — Official Signed Releases

Official signed Android release APKs and [Obtainium](https://github.com/ImranR98/Obtainium) auto-update feed for **GoRead** — a calm, local-first offline read-later library and bilingual article reader.

- **Official Website**: [goread.madvincent.app](https://goread.madvincent.app/)
- **Android Early Access & Setup Guide**: [goread.madvincent.app/android/](https://goread.madvincent.app/android/)
- **Pocket / Omnivore / Instapaper Migration Guide**: [goread.madvincent.app/pocket-alternative/](https://goread.madvincent.app/pocket-alternative/)
- **Privacy Policy**: [goread.madvincent.app/privacy/](https://goread.madvincent.app/privacy/)
- **iPhone & iPad (App Store)**: [Download on the App Store](https://apps.apple.com/app/id6845899205)

---

## Install & Automatic Updates

### Option 1: Track Automatically in Obtainium (Recommended for Direct APK)
1. Install [Obtainium](https://github.com/ImranR98/Obtainium).
2. Tap to add directly: `obtainium://add/https://github.com/JinghaoZhao/goread-android-releases` — or import [`obtainium-config.json`](./obtainium-config.json) inside Obtainium.

### Option 2: Direct APK Download
- Latest release APK: [`goread-global-release.apk`](https://github.com/JinghaoZhao/goread-android-releases/releases/latest/download/goread-global-release.apk)
- Checksum file: [`goread-global-release.apk.sha256`](https://github.com/JinghaoZhao/goread-android-releases/releases/latest/download/goread-global-release.apk.sha256)

---

## Package & Signing Verification

| Field | Value |
| :--- | :--- |
| **Package ID** | `ai.madvincent.goread` |
| **Supported Android** | Android 8.0+ (API 26 – API 35) |
| **Latest Version** | `v1.1` (versionCode `5`) |
| **Signer DN** | `CN=Jinghao Zhao, OU=MadVincent Apps, O=MadVincent Apps, L=Seattle, ST=WA, C=US` |
| **Signing Cert SHA-256** | `09:0F:91:04:6F:09:F9:B0:A5:22:14:DB:6C:F9:1F:4A:4D:42:5F:4D:09:43:D7:84:26:51:3D:72:2B:B9:F9:6B` |
| **`v1.1` APK SHA-256** | `5a758d01983d23ac1e52eca42af0d55be0911775b46ff98ee4ff22d692d058ab` |

Verify locally before installing:
```sh
shasum -a 256 -c goread-global-release.apk.sha256
```

---

## 中文说明

这里是 **GoRead 安卓原生国际版（`ai.madvincent.goread`）** 的官方正式签名 APK 发布仓库，支持通过 **Obtainium** 自动追踪更新，与 Google Play 正式版采用同一签名证书身份。

- **本地优先、零广告、零追踪**：支持免登录离线阅读、SQLite FTS5 毫秒全文检索与 `.goreadbackup` 跨端备份（与 iPhone / iPad 版互通）。
- **视口优先双语对照**：自带免费设备端离线翻译，支持 29 家 BYOK 大模型密钥直连（密钥仅存于 Android Keystore）。
- **通勤双语交替听书**：支持原文 / 译文 / 双语交替朗读及锁屏 `MediaSession` 媒体控制。
- **一键迁移**：纯本地解析导入 Pocket（HTML/CSV）、Omnivore（JSON/CSV）、Instapaper（CSV）、浏览器书签与 OPML。
