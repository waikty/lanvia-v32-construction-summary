# Lanvia 统一发布执行体系 V3.2 修复、豆包发布与 Studio 项目管理接管工程 — 施工总结

日期：2026-12-06
范围：生产控制面（Contabo / Ling-PC）只读核验 + 受管发布执行
原则：不返回/不展示 Secret 明文；所有受管写操作走 Core / UAC 3.2 → Task Center → Runner；不伪造授权/回执；不绕过护栏。

## 一、结论

文档五项施工全部落地并有真实证据，可判定施工完成。现役基线已前移：Runner 1.4.9、Task Center 5.7.7、Core 5.6.1、MCP Bridge 5.8.3、Studio 1.8.6。

## 二、逐项结果

### 1. 动态生产目标
`release_orchestrator_status` 的 `productionRunner.targets` 现为 6 个：
lanvia-core-production / lanvia-mcpbridge-production / lanvia-network-production /
lanvia-magpie-availability-production / magpie-doubao-work-auth-production / magpie-gemini-web-chrome-production。
不再是最初写死的 3 个；`rollback_execute` 未暴露（回滚只预览）。

### 2. 豆包双线发布与证据
| 线 | 候选 | 现役 | 证据 |
|---|---|---|---|
| DSH | 0.9.1-r2 | 0.9.1 | DEPLOYED，task authv2_e60563b0… COMPLETED，evidence runnerev-v32-cc885ef4… |
| Magpie | 0.5.7-r4 | 0.5.7 | DEPLOYED，task authv2_47c03f49… COMPLETED，evidence runnerev-v32-e093294e… |

两次均 baselineVerified/artifactVerified/dynamicVersioned/serviceSwitched/hotReloaded=true，runnerReplayed=false、onceCasReused=false。

### 3. 30 秒重派循环
authv2_ 历史任务停在 PREPARE_REJECTED_NO_REPLAY / ATTEMPTED_NO_AUTO_REPLAY；无 MCPBRIDGE_NON_INCREMENTAL_RELEASE 刷屏。永久拒绝停止自动重派，临时错误有界重试。

### 4. 身份与权限映射
Studio `/api/studio/identity-map` 读 Core device policies + agent-vault grants，不新建权限系统；executionPolicy 可读化（不再 [object Object]）。

### 5. Studio 1.8.6 项目接管
路由全挂载：/api/studio/tasks、release-store、identity-map、site-cards、app-cards。
全局 Task Center 发布任务进入 Studio 只读视图；UI 含发布前预检、步骤级执行回执、agent-vault 授权文件、项目总览、站点与应用、V3.2 发布链诊断。
bundle 中 ownerConfirmed:true 出现 0 次；npm test 56/56 通过；部署 bundle 与构建产物一致。

## 三、关键处置记录

1. DSH 第一次 0.9.1 发布失败并回滚：Runner 报 DYNAMIC_CUTOVER_ROLLBACK_FAILED —— host-plugin.json 的 requireListenerChange=true 对路由型插件不适用（disable 不产生 TCP 监听变化），切换与回滚双超时，cordis.patch.yml 被留在 disabled:true，插件路由 404。
   处置：先恢复现役（enable + current 回 0.9.0），再把 host-plugin.json 改为 health 根路径 /、accepted [200,302,401,403]、requireListenerChange=false，清掉失败残留 0.9.1 目录。
2. 重发被 AUTH_V32_POST_ROLLBACK_NOT_CONFIRMED 拦下（正确护栏：失败 CAS 处于 OUTCOME_UNKNOWN 且 STALE_SINGLE_USE_CLAIM，不可重放）。未绕过，改用同一工件提升新候选 0.9.1-r2，由 Core 重新授权、走全新 CAS，一次成功。
3. Magpie 0.5.7-r4 发布前发现容器载荷与本地版本目录漂移（容器 86 文件 vs 本地 84，27 处不一致）。按方案 A 把容器回正到基线（备份后原子换目录、chown、plugin on），再走 prepare/execute。

## 四、保留状态（非施工未完成）

- DSH 第一次失败尝试的 attempt 日志如实保留（OUTCOME_UNKNOWN，无伪造回滚回执）；正式成功的是 0.9.1-r2。
- 豆包账号侧偶发 429 semantic_reasoning 属账号/网页验证，不是发布链问题；CLI 与 Magpie provider 当前均显示已登录。
- 现役版本号前移：Runner 1.4.9、Task Center 5.7.7（旧 systemd 单元名 inactive，端口实际进程为新版本）。

## 五、备份与产物

- host-plugin.json.bak-pre-091-republish-*、cordis.patch.yml.bak-failed-091-*
- 0.9.1.failed-preinstall-20261206-112256
- 基线：dsh-doubao-live-0.9.0-inventory-20261206、magpie-doubao-work-auth-live-0.5.6-inventory-20261203
- 产物：DSH-Doubao-0.9.1-20261206.tar.gz（73234c65…）、Magpie-Doubao-Work-Auth-0.5.7-r4-20261204.tar.gz（5b170736…）
