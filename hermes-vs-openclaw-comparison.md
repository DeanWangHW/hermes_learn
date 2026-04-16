# Hermes Agent vs OpenClaw 深度对比

> 生成时间: 2026-04-14

---

## 一、架构设计对比

| 维度 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **开发理念** | 自我改进型 Agent，封闭学习循环 | 功能导向的命令执行器 |
| **项目结构** | 单体仓库，模块化设计（agent、tools、gateway、hermes_cli） | 多仓库/多模块结构 |
| **配置管理** | `~/.hermes/config.yaml` + `.env`（分离） | `openclaw.json`（单一巨大配置文件） |
| **多实例支持** | ✅ Profiles 系统（`hermes profile create`） | ❌ 单实例为主 |
| **安装方式** | 一键安装脚本 (`curl | bash`) | npm 或手动安装 |

---

## 二、内存系统对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **内置内存** | `~/.hermes/memories/MEMORY.md` + `USER.md` | `workspace/MEMORY.md` + `USER.md` |
| **内存管理器** | `MemoryManager` + `MemoryProvider` 抽象类 | 简单文件读写 |
| **外部 Provider** | ✅ Honcho, Mem0, Hindsight（同时激活一个） | 有限支持 |
| **跨会话搜索** | ✅ FTS5 SQLite 全文搜索 | ❌ 无内置搜索 |
| **内存写入控制** | 每轮 `sync_turn()` + 异步刷新 | 同步写入 |
| **用户建模** | ✅ Honcho 方言集成 | ❌ 无 |

---

## 三、技能系统对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **技能格式** | `SKILL.md` + YAML frontmatter（agentskills.io 标准） | 主要是 `*.md` 文件 |
| **技能位置** | `~/.hermes/skills/`（集中管理） | 分散在 `workspace/skills/`, `~/.agents/skills/` |
| **Skills Hub** | ✅ 官方 Hub（`hermes skills browse`） | ❌ ClawHub（社区维护） |
| **渐进式披露** | ✅ 元数据优先，完整内容按需加载 | ❌ 无区分 |
| **平台绑定** | ✅ 每平台独立启用/禁用 | ❌ 无此机制 |
| **条件激活** | ✅ 基于条件工具可用性 | ❌ 无 |
| **前置要求检查** | ✅ 依赖环境变量、命令检查 | ❌ 无 |

---

## 四、工具系统对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **工具注册** | ✅ 中央 `tools/registry.py` | 分散在各模块 |
| **工具验证** | ✅ 运行时检查（`check_*_requirements()`） | ❌ 有限 |
| **工具集** | ✅ `toolsets.py` 定义，可配置 | ❌ 无显式工具集 |
| **MCP 支持** | ✅ 原生客户端（stdio + HTTP + Sampling） | 有但不完善 |
| **子 Agent** | ✅ `delegate_tool.py`，深度限制 2 层，隔离上下文 | ❌ 无或简陋 |
| **终端后端** | ✅ 6 种：local, Docker, SSH, Modal, Daytona, Singularity | 有限 |
| **文件系统** | ✅ 检查点 + `/rollback` 恢复能力 | ❌ 无 |

---

## 五、消息平台对比

| 平台 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **架构** | 单一 Gateway 进程，统一会话管理 | 分散适配器 |
| **支持平台** | Telegram, Discord, Slack, WhatsApp, Signal, Email, Home Assistant, Matrix, Mattermost, Feishu, WeCom | 类似但可能少几个 |
| **Telegram 特性** | ✅ Webhook 模式、Private Topics、群组提及控制、Forum 隔离 | 基础支持 |
| **Slack 特性** | ✅ 多工作区 OAuth | 基础支持 |
| **Feishu/Lark** | ✅ 原生支持 | ❌ 无 |
| **WeCom (企业微信)** | ✅ 原生支持 | ❌ 无 |
| **媒体支持** | ✅ 文档、视频、图片、语音 | 有限 |
| **会话持久化** | ✅ `SessionStore` SQLite | 可能不同 |

---

## 六、调度系统对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **调度器** | ✅ 内置 Cron (`cron/scheduler.py`) | 依赖外部 |
| **交付** | ✅ 可交付到任意平台（telegram/discord/slack等） | 有限 |
| **Silent 标记** | ✅ `[SILENT]` 抑制交付 | ❌ 无 |
| **文件锁** | ✅ 防止并发执行 | 可能无 |
| **后台任务** | ✅ 独立进程管理 + 通知 | ❌ 无 |

---

## 七、CLI 体验对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **TUI** | ✅ 完整 Curses 界面，多行编辑，状态栏 | 基础 prompt |
| **斜杠命令** | ✅ 自动补全、类别分组、帮助系统 | 可能有限 |
| **状态栏** | ✅ Token 使用、上下文压力百分比 | ❌ 无 |
| **换肤** | ✅ 7+ 内置皮肤 + YAML 自定义 | ❌ 无 |
| **Session 浏览** | ✅ 交互式会话列表 + 搜索 + 恢复 | ❌ 无 |
| **快速命令** | ✅ 用户自定义绕过 Agent 循环 | ❌ 无 |
| **Reasoning 显示** | ✅ 可配置推理强度和显示 | ❌ 无 |

---

## 八、提供商和模型支持对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **提供商标识符** | ✅ 统一 `call_llm()` / `async_call_llm()` | 分散处理 |
| **提供商路由** | ✅ 集中式路由器 + 凭证池 | 分散 |
| **Fallback 链** | ✅ 有序自动故障转移（`fallback_providers`） | ❌ 无 |
| **Nous Portal** | ✅ 一级提供商，400+ 模型 | 可能有 |
| **OpenRouter** | ✅ 200+ 模型，提供商偏好 | 可能有 |
| **Hugging Face** | ✅ 一级提供商 | ❌ 无 |
| **自定义提供商** | ✅ `custom_providers` 支持 | 有限 |
| **上下文长度探测** | ✅ 智能探测 + 缓存 + Banner 显示 | 可能硬编码 |

---

## 九、安全性对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|-----------|
| **危险命令检测** | ✅ `approval.py` 多模式匹配，路径保护 | 可能有 |
| **命令批准** | ✅ off / smart / manual 模式，可配置超时 | 有限 |
| **Secret 红化** | ✅ 输出时自动脱敏（API Keys、Token） | 可能有限 |
| **SSRF 保护** | ✅ Browser + Web 工具 URL 白名单 | ❌ 无 |
| **Path Traversal 防护** | ✅ 多处验证（技能、文件工具） | 可能有限 |
| **供应链审计** | ✅ CI 工作流扫描 PR + uv.lock 哈希 | ❌ 无 |
| **原子写入** | ✅ 关键文件防崩溃数据丢失（.env, config, cron） | ❌ 无 |
| **敏感路径保护** | ✅ `/etc/`, `/boot/`, `docker.sock` 写入拦截 | ❌ 无 |

---

## 十、迁移能力对比

Hermes 提供了完整的 OpenClaw 迁移工具 (`hermes claw migrate`)：

### 可迁移项目

| OpenClaw 数据项 | Hermes 目标 | 支持 |
|----------------|--------------|------|
| `SOUL.md` | `~/.hermes/SOUL.md` | ✅ |
| `MEMORY.md` | `~/.hermes/memories/MEMORY.md` | ✅ |
| `USER.md` | `~/.hermes/memories/USER.md` | ✅ |
| Skills (4 个来源) | `~/.hermes/skills/openclaw-imports/` | ✅ |
| 模型配置 | `config.yaml` | ✅ |
| 自定义提供商 | `config.yaml` | ✅ |
| API Keys | `~/.hermes/.env` | ✅（白名单限定） |
| 批准模式 | `command_allowlist` | ✅ |
| MCP 服务器 | `mcp_servers` | ✅ |
| TTS 设置 | `tts.*` | ✅ |
| 消息平台令牌 | `.env` | ✅ |
| 时区、超时等 | 对应配置 | ✅ |
| 会话重置策略 | `session_reset.*` | ✅ |

### 需手动迁移的 OpenClaw 特有功能

| 项目 | OpenClaw | Hermes 替代方案 |
|------|-----------|----------------|
| `IDENTITY.md` | `IDENTITY.md` | 合并到 `SOUL.md` |
| `TOOLS.md` | `TOOLS.md` | Hermes 有内置工具指令 |
| `HEARTBEAT.md` | `HEARTBEAT.md` | 使用 Cron 周期任务 |
| `BOOTSTRAP.md` | `BOOTSTRAP.md` | 使用 Context Files 或 Skills |
| Cron jobs | `cron-config.json` | 用 `hermes cron create` 重建 |
| Plugins | `plugins-config.json` | 用 Hermes 插件系统 |
| Hooks/Webhooks | `hooks-config.json` | 用 `hermes webhook` 或 Gateway hooks |
| Memory backend | `memory-backend-config.json` | 通过 `hermes honcho` 配置 |
| Skills registry | `skills-registry-config.json` | 用 `hermes skills config` |
| UI/identity | `ui-identity-config.json` | 用 `/skin` 命令 |
| Logging | `logging-diagnostics-config.json` | 在 `config.yaml` 中设置 |
| Multi-agent list | `agents-list.json` | 用 Hermes Profiles |
| Channel bindings | `bindings.json` | 手动设置每个平台 |

---

## 十一、Hermes 的独特优势

### 1. 封闭学习循环
- 技能自我改进
- 跨会话记忆和搜索
- Honcho 方言用户建模
- 定期记忆提醒

### 2. Profiles 多实例
- 同一安装运行多个隔离 Agent
- 每个 Profile 独立配置、内存、会话
- Token 锁防止凭证冲突

### 3. MCP Server 模式
- `hermes mcp serve` 暴露给编辑器
- 支持 stdio 和 Streamable HTTP
- 对话、会话、附件管理

### 4. Fallback Provider 链
- 有序自动故障转移
- `fallback_providers` 配置
- 提高可用性

### 5. 文件系统检查点
- 自动快照破坏性操作
- `/rollback` 恢复能力
- 防止误操作损失

### 6. Nix 支持
- Flake + NixOS 模块
- `uv2nix` 构建
- 持久化容器模式

### 7. Telegram Private Topics
- 单聊天内项目隔离
- 功能性技能绑定
- 工作流隔离

### 8. 国内平台支持
- Feishu/Lark 原生支持
- WeCom (企业微信) 原生支持
- 消息卡片、回调验证

### 9. Docker 容器
- 官方 Dockerfile
- 支持 CLI 和 Gateway 模式
- 卷挂载配置

### 10. ACP Server
- VS Code / Zed / JetBrains 集成
- Agent Communication Protocol 标准

---

## 十二、OpenClaw 的可能特有功能

| 功能 | 说明 |
|------|------|
| **UI/身份系统** | `ui-identity-config.json` 自定义界面 |
| **Skill 注册表** | `skills-registry-config.json` 技能管理 |
| **更早的 WeChat 集成** | Hermes 需通过 HermesClaw 桥接 |
| **Multi-agent 架构** | 原 `agents-list.json` 多 Agent 管理 |

---

## 十三、迁移命令速查

```bash
# 交互式迁移（预会显示预览）
hermes claw migrate

# 仅预览
hermes claw migrate --dry-run

# 用户数据模式（不迁移密钥）
hermes claw migrate --preset user-data

# 完整迁移（包含密钥）
hermes claw migrate --preset full --yes

# 自定义源路径
hermes claw migrate --source /custom/path/.openclaw

# 处理技能冲突
hermes claw migrate --skill-conflict rename  # skip/overwrite/rename

# 完全覆盖
hermes claw migrate --overwrite

# 迁移后清理
hermes claw cleanup
```

---

## 十四、核心差异总结

### 相比 OpenClaw，Hermes Agent 的核心改进：

1. **现代化架构** - 模块化、Provider 抽象、统一接口
2. **学习能力** - 记忆、技能、用户建模的闭环
3. **用户体验** - 完整 TUI、自动补全、状态反馈
4. **多实例** - Profiles 系统实现真正的多 Agent
5. **安全性** - 供应链审计、原子写入、SSRF 保护
6. **可扩展性** - MCP 双向（客户端+服务端）、插件系统
7. **生产就绪** - Webhook 模式、Fallback、原子操作
8. **平台覆盖** - 10+ 平台，包括国内主流工具

---

*本文档基于 Hermes Agent v0.6.0+ 代码和文档分析生成*
