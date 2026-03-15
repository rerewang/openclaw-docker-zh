# OpenClaw Docker Environment Setup

## TL;DR
> **Quick Summary**: Set up a Docker-based environment for OpenClaw, replicating the structure of `justlovemaki/openclaw-docker-cn-im`. The primary optimizations are to pre-install a set of IM-focused OpenClaw plugins and enhance the usability of configuration files (`.env` and `openclaw.json.example`).
>
> **Deliverables**:
> - `Dockerfile`: Configured for pre-compilation, version control via ARG, and Chinese localization (fonts, timezone).
> - `docker-compose.yml`: Orchestrating `openclaw-gateway`, with volume for persistence, and Chinese timezone setting.
> - `init.sh`: Intelligent configuration synchronization script from reference, integrated with updated configs.
> - `.env`: Simplified for essential variables, with clear Chinese comments.
> - `openclaw.json.example`: Clear Chinese comments, good defaults, and support for pre-installed plugins.
> - Pre-installed Chinese IM plugins (DingTalk, NapCat, WeCom, QQBot).
> - Verifiable Chinese TTS functionality.
>
> **Estimated Effort**: Medium
> **Parallel Execution**: YES - 3 waves
> **Critical Path**: Task 4 → Task 5 → Task 7

---

## Context

### Original Request
用户希望为 OpenClaw 应用创建一个基于 Docker 的统一环境，解决不同机器环境导致的问题。需要参考 `https://github.com/justlovemaki/openclaw-docker-cn-im.git` 项目，并结合用户需求进行改造和优化。

### Interview Summary
**Key Discussions**:
- **核心项目定位**: 专注于构建 OpenClaw 的 Docker 编排脚本，与参考项目保持一致。
- **构建方式**: 镜像构建时预编译 OpenClaw 核心和插件，而非运行时构建。
- **版本控制**: 通过 `Dockerfile` `ARG` 参数指定 OpenClaw 核心及插件版本。
- **配置管理**: 沿用参考项目 `init.sh` 中的 Python 脚本进行智能动态配置。
- **服务/持久化**: 无需额外数据库服务，仅持久化 `/home/node/.openclaw` 目录。
- **本地化方案**: Dockerfile 安装中文字体，docker-compose 设置时区 (`Asia/Shanghai`)，`openclaw.json` 配置中文 TTS (`zh-CN-XiaoxiaoNeural`)。
- **测试策略**: 采用 "测试后置" 策略，每个任务完成后通过 Agent-Executed QA 场景验证。
- **主要优化方向**:
    - **预装插件**: 预装参考项目中所有针对中国用户的 IM 渠道插件 (钉钉、NapCat、企业微信、QQBot) 及 OpenClaw 核心依赖。
    - **配置易用性**: 优化 `.env` 文件 (精简核心变量，高级/可选变量注释或独立文件说明)，优化 `openclaw.json.example` (清晰中文注释，良好默认值)。

**Research Findings**:
- 详细分析了 `justlovemaki/openclaw-docker-cn-im` 的 `Dockerfile`, `docker-compose.yml`, `init.sh`, `.env.example`, `openclaw.json.example`。
- 确认参考项目已采用构建时预编译、`ARG` 版本控制（对核心 OpenClaw 通过 `npm` 版本号，对插件通过 Git Tag/Branch）、Python 脚本动态配置等。
- 确认参考项目未集成额外数据库，且 `/home/node/.openclaw` 为主要持久化目录。
- 确认参考项目在 `Dockerfile` 中安装中文字体 (`fonts-noto-cjk`)，在 `docker-compose.yml` 中设置 `TZ: Asia/Shanghai`，并在 `openclaw.json.example` 中配置了 `messages.tts.edge.voice: "zh-CN-XiaoxiaoNeural"`。
- **OpenClaw TTS 验证研究**: 未找到直接的 API 或命令行验证方法。将通过检查 `openclaw.json` 中配置的存在和值，以及容器启动日志来间接验证。

### Metis Review
**Identified Gaps** (addressed):
- **Undefined Plugin Scope**: 已明确要预装的插件列表为参考项目中所有中国 IM 渠道插件。
- **Ambiguous Usability Improvements**: 已明确 `.env` 和 `openclaw.json.example` 的优化目标为提升最终用户体验，包括精简 `.env`、增加清晰中文注释、设置良好默认值。
- **Unverifiable Localization**: 已确定通过检查配置文件和日志来间接验证 TTS 功能。
- **Breaking Changes in Reference Project**: 将通过固定 OpenClaw 核心版本（npm 包版本）和插件版本（Git Tag/Branch）来降低风险。
- **Plugin Installation Failures/Conflicts**: 计划通过隔离安装步骤和细致的 QA 场景来解决。

---

## Work Objectives

### Core Objective
构建一个高效、稳定、易于配置且具备中文本地化支持的 OpenClaw Docker 环境，使其与参考项目 `justlovemaki/openclaw-docker-cn-im` 结构一致，并通过预装关键中国 IM 渠道插件和优化配置文件来提升用户体验。

### Concrete Deliverables
- `Dockerfile`
- `docker-compose.yml`
- `init.sh`
- `.env`
- `openclaw.json.example`
- OpenClaw Docker Image (containing core, IM plugins)

### Definition of Done
- [ ] 所有 Docker 文件 (`Dockerfile`, `docker-compose.yml`, `init.sh`, `.env`, `openclaw.json.example`) 都已创建并符合预期。
- [ ] Docker 镜像成功构建并包含所有预装插件。
- [ ] Docker Compose 服务成功启动，OpenClaw 网关正常运行。
- [ ] OpenClaw 配置能够通过 `.env` 环境变量动态同步并生效。
- [ ] 中文本地化 (字体、时区、TTS) 已正确配置并可验证。
- [ ] `.env` 和 `openclaw.json.example` 文件易用性得到提升，注释清晰，默认值合理。
- [ ] 所有 Agent-Executed QA 场景均通过。

### Must Have
- OpenClaw 核心及指定 IM 插件在镜像构建时完成预编译和安装。
- 能够通过 `Dockerfile` `ARG` 控制 OpenClaw 核心及插件版本。
- `.env` 变量能够智能地同步到 `openclaw.json`。
- Docker Compose 能够启动 OpenClaw 网关服务。
- `/home/node/.openclaw` 目录能够持久化。
- 支持中文显示、`Asia/Shanghai` 时区和中文 TTS。
- `.env` 和 `openclaw.json.example` 具有良好的用户体验。

### Must NOT Have (Guardrails)
- 不能引入额外的数据库服务到 `docker-compose.yml`。
- 不能修改 OpenClaw 核心逻辑。
- 不能偏离参考项目的核心编排模式。
- 不能有需要人工干预才能验证的 QA 场景。

---

## Verification Strategy (MANDATORY)

> **ZERO HUMAN INTERVENTION** — ALL verification is agent-executed. No exceptions.
> Acceptance criteria requiring "user manually tests/confirms" are FORBIDDEN.

### Test Decision
- **Infrastructure exists**: YES (Docker, Docker Compose)
- **Automated tests**: Tests-after
- **Framework**: Bash scripts for Docker commands and assertions.
- **If TDD**: N/A

### QA Policy
Every task MUST include agent-executed QA scenarios. Evidence saved to `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`.

- **CLI/TUI**: Use interactive_bash (tmux) — Run command, send keystrokes, validate output
- **API/Backend**: Use Bash (curl) — Send requests, assert status + response fields
- **File System**: Use Bash (cat, grep, ls) — Check file content, existence, permissions

---

## Execution Strategy

### Parallel Execution Waves

> Maximize throughput by grouping independent tasks into parallel waves.
> Each wave completes before the next begins.
> Target: 5-8 tasks per wave. Fewer than 3 per wave (except final) = under-splitting.

```
Wave 1 (Initial Setup & Research - Completed in Interview Mode):
├── Task 1: Clarify Plugin List [completed]
├── Task 2: Define Usability Improvements [completed]
└── Task 3: Research OpenClaw TTS Verification [completed]

Wave 2 (Foundation & Configuration - MAX PARALLEL):
├── Task 4: Initial Dockerfile Setup and Base Image [deep]
├── Task 5: Implement Plugin Pre-installation [deep]
└── Task 6: Update .env.example and openclaw.json.example [quick]

Wave 3 (Integration & Localization):
└── Task 7: Configure Localization and `init.sh` Integration [deep]

Wave FINAL (Verification & Cleanup):
├── Task 8: Final Integration Test and QA [deep]
└── Task 9: Clean up Draft File [quick]
```

### Dependency Matrix (abbreviated — show ALL tasks in your generated plan)

- **4**: None — 5, 6, 7
- **5**: 4 — 7
- **6**: None — 7
- **7**: 3, 5, 6 — 8

### Agent Dispatch Summary

- **Wave 2**: T4 → `deep`, T5 → `deep`, T6 → `quick`
- **Wave 3**: T7 → `deep`
- **Wave FINAL**: T8 → `deep`, T9 → `quick`

---

## TODOs

> Implementation + Test = ONE Task. Never separate.
> EVERY task MUST have: Recommended Agent Profile + Parallelization info + QA Scenarios.
> **A task WITHOUT QA Scenarios is INCOMPLETE. No exceptions.**

- [ ] 4. Initial Dockerfile Setup and Base Image

  **What to do**:
  - Replicate the base `Dockerfile` structure from `justlovemaki/openclaw-docker-cn-im`, but using `node:22-slim` as the base image.
  - Set `WORKDIR` to `/app`.
  - Install core system dependencies (`bash`, `git`, `jq`, `locales`, `chromium`, `ffmpeg`, `python3`, `socat`, `tini`, `unzip`, `websockify`, `fonts-noto-cjk`) using `apt-get`.
  - Add `ARG OPENCLAW_CORE_VERSION=2026.3.13` and install `openclaw` CLI globally using `npm install -g openclaw@${OPENCLAW_CORE_VERSION}`.
  - Set up `bun`, `uv`, `qmd`, `playwright` and its chromium browser dependencies.
  - Configure `HOME=/home/node`, `TERM=xterm-256color`, `NODE_PATH`, `LANG`, `LANGUAGE`, `LC_ALL`, `NODE_ENV`, `PATH` including `.linuxbrew` paths (if needed, otherwise remove `linuxbrew` setup).
  - Expose ports `18789` and `18790`.
  - Copy `init.sh` to `/usr/local/bin/init.sh` and make it executable.
  - Set `ENTRYPOINT ["/bin/bash", "/usr/local/bin/init.sh"]`.

  **Must NOT do**:
  - Do not install plugins yet; this will be handled in Task 5.
  - Do not include `linuxbrew` setup unless strictly necessary for OpenClaw core functionality. (Reference project includes it, but it might not be for OpenClaw core itself).

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: Requires careful replication and adaptation of a complex Dockerfile, handling dependencies and build processes correctly.
  - **Skills**: [`bash`]
    - `bash`: For Dockerfile commands and script execution.

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: 5. Implement Plugin Pre-installation, 7. Configure Localization and `init.sh` Integration
  - **Blocked By**: None (can start immediately)

  **References** (CRITICAL - Be Exhaustive):
  **Pattern References** (existing code to follow):
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/Dockerfile` - The primary reference Dockerfile for structure and dependency installation.

  **API/Type References** (contracts to implement against):
  - OpenClaw CLI `npm install` options.

  **Test References** (testing patterns to follow):
  - N/A

  **External References** (libraries and frameworks):
  - `https://docs.docker.com/engine/reference/builder/` - Dockerfile reference.
  - `https://nodejs.org/docs/latest/api/` - Node.js environment variables.
  - `https://playwright.dev/docs/intro` - Playwright installation.

  **WHY Each Reference Matters**:
  - `Dockerfile` (reference): Provides the exact commands and order for installing dependencies and setting up the environment.
  - Dockerfile reference: Ensures correct syntax and best practices for Dockerfile creation.
  - Node.js environment variables: Guides correct setup of Node.js related environment variables.
  - Playwright installation: Ensures correct installation of Playwright and its browser dependencies.

  **Acceptance Criteria**:
  - [ ] `Dockerfile` is created.
  - [ ] Docker image named `openclaw-base` builds successfully without errors.

  **QA Scenarios (MANDATORY — task is INCOMPLETE without these):**
  ```
  Scenario: Docker image builds successfully
    Tool: Bash
    Preconditions: Docker daemon is running.
    Steps:
      1. Navigate to the project root directory.
      2. Execute `docker build -t openclaw-base --build-arg OPENCLAW_CORE_VERSION=2026.3.13 .`
      3. Check exit code of the command.
    Expected Result: Command exits with 0.
    Failure Indicators: Non-zero exit code, error messages in build output.
    Evidence: .sisyphus/evidence/task-4-build-success.log

  Scenario: Verify base image components
    Tool: Bash
    Preconditions: `openclaw-base` image built.
    Steps:
      1. Run a temporary container from `openclaw-base`: `docker run --rm openclaw-base bash -c "npm list -g openclaw && which openclaw && node -v && npm -v"`
      2. Check if `openclaw` CLI, Node.js, and npm are installed and accessible.
    Expected Result: Output shows `openclaw` installed globally, `openclaw` command path, Node.js version (v22 or later), npm version (latest).
    Failure Indicators: Command not found errors, unexpected versions.
    Evidence: .sisyphus/evidence/task-4-verify-components.log

  Scenario: Verify Chinese font installation
    Tool: Bash
    Preconditions: `openclaw-base` image built.
    Steps:
      1. Run a temporary container from `openclaw-base`: `docker run --rm openclaw-base bash -c "fc-list :lang=zh"`
      2. Check if Chinese fonts are listed.
    Expected Result: Output contains a list of Chinese fonts.
    Failure Indicators: No Chinese fonts listed, `fc-list` command not found.
    Evidence: .sisyphus/evidence/task-4-verify-fonts.log
  ```

  **Evidence to Capture:**
  - [ ] Each evidence file named: task-{N}-{scenario-slug}.{ext}
  - [ ] Terminal output for CLI commands.

  **Commit**: YES
  - Message: `feat(docker): Initial Dockerfile setup for OpenClaw base image`
  - Files: `Dockerfile`
  - Pre-commit: `docker build -t openclaw-base .`

- [ ] 5. Implement Plugin Pre-installation

  **What to do**:
  - Modify the `Dockerfile` to install the following Chinese IM channel plugins:
    - **DingTalk**: `git clone --depth 1 https://github.com/soimy/openclaw-channel-dingtalk.git dingtalk && cd dingtalk && npm install --omit=dev --legacy-peer-deps && timeout 300 openclaw plugins install -l . || true`
    - **NapCat (OneBot v11)**: `git clone --depth 1 -b v4.17.25 https://github.com/Daiyimo/openclaw-napcat.git napcat && cd napcat && npm install --production && timeout 300 openclaw plugins install -l . || true`
    - **QQ 机器人**: `git clone https://github.com/sliverp/qqbot.git && cd qqbot && timeout 300 bash ./scripts/upgrade.sh || true && timeout 300 openclaw plugins install . || true`
    - **企业微信 (WeCom)**: `timeout 300 openclaw plugins install @sunnoy/wecom || true`
  - Ensure plugins are cloned into `/home/node/.openclaw/extensions` as in the reference.
  - Include cleanup steps (`rm -rf .git`) for cloned repositories to reduce image size.
  - The installation should be performed as the `node` user to avoid permission issues and reduce image size bloat from root operations.

  **Must NOT do**:
  - Do not change the OpenClaw core installation or base image setup from Task 4.
  - Do not introduce new plugins beyond the specified list unless explicitly requested.

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: Requires precise replication of plugin installation steps, handling Git cloning, npm installs, and OpenClaw CLI commands within a Docker build context.
  - **Skills**: [`bash`]
    - `bash`: For Dockerfile RUN commands, Git, npm, and OpenClaw CLI.

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: 7. Configure Localization and `init.sh` Integration
  - **Blocked By**: 4. Initial Dockerfile Setup and Base Image

  **References** (CRITICAL - Be Exhaustive):
  **Pattern References** (existing code to follow):
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/Dockerfile` - The plugin installation section for exact commands.

  **API/Type References** (contracts to implement against):
  - `openclaw plugins install` CLI command.

  **Test References** (testing patterns to follow):
  - N/A

  **External References** (libraries and frameworks):
  - Git documentation for `git clone`.
  - npm documentation for `npm install`.

  **WHY Each Reference Matters**:
  - `Dockerfile` (reference): Provides the exact commands and sequence for installing each specific plugin.
  - `openclaw plugins install` command: Ensures the plugins are correctly registered with OpenClaw.

  **Acceptance Criteria**:
  - [ ] Dockerfile updated with plugin installation steps.
  - [ ] Docker image builds successfully after plugin installation.
  - [ ] All specified plugins are detectable within the built image.

  **QA Scenarios (MANDATORY — task is INCOMPLETE without these):**
  ```
  Scenario: Docker image builds successfully with plugins
    Tool: Bash
    Preconditions: Docker daemon is running, `Dockerfile` updated from Task 4.
    Steps:
      1. Navigate to the project root directory.
      2. Execute `docker build -t openclaw-plugins --build-arg OPENCLAW_CORE_VERSION=2026.3.13 .`
      3. Check exit code.
    Expected Result: Command exits with 0.
    Failure Indicators: Non-zero exit code, error messages during build.
    Evidence: .sisyphus/evidence/task-5-build-plugins-success.log

  Scenario: Verify DingTalk plugin is installed
    Tool: Bash
    Preconditions: `openclaw-plugins` image built.
    Steps:
      1. Run a temporary container: `docker run --rm openclaw-plugins bash -c "ls -d /home/node/.openclaw/extensions/dingtalk"`
      2. Check for directory existence.
    Expected Result: Directory `/home/node/.openclaw/extensions/dingtalk` exists.
    Failure Indicators: Directory not found.
    Evidence: .sisyphus/evidence/task-5-verify-dingtalk.log

  Scenario: Verify NapCat plugin is installed
    Tool: Bash
    Preconditions: `openclaw-plugins` image built.
    Steps:
      1. Run a temporary container: `docker run --rm openclaw-plugins bash -c "ls -d /home/node/.openclaw/extensions/napcat"`
      2. Check for directory existence.
    Expected Result: Directory `/home/node/.openclaw/extensions/napcat` exists.
    Failure Indicators: Directory not found.
    Evidence: .sisyphus/evidence/task-5-verify-napcat.log

  Scenario: Verify QQBot plugin is installed
    Tool: Bash
    Preconditions: `openclaw-plugins` image built.
    Steps:
      1. Run a temporary container: `docker run --rm openclaw-plugins bash -c "ls -d /home/node/.openclaw/qqbot"`
      2. Check for directory existence.
    Expected Result: Directory `/home/node/.openclaw/qqbot` exists.
    Failure Indicators: Directory not found.
    Evidence: .sisyphus/evidence/task-5-verify-qqbot.log

  Scenario: Verify WeCom plugin is installed (npm global package)
    Tool: Bash
    Preconditions: `openclaw-plugins` image built.
    Steps:
      1. Run a temporary container: `docker run --rm openclaw-plugins bash -c "npm list -g @sunnoy/wecom"`
      2. Check if package is listed.
    Expected Result: `@sunnoy/wecom` is listed as a global npm package.
    Failure Indicators: Package not found.
    Evidence: .sisyphus/evidence/task-5-verify-wecom.log
  ```

  **Evidence to Capture:**
  - [ ] Each evidence file named: task-{N}-{scenario-slug}.{ext}
  - [ ] Terminal output for CLI commands.

  **Commit**: YES
  - Message: `feat(docker): Pre-install Chinese IM channel plugins`
  - Files: `Dockerfile`
  - Pre-commit: `docker build -t openclaw-plugins --build-arg OPENCLAW_CORE_VERSION=2026.3.13 .`

- [ ] 6. Update .env.example and openclaw.json.example

  **What to do**:
  - Create a simplified `.env` file (`.env.example`) that only includes the most essential variables required for a basic OpenClaw setup with pre-installed IM plugins.
  - Move advanced/optional configurations to a supplementary `.env.full.example` file or embed them as clear comments in the main `.env.example` with instructions for uncommenting.
  - Ensure all variables in `.env.example` have clear, concise Chinese comments explaining their purpose.
  - Review `openclaw.json.example` to ensure it has clear and accurate Chinese comments.
  - Set good default values in `openclaw.json.example` for pre-installed plugins and general OpenClaw settings to reduce initial configuration burden.

  **Must NOT do**:
  - Do not remove any functionality from the `.env` or `openclaw.json.example` that is present in the reference project, only refactor for usability.
  - Do not introduce new configuration options not present in the reference unless explicitly required for pre-installed plugins.

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Involves direct editing of configuration files based on clear guidelines.
  - **Skills**: [`writing`]
    - `writing`: For clear and concise Chinese comments.

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2
  - **Blocks**: 7. Configure Localization and `init.sh` Integration
  - **Blocked By**: None (can start immediately)

  **References** (CRITICAL - Be Exhaustive):
  **Pattern References** (existing code to follow):
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/.env.example` - Reference for all possible environment variables.
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/openclaw.json.example` - Reference for OpenClaw's default configuration structure.

  **API/Type References** (contracts to implement against):
  - N/A

  **Test References** (testing patterns to follow):
  - N/A

  **External References** (libraries and frameworks):
  - N/A

  **WHY Each Reference Matters**:
  - `.env.example` (reference): Provides the complete list of variables to consider for simplification and commenting.
  - `openclaw.json.example` (reference): Provides the structure for adding comments and setting defaults.

  **Acceptance Criteria**:
  - [ ] `.env.example` is created/updated with simplified essential variables and clear Chinese comments.
  - [ ] If applicable, a `.env.full.example` (or similar) is created for advanced options, or advanced options are clearly commented out in `.env.example`.
  - [ ] `openclaw.json.example` is updated with clear Chinese comments and sensible default values for pre-installed plugins.

  **QA Scenarios (MANDATORY — task is INCOMPLETE without these):**
  ```
  Scenario: Verify .env.example simplification
    Tool: Bash
    Preconditions: `.env.example` file is updated.
    Steps:
      1. Count the number of uncommented essential variables in `.env.example`.
      2. Check for the presence of a clear comment explaining advanced options.
    Expected Result: Number of essential variables is significantly reduced and advanced options are handled as agreed.
    Failure Indicators: Too many uncommented variables, lack of guidance for advanced options.
    Evidence: .sisyphus/evidence/task-6-env-simplified.log

  Scenario: Verify .env.example Chinese comments
    Tool: Bash
    Preconditions: `.env.example` file is updated.
    Steps:
      1. Use `grep -c '#'` to count comments.
      2. Use `grep` to check for specific Chinese comments (e.g., `# 模型 ID`).
    Expected Result: A high count of comments, including specific Chinese comments identified.
    Failure Indicators: Missing comments, unclear comments, non-Chinese comments where expected.
    Evidence: .sisyphus/evidence/task-6-env-comments.log

  Scenario: Verify openclaw.json.example comments and defaults
    Tool: Bash
    Preconditions: `openclaw.json.example` file is updated.
    Steps:
      1. Use `grep` to check for specific Chinese comments within the JSON structure.
      2. Use `jq` to inspect default values for pre-installed plugins (e.g., `jq '.channels.dingtalk.enabled' openclaw.json.example`).
    Expected Result: Expected Chinese comments are present, default values for plugins (like `enabled: true`) are set.
    Failure Indicators: Missing comments, incorrect default values.
    Evidence: .sisyphus/evidence/task-6-json-defaults.log
  ```

  **Evidence to Capture:**
  - [ ] Each evidence file named: task-{N}-{scenario-slug}.{ext}
  - [ ] Terminal output for CLI commands.

  **Commit**: YES
  - Message: `refactor(config): Enhance .env.example and openclaw.json.example usability`
  - Files: `.env.example`, `openclaw.json.example`
  - Pre-commit: N/A

- [ ] 7. Configure Localization and `init.sh` Integration

  **What to do**:
  - Ensure the `Dockerfile` includes `fonts-noto-cjk` installation and `LANG`, `LANGUAGE`, `LC_ALL` environment variables as `en_US.UTF-8` (as per reference, unless user wants `zh_CN.UTF-8`).
  - Ensure `docker-compose.yml` sets `TZ: Asia/Shanghai` in the `openclaw-gateway` service's environment.
  - Modify the `init.sh` script to ensure it correctly handles the updated `openclaw.json.example` and `.env` structure.
  - Ensure `openclaw.json.example` (or the base `openclaw.json` generated by `init.sh`) contains `messages.tts.edge.voice: "zh-CN-XiaoxiaoNeural"`.
  - Review and adapt `init.sh`'s Python script for any potential changes in OpenClaw's configuration structure due to version updates or new plugins.

  **Must NOT do**:
  - Do not change the base image or core OpenClaw installation.
  - Do not change plugin installation from Task 5.

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: Involves integrating changes across multiple files and ensuring correct script logic.
  - **Skills**: [`bash`, `python`]
    - `bash`: For Dockerfile and shell script commands.
    - `python`: For understanding and potentially adapting the Python script within `init.sh`.

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 3
  - **Blocks**: 8. Final Integration Test and QA
  - **Blocked By**: 3. Research OpenClaw TTS Verification, 5. Implement Plugin Pre-installation, 6. Update .env.example and openclaw.json.example

  **References** (CRITICAL - Be Exhaustive):
  **Pattern References** (existing code to follow):
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/Dockerfile` - Reference for `fonts-noto-cjk` installation and locale settings.
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/docker-compose.yml` - Reference for `TZ` setting.
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/openclaw.json.example` - Reference for TTS voice setting.
  - `https://raw.githubusercontent.com/justlovemaki/openclaw-docker-cn-im/master/init.sh` - Reference for the Python configuration synchronization script.

  **API/Type References** (contracts to implement against):
  - OpenClaw's configuration structure (specifically `messages.tts.edge.voice`).

  **Test References** (testing patterns to follow):
  - N/A

  **External References** (libraries and frameworks):
  - Linux `locale` and `timezone` settings.

  **WHY Each Reference Matters**:
  - Dockerfile, docker-compose.yml, openclaw.json.example (references): Provide the exact settings for localization.
  - `init.sh` (reference): Essential for understanding and adapting the dynamic configuration logic.

  **Acceptance Criteria**:
  - [ ] `Dockerfile` includes `fonts-noto-cjk` installation.
  - [ ] `docker-compose.yml` sets `TZ: Asia/Shanghai`.
  - [ ] `openclaw.json` contains `messages.tts.edge.voice: "zh-CN-XiaoxiaoNeural"`.
  - [ ] `init.sh` script is robust and correctly applies `.env` configs to the updated `openclaw.json` structure.

  **QA Scenarios (MANDATORY — task is INCOMPLETE without these):**
  ```
  Scenario: Verify Asia/Shanghai timezone is set
    Tool: Bash
    Preconditions: `docker-compose up -d` has successfully started the `openclaw-gateway` service.
    Steps:
      1. Execute `docker-compose exec openclaw-gateway date`
    Expected Result: Output shows current time with `CST` or `Asia/Shanghai` timezone.
    Failure Indicators: Incorrect timezone shown.
    Evidence: .sisyphus/evidence/task-7-verify-timezone.log

  Scenario: Verify Chinese TTS configuration in openclaw.json
    Tool: Bash
    Preconditions: `docker-compose up -d` has successfully started the `openclaw-gateway` service.
    Steps:
      1. Execute `docker-compose exec openclaw-gateway cat /home/node/.openclaw/openclaw.json | jq '.messages.tts.edge.voice'`
    Expected Result: Output is `"zh-CN-XiaoxiaoNeural"`.
    Failure Indicators: Incorrect or missing TTS voice setting.
    Evidence: .sisyphus/evidence/task-7-verify-tts-config.log

  Scenario: Verify dynamic config sync with an example variable (e.g., FEISHU_APP_ID)
    Tool: Bash
    Preconditions: `.env` is set up with `FEISHU_APP_ID=test_feishu_id`, `docker-compose up -d` has successfully started.
    Steps:
      1. Execute `docker-compose exec openclaw-gateway cat /home/node/.openclaw/openclaw.json | jq '.channels.feishu.appId'`
    Expected Result: Output is `"test_feishu_id"`.
    Failure Indicators: Incorrect or missing `appId` in `openclaw.json`.
    Evidence: .sisyphus/evidence/task-7-verify-feishu-id-sync.log
  ```

  **Evidence to Capture:**
  - [ ] Each evidence file named: task-{N}-{scenario-slug}.{ext}
  - [ ] Terminal output for CLI commands.

  **Commit**: YES
  - Message: `feat(localization): Configure Chinese localization and init.sh integration`
  - Files: `Dockerfile`, `docker-compose.yml`, `init.sh`, `openclaw.json.example`
  - Pre-commit: N/A

- [ ] 8. Final Integration Test and QA

  **What to do**:
  - Execute all QA scenarios from all previous tasks to ensure full system integration.
  - Verify overall Docker image size to ensure it's reasonable after all plugins and dependencies are installed.
  - Perform an end-to-end check of OpenClaw service startup and initial functionality (e.g., checking logs for successful plugin loading).

  **Must NOT do**:
  - Introduce new code or configuration. This task is purely for testing and verification.

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: Comprehensive system-level testing and verification.
  - **Skills**: [`bash`]
    - `bash`: For executing all Docker and OpenClaw related commands.

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave FINAL
  - **Blocks**: None
  - **Blocked By**: 7. Configure Localization and `init.sh` Integration

  **References** (CRITICAL - Be Exhaustive):
  **Pattern References** (existing code to follow):
  - All previous task QA scenarios.

  **API/Type References** (contracts to implement against):
  - N/A

  **Test References** (testing patterns to follow):
  - N/A

  **External References** (libraries and frameworks):
  - N/A

  **WHY Each Reference Matters**:
  - Previous QA scenarios: Provide the exact steps and expected outcomes for comprehensive integration testing.

  **Acceptance Criteria**:
  - [ ] All QA scenarios from previous tasks pass.
  - [ ] Docker image size is within acceptable limits (e.g., < 2GB, or a specific user-defined limit if provided).
  - [ ] OpenClaw service starts and logs indicate successful loading of all configured plugins.

  **QA Scenarios (MANDATORY — task is INCOMPLETE without these):**
  ```
  Scenario: All previous QA scenarios pass
    Tool: Bash
    Preconditions: All previous tasks completed.
    Steps:
      1. Execute all QA scenarios from tasks 4, 5, 6, 7.
    Expected Result: All individual QA scenarios pass.
    Failure Indicators: Any individual QA scenario fails.
    Evidence: .sisyphus/evidence/task-8-all-qas.log

  Scenario: Verify Docker image size is reasonable
    Tool: Bash
    Preconditions: All Dockerfile changes applied, image built.
    Steps:
      1. Execute `docker images openclaw-docker-zh | grep 'openclaw-docker-zh' | awk '{print $7}'`
      2. Compare size to a predefined reasonable limit (e.g., 2GB).
    Expected Result: Image size is less than 2GB (or user-defined limit).
    Failure Indicators: Image size exceeds the limit.
    Evidence: .sisyphus/evidence/task-8-image-size.log

  Scenario: Verify OpenClaw service starts and plugins load correctly
    Tool: Bash
    Preconditions: `docker-compose up -d` has started services.
    Steps:
      1. Execute `docker-compose logs openclaw-gateway | grep 'OpenClaw gateway started'`
      2. Execute `docker-compose logs openclaw-gateway | grep 'Plugin dingtalk loaded'` (for each plugin)
      3. Execute `docker-compose logs openclaw-gateway | grep 'Plugin napcat loaded'`
      4. Execute `docker-compose logs openclaw-gateway | grep 'Plugin wecom loaded'`
      5. Execute `docker-compose logs openclaw-gateway | grep 'Plugin qqbot loaded'`
    Expected Result: OpenClaw gateway start message is present, and all expected plugin loaded messages are present without errors.
    Failure Indicators: Service start message missing, plugin load messages missing, error messages in logs.
    Evidence: .sisyphus/evidence/task-8-service-startup-plugins.log
  ```

  **Evidence to Capture:**
  - [ ] Each evidence file named: task-{N}-{scenario-slug}.{ext}
  - [ ] Terminal output for CLI commands.

  **Commit**: YES
  - Message: `test: Final integration test and QA`
  - Files: N/A (this is a test task)
  - Pre-commit: N/A

- [ ] 9. Clean up Draft File

  **What to do**:
  - Delete the `.sisyphus/drafts/openclaw-docker-project.md` file.

  **Must NOT do**:
  - Delete any other files.

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Simple file system operation.
  - **Skills**: [`bash`]
    - `bash`: For `rm` command.

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave FINAL
  - **Blocks**: None
  - **Blocked By**: 8. Final Integration Test and QA

  **References** (CRITICAL - Be Exhaustive):
  **Pattern References** (existing code to follow):
  - N/A

  **API/Type References** (contracts to implement against):
  - N/A

  **Test References** (testing patterns to follow):
  - N/A

  **External References** (libraries and frameworks):
  - N/A

  **WHY Each Reference Matters**:
  - N/A

  **Acceptance Criteria**:
  - [ ] `.sisyphus/drafts/openclaw-docker-project.md` file is deleted.

  **QA Scenarios (MANDATORY — task is INCOMPLETE without these):**
  ```
  Scenario: Verify draft file is deleted
    Tool: Bash
    Preconditions: Task 9 executed.
    Steps:
      1. Execute `ls .sisyphus/drafts/openclaw-docker-project.md`
    Expected Result: Command fails with "No such file or directory".
    Failure Indicators: File still exists.
    Evidence: .sisyphus/evidence/task-9-verify-deletion.log
  ```

  **Evidence to Capture:**
  - [ ] Each evidence file named: task-{N}-{scenario-slug}.{ext}
  - [ ] Terminal output for CLI commands.

  **Commit**: YES
  - Message: `chore: Clean up planning draft`
  - Files: `.sisyphus/drafts/openclaw-docker-project.md`
  - Pre-commit: N/A