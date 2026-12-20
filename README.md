# PKU Beamer Template

基于 Pure Minimalistic 改编的非官方北京大学学术汇报模板。支持中文学术汇报与技术课程展示，采用 16:9 页面、北大校徽、博雅塔以及可点击的章节导航。

[PDF 预览](main.pdf)

## 模板预览

![封面](preview/cover.png)

| 目录与章节导航 | 表格 |
|---|---|
| ![目录](preview/contents.png) | ![表格](preview/table.png) |
| **多图矩阵** | **流程图** |
| ![多图矩阵](preview/multi-image.png) | ![流程图](preview/flow.png) |
| **公式与配图** | |
| ![公式与配图](preview/formula.png) | |



## 快速开始

使用 TeX Live（含 Beamer、CTeX、Fandol、TikZ、latexmk）。本地运行：

```sh
latexmk -xelatex -outdir=build main.tex
```

也可在 Overleaf 上传项目并将编译器设为 XeLaTeX。首次编译后需要再次编译以更新目录、章节和页码。

## 文件结构

- main.tex：汇报元数据和可直接复制的示例版式。
- pkulayouts.sty：统一的字号、配色、图片占位及图表辅助命令。
- beamer*sty：上游主题及北大风格定制。
- figures/：用户的图片。
- logos/：校徽与封面装饰。
- .vscode/：LaTeX Workshop 配置。

## 版式

封面、目录、章节过渡、正文列表、双栏文字、单图、图文、双图、三图、四图矩阵、主图与细节图、表格、图表混排、流程图、公式、分步推导、公式配图、逐步展示、结束页。

示例内容采用期刊评价主题，个人资料使用 xxx。图片根据文件名自动载入，缺图时显示占位框。复制或删去 frame 环境即可组合所需页面。章节由 section 命令控制。

## 参考文献

默认使用来源栏的可点击链接，例如 `\src{\refurl{https://example.org}{文献名称}}`。附带 references.bib 作为 BibTeX 示例。需要正式参考文献页时，在正文使用 `\cite{seglen1997}`，并在结束页之前加入：

```latex
\begin{frame}[allowframebreaks]{参考文献}
  \bibliographystyle{plain}
  \bibliography{references}
\end{frame}
```

latexmk 会根据引用自动运行 BibTeX。逐步展示使用 Beamer 的 overlay 语法，若用于静态 PDF，可在 documentclass 中加入 handout 选项。

## 字体与颜色

中文采用 Fandol 宋体和黑体，西文优先 Times New Roman，缺失时回退到 TeX Gyre Termes。尺寸、强调色和来源栏在 pkulayouts.sty 集中设置。校徽位置及章节导航在外部主题中设置。

## 许可证

基于 Kai Norman Clasen 的 [Pure Minimalistic](https://github.com/kai-tub/latex-beamer-pure-minimalistic)，原作者版权声明保留于主题文件中。代码许可采用 GPL-3.0-or-later，见 LICENSE。

北大校徽与博雅塔素材的权利归相应权利人所有，代码许可证不涵盖这些图片。公开发布前请确认素材的分发许可。本项目为个人维护的非官方模板。
