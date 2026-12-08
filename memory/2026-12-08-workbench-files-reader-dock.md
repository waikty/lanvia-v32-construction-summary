# Workbench 文件链路 · 统一阅读器 · Dock 施工记忆（2026-12-08）

## 一、已落地并有实测证据

1. **同源文件链路**：OpenList(5244) `/lanvia` ↔ KODBOX `{io:2}/` ↔ files.lanvia.art(3442) `openlist`。
   - 统一 `fileId = f_ + sha256(root + "\0" + name).slice(0,24)`，Workbench 与 Files Broker 计算一致（实测同一 ID）。
   - Files Broker 增加 OpenList 分页浏览、按修改时间倒序、`openlist` 聚合节点健康状态。
   - Files Broker 新增流式上传与回收站接口，与 Workbench 共用 `recycle-ledger.json`。
2. **对话回收站**：表 `wb_conversation_trash`。删除=隐藏+记账，不动 Core 消息与附件；恢复取消隐藏；彻底删除才调 Core DELETE。
3. **阅读器**：占中央舞台（保留左导航与右 Dock），打开绑定 Active Material，关闭自动收纳到 Dock；文本目录+搜索、图片组、媒体播放、PDF。
4. **资源压力**：废弃 Task Center 5.7.7/5.7.9 单元崩溃重启已停用，压力 NORMAL/OPEN。
5. **LeiBox**：官方 npx 安装完成；Workbench `capabilities/leibox` 与 Task Center `/v1/skills` 已注册。

## 二、坑与事实

- MCP `timeoutMs` 需 120000；改配置后要重启 ZCode。
- H3 / MeshCentral / Task Center 是本机服务，可 bash 修改。
- SeerMate 宿主：`Native task-selection: candidate-only`，未做勾选前后 diff 前禁止程序化勾选。
- hoptodesk “机械革命-极光X” `over_limit=true`，agent-desktop 通道不可用。
- `memory_context` 返回 `MEMORYHUB_NATIVE_BACKEND_UNAVAILABLE`；OpenViking 无通用 memory 写接口。

## 三、待办

- LeiBox SKILL.md/scripts 写入 Windows `C:\Lanvia\TaskCenter\skills\leibox\`。
- LeiBox P0 组件接入对话区。
- 机械革命恢复额度后走 agent-desktop → SeerMate/XYRM。
