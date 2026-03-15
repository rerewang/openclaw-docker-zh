# OpenClaw-Docker-ZH

> 面向中国使用场景优化的 OpenClaw 容器化部署方案。通过 Docker 编排技术，彻底解决因宿主机系统和依赖环境各异导致的部署问题，实现“开箱即用”。

---

## 🎯 项目目的

在现场机器上直接安装 OpenClaw 时，往往会因为 Node.js 版本、系统缺库、国内网络等原因遇到各种报错。本项目的核心目标是：
1. **统一运行环境**：利用 Docker 提供完全一致、纯净且隔离的运行环境。
2. **降低上手门槛**：告别繁琐的 `.json` 配置文件，通过精简的 `.env` 环境变量即可启动服务。
3. **开箱即用国内 IM**：免去繁琐的插件安装步骤，镜像构建时自动预装中国主流 IM（企业微信、钉钉、飞书、QQBot、NapCat）插件。
4. **轻量化部署**：保持原汁原味的架构，无需引入外部的 MySQL、Redis 等数据库，所有的持久化数据仅保留在一个挂载目录中。

---

## 🛠️ 架构设计

本项目的核心理念是 **“轻量化编排 + 构建期预装 + 运行时智能配置”**：

- **基础镜像优化**：基于官方推荐的 `node:22-slim`，安装了包括 Playwright 浏览器（Chromium）、中文基础字体（`fonts-noto-cjk`）、视频/音频处理（`ffmpeg`）等必备依赖，并显式将时区设定为 `Asia/Shanghai`。
- **构建期预编译 (Pre-build)**：在 `docker compose build` 阶段，我们会通过 `git clone` 和 `npm install` 提前下载并编译所有的中文 IM 渠道插件。这样容器在现场启动时，不需要再次联网下载，极大提高了启动速度和稳定性。
- **智能配置同步 (`init.sh`)**：为了将繁杂的 `openclaw.json` 转变为友好的环境变量配置，我们在容器启动时插入了一段智能的 Python 脚本：
  - 它会读取 `.env` 环境变量，自动生成或更新 `/home/node/.openclaw/openclaw.json`。
  - 它甚至能处理复杂的 JSON 嵌套逻辑、单/多账号无缝迁移以及兼容性校验。
- **按需环境变量 (`.env` vs `.env.full`)**：我们将庞大的全量环境变量拆分成了两部分：
  - `.env.example`：**极简版**，只保留网关 Token、大模型 API Key（如 OpenAI、Claude 等）以及最常用的基础设置。带有全中文注释，极其清晰。
  - `.env.full.example`：**全量版**，供高级用户随时查阅和覆盖更深度的配置。

---

## 🚀 快速开始 (用法)

### 1. 环境准备
- 一台已安装 [Docker](https://docs.docker.com/engine/install/) 和 [Docker Compose](https://docs.docker.com/compose/install/) 的服务器。

### 2. 获取代码与配置
克隆本仓库到本地，并基于基础示例创建自己的环境配置：

```bash
git clone https://github.com/rerewang/openclaw-docker-zh.git
cd openclaw-docker-zh

# 复制基础环境变量模板
cp .env.example .env
```

### 3. 修改环境变量
打开刚创建的 `.env` 文件，填写**最关键的参数**：
- `OPENCLAW_GATEWAY_TOKEN`: 修改为一个复杂的随机字符串（客户端连接网关时必须）。
- 大模型 API 密钥（至少填写一个，例如 `OPENAI_API_KEY` 或 `ANTHROPIC_API_KEY` 等）。
- 国内 IM 的对应配置（如需启用，请取消对应行的注释）。

*(高级用法：如果你需要修改默认的端口映射，或更改配置挂载目录，也可以修改 `.env` 头部的 `OPENCLAW_DATA_DIR` 和端口设置。详见 `.env.full.example`)*

### 4. 构建并启动服务
使用 Docker Compose 进行构建和后台运行：

```bash
docker compose up -d --build
```
*注：首次运行 `--build` 时，由于需要安装系统依赖、Playwright 内核和 IM 插件，可能需要几分钟时间，请耐心等待（依赖网络情况）。*

### 5. 验证与日志
查看服务是否启动成功：
```bash
docker compose logs -f openclaw-gateway
```
如果日志中打印了 `✅ 配置同步完成` 和 `Starting OpenClaw gateway...` 等信息，说明你的 OpenClaw 已经就绪！

所有的运行状态、配置、下载的模型记忆等，都被安全地保存在了你指定的 `OPENCLAW_DATA_DIR`（默认为 `./data`）目录下，随时可以打包带走。

---

## 🧩 已预装的中国生态插件

| 渠道插件 | 说明 | 支持程度 |
| --- | --- | --- |
| **企业微信 (WeCom)** | 官方应用和自建应用 | 原生支持 |
| **钉钉 (DingTalk)** | 钉钉机器人 | 社区优质插件 |
| **飞书 (Feishu/Lark)**| 飞书机器人 | 原生支持 |
| **QQBot** | 官方 QQ 频道机器人 | 社区优质插件 |
| **NapCat** | 基于 NapCat 协议的 QQ 接入 | 社区优质插件 |

---

## 🙋‍♂️ 常见问题

**Q: 容器启动后报 `node` 用户没有权限写入 `./data` 目录怎么办？**  
A: `init.sh` 脚本内置了权限自动修复机制，但如果宿主机挂载卷存在严格的 ACL 限制，你可以尝试在宿主机手动执行：
```bash
sudo chown -R 1000:1000 ./data
```

**Q: 我想使用一个没在 `.env.example` 中出现的复杂配置，该怎么做？**  
A: 请打开 `.env.full.example` 文件搜索你需要的环境变量，将对应行复制到你的 `.env` 文件中修改即可，`init.sh` 会在下次重启时自动处理合并。

**Q: 我还需要配置独立的数据库吗？**  
A: **不需要。** 本项目主打轻量化设计，OpenClaw 内置了支持 JSON 文件及 SQLite 的数据层，且已配置好相关的挂载（`/home/node/.openclaw`）。你只需要关心这一个目录即可，无需维护 MySQL/PostgreSQL 等重型组件。
