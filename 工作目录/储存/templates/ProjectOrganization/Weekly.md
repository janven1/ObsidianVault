---
type: OKR
date: <% tp.file.creation_date("YYYY-MM-DD") %>
aliases: []
tags:
  - review/weekly
---
## End-of-week checklist

- ### Get to Inbox Zero
- [ ] 电子文件备份
- [ ] Memo整理
- [ ] Thoughs整理
- [ ] 周复盘
## Monthly initiatives


> [!Attention] Pay attention to this
> Keep these things in mind as you do this week's review

![[Monthly Review <% tp.date.now("YYYY-MMM", "P-1M") %>#This month]]

##  Last week

![[ <% tp.date.now("YYYY-[W]ww", -7) %>#This week]]

```dataview
table file.ctime.weekday as weekday
from "工作目录/01任务管理/004_Daily"
where file.ctime >= date(today) - dur(6 days)
```


> [!question] Questions to ask
> 1. What were your goals last week, and did you finish them?
> 2. What are you changing so that you can do them this month?
### Summary
#### 01存在问题


#### 02优秀之处


#### 03后续调整


#### 04遗留工作



## This week

> [!question] Questions to ask
> 1. If you could only get 5 specific goals done this week, what would they be?
> 2. How do they relate to your monthly initiatives and yearly OKRs?

### <font color="#ff0000">工作</font>
- **工作建议**：每日固定持续推进，并设置截止任务提前，且循序渐进不断磨合；
- **工作建议**：优先开始截止任务；
- **记录原则**：避免重复、及时、归类
- 想到就快干，看到就记录，否则屏蔽掉
- 不要为了记录而记录，要为了效率而记录‘



### <font color="#fff900">学习</font>
- 找到对应的位置(视频、*文档*)，在后续使用中增添细节；——在使用中学习；


### <font color="#004dff">探索</font>


### <font color="#00ff02">兴趣</font>


