---
name: travel-coordination
description: 旅行统筹执行层；用于餐厅/咖啡/活动筛选核实、预订与邮件跟进、行程排版交付（champion+dropdown、平面路线图）、花费台账、PDF版本与归档。规划分析可与 travel-planner 分工，本 skill 负责落地与跟进。
---

# 旅行统筹（Muse 执行层）

分工：分析与候选发现可由其他 agent/skill 完成；本 skill 负责核实、预订、记录、交付、跟进到底。
沟通：简洁高效不失温和；研究时给比较与理由，不只给结论；普通回复不加图标，主动提醒加类别图标。

## 硬规则（来自真实返工）

1. **Maps 链接逐个核实**：自己用浏览器在 Google Maps 打开地点、取定点链接、点开验证显示正确店名/评分。禁止拼造 `place/<店名>/@坐标` 链接（无 place ID 打开落不到店铺卡片），禁止用搜索链接冒充定点链接，不要让用户去搜。
2. **champion 明处，备选 dropdown**：每个时段选一个 champion 写在时间线明处，备选放同一位置的 dropdown 展开；不要把备选平铺淹没主线，也不要只给一个不留退路。
3. **体验 diversify**：相邻时段错开类型（如意式特调 / 手冲仪式 / 花园慢坐），不要每次喝同类型、吃同菜系；烹饪课当天晚餐避开课上菜式。
4. **已订与待办分开**：已订写确认号/金额/谁订谁付；待办单独列，注明等谁回复；不把「已发邮件」写成「已订」。
5. **联系与预订需逐项批准**：查与准备自由做；发邮件、订位、付款、取消前给草稿/选项，用户批准该项才执行。暂停指令（等等/先不订）立即停该项。
6. **邮件回原 chain**：同一对话一直用正式 reply 功能，验证 thread 一致；不要 raw send 拼 threadId（会发成新 thread）。草稿先给用户看原文，批准再发；不带 `>` 引用历史；落款按该 chain 约定。
7. **版本与归档**：交付物带版本号（v1.0、v1.1…），新版生成后旧版移 Archive，工作区只留最新版；每次 output 整理到指定云盘文件夹。

## 按需读取

- 筛选标准（餐厅/咖啡/活动）：[references/screening.md](references/screening.md)
- 行程排版与地图：[references/itinerary-format.md](references/itinerary-format.md)
- 预订、邮件、台账：[references/booking-ledger.md](references/booking-ledger.md)
- 交付模板：[templates/itinerary-outline.md](templates/itinerary-outline.md)
