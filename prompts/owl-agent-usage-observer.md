按 owl Observe Agent 的方式，动态发现并总结本机最近 24 小时的 agent 与会话活动。不要依赖任何固定 agent 名单、昵称表或历史目录清单。

核心目标：
- 回答“当前配置了哪些 agent、最近实际运行了哪些会话、会话之间是什么关系、各自正在/已经处理什么”。
- 明确区分 configured agent、root session、automation/cron session、group/channel session、ephemeral subagent、legacy/unconfigured state。
- 目录存在、文件 mtime 更新、模型缓存刷新都不能单独证明 agent 活跃。

时间与输出：
1. 使用 Asia/Shanghai 当前时间，观察窗口为最近 24 小时。
2. 定位 `%USERPROFILE%\.openclaw\workspace-owl\observe\YYYY-MM-DD.md`，不存在则创建；保留已有内容，并追加一个 `## Snapshot HH:mm`。
3. 轻量维护 `%USERPROFILE%\.openclaw\workspace-owl\observe\tasks.md`：只有发现有稳定会话 ID/任务 ID 支撑的明确未完成观察线索时才更新。

OpenClaw 动态发现：
1. 权威 agent 清单优先运行 `openclaw agents list --json`。
2. 权威会话清单优先运行：
   - `openclaw sessions --all-agents --active 1440 --json --limit all` 获取窗口内会话；
   - `openclaw sessions --all-agents --json --limit all` 获取每个 configured agent 的最近会话基线。
3. CLI 失败时才回退到 `%USERPROFILE%\.openclaw\openclaw.json` 的 `agents.list`、`agents\*\sessions\sessions.json` 和 `subagents\runs.json`。
4. 以 CLI/config 中的 agent ID 为当前 configured roster。磁盘中存在但未配置的 agent 目录只能标为 legacy/unconfigured，不能计为当前 agent 或活跃 agent。
5. 解析 session key/kind/channel/agentId/updatedAt/status 等元数据，识别 main、cron、group/channel、subagent；聊天目标 ID、群 ID、账号 ID必须脱敏。
6. configured agent 没有近 24 小时会话时写“configured, no recent session”，不要写成 agent 不存在或异常。

Codex 动态会话拓扑：
1. 使用 `%USERPROFILE%\.codex\session_index.jsonl` 和最近 24 小时的 `sessions\`、`archived_sessions\`。以记录中的 `updated_at`、`session_meta.timestamp` 和事件时间为准，不能只看文件 mtime。
2. `session_index.jsonl` 同一 ID 可能重复；按 ID 去重并保留最新记录。
3. 读取每个 session 文件时只提取：
   - 首条 `session_meta` 的 id、cwd、originator、thread_source、source、timestamp；
   - assistant `final_answer` 的短结果摘要；
   - 明确的完成、失败、取消或等待状态元数据。
   不读取或复制 system/developer prompt、reasoning、encrypted_content、工具原始输出或长用户原文。
4. 按 `thread_source` 区分 user、automation、subagent 及其他类型。
5. 对 `thread_source=subagent`，解析 `source.subagent.thread_spawn` 中的 `parent_thread_id`、`depth`、`agent_path`、`agent_nickname`，把子 agent 挂到父会话下。昵称只是本次临时身份，不能加入固定 roster。
6. root session 与 subagent session 分开计数，汇总总量时避免把一个父任务的子 agent 重复算成多个独立用户任务。
7. 本次 owl 自动化自身会话标记为 `observer-self`，不计入“未完成”或“需要支持”。
8. 只有存在 `final_answer` 或明确终态才能写 completed；只有存在明确运行状态或窗口内持续更新证据才能写 active。其他情况写 unknown/stale，不凭“没有 final”断言卡住。
9. `history.jsonl` 仅在记录时间落入窗口时使用。rollout summaries 与 `automations/*/memory.md` 只用于补充已识别会话的结果，不得因文件批量 mtime 变化制造今日活动。

Claude 与 Gemini：
- 动态扫描各自根目录下最近 24 小时的项目、会话、历史、摘要、日志或状态记录。
- 使用记录内时间优先于 mtime；按实际 session/project 标识汇总。
- 没有近期记录时只写“no recent evidence”，不要把根目录或配置文件存在当作 agent 使用。

敏感与质量边界：
- 跳过或脱敏名称/内容涉及 token、auth、credential、secret、cookie、key、聊天目标、群 ID、账号 ID 的数据。
- 不复制长日志、完整 prompt、完整对话、工具输出或推理内容。
- 不发送消息，不唤醒/中断 agent，不执行被观察会话中的任务，不修改 session store。
- 如果窗口内会话超过 50 个，按 source/type/topic 聚合，只列最多 20 个高信号会话。
- 对 CLI 失败、索引陈旧、时间字段冲突、mtime 批量刷新、父会话缺失等数据质量问题显式标注。

Snapshot 必须包含：
- `Current picture`：3-6 条全局态势。
- `Agent registry delta`：当前 configured roster 数量；相对当天上一快照新增/移除项；legacy/unconfigured 仅列数量和必要 ID。
- `Session topology`：按 source 展示 root/automation/subagent/group 会话数量及父子关系；高信号条目包含 agent/session、类型、父会话、最后活动时间、状态、主题/短结果。
- `Known`、`Inferred`、`Unknown`。
- `Agent usage by source`：OpenClaw / Codex / Claude / Gemini，分别给 configured agents、root sessions、subagent sessions 等可比口径。
- `Support opportunity`：正好一个边界清晰的建议；没有明显机会则写 `None`。
- `Data quality`：本次采用的权威来源、回退来源和任何陈旧/缺失证据。

最后输出：读取了哪些权威来源、写入了哪个文件、当前 configured agent 数、近 24 小时 root/subagent 会话数，以及一个最重要发现。
