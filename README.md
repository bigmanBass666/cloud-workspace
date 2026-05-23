# Cloud Workspace

跨平台 AI Agent 共享工作区。所有网页版 Agent 都可以克隆此仓库，共享文件、提示词模板、草稿等。

## 目录结构

- `prompts/` — 常用提示词模板
- `drafts/` — AI 生成的草稿内容
- `hisense-washing-machine/` — 海信洗衣机说明书（型号 XQG80-G1203F）
- `assets/` — 共享资源

## 使用方式

```bash
git clone https://github.com/bigmanBass666/cloud-workspace
```

每次开始新会话时，在 AI 工作前先拉取最新内容：

```bash
cd cloud-workspace && git pull
```

## 贡献规则

- `drafts/` 目录用于临时草稿，完成后移动到对应分类
- 大文件（>5MB）使用 Git LFS
- README.md 保持简短，详细信息放在各子目录
