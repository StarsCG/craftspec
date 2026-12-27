<div align="center">

# CraftSpec 质感谱 1.1.0

**把“弹窗出来得太硬了”变成能预览、能调整、能交给 AI 实现的设计要求。**

简体中文 | [English](README.en.md)

[在线预览（GitHub Pages）](https://starscg.github.io/craftspec/) · [v1.1.0 Release 下载](https://github.com/StarsCG/craftspec/releases/tag/v1.1.0) · [一键安装 Skill](#一键安装-agent-skill)

</div>

<p align="center">
  <img src="docs/assets/craftspec-1.1.0.gif" alt="CraftSpec 质感谱 1.1.0 演示：流式输出、边框光束、微光和模拟任务进度" width="880">
</p>

说不出效果的名字时，可以先说说哪里不对。**CraftSpec 质感谱**（原「形色设计词典」）把 **100 个设计手感与视觉术语**做成了一本可以操作的离线词典：你可以实时预览效果、并排比较差别、拖动参数滑块、通过链接分享参数，再把带有参数、限制和验收标准的需求交给 AI。

## 先试一个弹窗

1. 打开词典，搜索“弹窗太硬”或“弹簧动画”，选第 22 项。
2. 点击重播，看看窗口停下来之前有没有回弹。
3. 把阻尼比从 `0.7` 调到 `1`，保持固有频率 `2.5 Hz`，再重播一次（也可直接访问 `#22?v=1,2.5` 复现）。
4. 如果喜欢第二种手感，点“复制需求”，粘贴给 AI。

同一句“别弹得太夸张”，有人想要轻微回弹，有人希望完全不越过终点。亲手试一次，就能把差别说清楚。

## v1.1.0 新特性

- **自由多开分类折叠目录**：按 9 大分类展开目录，可同时打开多类，顶部支持一键全部展开/收起；搜索会临时跨类展开命中组，清空后恢复原展开状态。
- **精选 8 词凑满 100 项**：新增 `#93 流式输出节奏`、`#94 思考过程折叠动效`、`#95 生成中呼吸微光`、`#96 渐进式背景模糊`、`#97 边框光束`、`#98 内发光玻璃描边`、`#99 长按蓄力确认`、`#100 橡皮筋过滚回弹`（保留 `01–92` 编号、名称、分类与参数不变）。
- **参数直链分享**：点击「复制链接」可分享当前词条参数（如 `#22?v=1,2.5`）。在线版复制完整站点地址，离线版仅复制定位片段避免泄露本机路径；参数数量、范围或步长不合法时整组回退默认值。
- **3 组微手感组合示例**：打开空「组合」弹窗可选「柔和弹窗」「玻璃卡片」「生成反馈」一键体验搭配与 Markdown 导出（示例会应用预设值，重要参数请先另存）。
- **说明**：`#94` 展示本地模拟的公开任务进度；`#82` 演示最大拉伸距离，`#100` 演示固定最大距离下的过滚阻尼；流式输出速率以示例中文字计，不等于模型 token 速率。

<p align="center">
  <img src="docs/assets/themes-preview.png" alt="CraftSpec 浅色与深色主题对照" width="880">
</p>

## 怎么选下载文件

| 想怎么用 | 下载哪个文件 | 第一步 |
| --- | --- | --- |
| 自己浏览或分享给朋友 | [独立离线单页 (craftspec-1.1.0.html)](https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.html) | 保存到本地，用浏览器打开 |
| 让智能体也能查词、打开演示 | [完整 Skill 包 (craftspec-1.1.0.zip)](https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip) | 完整解压，查看 `design-vocabulary` 文件夹里的 `README.md` |

完整包已经包含同一份网页，选一个下载即可。下载校验值见 [SHA256SUMS.txt](https://github.com/StarsCG/craftspec/releases/download/v1.1.0/SHA256SUMS.txt)。网页无需安装、注册或启动服务器。

## 一键安装 Agent Skill

运行 Skill 脚本需要本机 Node.js（建议 22 或更新版本）。Skill 目录名保持 `design-vocabulary` 以兼容现有配置：

### Windows（PowerShell）

```powershell
# 通用 ~/.agents/skills
$zip="$env:TEMP\craftspec-1.1.0.zip"; Invoke-WebRequest "https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip" -OutFile $zip; Expand-Archive $zip "$HOME\.agents\skills" -Force; Remove-Item $zip

# Claude Code (~/.claude/skills)
$zip="$env:TEMP\craftspec-1.1.0.zip"; Invoke-WebRequest "https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip" -OutFile $zip; Expand-Archive $zip "$HOME\.claude\skills" -Force; Remove-Item $zip

# Antigravity (~/.gemini/config/skills)
$zip="$env:TEMP\craftspec-1.1.0.zip"; Invoke-WebRequest "https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip" -OutFile $zip; Expand-Archive $zip "$HOME\.gemini\config\skills" -Force; Remove-Item $zip
```

### macOS / Linux（bash / zsh）

```bash
# 通用 ~/.agents/skills（Claude Code 改为 ~/.claude/skills，Antigravity 改为 ~/.gemini/config/skills）
mkdir -p ~/.agents/skills && curl -fsSL "https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip" -o /tmp/craftspec-1.1.0.zip && unzip -qo /tmp/craftspec-1.1.0.zip -d ~/.agents/skills && rm /tmp/craftspec-1.1.0.zip
```

安装后可直接对智能体说：「打开设计词典」「让我看看毛玻璃效果」「打开第 100 项橡皮筋过滚回弹」，或直接询问参数与排除限制（API `1.2.1`，词库 `1.2`）。

## 数据迁移与本地使用说明

- 同一浏览器与存储范围内，首次打开会优先读取 `craftspec.v1`，若不存在则自动导入旧键 `xingse.v1` 的收藏、参数、主题与组合，并保留旧键。
- 更换域名、浏览器或本地文件路径可能导致旧存储不可见。升级前请先备份旧页、导出重要组合的 Markdown 并记下收藏编号（Markdown 用于查阅，不支持自动导入）。
- 网页浏览与词条检索可 100% 离线进行，无需额外付费 API；智能体不会自动同步网页中的选择。

## 仓库结构

```text
.
├── docs/
│   ├── assets/                     # README 演示 GIF 与主题预览图
│   └── index.html                  # GitHub Pages 在线预览页（与离线单页同字节）
├── skills/
│   └── design-vocabulary/          # 标准 Agent Skill 目录（含 SKILL.md、scripts、references、viewer）
├── LICENSE                         # MIT License
├── README.md                       # 简体中文说明
└── README.en.md                    # English README
```

## 致谢与许可

- 词条灵感源自 [@RhymeTheDev](https://x.com/RhymeTheDev) 的 *85 Design Terms for Vibe Coding*，以及小黑盒社区中文整理贴（[原帖](https://www.xiaoheihe.cn/app/bbs/link/6c2472f2ca32)）的启发。
- 本项目基于此独立重构并扩展至 100 个词条，所有离线交互演示、矢量图形、参数调节器、CSS/Markdown 导出与本地检索编译脚本均为原创实现。
- 本项目以 [MIT License](LICENSE) 开源。
