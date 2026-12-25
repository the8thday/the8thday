<a href="https://dibatian.com/"><picture><source media="(max-width: 580px)" srcset="assets/field/byline-sm.svg" /><img src="assets/field/byline.svg" width="100%" alt="Cong Liu · The8thDay · Biology meets code." /></picture></a>

我在药企做生物信息学研究，用计算和统计方法分析基因表达数据，也在探索 **AI 辅助药物发现（AIDD）**。在蛋白质和抗体设计中，我尤其关心模型给出的建议能否经得起实验检验。更多研究笔记见[第八天的大问题](https://dibatian.com/)。

## Selected projects

<p align="center">
  <a href="https://github.com/the8thday/AgenticPrism-SKILL"><picture><source media="(max-width: 460px)" srcset="assets/field/prism-sm.svg" /><img src="assets/field/prism.svg" alt="AgenticPrism · Agent Skills · Biologics R&amp;D — Statistical workflows with saved evidence." /></picture></a>
  <a href="https://github.com/the8thday/DESeq2Agent"><picture><source media="(max-width: 460px)" srcset="assets/field/deseq-sm.svg" /><img src="assets/field/deseq.svg" alt="DESeq2Agent · RNA-seq · R + Python — From count matrices to analysis reports." /></picture></a>
  <a href="https://github.com/the8thday/single_cell_RNA"><picture><source media="(max-width: 460px)" srcset="assets/field/cells-sm.svg" /><img src="assets/field/cells.svg" alt="single_cell_RNA · Single cell · Spatial — Workflows, methods and field notes." /></picture></a>
  <a href="https://github.com/the8thday/bioquorum"><picture><source media="(max-width: 460px)" srcset="assets/field/quorum-sm.svg" /><img src="assets/field/quorum.svg" alt="BioQuorum · AI · Biomedical research — Research workbench with traceable evidence." /></picture></a>
</p>

### Inside the code

**DESeq2Agent · 火山图里的 7 个橙色点**

<a href="https://github.com/the8thday/DESeq2Agent/blob/c38ba0079857707481f00be3e63657470d5af74f/r_scripts/03_de_analysis.R#L157-L185"><picture><source media="(max-width: 780px), (min-width: 980px) and (max-width: 1170px)" srcset="assets/field/source-sm.svg" /><img width="100%" src="assets/field/source.svg" alt="DESeq2Agent · 03_de_analysis.R 第 160 至 164 行。示例中 padj 小于 0.05 且 log2FoldChange 至少为 1 的 7 个点标为 Up。点击查看 R 源码。" /></picture></a>

这张图根据仓库示例重绘。脚本跳过了 58 行缺少校正后 P 值的记录。余下 42 行中，7 个基因达到上调标准，没有基因达到下调标准。

[Python](https://github.com/the8thday/DESeq2Agent/blob/c38ba0079857707481f00be3e63657470d5af74f/deseq2_agent/pipeline.py#L342-L354) → [R 源码](https://github.com/the8thday/DESeq2Agent/blob/c38ba0079857707481f00be3e63657470d5af74f/r_scripts/03_de_analysis.R#L157-L185) → [CSV](https://github.com/the8thday/DESeq2Agent/blob/c38ba0079857707481f00be3e63657470d5af74f/results/TreatmentvsControl_results.csv) · [原图](https://github.com/the8thday/DESeq2Agent/blob/c38ba0079857707481f00be3e63657470d5af74f/results/de_plots/TreatmentvsControl_volcano.png)

<a href="https://github.com/the8thday/AgenticPrism-SKILL/blob/250b19c5bb0e77ad73ebb6dca6984fc6ab44bf2e/src/agentic_prism/donor_curve_fit.py#L353-L385"><img align="left" width="42" src="assets/field/file-py.svg" alt="AgenticPrism source" /></a>

**AgenticPrism**　[`fit_donor_curves()`](https://github.com/the8thday/AgenticPrism-SKILL/blob/250b19c5bb0e77ad73ebb6dca6984fc6ab44bf2e/src/agentic_prism/donor_curve_fit.py#L353-L385)<br />
同一批供者的两条剂量反应曲线，怎么拟合和比较？　[验证记录 ↗](https://github.com/the8thday/AgenticPrism-SKILL/blob/250b19c5bb0e77ad73ebb6dca6984fc6ab44bf2e/validation/RELEASE_0.17.0.md)

<a href="https://github.com/the8thday/single_cell_RNA/blob/a5de60a7fec81a76db05e0ffa7faba2e2753a291/2025scRNA_workflow.qmd#L435-L448"><img align="left" width="42" src="assets/field/file-qmd.svg" alt="single_cell_RNA source" /></a>

**single_cell_RNA**　[`RunUMAP()`](https://github.com/the8thday/single_cell_RNA/blob/a5de60a7fec81a76db05e0ffa7faba2e2753a291/2025scRNA_workflow.qmd#L435-L448)<br />
在 Seurat 里取前 20 个主成分做 UMAP。　[Python 笔记本 ↗](https://github.com/the8thday/single_cell_RNA/blob/a5de60a7fec81a76db05e0ffa7faba2e2753a291/scRNAseq_workflow.ipynb)

<a href="https://github.com/the8thday/bioquorum/blob/03e9b8794353b6d67c0e2e75a52a0ba6611fc611/web/src/Evidence.tsx#L21-L35"><img align="left" width="42" src="assets/field/file-tsx.svg" alt="BioQuorum source" /></a>

**BioQuorum**　[`readEvidence()`](https://github.com/the8thday/bioquorum/blob/03e9b8794353b6d67c0e2e75a52a0ba6611fc611/web/src/Evidence.tsx#L21-L35)<br />
点数字追溯计算过程，点引文核对原文。　[TYK2 示例 ↗](https://github.com/the8thday/bioquorum/blob/03e9b8794353b6d67c0e2e75a52a0ba6611fc611/docs/demo-v1.0.md)

## Research & tools

I work at the intersection of **bioinformatics, medical statistics, and AI-assisted scientific analysis**. I build analysis workflows and tools that connect biological questions with code, interpretable results, and reproducible reports.

My interests also include **AI-assisted protein and antibody design**, especially how sequence and structure models can inform design decisions and how experimental data can help evaluate those decisions.

**Explore biology** — bulk RNA-seq, single-cell and spatial transcriptomics.<br />
`Seurat` `Scanpy` `DESeq2`

**Make methods explicit** — statistical analysis for antibody and biologics research.<br />
`R` `Python` `SciPy`

**Build with agents** — turn analysis workflows into reusable scientific tools.<br />
`Quarto` `R Markdown` `Jupyter` `Agent Skills`

> **我最近在想**　怎样把我判断证据、选择分析方法的经验教给 Agent，让下一位同事也用得上？ [读我的手记 ↗](https://dibatian.com/writing/personal-agent-1/)

## Selected writing

<a href="https://dibatian.com/writing/scrna-dotplot-detection/"><picture><source media="(max-width: 540px)" srcset="assets/field/forty-sm.svg" /><img align="left" src="assets/field/forty.svg" alt="示意图，100 个点里有 40 个橙色点，代表本次测序检出的细胞" /></picture></a>

**[单细胞「表达占比」可信吗？](https://dibatian.com/writing/scrna-dotplot-detection/)** · Reading a single-cell dot plot

图里有 100 个点，40 个橙色点代表这次测序中检出了这个基因的细胞。剩下的 60 个里，有多少只是没测到？这是我读单细胞图时会多问的一句。

<br clear="left" />

<a href="https://dibatian.com/writing/how-scientists-use-claude/"><picture><source media="(max-width: 540px)" srcset="assets/field/reading-sm.svg" /><img align="left" src="assets/field/reading.svg" alt="" /></picture></a>

**[科研人员如何使用 Claude](https://dibatian.com/writing/how-scientists-use-claude/)** · How scientists use Claude

我把 Anthropic 和 OpenAI 的报告放在一起读，想知道科学家在哪些环节用上了 AI，为什么有些学科省下的时间更多。

<br clear="left" />

<a href="https://dibatian.com/writing/agenticprism-skill-validation/"><picture><source media="(max-width: 540px)" srcset="assets/field/checks-sm.svg" /><img align="left" src="assets/field/checks.svg" alt="" /></picture></a>

**[如何验证 AgenticPrism？](https://dibatian.com/writing/agenticprism-skill-validation/)** · Testing statistical methods

程序跑完了，怎么知道结果算对了？我写了如何对照参考实现、用模拟数据校准，以及怎样测试 Agent 会在哪些场景用错工具。

<br clear="left" />

---

<a href="https://dibatian.com/writing/song-interpretations/"><img align="left" width="68" src="assets/field/record.svg" alt="黑胶唱片" /></a>

**下班以后**　我也读哲学，写[听歌笔记](https://dibatian.com/writing/song-interpretations/)。《黑色信封》里反复出现的「他说」让我停了下来。这个「他」是谁？那些我们觉得自己「应该」做的事，又是谁说的？

<br clear="left" />

<p align="center"><a href="https://dibatian.com/about/">关于我</a>　·　<a href="https://dibatian.com/writing/">全部文章</a>　·　<a href="https://github.com/the8thday?tab=repositories">All repositories ↗</a></p>
