# zelin_skills

个人收集仓，定位：换机或新机器也用得上的好东西——skill、好软件、好开源仓库、工具。skill 部分一个目录一个，入口为各目录下的 `SKILL.md`；独立提示词放 `prompts/` 目录，一个文件一条 prompt；工具与软件收录在下方「工具与软件收藏」。

## 收录清单

| skill | 作用 |
| --- | --- |
| [bilingual-doc](./bilingual-doc/SKILL.md) | 把外文技术文件（SKILL.md、提示词、协议或配置文档）做成单文件中英对照 HTML：左列原文照录并标注行区间，右列忠实中文翻译，带来源基线页头、出处标注和结构自检。本仓自研，无上游开源仓库 |
| [archify](./archify/SKILL.md) | 画架构、工作流、时序、数据流、生命周期、ERD、类图、树、时间线、瀑布图等原生图表并输出可交互单文件 HTML；把答案做成单页 explainer 页面（内置悬浮目录，可拖动、记忆位置）；支持仓库架构健康检查与 Story 视频。基于官方 3.3.0（Apache-2.0）本地增强，原始仓库：https://github.com/tt-a1i/archify （起源仓库 https://github.com/Cocoon-AI/architecture-diagram-generator ，另见 `archify/NOTICE`） |
| [i-have-adhd](./i-have-adhd/SKILL.md) | 按 ADHD 读者习惯塑形输出：先给下一步动作、多步任务编号、跨轮次重述进度、不岔开话题、给具体时间估计、让完成的工作可见。基于 upstream i-have-adhd（MIT，Ayoub Ghriss）原样收录，原始仓库：https://github.com/ayghri/i-have-adhd |
| [human-writing](./human-writing/SKILL.md) | 活人感写作，中文写作与改稿、给中文稿去 AI 味：知乎回答、论坛长帖、公众号文章、博客、人物故事、历史叙事、科普、教程、评测、小说、对白、口播和演讲稿。非虚构长文先核验材料是否够五件，不够就研究、追问或缩短，不靠重复解释凑字数；公文、合同、技术文档等格式化文体不适用。v1.2.0（MIT），原始仓库：https://github.com/KKKKhazix/human-writing |
| [answer-me-with-html](./answer-me-with-html/SKILL.md) | 把答案变成单页可视化 HTML 讲解页：模型只写 Markdown 草稿，内置 CLI（`scripts/am.mjs`，单文件零依赖，Node 20+）负责排版、配色、暗色模式、图表坐标与 STE 简化写作检查，支持单面板补丁、PDF/PNG 导出与讲解视频。基于 upstream 0.6.4（MIT）原样收录。原始仓库：https://github.com/QingYunA/answer-me-with-html ；本仓开发链接：https://github.com/354246695/zelin_skills 。详见 [answer-me-with-html/NOTICE.md](./answer-me-with-html/NOTICE.md) |
| [huashu-design](./huashu-design/SKILL.md) | 花叔Design：用 HTML 做高保真原型、幻灯片、动画、可视化与专家评审，覆盖 App 原型、微信小程序、App Store 宣传图/商店截图、PPT、UI mockup，导出 PDF、可编辑 PPTX、MP4/GIF。任何新设计 100% 先出三个方向初稿给用户选（指定风格/品牌也不豁免），选定才执行；带 polish 轮审、design_lint 体检与 playwright 逐屏渲染。生产级 Web App / 需后端的系统不适用。基于 upstream v3.5.0（MIT，作者花叔，对应上游提交 5906569）收录，含一处本地修改（`scripts/offline.py`）。原始仓库：https://github.com/alchaincyf/huashu-design |

## 工具与软件收藏

换机或新机器装完即用的好东西，不限于 skill。

| 工具 | 作用 |
| --- | --- |
| [Winc](https://github.com/DEEIX-AI/Winc) | 轻量桌面编辑器，VSCode 替代品，Rust 编写。冷启动到第一帧约 95 ms，打开 100 MB 文件内存约 35 MB。功能：多光标、查找替换、分栏、Vim 模式；Markdown/Mermaid/PDF/Word 预览；Git 侧边 diff、按 hunk 暂存、提交图、blame；集成终端；SSH 远程和 WSL。界面支持简体中文，GPL-3.0-or-later，macOS/Linux/Windows 三平台。安装：Windows `winget install DEEIX-AI.Winc`，macOS `brew install --cask winc`，Arch `sudo pacman -S winc`，其余见 [winc.si/downloads](https://winc.si/downloads)。 |

## Prompt 收录

`prompts/` 目录收录独立提示词，文件名沿用上游仓库编号。

| prompt | 作用 |
| --- | --- |
| [01-make-this-100x-faster.zh-CN.txt](./prompts/01-make-this-100x-faster.zh-CN.txt) | 性能优化提示词：改代码前先写 benchmark（p50、p95，冷启动和热启动都测）记基线，做 profiling 列出最大开销；然后按删掉工作、缓存、批处理、预计算、换算法或数据布局、移出关键路径找数量级收益。规则：不动现有测试，用户可见行为不变，每步改动后重跑 benchmark 并维护「改动 \| 之前 \| 之后 \| 倍数」表，到不了 100 倍就停下报告剩余开销。来自 awesome-100x-prompts，原始仓库：https://github.com/songth1ef/awesome-100x-prompts |

## 通用模板

- [AGENTS.md](./AGENTS.md)：工作区规则通用模板，含目录结构、文档产出位置、文档目录命名与整理、协作方式、Git 规范、回答风格、文档写作七章；整份复制为目标工作区的 AGENTS.md 即可直接使用，可按需在文末追加工作区自有章节。

## 安装

把对应 skill 目录复制到 agent 的用户级 skill 目录（如 `~/.agents/skills/` 或 `~/.claude/skills/`）：

```powershell
Copy-Item -Recurse ./bilingual-doc ~/.agents/skills/
```

## 维护约定

- 本仓为源头，安装目录为生效副本：修改先改本仓，再同步到安装目录。
- 提交信息用中文，Conventional Commit 前缀（feat / fix / docs / refactor）。
