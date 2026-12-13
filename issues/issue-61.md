# 生统爱好者周刊（第 61 期）：AI“证明”黎曼猜想后，科学家和大学还剩什么？

这里记录每周值得分享的生统相关内容，周五发布。

本杂志开源（GitHub: [openbiostat/biostat-weekly](https://github.com/openbiostat/biostat-weekly "openbiostat/biostat-weekly")），欢迎提交 issue 投稿或推荐生统相关内容。

[「生统爱好者周刊讨论区」](https://github.com/openbiostat/biostat-weekly/discussions "生统爱好者周刊讨论区")

## 封面图

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213134726.png)

## 本周话题：[AI“证明”黎曼猜想后，科学家和大学还剩什么？](https://mp.weixin.qq.com/s/hJX4Y5481vxijacY1LX1MQ)

11月20日，Anthropic数学家莱文特·阿尔珀格（Levent Alpöge）公布了与Claude合作给出的黎曼猜想证明。约1700万行Lean代码次日通过多套独立程序的核验。推导已经可以检验，证明里的新思路还有待同行理解。

## 生统研究

1. [Nature Communications | 比哈尔邦的空气，悄悄分了南北——穷人和富人谁更“吃亏”](https://mp.weixin.qq.com/s/SadgJjTUQIbUwxdM6ie67g%EF%BC%9B10.1038/s41467-026-77148-1)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213134939.png)

空气这东西，看不见摸不着，但谁呼吸谁承受。印度比哈尔邦，恒河贯穿东西，人口密度是印度全国平均的三倍，每平方公里挤着1106人。这里的空气里飘着的细颗粒物（即PM2.5，直径不超过2.5微米的悬浮粒子，小到可以直接穿透肺屏障进入血液），浓度高到什么程度？冬季部分村落日均值可以超过每立方米180微克——是印度国家标准的四倍半，是世界卫生组织24小时安全限值的十二倍。问题在于，过去没人能说清楚，具体是哪里的什么人，在承受多大的风险。

- 论文 DOI：10.1038/s41467-026-77148-1

2. [Environmental Health Perspectives | 住得越绿衰老越慢](https://mp.weixin.qq.com/s/DEVVWamTfFvSaL_fTgkHyA)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213135115.png)

身份证上的“日历年龄（Chronological Age）”在匀速增长，但在细胞与生理功能层面，人体的衰老节奏却千差万别。在高污染工业城市中，城市绿地究竟能不能抵消空气污染催人老化的负面效应？这一保护作用又是通过什么路径实现的？河北医科大学公共卫生学院张晓琳教授、闫丽娜副教授团队在环境健康顶刊《Environmental Health Perspectives (EHP)》上发表了最新重磅成果。研究基于高污染典型工业城市石家庄的 11760 名成年人（20—65 岁）加速纵向随访队列，采用 Klemera-Doubal 法（KDM）测算了多系统生物学年龄加速度（BAA），并依托基于群组的轨迹建模（GBTM）刻画了人群的异质性衰老轨迹。结果证实：周边绿地（500 米 NDVI）能使人群进入“加速衰老”轨道的几率显著降低 16%（OR: 0.84），而空气污染混合物则显著促进加速衰老；中介分析进一步量化揭示，绿地抗衰老获益中有整整 25.0% 是通过削减空气污染暴露来实现的。

- 论文 DOI：10.1021/EHP.6c00004

## 博文资讯

3. [固定效应模型、随机效应模型、线性混合效应模型之间有什么区别](https://mp.weixin.qq.com/s/KTdJfRNWj05CoUvSn2dF2w)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213135325.png)

固定效应模型（Fixed Effects Model, FE）、随机效应模型（Random Effects Model, RE）和线性混合效应模型（Linear Mixed Effects Model, LME）都是处理面板数据（或纵向数据）的重要方法，它们在控制个体差异和时间效应方面各有特点。

4. [GPT-6.1 Terra](https://openai.com/index/introducing-gpt-6-1-terra/?utm_source=chatgpt.com "GPT-6.1 Terra")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213135440.png)

Terra 更擅长快速处理视觉、电脑操作和明确的小任务；Sol 更擅长复杂推理、编程和长期多步骤项目。建议：日常任务用 Terra，科研分析和复杂编程用 Sol，最困难的研究设计用 Astra。

## 工具

5. [给 AI 编程助手加成本仪表、预算刹车和跨窗口交接](https://github.com/121212165/dsh-plugin-family "给 AI 编程助手加成本仪表、预算刹车和跨窗口交接")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213135606.png)

围绕 DeepSeek Harness（dsh）做的插件家族，25 个插件按真实工作流组织，原则是「选上就能用，不填表单、不学格式」。

6. [Knovum，本地优先的知识库工作台，问答结果逐句可回跳出处](https://github.com/madebyzan/knovum "Knovum，本地优先的知识库工作台，问答结果逐句可回跳出处")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213135730.png)

MIT 协议的桌面应用，macOS 与 Windows 可用。把 PDF、Word、扫描件、录音、视频放进一个 Space，语音转写、OCR、说话人分离和向量索引都在本机跑，不调云端接口，也不需要 API Key。转写用 whisper.cpp 加 Silero VAD，说话人分离用 pyannote，扫描件走 PP-OCR，索引用 Qwen3 embedding 配嵌入式 LanceDB。问答每句话带出处编号，点开跳回原文段落，源文件被替换后旧结论自动标记过期，这一点对做文献整理和录音复盘的人比较关键，因为本地问答最容易出的问题就是给一段看着通顺却无从核对的话。界面含简中在内 11 种语言，v0.5.0 于 12 月 3 日发布。安装包约 223 MB，端侧模型打进去了，装上即可离线运行。暂无 Linux 版。对统计与生统场景它没有内置模型库或统计接口，价值主要在把讲义、论文、录音和幻灯片整理成可回查的资料库。

## 资源

7. [目标试验模拟报告指南TARGET](https://mp.weixin.qq.com/s/NhtGTxYViHtsPLOOBB_8RA)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261213140014.png)

专为目标试验模拟（Target Trial Emulation, TTE）研究制定的报告指南，旨在提高观察性因果推断研究的透明度、规范性与可重复性。平台提供标准化报告清单、目标试验方案表、研究对象筛选流程图及相关方法学资源，帮助研究者完整报告研究设计、分析方法与结果。该指南由国际流行病学、统计学及临床研究专家共同开发，可为论文撰写、同行评审及研究质量评价提供参考。

## 贡献者（GitHub ID）

「OpenBioStat 生统爱好者周刊」运维小组：

- [`@Leslie-Lu`]（陆震）
- [`@YihanChen325`]（陈奕含）
- [`@kirihsia`]（夏鑫辛）
- [`@GCRPM`]（徐林玉）
- [`@Jinyu-Luo`]（罗瑾瑜）

## 订阅

本周刊每周五发布，更新在微信公众号「陆震生物统计」（luzhen-biostat）上，微信搜索`陆震生物统计`或者扫描二维码，即可订阅。

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20251113212819.png)

同时，本周刊同步支持 [RSS 订阅](https://leslie-lu.github.io/biostat_weekly_rss.xml "生统爱好者周刊 RSS 订阅")；本周刊同名中文播客现已正式在[苹果播客（Apple Podcasts）](https://podcasts.apple.com/cn/podcast/%E7%94%9F%E7%BB%9F%E7%88%B1%E5%A5%BD%E8%80%85%E5%91%A8%E5%88%8A/id1868591486?l=en-GB "Apple Podcasts 订阅")和[小宇宙](https://www.xiaoyuzhoufm.com/podcast/69650caa93e769238063a05e "小宇宙订阅")平台上线，搜索`生统爱好者周刊`即可订阅收听。该播客内容基于本周刊公开内容制作，相关学术论文链接及原始资讯请查阅本周刊文字版。

（完）
