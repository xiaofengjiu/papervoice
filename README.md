# 纸声 PaperVoice

一个给人用的 iOS 电子书阅读器：**能看，也能听**。界面极简，安装包 15 MB 左右，不预置字体和语音包。

- PDF（文字版 + 扫描版 OCR）
- EPUB / TXT / MOBI / AZW / AZW3（MOBI 系为实验支持）
- 逐句高亮朗读、变速、睡眠定时、锁屏与耳机控制、后台播放
- 朗读引擎双轨：iOS 系统语音（免费离线）／ Azure 神经语音（更像真人，需自备 key）

## 技术形态

| 项目 | 选择 | 原因 |
| --- | --- | --- |
| 界面 | SwiftUI | 体积小、原生手感 |
| PDF 渲染 | PDFKit | 系统框架，按页渲染按页释放 |
| 扫描件文字 | Vision OCR | 纯离线，免费 |
| EPUB 解包 | 自写 ZIP 读取（Compression 框架解压） | 零第三方依赖，装包更小 |
| MOBI | 自写 PalmDOC 解压 + HTML 提纯 | 同上 |
| 朗读 | AVSpeechSynthesizer + AVAudioPlayer | 前者离线免费，后者播云端 MP3 |
| 工程生成 | XcodeGen | 一份 YAML 生成工程，避免手改 pbxproj |

无任何第三方 Pod / SPM 依赖。

## 目录

```
PaperVoice/
├─ project.yml                 # XcodeGen 工程定义（改 bundle id、版本在这里）
├─ .github/workflows/build.yml # GitHub Actions 云编译出 .ipa
├─ PaperVoice/
│  ├─ App/                     # 入口、Tab 结构
│  ├─ Models/                  # Book、BookUnit
│  ├─ Store/                   # 书架、正文、阅读状态
│  ├─ Import/                  # PDF / EPUB / ZIP / MOBI / TXT / OCR
│  ├─ Speech/                  # 切句、朗读调度、Azure 客户端
│  ├─ Net/                     # 局域网传书（Wi-Fi 上传页）
│  └─ Views/                   # 书架、阅读页、播放条、设置、传书
├─ 安装指南.md                  # 在未越狱 iPhone 上装的完整步骤
├─ 申请云端语音key.md            # 5 分钟拿到免费 Azure key
└─ 使用说明.md
```

## 云编译（推荐）

推到 GitHub 的 `main` 分支即自动编译，产物在 Actions → 运行记录 → Artifacts → `PaperVoice-ipa.zip`。

本地有 Mac 的话：

```bash
brew install xcodegen
xcodegen generate
open PaperVoice.xcodeproj
```

## 已知限制

- 带 DRM 的书（Kindle、微信读书、掌阅等购买的书）无法解析正文。
- MOBI 系若使用 HUFF/CDIC 压缩会提示先转换；用 Calibre 转 EPUB 最稳。
- 扫描版 PDF 首次朗读某页需 OCR，约 1–3 秒。
- 免费 Apple ID 签名 7 天有效，需在电脑上续签（书不丢）。

## 版本

1.0.0 — 首个可安装版本
