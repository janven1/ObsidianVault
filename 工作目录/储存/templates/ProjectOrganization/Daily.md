---
type: OKR
date: <% tp.file.creation_date("YYYY-MM-DD-dddd") %>
<%* 
let url = 'https://www.tianqi.com/beijing/'
let res = await request({url: url,method: "GET"});
res = res.replace(/\s/g,'') 
r=/<ddclass="weather">[\s\S]*?<\/dd>/g
let data = r.exec(res)[0] 
r = /<span><b>(.*?)<\/b>(.*?)<\/span>/g
data = r.exec(data)
let weather='北京'+' '+data[1]+' '+data[2]
-%>
weather: <% weather %>
论文收集: 
论文阅读: 
复盘: 
tags: "review/daily"
---

[BackToHome](obsidian://open?vault=obsidian-study)
## DIRECTION
[[<% tp.date.now("YYYY-[W]ww", -7) %>#This week|本周任务规划]]
## GET READY
### GTD & Top Priority Tasks
- [>] [[<% tp.date.yesterday("YYYY-MM-DD") %>|Yesterday]]
![[<% tp.date.yesterday("YYYY-MM-DD") %>#Opportunities & Action Plan]]


## INSPIRATION
### Thoughts & Problems
- 两天之内的事情，在未来大概率是不会再处理；


### Memo


## TASK RECORD
### Deadline task



### Schedule task



## REVIEW
### What happened today?




### Summary
- 找到每天重复需要完成的事情想办法较给机器完成；
- 效率分析：判断自己每天能够优化的内容以及固定工作的效率提升；（比昨天进步一点就是成功）
#### 01存在问题


#### 02优秀之处


#### 03后续调整


### Opportunities & Action Plan
- 对于阶段重复任务输入模板避免重复劳动
- 每日任务与学习链接相连，避免与知识笔记本身相互链接
- 三思而后行，做可以很快，但是思考一定要慢下来；谋定而后动，审清题目
#### <font color="#ff0000">工作</font>
- **工作建议**：每日固定持续推进，并设置截止任务提前，且循序渐进不断磨合；
- **工作建议**：优先开始截止任务；
- **记录原则**：避免重复、及时、归类
- 想到就快干，看到就记录，否则屏蔽掉
- 不要为了记录而记录，要为了效率而记录‘



#### <font color="#fff900">学习</font>
- 找到对应的位置(视频、*文档*)，在后续使用中增添细节；——在使用中学习；
- 将学习链接与每日工作进行连接进行任务管理；
- 学习链接中应当包含最基础的学习目标或者学习期望——在使用中学习；



#### <font color="#004dff">探索</font>



#### <font color="#00ff02">兴趣/日常</font>



### Emotion



### Be Grateful!
- 


## END-OF-DAY CHECKLIST



## HABIT TRACKER

- [>] [[<% tp.date.tomorrow("YYYY-MM-DD") %>|Tomorrow]]

