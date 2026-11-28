# 生统爱好者周刊（第 59 期）：GPT-6系列展现蛋白质设计能力

这里记录每周值得分享的生统相关内容，周五发布。

本杂志开源（GitHub: [openbiostat/biostat-weekly](https://github.com/openbiostat/biostat-weekly "openbiostat/biostat-weekly")），欢迎提交 issue 投稿或推荐生统相关内容。

[「生统爱好者周刊讨论区」](https://github.com/openbiostat/biostat-weekly/discussions "生统爱好者周刊讨论区")

## 封面图

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127202459.png)

## 本周话题：[GPT-6系列展现蛋白质设计能力](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/ "GPT-6系列展现蛋白质设计能力")

OpenAI报告通用GPT-6系列模型能够生成候选蛋白质结构和序列，实验检测发现针对五种靶标的结合证据。在包含30个问题的基序支架构建评估中，较新的内部模型计算成功率为43.7%，RFdiffusion为27.8%；下游序列设计与结构评价仍使用专业模型。完整蛋白质结构预测方面，内部模型平均TM-score为0.38，明显低于ESMFold2的0.93。

## 生统研究

1. [Nature Medicine | 用动作预测18个身体系统健康指标](https://mp.weixin.qq.com/s/Pf78qyb5r9RoDSHO53ma_A)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127202924.png)

近年已有工作用自监督学习做步态表征，但多数仍局限在单一疾病或特定生物力学任务上。本文想做的是全表型组（phenome-wide）层面的检验。用一台 Azure Kinect 深度相机，在约 10 分钟内记录 3,328 名成年人完成 5 项标准动作（两种跑步机步行、坐站、原地踏步、闭眼 Romberg 站立）时 26 个关节的三维轨迹；以掩码自编码器（MAE）自监督预训练一个双流时空 Transformer，把运动变成「步态嵌入」，再去预测人类表型计划（HPP）里 18 个身体系统的 3,210 个表型。嵌入预测年龄 r = 0.69、BMI r = 0.91、内脏脂肪面积 r = 0.83，明显优于传统步态指标；只用步态就显著预测了 1,887 / 3,210 个表型；在年龄、BMI、内脏脂肪和身高之外，步态仍让男性 18/18、女性 17/18 个系统的预测显著提升，还能提升抑郁、糖尿病、消化性溃疡等诊断与用药的识别。

- 论文 DOI：10.1038/s41591-026-04724-9

2. [Lancet Public Health | 全球27亿人正在被"慢性毒杀"](https://mp.weixin.qq.com/s/Sp_91Gv9gRbnXOlLVp-t5A)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127203424.png)

2026年9月，全球疾病负担研究（GBD）在《柳叶刀-公共卫生》上发表了一篇重磅论文，IF高达26.5。研究团队把全球204个国家、长达33年的数据全部摊开——结果令人震惊：全球有27.1亿人暴露于二手烟。换算一下，地球上每4个人里就有1个在被动吸烟。其中7.67亿是0到14岁的儿童——他们甚至没有选择离开烟雾环境的权利。

- 论文 DOI：10.1016/S2468-2667(26)00168-4

## 博文资讯

3. [Scaling洼地：AI制药的第一性原理是结构而非序列](https://mp.weixin.qq.com/s/3LXlN6CWtOuEXaXRVKW4Cg)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127203717.png)

UCLA顾全全创立Geodesic Intelligence并发布NovaAtom-Lite，在FoldBench部分超越AlphaFold 3与IsoDDE。其核心判断是AI制药存在显著scaling空间：公开结构数据达13亿，SeedFold仅用2650万条（900M参数 vs AlphaFold 3 400M），算力与scaling经验而非数据是瓶颈。基于Chai-2验证的结构预测-生成范式，SeedProteo已实现70%-80% miniprotein命中率。团队主张自建湿实验室以构成“设计-验证-强化学习”闭环，并聚焦大分子药物管线与平台化合作。

4. [MAIC悖论：同一数据，为何得出相反结论？](https://mp.weixin.qq.com/s/2smZ44kyFiq_97cf1ppjDA)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127203932.png)

本文围绕卫生技术评估(HTA)中常用的人群调整间接比较方法展开，核心是介绍 MAIC悖论的成因、仲裁式间接比较(Arbitrated Indirect Treatment Comparison)的解决思路，及R语言复现。Jiang等指出，以种族为唯一效应修饰因子时，分别以AC、BC人群为目标的MAIC，得出生存结局logOR方向相反的估计。Fang & He引入第三方仲裁，经重叠权重调整至共同重叠人群后，A vs B效应归零，且ESS保留率由66.7%升至88.9%。

## 工具

5. [GPT+Codex科研机制图工作流](https://mp.weixin.qq.com/s/gKQYYQeQIVDQXWVMaOtSvQ)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127204119.png)

文章以PD-1/PD-L1肿瘤免疫逃逸为示例，结构化提取强调仅依据材料、区分相关与因果、保留原文术语并单列冲突项，经人工确认关系表后再生成16:9概念图。本次评估中GPT首轮候选在关系表达与阅读顺序占优，机制4/5、清晰度5/5；Codex为3/5、4/5，但以后者项目化归档、原生PPT矢量重绘见长，要求文本框、细胞、受体与连接线均可独立编辑。流程建议为先GPT看样、再交Codex落地。

6. [如何让 Codex 的审美向 Claude 靠近？](https://mp.weixin.qq.com/s/ijO4lv5CwxBWa13pk9AKfw)

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127204335.png)

公认 Claude 前端审美远强于 Codex，但不必为模型差距焦虑、被Claude风控折磨，不如把 Codex 打磨成趁手工具。作者推荐四个推荐 Skill，各有侧重、可配合用。Claude的模型能力无法复制，但如果使用成本高于收益，不如用 细节规范Skill + 高质量视觉投喂，慢慢把谨慎的Codex调成适合自己的工具。

## 资源

7. [OpenAlex](https://openalex.org/ "OpenAlex - 一个开放的学术数据库")

![](https://cdn.jsdelivr.net/gh/Leslie-Lu/images/images/20261127204520.png)

OpenAlex 是一个免费、开放的全球学术文献与引文数据库，可以理解为开放版的 Web of Science 和 Scopus。 它特别适合大规模文献检索、系统综述、引文追踪、文献计量学和自动化科研工作。开展系统综述、Meta-analysis、研究证据更新及文献自动追踪时也可以反复使用。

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
