# Codex + Hanako 多 Agent 共享工作区

## 共享范围

`OH-WorkSpace` 同时是 Hanako 与 Codex 的治理根。两个 Agent 共享 `projects/`、`storage/`、`inbox/`、生命周期明确的 `_temp/` 内容以及根 `AGENTS.md`。它们不共享身份、cwd、内存、会话、数据库或凭据。

```text
OH-WorkSpace/
├── AGENTS.md
├── .optimize/
│   ├── rules.json                # Hanako
│   ├── codex-rules.json          # Codex
│   └── COLLABORATION.md          # 双方共享契约
├── _temp/
│   ├── collaboration/
│   │   ├── leases/
│   │   └── events.jsonl
│   ├── 检查点/                  # Hanako
│   ├── checkpoints/              # Codex
│   ├── 反悔区/                  # Hanako
│   └── trash/                    # Codex
└── projects/<slug>/
    ├── README.md
    ├── source.md
    ├── AGENTS.md
    ├── work/checkpoints/
    └── outputs/
```

两套 Agent 的备份与回收目录可共存，但回收账本不能混记。一个 Agent 不得以“同根”为由读取、搬移或删除另一个 Agent 的私有状态。

## 编辑与交接

1. 解析绝对路径，确认目标是共享根内路径。
2. 读 `.optimize/COLLABORATION.md`、项目 `README.md`、`source.md`、项目 `AGENTS.md`。
3. 用 `codex-optimizer/scripts/codex_optimizer.py collaborate status` 查租约；空闲时 `claim`，写明 Agent、目的、会话 ID。
4. 租约默认 30 分钟。有效租约属于另一 Agent 时停止写入；过期后恢复也要先核对 hash、最后检查点和 Git 状态。
5. 共用同一个 Agent 的重复 `claim` 返回现有租约；换入新任务时可由持租人显式 `--takeover` 延长。
6. 不同项目可并行；同项目不同文件只有依赖关系明确时才缩小租约范围。
7. 完成后运行验证，写双方可读的 `_temp/collaboration/checkpoint-<date>-<slug>.md` 和项目 `work/checkpoints/`。
8. `collaborate handoff` 只追加交接事件，最后 `release` 租约；事件不等于聊天消息，不向用户另行发送。

## 冲突边界

- 同名不同内容两份都保留；以 SHA256、来源和用户明确选择判定，不以 mtime 自动覆盖。
- 文本合并后重新检查编码、关系和验证命令。二进制冲突交用户裁决。
- 一边正在 Git 历史改写、合并或 rebase 时不并行写同项目；不要跨 checkout `reset --hard` 或强推。
- `.git`、sessions、历史会话、memories、插件、skills、数据库/WAL、认证与 `.env` 是不可跨 Agent 共享的私有面。
- 日期目录迁入项目时在 `source.md` 写来源与 hash；`项目索引.md` 和 `README.md` 只算名称/入口证据，不代替迁移记录。

## 治理与清理

- 活跃租约覆盖的项目不进入自动回收。
- 共享根清理先查两个 Agent 的检查点、回收账本和引用；任一仍在使用就保留。
- 两个 Agent 可各自软删自己的批次，但不得删除对方 `_temp` 恢复区。
- 同一个 `projects/` 项目只有一个主编辑位；各 Agent 的 Git checkout 独立，不能把未提交文件当作另一侧已保存。
- 规则阈值仍按各自现场文件生效；共享协议只约束路径、租约、交接、冲突与验证。
