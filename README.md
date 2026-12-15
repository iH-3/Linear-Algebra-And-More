# 线性代数与代数学进阶

[原始资料](raw-data/) 按主题保存可独立编译的源文件与对应 PDF。[成稿](manuscripts/) 单独存放后续正式稿件。

## 原始资料索引

| 主题 | 内容 | 文件 |
| --- | --- | --- |
| 范畴论基础 | 从线性空间选基与双对偶出发，介绍范畴等价、极限、米田引理、伴随、正合性与模函子。末附三道练习及解答。 | [阅读 PDF](raw-data/category-theory/category-basics.pdf) · [查看 TeX](raw-data/category-theory/category-basics.tex) |
| 群论基础 | 从正三角形的对称出发，介绍同构定理、群作用、Sylow 定理、半直积、有限生成阿贝尔群、可解群与线性表示。末附四道练习及解答。 | [阅读 PDF](raw-data/group-theory/group-basics.pdf) · [查看 TeX](raw-data/group-theory/group-basics.tex) |
| 环论基础 | 从模十二的幂等元出发，介绍商环、中国剩余定理、唯一分解、多项式环、诺特环、局部化、素谱与矩阵环。末附四道练习及解答。 | [阅读 PDF](raw-data/ring-theory/ring-basics.pdf) · [查看 TeX](raw-data/ring-theory/ring-basics.tex) |

## 编译

在安装了 XeLaTeX、fontspec、amsmath、amssymb、tikz-cd、geometry、fancyhdr 和 hyperref 的环境下运行以下命令。中文字体优先使用 Noto Serif CJK SC，缺少时使用 Fandol 宋体。

```sh
cd raw-data/ring-theory
xelatex -halt-on-error ring-basics.tex
xelatex -halt-on-error ring-basics.tex

cd ../group-theory
xelatex -halt-on-error group-basics.tex
xelatex -halt-on-error group-basics.tex

cd ../category-theory
xelatex -halt-on-error category-basics.tex
xelatex -halt-on-error category-basics.tex
```
