## 中国公募信息缺失下的研究结论
有，而且中国文献已经形成了几条专门路径。

第一，制度上确实要先承认数据缺口。证监会 2026 年新规把定期报告统一为季度报告、中期报告和年度报告，季度报告需在季度结束后 15 个工作日内完成，中期报告 2 个月内、年度报告 3 个月内完成；投资组合报告披露资产组合、行业股票组合和规定范围内的股票/债券明细。旧格式和行业实践中，季度主要看前十大股票，中期/年度可看更完整持仓，且 2026 年起细节更多依赖基金业协会 XBRL 模板。证监会英文旧准则也明确：中期报告有全部股票明细，季度报告为前十大股票明细。来源：CSRC 2026 准则与附件、CSRC No.3/No.4 旧准则、AMAC 2026 XBRL 模板公告。([csrc.gov.cn](https://www.csrc.gov.cn/csrc/c101954/c7619929/7619929/files/%E9%99%84%E4%BB%B61%EF%BC%9A%E5%85%AC%E5%BC%80%E5%8B%9F%E9%9B%86%E8%AF%81%E5%88%B8%E6%8A%95%E8%B5%84%E5%9F%BA%E9%87%91%E4%BF%A1%E6%81%AF%E6%8A%AB%E9%9C%B2%E5%86%85%E5%AE%B9%E4%B8%8E%E6%A0%BC%E5%BC%8F%E5%87%86%E5%88%99%E7%AC%AC2%E5%8F%B7%E2%80%94%E5%AE%9A%E6%9C%9F%E6%8A%A5%E5%91%8A%E7%9A%84%E5%86%85%E5%AE%B9%E4%B8%8E%E6%A0%BC%E5%BC%8F.pdf)) ([csrc.gov.cn](https://www.csrc.gov.cn/csrc_en/c102030/c1371144/content.shtml)) ([amac.org.cn](https://www.amac.org.cn/xwfb/xhyw/202603/t20260313_27409.html?utm_source=openai))

第二，**用半年/年度完整持仓做“真值校准”**。Wang, Paek & Ko 的中国扩展 DGTW 研究，用中国权益基金数据，把 CS、CT、AS 进一步拆成 holding/rebalancing 部分，发现中国基金较好的 selectivity 主要来自 holding CS，而 timing 较弱。这个很适合做你的半年度基准模型。([ideas.repec.org](https://ideas.repec.org/a/eee/japwor/v51y2019ic2.html))

第三，**季度前十大并非废数据，而是高确信度信号**。一篇专门研究中国权益基金前十大持仓的信息含量的论文发现，Wind 2019Q1-2021Q1 的前十大持仓对未来股票超额收益有预测力，预测期限最长约三季度，第四季度衰减。([sciencedirect.com](https://www.sciencedirect.com/org/science/article/pii/S1746880922000195?utm_source=openai))

第四，**但前十大有窗口粉饰风险**。Ouyang & Cao 研究 2009-2016 年中国基金季度前十大重仓，发现部分重仓股在季末被 pump-and-dump，季末前后出现收益反转，尤其与基金家族共同持有、较小股票有关。([sciencedirect.com](https://www.sciencedirect.com/science/article/pii/S1566014118302620?utm_source=openai)) 另一篇 CJAR 文章也用第 10 与第 11 大持仓的断点检验发现，投资者过度关注 top-10，会诱发 window dressing。([sciencedirect.com](https://www.sciencedirect.com/science/article/pii/S1755309123000400?utm_source=openai))

第五，**用 Return Gap 弥补披露窗口内交易不可见**。Chen & Chi 的 “Smart beta, smart money” 发现中国主动股基有显著 size-factor timing，且这种择时主要来自披露期内交易；Return Gap 更大的基金后续 timing skill 更强。([sciencedirect.com](https://www.sciencedirect.com/science/article/pii/S0927539818300598?utm_source=openai))

第六，**用持仓变化而非静态持仓识别 skill**。Xiao, Ren & Sun 比较基金最新持仓与上期持仓在未来六个月、财报公告期、非公告期的表现差，认为这能识别中期交易 skill；它与 Return Gap 互补，后者更偏短期披露外行为。([ideas.repec.org](https://ideas.repec.org/a/eee/pacfin/v68y2021ics0927538x21001190.html))

第七，**用中国化风格漂移指标**。中国基金风格漂移研究普遍用季度持仓、Wind/RESSET 数据，构造规模、价值、动量等风格偏离；结论通常是风格漂移会提高原始收益，但很多收益来自共同风险暴露，不一定是纯 alpha。([sciencedirect.com](https://www.sciencedirect.com/science/article/abs/pii/S0264999319310351?utm_source=openai)) ([pmc.ncbi.nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC11801626/))

第八，**用异常基金持有数替代持仓金额**。2026 年一篇中国研究提出 Abnormal Fund Holding Count，把持有某股的基金数量对市值、估值、流动性、过去收益等回归取残差；高 AFHC 能预测未来收益，适合解决“大基金权重支配”问题。([sciencedirect.com](https://www.sciencedirect.com/science/article/pii/S1544612326011086?utm_source=openai))

我的落地建议是：不要试图还原完整季度持仓。更稳的是三层结构：

```text
半年/年度完整持仓：训练 CS、风格、行业能力圈
季度前十大持仓：提取高确信度股票观点，但加窗口粉饰惩罚
日度/周度净值：补 Return Gap、R²、因子暴露和披露外行为置信度
```

一句话：**中国公募数据缺，但不是不能做；要把“缺失”本身建模成 observability/confidence，而不是假装季度前十大就是完整组合。**

```text
已处理。`paper1` 里现在有：

- [Fund style drift and fund performance - Evidence from China.pdf](/home/yongyi.xie/skills项目/public-offering-research/paper1/Fund%20style%20drift%20and%20fund%20performance%20-%20Evidence%20from%20China.pdf)  
  这篇从 PLOS/PMC 开放 PDF 成功下载，已校验为 PDF。

我也放了下载状态清单：

- [download_status.md](/home/yongyi.xie/skills项目/public-offering-research/paper1/download_status.md)

没能下载的主要是这些：`Top holdings informativeness`、`Selective pump-and-dump`、`Smart beta, smart money`、`Chinese equity funds: extension of DGTW`、`Deriving managerial skills`、`Window dressing measure`、`The devil in the style`、`Abnormal Fund Holding Count`。

原因分两类：ScienceDirect/Emerald/OpenAlex 显示 closed 或订阅限制，官方 PDF 端点返回 403；SSRN 两篇虽然页面有下载入口，但命令行下载和 cookie 流程也返回 403。后续可能需要你用浏览器登录 SSRN，或通过机构 VPN/图书馆权限下载。
```