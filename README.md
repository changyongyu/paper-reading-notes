# 论文阅读笔记

这里按论文整理我的阅读笔记。每篇论文有自己的文件夹，原文、笔记和配图放在一起。首页按主题列出阅读入口。

## 单细胞与扰动预测

### CellGemma

*Predicting Transcriptional Responses to Diverse Perturbations with CellGemma*，2026 年 12 月。

这篇论文问的是，给定细胞原本的表达状态，能否预测扰动之后哪些基因会发生变化。两份学习页可以按问题选读。

| 想看什么 | 阅读入口 |
| --- | --- |
| 模型怎样把基因表达写成词元，又怎样从词元还原表达值？ | [交互式学习页](papers/cellgemma/cellgemma.html) |
| 论文里的 48.9% 怎么算？同样只留 5% 的训练数据，抽样方式会带来多大差别？ | [读图手记](papers/cellgemma/cellgemma-notes.html) |
| 对照方法、公式和附表 | [论文 PDF](papers/cellgemma/cellgemma-report.pdf) |

**打开交互页**　从仓库的 **Code → Download ZIP** 下载并解压，在浏览器中打开对应的 HTML。保留同一目录里的 PDF，手记中的页码链接就能直接跳到原文。

## 归档方式

后续论文放在 `papers/<论文简称>/` 下，并在首页对应主题中补一条目录。每篇可以是一段 Markdown 笔记，也可以像 CellGemma 这样，用交互页拆开一个公式或一张图。
