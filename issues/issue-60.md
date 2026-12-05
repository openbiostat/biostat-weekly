# 生统爱好者周刊（第 60 期）：科研之痛，没有统一的参考曲线

这里记录每周值得分享的生统相关内容，周五发布。

本杂志开源（GitHub: [openbiostat/biostat-weekly](https://github.com/openbiostat/biostat-weekly "openbiostat/biostat-weekly")），欢迎提交 issue 投稿或推荐生统相关内容。

[「生统爱好者周刊讨论区」](https://github.com/openbiostat/biostat-weekly/discussions "生统爱好者周刊讨论区")

## 封面图

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205141334.png)

本期封面图来自《Nature Medicine》[第 32 卷第 11 期](https://media.springernature.com/full/springer-static/cover-hires/journal/41591/32/11 "Global patterns of pain")。画面以五个处于不同年龄阶段的人物勾勒出从婴幼儿期到老年期的生命历程。人物身上错落分布的彩色拼块，象征着疼痛因人而异，疼痛的部位也随年龄而改变。人物脚下交织起伏的彩带与流动的线条，则呼应了研究团队基于全球 118 个国家、610 万人的数据所构建的疼痛参考曲线。

## 本周话题：[科研之痛，没有统一的参考曲线](https://mp.weixin.qq.com/s/weoYbonWNa9yzVpdJx9hfw)

从生理疼痛到科研困境，痛点从来不是均质分布的。正如不同生命阶段的人群有着不同的疼痛体验，处于不同学术生涯阶段的科研人员，也面临着截然不同的压力与困境。

近期，百余位高校教师联合发起的“慢科研”倡议引发了广泛讨论。当教师呼吁回归科研本质、摆脱对论文数量的盲目追逐时，仍在为升学、毕业与职业发展奔波的学生却不得不面对一个现实的问题：在既有的学术评价体系下，自己是否拥有慢下来的资格？

教师与学生或许都在经历科研生态带来的痛，只是疼痛的程度和代价并不相同。当我们试图用一把统一的标尺衡量科研能力时，是否也忽视了不同群体所面临的困境？

## 生统研究

1. [Biometrika | 观察多久才够？自适应选择限制性平均生存时间的截止时间](https://academic.oup.com/biomet/article/113/4/asag056/8828005 "Biometrika")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205141841.png)

限制性平均生存时间（Restricted Mean Survival Time, RMST）是指在给定时间窗口 [0, τ] 内，研究对象的平均无事件生存时间。作为风险比（Hazard Ratio）的一种非参数替代指标，RMST 尤其适用于不满足比例风险假设的临床试验。然而，限制时间 τ 的选择至今尚无统一标准：选得太早，可能错过延迟出现的治疗获益；选得太晚，则可能因风险集缩小和删失增加而降低估计精度，反而削弱统计检验效能。

本文提出了一种数据驱动的自适应 RMST 方法，通过权衡治疗效应大小与估计精度，寻找最优限制时间，并将数据驱动选择所引入的额外不确定性纳入统计推断。模拟研究表明，与传统 RMST 分析及 Log-rank 检验相比，该方法能够在第一类错误率基本维持于名义水平的同时，提高统计检验效能。作者进一步利用一项胰腺癌 III 期临床试验的重建数据进行再分析，识别出了传统分析方法未能充分揭示的早期短暂治疗获益。需要注意的是，自适应选择的限制时间反映的是累积治疗效应最易被统计识别的时间范围，而非治疗获益持续时间的终点。

观察多久，既不是越久越好，也不是越快越好。关键在于如何在时间、信息与统计推断的可靠性之间找到平衡。

- 论文 DOI：10.1093/biomet/asag056

2. [JRSS | 在患者获益与科学证据之间寻找平衡](https://academic.oup.com/jrsssb/advance-article/doi/10.1093/jrsssb/qkag148/9121082 "JRSS")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205142005.png)

在多臂临床试验中，传统的固定随机分配能够保证各治疗组得到较为充分的研究，却可能使更多患者接受相对欠佳的治疗。反应自适应随机化（Response-Adaptive Randomization, RAR）则允许研究者根据不断积累的临床数据，将更多患者分配至当前表现较好的治疗组。然而，过早倾向某一治疗方案，也可能导致其他治疗组的信息积累不足，从而降低统计检验效能。

本文针对连续型终点的多臂临床试验，提出了一种基于加权熵（Weighted Entropy）的反应自适应设计。该方法以预先设定的临床目标为导向，通过动态调整患者分配，并利用调节参数平衡试验参与者的获益与统计检验效能。模拟研究显示，在适当的参数校准下，该方法能够使更多患者接受最优治疗，同时维持接近传统固定随机分配设计的统计检验效能。

- 论文 DOI：10.1093/jrsssb/qkag148

## 博文资讯

3. [在虚拟患者身上“试药”：计算机临床试验的潜力与边界](https://mp.weixin.qq.com/s/wAsZzWu3uyH3PJiPxUTwEw)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205142106.png)

一款新药从研发走向上市，往往需要经历漫长的临床试验，而一些潜在的安全性风险直到研发后期才会暴露。例如，偏头痛治疗药物 telcagepant 就曾因肝毒性问题被终止开发。那么，能否在真实临床试验之前，先让药物在计算机中接受检验？

这篇博文介绍了计算机模拟临床试验（In Silico Clinical Trials）的研究进展及应用潜力。在其中一个案例中，研究人员通过数学模型构建了285名具有个体异质性的虚拟患者，成功识别出 telcagepant 的潜在肝损伤风险，并预测后续四款同类药物具有较低的肝毒性风险。这一预测与后续临床安全性数据所呈现的趋势一致。

然而，虚拟患者数量的增加并不能弥补模型自身的局限性，例如关键生物学机制的缺失，或模型参数与目标人群之间的偏差。模型的可信度也取决于其具体应用场景：所支持的决策越重要，错误判断的潜在后果越严重，对模型验证的要求就越高。模拟可以让判断更早发生，却不能让验证提前结束。

4. [当11个 AI Agent 组成一家生物技术公司](https://mp.weixin.qq.com/s/KArTVfC1UMrkaBZzmwDN9A)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205142152.png)

如果一家生物技术公司的科研团队由 AI 组成，药物研发会发生怎样的变化？

斯坦福大学 James Zou 团队在 Science 发表了一项[研究](https://www.science.org/doi/10.1126/science.aeg6779 "The Virtual Biotech: A multi-agent AI framework for therapeutic discovery and development")，构建了名为 Virtual Biotech 的多智能体平台，由11个 AI Agent 协作完成药物靶点识别、安全性评估及临床证据整合。研究团队整合了55,984项临床试验的数据，发现靶点的细胞类型特异性与更高的临床研发成功率及更低的不良事件率存在统计关联。在实际案例中，系统仅用不到一天、花费46美元的 API 调用成本，便完成了一项肺癌治疗靶点的综合评估。然而，信息泄漏、观察性研究中的混杂偏倚以及智能体之间的错误传播，仍然限制着研究结论的可靠性。

## 工具

5. [Quarto：少些重复，多些思考](https://mp.weixin.qq.com/s/fas6j6bDTpk_Eh0_tQhFDQ)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205142825.png)

在传统的科研工作流程中，数据分析与论文写作往往相互独立。每当数据或统计方法发生变化，研究人员便需要重新生成图表、更新结果并核对文稿，不仅耗费时间，也容易引入人为错误。

Quarto 是一款开源科学与技术出版工具，支持 R、Python、Julia 等编程语言，将数据分析、代码、可视化与学术写作整合在同一份文档中，并支持输出 PDF、Word、HTML、演示文稿及学术网站等多种格式。通过自动化渲染，研究人员能够同步更新分析结果与研究报告，提高科研的可重复性、透明度和工作效率。

并非所有科研环节都需要慢下来。让重复性的工作更快一些，或许能够让真正需要思考的科学问题慢一些。Quarto 的价值，正是让研究人员将更多时间留给科学本身。

6. [Asta：让检索更快，让思考更深](https://mp.weixin.qq.com/s/2jj5L8BWp30XrUVrXPl70g)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205142919.png)

面对不断增长的学术文献，如何快速找到真正有价值的研究，已成为科研人员面临的一大挑战。

Asta 是由艾伦人工智能研究所（Allen Institute for AI, Ai2）开发的 AI 科研助手，能够基于自然语言理解研究问题，辅助开展学术文献检索、证据整合与科学探索。与传统的关键词检索不同，Asta 更侧重理解研究者的科学意图，帮助研究者发现潜在相关的学术证据。

本文推荐给希望借助 AI 工具优化文献调研流程、提高科研效率的读者。AI 可以缩短寻找知识的时间，但不能替代研究者对知识的理解、批判与判断。让文献检索更快一些，让科学思考更深入一些，或许才是 AI 科研工具真正的价值所在。

## 资源

7. [Quarto: The Practical Guide](https://quarto-tdg.org/ "Quarto: The Practical Guide")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205143027.png)

《Quarto: The Practical Guide》是由 Mine Çetinkaya-Rundel 和 Charlotte Wickham 编写的一本在线实践指南。本书从 Quarto 的基础语法、代码嵌入及参数配置入手，逐步深入 R 与 Python 的集成应用、文档排版、演示文稿制作、项目管理及网站构建。无论是初次接触 Quarto 的研究人员，还是希望进一步优化可重复科研工作流程的进阶用户，都可以将本书作为系统学习与日常查阅的参考资料。

8. [The targets R Package User Manual](https://books.ropensci.org/targets/ "targets R Package User Manual")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261205143129.png)

《The targets R Package User Manual》是由 Will Landau 编写的一本免费在线指南，系统介绍了如何利用 R 语言的 targets 包构建自动化、可重复的科研分析工作流。该工具能够自动追踪数据、代码与分析任务之间的依赖关系，仅重新执行受到变更影响的计算步骤，从而避免不必要的重复计算。本书涵盖工作流构建、项目管理、程序调试、并行计算及动态分支等内容，尤其适合开展复杂统计建模、大规模模拟研究以及希望提高科研可重复性与计算效率的研究人员。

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
