# 成稿

## 拓扑学

**《拓扑学：从连续性到流形对偶》** · [阅读教材（257 页）](topology/topology-textbook.pdf) · [独立 TeX 源文件](topology/topology-textbook.tex)

全书五篇十七章，从集合、开集与连续映射讲到基本群、同调与流形对偶，最后介绍应用与研究方向。含 12 幅图解、68 道例题、102 道分步习题和 17 道选做探究。习题和探究可与书末解答、思路双向跳转。

### 编译说明

使用带有 TikZ、needspace、titlesec、booktabs 和 hyperref 的完整 TeX Live 环境。西文字体需 Latin Modern Roman，中文优先使用 Noto Serif CJK SC，缺少时使用 Fandol 宋体。插图已嵌入源文件。

从仓库根目录运行以下命令，连续编译三次以更新目录和交叉引用。

```sh
cd manuscripts/topology
xelatex -halt-on-error topology-textbook.tex
xelatex -halt-on-error topology-textbook.tex
xelatex -halt-on-error topology-textbook.tex
```

[拓扑学原始资料与历次稿件](../raw-data/topology/)
