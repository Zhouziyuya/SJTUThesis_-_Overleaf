# 上传与编译

新建 Overleaf 项目并上传本压缩包；主文件 main.tex，编译器 XeLaTeX，TeX Live 选择平台提供的最新版本，再从头编译。

个人信息在 setup.tex；正文在 contents/01_intro.tex 至 07_summary.tex；参考文献统一放 refs.bib，由 BibLaTeX/Biber 自动生成。

本项目采用官方 SJTUThesis 配置，本地验证版本为 TeX Live 2026 / SJTUTeX 2.3.1。核心模板由发行版提供。若将文件合并到旧项目，应先移除旧 texmf/sjtutex 目录，避免旧类文件覆盖发行版。

needinfo 为作者待核对标记，定义在 setup.tex，当前仍属正文初稿。
