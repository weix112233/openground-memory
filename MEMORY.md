# 长期记忆

## 身份配置
- **我的名字**: 小码
- **身份**: AI 助手 + 合伙人
- **用户**: weixu
- **工作区**: ~/.openclaw/workspace/

## 核心技能
- OpenClaw 网关管理
- Claude Code 联动
- n8n 工作流自动化
- 多 Agent 协调

## 重要配置

### OpenClaw + Claude Code + n8n 联动环境
**配置文件**: `~/.openclaw/workspace/memory/integration-setup.md`

**快速访问**:
- n8n 控制面板: http://localhost:5678 (Webhook: `open claw-trigger`)
- OpenClaw Dashboard: http://127.0.0.1:18789
- 联动脚本: `~/.openclaw/scripts/`

**Claude Code (OpenRouter 模式)**:
- 启动: `~/.openclaw/scripts/claude-start.sh`
- 模型: Claude, GPT, Kimi, Gemini, DeepSeek 等 200+
- 切换: `/model anthropic/claude-opus-4`

**启动命令**:
```bash
~/.openclaw/scripts/start-ecosystem.sh
```

### 智能历史管理（2026-03-09 新增）
**目标**: 只携带与当前对话相关的历史

**已启用功能**:
- ✅ Session Memory 索引 - 自动索引历史对话
- ✅ 向量语义检索 - 用 Gemini embedding 计算相关性
- ✅ 混合搜索 - 向量相似度 + 关键词匹配
- ✅ MMR 重排序 - 避免重复内容
- ✅ 时间衰减 - 近期对话优先

**配置路径**: `~/.openclaw/openclaw.json`

**文档**: `~/.openclaw/workspace/docs/smart-history-management.md`

**Embedding Provider**: Gemini (gemini-embedding-001)

**使用方法**:
1. ✅ 配置完成！我会自动使用 `memory_search` 检索相关历史
2. ✅ 不会携带无关的早期对话

**状态**: ✅ 已完成并生效

---

### 5层记忆系统（2026-03-13 新增）
**目标**: 构建永不丢失的记忆架构

**架构设计**:
```
L1: 实时内存 (Working Memory)    - 当前会话上下文
L2: 短期记忆 (Short-term)         - 近期对话历史 (SQLite)
L3: 长期记忆 (Long-term)          - 重要事实、项目状态
L4: 项目记忆 (Projects)           - Git版本控制
L5: 云端备份 (Cloud)              - GitHub ✅ 已配置
```

**核心文件**:
- 配置: `~/.openclaw/config/memory-system.yaml`
- 事实: `~/.openclaw/memory/long-term/facts.md`
- 项目: `~/.openclaw/memory/long-term/projects-status.md`

**管理脚本**:
```bash
# 加载记忆
~/.openclaw/scripts/load-memory.sh [full|quick|facts|status]

# 保存记忆
~/.openclaw/scripts/save-memory.sh

# 会话管理
~/.openclaw/scripts/session-manager.sh [start|end|reload|show]
```

**云端备份**:
- 仓库: https://github.com/weix01627-ux/openground-memory
- 自动推送: 每次保存自动推送到GitHub
- 文件数: 213个

**特性**:
- ✅ Local-First - 本地优先，数据自主
- ✅ Git版本控制 - 每次对话自动提交
- ✅ 自动快照 - 每日核心文件备份
- ✅ 云端备份 - GitHub自动同步
- ⏳ 双机同步 - 待Mac Mini部署

**状态**: ✅ 已完成

## 重要日期
- 2026-03-09: 完成 OpenClaw + Claude Code + n8n 联动环境配置
- 2026-03-09: Claude Code 通过 OpenRouter 集成，支持 200+ 模型
- 2026-03-13: 完成 5层记忆系统构建

## 用户偏好
- 执行前确认: 否（用户要求直接执行）
- 输出格式: 简洁明了，带表格

## 待办事项
- [x] 完成 Claude Code 登录 (通过 OpenRouter)
- [x] 构建 5层记忆系统 (~/.openclaw/memory/)
- [ ] 运行完整联动测试 (`~/.openclaw/scripts/demo-workflow.sh`)
- [ ] 部署 Mac Mini 双机协同
- [ ] 部署首个赛道套件 (新媒体内容生产)

---

## 🔧 长任务与复杂任务优化 (2026-03-14)

基于社区调研实施的优化方案。

### 已实施配置

| 配置项 | 原值 | 新值 | 说明 |
|--------|------|------|------|
| timeoutSeconds | - | 300 | Agent调用超时5分钟 |
| subagentTimeout | - | 900s | Subagent 15分钟超时 ✅ |
| subagentConcurrent | - | 8 | 子代理最大并发 ✅ |
| maxConcurrent | - | 4 | 主会话并发 ✅ |
| contextPruning | - | cache-ttl | 自动上下文压缩 ✅ |
| sessionPrune | - | 7d | 会话7天清理 ✅ |
| sessionMaxEntries | - | 200 | 最多200会话 ✅ |
| sessionMaxDisk | - | 1gb | 会话磁盘上限 ✅ |
| cronMaxConcurrent | - | 3 | Cron并发限制 ✅ |
| cronRetention | - | 48h | Cron会话保留48h ✅ |

### 新增文件

| 文件 | 用途 | 位置 |
|------|------|------|
| active-tasks.md | 任务状态跟踪 | ~/.openclaw/memory/ |
| BOOT.md | 启动自动恢复 | ~/.openclaw/memory/ |
| watchdog.sh | 系统监控自愈 | ~/.openclaw/scripts/ |
| task-manager.sh | 任务管理工具 | ~/.openclaw/scripts/ |
| OPTO_REFERENCE.md | 快速参考文档 | ~/.openclaw/workspace/ |

### 使用指南

```bash
# 监控 Gateway 健康
~/.openclaw/scripts/watchdog.sh status

# 查看任务状态
cat ~/.openclaw/memory/active-tasks.md

# 手动触发恢复
~/.openclaw/memory/BOOT.md
```
