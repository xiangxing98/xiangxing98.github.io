# xiangxing98.github.io

## 简介

侯祥胡（Stone_Hou）的 GitHub Pages 个人站点与技术学习资料仓库。站点以个人职业展示为主，呈现半导体薄膜工艺领域的工作背景、职业历程、教育经历与推荐资源，并作为 Git、R 语言、数据科学及 Python 等学习笔记的静态归档与索引入口。

站点由纯静态 HTML 构成，无前端框架、构建流程或服务端逻辑；`index.html` 为主页入口，样式全部内联，未引用外部脚本或样式资源。

Hello github，This is [侯祥胡的Git Pages](https://xiangxing98.github.io "侯祥胡的Git Pages") link.

This is [Back to Xiangxing98 Github Profile](https://github.com/xiangxing98 "xiangxing98") inline link.

### 有用的文章、链接

- [侯祥胡 linkedin Information](https://www.linkedin.com/in/祥胡-侯-9703b4123)
- [Git_CheatSheet](GitLearning/Git_CheatSheet.md)
- [Configuring a Remote for a Forked Repository and Synchronization](GitLearning/Configuring_a_Remote_for_a_Forked_Repository_And_Synchronization.md)
- [Update Forked Project in Github](GitLearning/Update_Forked_Project_in_Github.md)
- [Markdownlint Rules](Collections/Markdownlint_Rules.md)
- [个人简历](resume/Xianghu_Hou_Resume_20260816.html)

## 核心功能

- **个人主页**：展示职业身份、技术方向、教育经历与联系方式（GitHub、LinkedIn、Email、简历）。
- **职业历程**：以时间线呈现 2011 年至今的工作与公开分享记录。
- **学习笔记索引**：按 Git 版本管理、R 语言与数据科学、其他技术笔记三类组织主页链接。
- **目录资料导航**：按技术与工程、数据与统计、个人文档与专题、收集与归档四类集中展示 9 个资料目录入口，提供目录列表跳转与代表资料直达链接。
- **推荐资源**：汇总 R 语言、数据科学、数据可视化与 Git 等外部资源入口。
- **静态资料归档**：按主题目录保存 Markdown / R Markdown 笔记、渲染后的 HTML、示例代码与数据集。
- **独立页面**：提供简历页与 2026 年末互动来信 H5 页面。

## 架构与模块划分

仓库采用无构建的静态目录结构，可分为三层：

- **站点入口层**：`index.html` 单文件主页，内联 CSS，由 Hero、吸顶导航、关于我、职业历程、学习笔记、目录资料导航、推荐资源与页脚组成；各资料目录另设 `index.html` 静态索引页，列出该目录可直接访问的资料条目。
- **内容归档层**：按技术主题划分的目录（Git、R、Python、性能与数据处理、Collections、Kindle），混排源文件（`.md`、`.rmd`、`.py`、`.r`）、渲染产物（`.nb.html`、`.html`）及配套数据与图片。
- **展示与配置层**：`resume/` 与根目录独立 HTML 页面；`images/` 公共图片；`stylesheets/`、`javascripts/` 早期静态页面主题资源；`params.json`、`.gitignore`、`xiangxing98.github.io.Rproj` 及本地工作痕迹文件。

## 主要目录职责

| 目录 | 职责 | 主要构成 |
| --- | --- | --- |
| `GitLearning/` | Git 使用笔记、速查表与 Pro Git 中文资料 | 20 个 `.md`、10 个 `.html`、7 个 `.pdf`、162 个 `.png`，含 `progit/`、`xirong_my_git/` 及 `startUp`、`.bashrc`、`.gitconfig` 等配置样本 |
| `R_Learning/` | R 语言与数据科学学习笔记 | 34 个 `.rmd`、34 个 `.nb.html`、12 个 `.md`，含 DataCamp 入门教程、`Working_As_Data_Scientists.md`、`select element in matrix.md` 及示例数据与图片 |
| `R_For_Data_Science/` | R for Data Science 配套笔记与练习数据 | 7 个 `.rmd`、8 个 `.html`、`Import Data/` 与 `tidyverse/` 数据集 |
| `Python_Learning/` | Python 基础课程与练习脚本 | 101 个 `.py`、7 个 `.md`、图片与示例数据，含 `images/`、`www/` |
| `HighPerformance/` | R 性能对比与 JSON 处理示例 | 3 个 `.r`、3 个 `.json` |
| `Collections/` | 软件检索、Markdown 规范与早期归档页面 | 5 个 `.md`/`.html`，含 `Markdownlint_Rules.md`、`www_tech_tutorial.html`、`DailyDiary20160216.html` |
| `Kindle/` | Kindle 与 Calibre 使用笔记 | 2 个 `.md` |
| `Letters/` | 个人专题页面 | `letter-2026.html`（2026 年末互动来信 H5） |
| `resume/` | 简历文档与页面 | `Xianghu_Hou_Resume_20260816.html`、`resume.md`、`resume.nb.html` |
| `images/` | 站点与笔记共用图片 | 21 个 `.png`/`.jpg`，含主页头像 `Avatar.png` |
| `stylesheets/`、`javascripts/` | 早期静态页面主题资源 | `styles.css`、`pygment_trac.css`、`scale.fix.js`，现仅由 `Collections/DailyDiary20160216.html` 引用 |

## 关键入口与配置项

- **站点主页**：`index.html`，对应 `https://xiangxing98.github.io`；其中「简历」指向 `resume/Xianghu_Hou_Resume_20260816.html`。学习笔记索引中 `GitLearning/001-Git_Note_Advanced` 与当前文件名不一致，其余链接已按实际文件校准。
- **独立 H5 页面**：`Letters/letter-2026.html` 为 2026 年末互动来信页面，主页未设置入口。
- **根目录文件**：仅保留站点入口 `index.html`、文档 `README.md` 及项目配置（`params.json`、`xiangxing98.github.io.Rproj`、`.gitignore`），其余资料已归入对应主题目录。
- **`params.json`**：GitHub Pages 自动页面生成器遗留元数据（含 `name`、`tagline`、`body` 等字段），当前站点未读取；文件内注明用于页面重新生成，不可删除。
- **`xiangxing98.github.io.Rproj`**：RStudio 项目配置，UTF-8 编码、2 空格缩进、Sweave / pdfLaTeX。
- **`.gitignore`**：忽略 R / Python 临时产物、IDE 与系统文件；`.RData`、`.Rhistory`、`.Rproj.user/`、`.history/`、`.vscode/` 为本地工作痕迹，不参与站点展示。
- **构建与部署**：无 `package.json`、构建脚本或 CI 配置；由 GitHub Pages 直接托管静态文件。

Updated @ 2026-12-29
