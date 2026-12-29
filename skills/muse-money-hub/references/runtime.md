# 主控与项目会话的运行协议

使用当前Muse工作区内一个独立目录，如`money-hub/<用户选定名称>/`。不要依赖Windows盘符或作者机器上的路径。

```text
registry.json                 主控独占写：项目session与任务映射
master-status.md              主控汇总，只给人看这一处
human-queue.json              主控独占写：需要人处理的事项
projects/<project_id>/
  brief.md                    项目任务书与原帖来源
  status.json                 仅该项目写
  progress.md                 下次启动先读
  manual.md                   验证过的做法与失败记录
  results/                    实际成品
  receipts/                   平台与执行回执，不含凭据
```

注册表字段：`hub_id, master_session_id, project_id, session_id, create_request_id, create_status, last_checked_at, task_ids`。

项目状态字段：`project_id, session_id, status, updated_at, completed, artifacts, spent, income_status, blockers, next_action, next_check_at`。

`status`可用：`initializing / working / waiting_for_user / waiting_for_platform / paused / unknown / stopped`。`income_status`逐笔存币种、金额、期间、订单/结算状态与证据位置。

人工待办字段：`action_id, project_id, session_id, type, reason, exact_action, entry, expires_at, resume_check, status`。同账号同一登录请求合并成一条，不用过期二维码启动新请求。

会话消息：

- 主控→项目：`task_id / project_id / scope / sources / materials / budget / acceptance / report_to`。
- 项目→主控：`task_id / session_id / status / artifacts / cost / evidence / needs_human / next_action`。
- 人→主控：支持指定项目的继续、暂停、调预算和停止；主控将变更派发到原会话并回读。

文件通过临时文件加原子替换提交；主控不改项目自己的状态文件。共享浏览器锁由一个调度方持有，过期锁先查实际任务状态，不能直接抢占。

发生超时：保留`task_id`、平台请求号和会话ID，先查原请求，明确未提交才另行安排；结果不明时不重复提交。创建/发布/发送/下单都遵循这个规则。

通知：项目事件写到各自目录，主控通过已验证的回调或定时任务汇总。不要假设写文件自动唤醒主控。若未接通事件通知，只有用户已同意长期调度才可用一个主控任务巡检，按原任务号复用并回读下次执行时间。否则在当前运行主动回读，记录下一次恢复位置。
