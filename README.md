<div align="center">

# Kook-Bot

**KOOK 多机器人项目合集** — 音乐播放 · 额度看板 · AI 对话 · 运维监控 · GitHub 通知 · 自动化助手

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-blue.svg)](LICENSE)
[![CI](https://github.com/chixiaotao-Exm/Kook-Bot/actions/workflows/test.yml/badge.svg)](https://github.com/chixiaotao-Exm/Kook-Bot/actions/workflows/test.yml)
![Node.js](https://img.shields.io/badge/Node.js-22%2B%20%2F%2024-339933?logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-KOOK-80E220)

[项目总览](#-项目总览) · [目录结构](#-目录结构) · [快速开始](#-快速开始) · [开发验证](#-开发验证) · [安全说明](#-安全与隐私) · [许可协议](#-许可协议)

</div>

---

## ✨ 特性概览

- **模块化独立部署**：仓库内 8 个子项目彼此独立，各自维护 `.env`、`data/`、端口、依赖与系统服务，可按需部署在同一台或多台 Linux 服务器。
- **多音源语音频道点歌**：支持网易云音乐、QQ 音乐与汽水音乐三音源接入、多机器人独立房间、网页控制台与多人协同切歌。
- **AI 与研发运维闭环**：涵盖 AI 文字/图片对话、Sub2API 额度看板、Linux 服务与证书巡检告警、GitHub 提交/PR/CI 通知桥以及仓库自动化执行工具。
- **隐私与边界隔离**：仓库不包含任何真实 Token、平台 Cookie、账号密码或私有素材；音乐网页默认使用原创 SVG 渐变背景。

---

## 📦 项目总览

| 项目 | 运行环境 / 默认端口 | 核心功能 | 文档 |
| :--- | :--- | :--- | :---: |
| 🎵 **`music-bot/`** | Node.js 24 · Python 3.10+ · FFmpeg<br>Web `:8787` | 网易云 / QQ 音乐 / 汽水音乐三音源点歌、多机器人独立语音房间、网页控制台、多人控制与管理员登录 | [README](music-bot/README.md) |
| 📊 **`quota-dashboard/`** | Node.js 22+ · 中文字体<br>Web `:18998` | Sub2API 账号额度、API Key 用量查询、KOOK 对话查询与定时图片播报 | [README](quota-dashboard/README.md) |
| 🤖 **`ai-bot/`** | Node.js 22.16+<br>Health `:18999` | 文字 AI 对话、图片回复、实时进度，以及双机器人按话题轮流互聊 | [README](ai-bot/README.md) |
| 🛠️ **`code-agent/`** | Python / Node.js | 实际源码读写、隔离测试与草稿 PR，固定操作本仓库 | [README](code-agent/README.md) |
| 🔔 **`bridge-bot/`** | Node.js 22+ | GitHub 提交、PR 与 CI 结果的 KOOK 频道通知桥 | [README](bridge-bot/README.md) |
| 🖥️ **`ops-center/`** | Node.js 22+ | Linux 资源与服务监控、网站接口与证书巡检、机器人总览、KOOK 告警和状态查询 | [README](ops-center/README.md) |
| 🍜 **`menu-bot/`** | Node.js 22+（仅标准库） | 指定文字频道发送“菜单”直接回复 Gran Furama 中文菜单图片（来源见[菜单说明](menu-bot/assets/menu-source.md)） | [README](menu-bot/README.md) |
| 🛡️ **`report-bot/`** | Node.js 22+ · Docker | 指定频道昵称 / 截图识别、本人确认、单次 PUBG 举报及回执 | [README](report-bot/README.md) |

---

## 🗂️ 目录结构

```text
Kook-Bot/
├── music-bot/              # 三音源语音点歌机器人与网页控制台（含 qishui/ 与 qq/ 接口）
├── quota-dashboard/        # Sub2API 额度查询与定时播报机器人
├── ai-bot/                 # AI 对话与双机器人互聊服务
├── code-agent/             # 仓库源码执行与草稿 PR 助手
├── bridge-bot/             # GitHub -> KOOK 事件通知桥
├── ops-center/             # 服务器资源、服务与证书运维中心
├── menu-bot/               # Gran Furama 中文菜单图片机器人
├── report-bot/             # PUBG 举报识别与回执机器人
├── docs/                   # 补充设计文档
├── THIRD_PARTY_NOTICES.md  # 第三方代码、依赖与素材许可声明
├── SECURITY.md             # 安全策略与漏洞反馈说明
└── LICENSE                 # PolyForm Noncommercial License 1.0.0
```

---

## 🚀 快速开始

```bash
git clone https://github.com/chixiaotao-Exm/Kook-Bot.git
cd Kook-Bot
```

进入你需要部署的子目录，按各自 README 安装依赖、复制 `.env.example` 为 `.env` 并填写私有配置：

```bash
# 以 music-bot 为例
cd music-bot
cp .env.example .env
npm ci
npm run build:web
```

> [!IMPORTANT]
> - **不要在仓库根目录直接运行 `npm start`**，各子项目拥有独立的依赖、端口与进程管理方式。
> - **每个 KOOK Token 应仅由一个正在运行的服务实例独占使用**，避免网关会话冲突。

---

## 🧪 开发验证

在对应子目录中安装依赖并运行测试套件：

```bash
# 音乐机器人
cd music-bot
npm ci
npm run build:web
npm test

# 额度看板
cd ../quota-dashboard
npm ci
npm test

# AI 对话机器人
cd ../ai-bot
npm ci
npm test
```

GitHub Actions（[test.yml](.github/workflows/test.yml)）会自动对各子项目执行测试，并检查音乐机器人的 Python QQ 音乐接口。CI 自动化不会连接生产服务器，也不会发送真实 KOOK 消息。

---

## 🔐 安全与隐私

- 完整 Token、平台 Cookie、账号密码、真实用户数据及服务器部署记录均**不包含**在本仓库中。
- 音乐网页默认使用仓库内原创 SVG 渐变背景；私人部署所使用的第三方动漫海报、机器人头像与截图不随源码分发。
- 发现安全问题请参考 [SECURITY.md](SECURITY.md) 进行反馈。

---

## 📄 许可协议

Copyright (C) 2026 chixiaotao-Exm and contributors.

> [!NOTE]
> 本仓库自有代码采用 **[PolyForm Noncommercial License 1.0.0](LICENSE)**（`PolyForm-Noncommercial-1.0.0`）授权：**允许非商业用途的免费使用、修改与分发，禁止任何商业用途**（包括商业运营、收费服务、付费托管或盈利性机构内部业务）。

- 完整条款请参阅根目录 [LICENSE](LICENSE)。软件按“原样”提供，不附带任何明示或暗示担保。
- 如需商业授权，请联系仓库作者另行取得书面许可；分发或修改本软件时须保留原有版权声明与许可证文本。
- **第三方组件与素材声明**：第三方代码、依赖与素材保留各自原有许可证及版权声明，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。其中：
  - `music-bot/qishui/signer/` 子目录继续采用其原 MIT 许可；
  - QQ 音乐 Python 依赖采用 GPL；
  - 餐厅菜单图片与数据、平台音乐与封面等第三方内容不由本仓库许可证重新授权，详见 [菜单素材说明](menu-bot/assets/LICENSES.md) 与 [音乐素材说明](music-bot/web/assets/LICENSES.md)。
