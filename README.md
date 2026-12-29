# GoRead for Android — Official Releases

Official signed Android APKs and [Obtainium](https://github.com/ImranR98/Obtainium) auto-update feed for **GoRead** — a calm, offline-first read-later library and bilingual article reader.

- **Official Website**: [goread.madvincent.app](https://goread.madvincent.app/)
- **Android Download & Guide**: [goread.madvincent.app/android/](https://goread.madvincent.app/android/)
- **Pocket / Omnivore Migration Guide**: [goread.madvincent.app/pocket-alternative/](https://goread.madvincent.app/pocket-alternative/)
- **iOS & Mac (App Store)**: [Download on the App Store](https://apps.apple.com/app/id6845899205)
- **Privacy Policy**: [goread.madvincent.app/privacy/](https://goread.madvincent.app/privacy/)

---

## Download & Automatic Updates

### Direct APK Download
- Latest release APK: [`goread-global-release.apk`](https://github.com/JinghaoZhao/goread-android-releases/releases/latest/download/goread-global-release.apk)
- Checksum file: [`goread-global-release.apk.sha256`](https://github.com/JinghaoZhao/goread-android-releases/releases/latest/download/goread-global-release.apk.sha256)

### Automatic Updates via Obtainium
1. Install [Obtainium](https://github.com/ImranR98/Obtainium).
2. Add GoRead in one tap: `obtainium://add/https://github.com/JinghaoZhao/goread-android-releases` (or import [`obtainium-config.json`](./obtainium-config.json)).

---

## Package & Checksum Verification

| Field | Value |
| :--- | :--- |
| **Package ID** | `ai.madvincent.goread` |
| **System Requirement** | Android 8.0+ |
| **Latest Version** | `v1.1` |
| **APK SHA-256 (`v1.1`)** | `9f31f1f8c83ff13894dd811ae59111eb79e47b4a5d40c798ff8b42d1e1277db8` |
| **Signing Cert SHA-256** | `09:0F:91:04:6F:09:F9:B0:A5:22:14:DB:6C:F9:1F:4A:4D:42:5F:4D:09:43:D7:84:26:51:3D:72:2B:B9:F9:6B` |

```sh
shasum -a 256 -c goread-global-release.apk.sha256
```

---

## 中文说明

**GoRead for Android** 官方签名安装包发布仓库，支持直接下载 APK 或通过 **Obtainium** 自动接收后续版本更新。

- **本地优先、零广告、零追踪**：免注册打开即用，离线保存全文与配图，支持毫秒级全文检索及 `.goreadbackup` 跨平台备份（与 iOS / Mac 版互通）。
- **逐段双语对照**：内置免费设备端离线翻译，支持专属保留术语表，也可填入自己的 OpenAI、Claude、Gemini、DeepSeek 等 API Key 直连。
- **通勤双语交替听书**：支持原文、译文或双语交替朗读及系统锁屏播控。
- **一键书库迁移**：本机离线导入 Pocket（HTML/CSV）、Omnivore（JSON/CSV）、Instapaper（CSV）、浏览器书签与 OPML。
