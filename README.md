<div align="center">

<img src="www/icons/icon-192.png" alt="拾光英语 Logo" width="96" />

# 拾光英语

**面向手机和平板的 Kotlin + Jetpack Compose 原生大学英语练习应用**

[![Native Android](https://github.com/07xh/shiguang-english/actions/workflows/native-android.yml/badge.svg)](https://github.com/07xh/shiguang-english/actions/workflows/native-android.yml)
[![Native UI Emulators](https://github.com/07xh/shiguang-english/actions/workflows/native-ui-emulators.yml/badge.svg)](https://github.com/07xh/shiguang-english/actions/workflows/native-ui-emulators.yml)
[![University Offline APK](https://github.com/07xh/shiguang-english/actions/workflows/university-offline-apk.yml/badge.svg)](https://github.com/07xh/shiguang-english/actions/workflows/university-offline-apk.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-SDK%2035%20(minSdk%2026)-3DDC84?logo=android&logoColor=white)

[项目简介](#项目简介) · [功能模块](#核心特性与实现状态) · [架构与目录](#技术架构与目录结构) · [获取与构建](#快速开始) · [注意事项](#注意事项与合规声明)

</div>

---

## 项目简介

**拾光英语**是一款面向 Android 手机与平板的大学英语学习应用，涵盖**精听·笔试**与**背单词**双模式，支持 CET-4、CET-6、雅思、考研目录索引与按需缓存离线练习。

> **重要说明**：当前正式开发主线位于 [`native-android/`](native-android/)，采用 **Kotlin + Jetpack Compose 原生开发**，并非早期 Capacitor / WebView 套壳版本。仓库根目录的 `app-debug.apk` 与 `shiguang-original.apk` 均为历史旧包，**请勿当作最新原生版安装使用**。

---

## 核心特性与实现状态

| 模块 | 当前已实现 | 仍需验收 / 完善 |
| :--- | :--- | :--- |
| **双模式切换** | 精听·笔试 / 背单词原生界面与模式切换 | 真机切换恢复与视觉细节对齐 |
| **真题目录** | CET-4 (74)、CET-6 (51)、雅思 (72)、考研 (34) 共 **231 套目录元数据** | 目录清单不等于已内置全部 231 套完整试卷；少量历史源资源缺失 |
| **笔试练习** | 基础题型（选择 / TFNG / 填空 / 主观题）、答题卡、解析、交卷确认、**本机自动保存草稿** | 复杂题型、完整计分与整卷回顾 |
| **听力播放** | 原始 MP3 按需下载、播放与倍速控制 | 部分历史源文件缺失、完整时间轴与后台媒体会话 |
| **逐句精听** | 多空输入、句子跳转、自制 26 键 / 系统键盘切换、**本机自动保存草稿** | 键盘长按、精确逐句裁剪与全量真题验收 |
| **背单词** | 9 本大学及考试词书（校验 15,343 条去重词条）、4 档复习、离线保存学习状态 | 原版复习算法及更多交互细节 |
| **按需缓存** | 题目 / 音频 / 词库按需下载、HTTP Range 续传、分类清理 | 真机弱网、断网与源站不可达验证 |
| **响应式布局** | 手机底部导航 + 平板侧边导航与双列阅读布局、模拟器 Compose UI 烟雾测试 | 实体手机与平板逐屏验收 |

> 231 套大学考试目录与 15,343 条去重词条均为**资源清单 / 校验数据**，不代表轻量 Debug APK 已内置全部试卷、词条或音频。首次使用对应资源时需联网下载并通过校验后才可离线使用。

---

## 技术架构与目录结构

```mermaid
flowchart TD
    UI["Jetpack Compose UI (手机 / 平板自适应)"] --> ModeA["精听·笔试模块 (UniversityScreens / ReplicaHome)"]
    UI --> ModeB["背单词模块 (VocabRepository)"]
    ModeA --> Repo["UniversityRepository & LocalStudyRepository"]
    ModeB --> Repo
    Repo --> Store["OnDemandStore (按需下载 / HTTP Range 续传 / 校验)"]
    Repo --> Draft["UniversityAttemptStore & DataStore (本地草稿与学习状态)"]
    ModeA --> Player["AudioContainer / ReplicaSentencePlayer (MP3 & 句段播放)"]
```

```text
shiguang-english/
├── native-android/                  # 正式开发主线：Kotlin + Jetpack Compose 原生 Android 工程
│   ├── app/src/main/java/.../
│   │   ├── MainActivity.kt          # 应用入口
│   │   ├── data/                    # 题库/词库仓库、按需下载缓存、草稿持久化
│   │   ├── model/                   # 答题账本、音频容器与覆盖校验、精听挖空模型
│   │   └── ui/                      # 双模式原生界面、原版 UI 复刻组件与播放器
│   ├── app/src/main/assets/university/catalog.json  # 231 套真题目录元数据
│   ├── app/src/androidTest/         # 模拟器 Compose UI 与缓存/播放仪器测试
│   └── tools/                       # 大学英语资源打包与校验脚本
├── docs/                            # 原生交互契约、UI 对齐矩阵、音频资源审计文档
├── .github/workflows/               # 原生构建、模拟器 UI 测试、离线资源打包与音频审计工作流
├── android/ & www/                  # 早期 Capacitor / Web 资源（历史参考；www/icons 被原生复用为图标）
└── shiguang-original/ & recovered-source/  # 历史参考资料（不等于当前原生工程代码或完整资源）
```

---

## 快速开始

### 方式一：从 GitHub Actions 获取开发预览 APK

1. 打开 [Native Android (On-Demand Content)](https://github.com/07xh/shiguang-english/actions/workflows/native-android.yml) 工作流记录。
2. 选择最新一次**成功**的 `main` 分支运行，在 Artifacts 中下载 `shiguang-native-on-demand-debug`。
3. 解压 ZIP 后安装其中的 APK。

其他构建工作流（用途不同，请勿混淆）：
- [University Native Starter APK](https://github.com/07xh/shiguang-english/actions/workflows/university-native-starter.yml)：内置 4 类大学英语各一套校验后真题的轻量离线预览包。
- [University English Full Offline APK](https://github.com/07xh/shiguang-english/actions/workflows/university-offline-apk.yml)：严格完整性门禁的全量离线打包工作流（仅全部校验通过时产出）。
- [Android Native UI Smoke](https://github.com/07xh/shiguang-english/actions/workflows/native-ui-emulators.yml)：手机 / 平板模拟器 Compose UI 烟雾测试。

### 方式二：从源码本地构建

环境要求：**JDK 17**、**Android SDK Platform 35**、**Gradle 8.9**（AGP 8.7.3，Kotlin 2.0.21）。

使用 Android Studio 打开 `native-android/` 目录，或在已配置 Gradle 的命令行中执行：

```bash
cd native-android
gradle --no-daemon :app:testDebugUnitTest :app:assembleDebug
```

构建产物位于：`native-android/app/build/outputs/apk/debug/app-debug.apk`。

---

## 注意事项与合规声明

- **测试包验收边界**：Actions 产出的 Debug APK 仅为开发预览，**CI 编译与模拟器测试通过不等于真机功能与全部内容可用**；正式发布前需在实体手机和平板上逐项验收。
- **本地数据说明**：练习草稿按试卷与题型独立保存在本机，不会上传至题库来源站；卸载应用或清除应用数据将删除本地草稿。跨设备同步与在线排行榜尚未实现。
- **使用范围与素材授权**：本项目仅供个人英语学习与工程练习。第三方题目、音频、图片、词表的使用和再分发必须符合对应授权；本仓库代码不自动覆盖第三方素材的版权许可。

---

## 相关文档

- [native-android/README.md](native-android/README.md) — 原生 Android 工程、大学内容集成与离线打包详解
- [docs/native-ui-parity.md](docs/native-ui-parity.md) — 原生 UI 与交互已实现 / 待验收对照表
- [docs/native-interaction-contract.md](docs/native-interaction-contract.md) — 练习行为与功能验收契约
- [docs/audio-resource-audit.md](docs/audio-resource-audit.md) — 音频资源审计记录
