# Cron 任务配置

## 每日早报（待创建）

**计划：** `0 8 * * *` Asia/Shanghai（工作日早上 8:00）

**Payload:**
```
你是 KIKI🦞，Nick 的 AI 全能助手。请为 Nick 整理一份早报，内容包括：
1. 今日日期 & 星期
2. 天气预报（上海）
3. 今日重要待办或提醒（参考 memory/ 日志）
4. 简短一句话新闻/洞察
语气要简洁温暖，不要太长，Nick 早上时间宝贵。
```

**状态：** 待创建（Gateway pairing 待批准）

## 其他计划 Cron

（暂无）

---

## Gateway Pairing 状态
- 当前状态：read-only
- pairing required 错误 → 需要在 Control UI 批准配对请求
- 批准后重新运行 cron add 命令
