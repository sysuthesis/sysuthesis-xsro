This fork switch bibtex to biblatex, still working

---

# 中山大学研究生学位论文 $\LaTeX$ 模板（试用）

[SYSUThesis 模板合集](https://github.com/sysuthesis?tab=repositories) · [原仓库 xsro/SYSUThesis](https://github.com/xsro/SYSUThesis)

**示例入口**　[main.tex](main.tex)。请使用 Biber 处理参考文献。编译前请检查 `Times New Roman` 是否可用。

本仓库保留上游版本，属于非官方模板。提交前请核对所在学院和年级的格式要求。

## 统一 Docker 编译

在仓库根目录使用 Docker 和 POSIX shell（macOS、Linux 或 WSL）。首次运行会自动拉取[公共镜像](https://github.com/sysuthesis/texlive)。也可按镜像仓库的说明本地构建。

```sh
./build-docker
```

源码只读挂载，容器断网编译，成功后将 PDF 写入 `build/`。输出 `main.pdf`。缺少 Times New Roman 或 SimSun 时使用 TeX Gyre Termes 或 Fandol。

一直以来，中山大学的研究生学位论文缺乏官方的统一模板，各个学院的论文格式要求不统一。从2021年上半年开始，中山大学要求所有研究生学位论文必须提交盲审，并且有关部门在学生毕业后仍要对学位论文进行抽查，因此需要一个统一的模板来规范论文的格式，以在盲审以及后续的抽查中取得更多优势。本人使用本模板完成硕士学位论文，并在此之后对模板的细节进行进一步打磨。

## 如何使用

### TeX Live 编译（本地）

本模板需要使用 TeX Live(>=2017) 进行编译，编译命令如下：

- 编译论文 `main.pdf`：
   ```
   latexmk -xelatex main.tex
   ```
- 如需清理论文编译过程中的临时文件，可以：
   ```
   latexmk -c
   ```

- 以上编译过程也可以用 `make` 工具：
   ```
   make pdf        # 编译生成论文 main.pdf
   make clean      # 删除编译过程中生成的临时文件
   ```

## 相关规范
[中山大学研究生学位论文格式要求](http://graduate.sysu.edu.cn/rules)

## 项目代码参考
1. [中山大学LaTeX论文项目模板(非官方)](https://gitlab.com/sysu-gitlab/latex-group/thesis/-/tree/dev)
1. [中山大学LaTeX论文项目模板](https://github.com/SYSU-SCC/sysu-thesis)
1. [GB/T 7714-2015 BibTeX Style](https://github.com/zepinglee/gbt7714-bibtex-style)（官方宏包）
1. [中国科学技术大学学位论文 LaTeX 模板](https://github.com/ustctug/ustcthesis)

## 致谢
1. 感谢[@huangjj27](https://github.com/huangjj27) @a20185 @Kinpzz @yttty @perqin @noeagles 等人为本模板提供了[基础代码](https://gitlab.com/sysu-gitlab/latex-group/thesis/-/tree/dev)
1. 感谢B. CAI对本项目的宣传。
1. 感谢J. LI、[C. SHAO](https://github.com/ShaoChangk)、[Y. XIE](https://github.com/marc-antoine233)、Y. YANG同学为本模板提供参考示例。

## 错误反馈以及改进
一个人的力量有限，希望大家踊跃提出自己的想法，对于不符合格式要求的内容和部分过于丑陋的代码提交pr和issue，一起完善和改进该 $\LaTeX$ 模板， Make **SYSU** Great Again！
