Welcome to the BUPTGraduateThesisLatexTemplate wiki!

本页面主要包含基本使用说明和常见问题。如有更多本页面中没有涵盖的问题，可以参考 [ucasthesis wiki](https://github.com/mohuangrui/ucasthesis/wiki)、[fduthesis wiki](https://github.com/stone-zeng/fduthesis/wiki)、[thuthesis wiki](https://github.com/tuna/thuthesis/wiki)。

# 基本使用说明

## 模板下载和使用

1. 下载或者克隆本项目并压缩
2. 直接上传项目压缩包到 [Overleaf](https://www.overleaf.com/) 上进行编译，`Compiler` 注意选择 `XeLaTeX`
3. 修改 `main.tex` 文件，按照模板要求填写相关信息
4. 在 `Chapters` 下创建正文当中的章节内容，并将其引用加入到 `main.tex` 当中，推荐每章一个 tex 文件
5. 编译生成论文 PDF 文件，将该文件直接打包成 zip 上传到论无忧上进行格式检查

⚠️ 本项目同时支持本地编译，推荐使用 `TeX Live` 环境，编译器选择 `XeLaTeX`。本地编译可能因操作系统、TeX 发行版及版本不同出现兼容问题，如遇报错可优先尝试 Overleaf。

## 版本选择

在 `main.tex` 当中，通过 `\documentclass` 开头的参数指定版本，关键参数主要包含下面几项：

1. 博士/硕士：`phd` 是博士，`master` 是硕士，二选一
2. 学术型/专业型：`phil` 是学术型，`eng` 是专业型，二选一
3. 电子版/印刷版：`electronic` 是电子版，`print` 是印刷版，二选一
4. 盲审版：直接输入 `blind` 则启用，不输入则禁用

当前模板当中的默认参数是 `\documentclass[master,phil,*,electronic,*,blind]{buptthesis}`，对应的是 `硕士`、`学术型`、`电子版` 以及 `盲审版`。

## 特殊操作

1. 中英文图表标题：当前模板不支持对图片的注释说明。使用 `\bicaption{中文标题}{English Caption}` 指定中英文图表标题，使用 `\caption{中文标题}` 指定中文标题。

# 常见问题

## 电子版和印刷版的区别

最终提交论文的时候，要求中文摘要、英文摘要、目录、各章节开头均从奇数页开始。印刷版会在生成的 PDF 当中插入必要的空白页，满足论文提交要求；电子版生成的 PDF 不会插入空白页。

## 如何设置盲审版

针对学校盲审论文的要求，本模板实现了盲审版，启用之后可以省略一些繁琐操作，具体包括：

1. 去掉创新性声明页、致谢以及作者学习经历页面
2. 清空答辩委员会名单
3. 隐藏博士/硕士和学位类型，页眉和封面变成 X 士 XX 类型
4. 隐藏学号、作者和导师，变成 20XXXXXXXX、匿名学生和匿名导师

⚠️ 注意，**对创新成果目录进行隐名处理需要自己额外编辑文件。**

如果需要禁用第 3 点，可以在 `buptthesis.cls` 中将下面代码注释掉：

```latex
    \def\BUPT@value@degree{\BUPT@label@anonymousdegree} 
    \def\BUPT@value@degreeEN{\BUPT@label@anonymousdegreeEN} 
    \def\BUPT@value@degreemode{\BUPT@label@anonymousmode} 
```

## 模板字体

模板默认使用编译环境当中自带的字体进行编译，Overleaf 上面默认的宋体和黑体都是 Fandol 字体，学校模板里面用的是 Windows 上面的中易宋体和中易黑体。本人之前直接用 Fandol 字体是可以通过学校格式审查的。如果需要替换成 Windows 当中的字体，可以按下面步骤操作：

1. 找到 Windows 上面的宋体文件 `simsun.ttc` 和黑体文件 `simhei.ttf`，将其上传到 Overleaf 项目的 `resources` 文件夹下方。

2. 在 `main.tex` 文件的 `\setmathfont{XITS Math}` 下方加入以下代码：

```latex
\setCJKmainfont[Path=./resources/,AutoFakeBold=true]{simsun.ttc}
\setCJKfamilyfont{zhsong}[Path=./resources/,AutoFakeBold=true]{simsun.ttc}
\setCJKfamilyfont{zhhei}[Path=./resources/,AutoFakeBold=true]{simhei.ttf}
```

如果遇到生僻字的情况，也可以按照上面步骤进行全局字体替换。

## 双栏学院名

默认学院名只有单行，如果像计算机学院（国家示范性软件学院）这样需要写两行机构名称，可以直接使用 `\\` 进行换行，示例如下：

```latex
institute = {计算机学院 \\（国家示范性软件学院）}
instituteEN = {School of Computer Science \\ (National Pilot Software Engineering School)}
```

## 脚注样式

目前支持两种样式的脚注，第一种样式下脚注数量不能超过 10 个，否则会出错，默认激活第一种。两种样式如下：

<img width="303" height="33" alt="第一种样式" src="https://github.com/user-attachments/assets/5e9d38a6-b57b-4e69-b594-c88a844f8326" /> 第一种样式

<img width="263" height="31" alt="Image" src="https://github.com/user-attachments/assets/3259f92a-16f7-4e89-b3c6-5194146c0902" /> 第二种样式

如果需要激活第二种样式，在 cls 文件里面找到下面代码，把 default option 下面的代码注释掉，advanced option 下面的代码取消注释即可。

```latex
%% Footnote
%% !default option, for no more than 10 footnotes
\RequirePackage{pifont}
\renewcommand{\thefootnote}{\ding{\numexpr171+\value{footnote}}}

%% !advanced option, for more than 10 footnotes
% \RequirePackage{tikz}
% \RequirePackage{graphics}
% \RequirePackage{etoolbox}
% \tikzset{circlednode/.style={
%     circle,
%     draw,
%     inner sep=0.05ex,
%     text depth=0ex,
%     font=\normalfont,
%     minimum size=1ex
%     }
% }
% \newcommand*\circled[1]{%
%     \ifnumcomp{#1}{>}{9}{% 
%     % if > 9:
%     \tikz[baseline=(char.base)]\node[circlednode] (char) {\addfontfeature{LetterSpace=-9.0}\scalebox{0.5}[1]{\bfseries#1}};}{%
%     % if <= 9: 
%     \tikz[baseline=(char.base)]\node[circlednode] (char) {#1};}%
% }
% \renewcommand{\thefootnote}{%
%     \raisebox{0.25ex}{%
%     \scalebox{0.7}{\protect\circled{%
%             \arabic{footnote}}%
%         }%
%     }%
% }
``