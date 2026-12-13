# Muse 分区

Muse 可复用 Skills 的源码分区，与 `shared/`、`platforms/gpt/`、`platforms/grok/` 并列。
以后 Muse 沉淀的可复用经验都放这里，一 skill 一目录：

```text
muse/<skill>/
  SKILL.md            入口：frontmatter(name+description) + 路由
  references/         细则，按需读取
  templates/          交付模板
```

原则：
- 只存通用规则与模板；私人行程、订单号、凭证、内部链接不提交。
- 经验来自真实任务复盘，写清「为什么」和失败教训，不写空话。
- 与 shared/ 规则冲突时，以用户最新明确要求为准并报告冲突。
- 提交走 feature branch + PR，不直接推 main。

## Skills

| 名称 | 用途 |
|---|---|
| travel-coordination | 旅行统筹执行：筛选、核实、预订跟进、行程交付与台账 |
