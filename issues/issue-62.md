# 生统爱好者周刊（第 62 期）：AI时代的统计方法，到底在解决什么问题？

这里记录每周值得分享的生统相关内容，周五发布。

本杂志开源（GitHub: [openbiostat/biostat-weekly](https://github.com/openbiostat/biostat-weekly "openbiostat/biostat-weekly")），欢迎提交 issue 投稿或推荐生统相关内容。

[「生统爱好者周刊讨论区」](https://github.com/openbiostat/biostat-weekly/discussions "生统爱好者周刊讨论区")

## 封面图

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217204634.png)

## 本周话题：[AI时代的统计方法，到底在解决什么问题？](https://mp.weixin.qq.com/s/bz2_oQhQIs01j5tm-MJYyQ)

哈佛大学统计系在AI时代的前沿研究方向，涵盖生成式AI合成数据的统计推断有效性、过参数化模型的多重下降现象、AI辅助统计理论证明，以及分布偏移下因果关系的跨环境稳定性。相关研究强调，统计学不仅为人工智能提供方法支持，更承担着评估模型可靠性、解释预测风险和界定适用边界的作用。其核心议题是如何通过严谨的统计理论，在复杂模型与不确定环境中保障AI的推断有效性、可解释性与泛化能力。

## 生统研究

1. [Nature Communications | 自闭症大脑发育的“基因开关”出了什么问题？](https://mp.weixin.qq.com/s/QQkYESkBZmV8SMNOCk4BVw)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217204922.png)

Nature Communications发表了一项关于孤独症谱系障碍（ASD）早期神经发育机制的研究。研究利用10名男性ASD患者及其非孤独症父亲来源的前脑类器官，整合表观基因组与转录组数据，构建增强子驱动的基因调控网络，并通过CRISPR干扰和基因功能缺失实验进行验证。结果发现，FOXG1、BHLHE22、EOMES等转录因子在大头围与正常头围ASD亚组中呈现相反的调控活性，提示增强子介导的基因调控失衡可能通过改变兴奋性神经元的分化命运，参与ASD的早期发病及表型异质性形成。

- 论文 DOI：10.1038/s41467-026-79602-6

2. [Lancet Reg Health West Pac | 基于GBD 2023数据，揭示中国20年传染病负担变迁](https://mp.weixin.qq.com/s/koA4F4GVkknFFsfT5RHH1g)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217205120.png)

这篇文章通过全球疾病负担研究2023数据分析中国传染病负担，发现多数疾病负担下降但HIV/AIDS上升，且负担向老年人转移。当前中国传染病负担研究多聚焦单一病种或发病率，缺乏整合发病、DALY、年龄分层及归因风险的统一框架，且COVID-19后趋势解读受限。本文基于GBD 2023，系统分析2000–2023年五大类传染病负担演变，填补了综合评估与年龄特异性风险归因的空白。

- 论文 DOI：10.1016/j.lanwpc.2026.101884

## 博文资讯

3. [OpenAI发布GPT-6.3 Astra！首次原生理解音视频](https://mp.weixin.qq.com/s/RnzYhSkJKDwLK-5XF_H0zg)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217205344.png)

OpenAI推出新一代旗舰模型GPT-6.3 Astra，重点提升编程、视觉设计、工程分析及复杂专业任务的执行能力。该模型引入原生音视频理解机制，能够直接分析声音、连续画面及其关联信息，并通过持续模式支持长达24小时以上的复杂任务执行与迭代优化。

4. [2026年2月历史访谈：核对 AI 科学发现预测的条件](https://www.dwarkesh.com/p/dario-amodei-2 "Dario Amodei")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217205615.png)

它整理了 Dario Amodei 在 2026 年 2 月 13 日发布的 Dwarkesh 访谈中，对可验证任务向科学发现等开放式任务泛化的信心与疑虑，并区分嘉宾转述、未来判断和 AI 分析。

## 工具

5. [群体基因组分析工具Ohana](https://mp.weixin.qq.com/s/_g5DTPx2HPYjz5XLYR9d0Q)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217205809.png)

Ohana是一款用于群体遗传结构、祖源混合历史及自然选择检测的开源群体基因组学工具。该工具基于无监督学习、最大似然估计和多元高斯模型，无需预先划分人群，即可推断祖先成分及其等位基因频率，并通过似然比检验识别偏离中性演化预期的候选位点。Ohana兼具统计效力与计算效率，尤其适用于混合人群及复杂人口演化历史的分析，为探索人类适应性演化、群体遗传分化及祖源特异性选择提供了重要的方法学支持。

6. [ggNetView包](https://github.com/Jiawang1209/ggNetView "ggNetView包")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217205912.png)

一款用于可重复生物网络分析与可视化的开源R包，由中国科学院沈阳应用生态研究所团队开发，发表于《Methods in Ecology and Evolution》。该工具基于ggplot2、ggraph和tidygraph框架，集成网络构建、拓扑分析、关键节点识别、跨网络模块比较及环境变量关联分析等功能，支持多种可重复的网络布局与出版级图形绘制，适用于微生物共现网络、基因共表达网络及蛋白质相互作用网络等研究场景。

## 资源

7. [使用 Python 进行统计学习](https://online.stanford.edu/courses/sohs-ystatslearningp-statistical-learning-python "使用 Python 进行统计学习")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217210619.png)

由著名统计学家Trevor Hastie和Robert Tibshirani主讲，依托经典教材《An Introduction to Statistical Learning》，涵盖回归分析、正则化、随机森林、支持向量机、深度学习、生存分析及无监督学习等内容。课程注重方法理解与Python编程实践，数学门槛相对较低，适合统计学、数据科学及机器学习初学者系统学习。

8. [dHCP发育期人类脑连接组计划数据平台](https://www.developingconnectome.org/project/ "dHCP发育期人类脑连接组计划数据平台")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261217210809.png)

Developing Human Connectome Project（dHCP，发育期人类脑连接组计划）是由伦敦国王学院、帝国理工学院和牛津大学联合主导、欧洲研究理事会（ERC）资助的大型开放科学项目。该项目旨在构建受孕后20—44周人类脑连接组的四维动态图谱，整合神经影像、临床、行为及遗传信息，为探索早期脑发育规律、神经连接异质性及孤独症谱系障碍、脑性瘫痪等神经发育障碍的潜在机制提供重要的数据资源与研究基础。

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
