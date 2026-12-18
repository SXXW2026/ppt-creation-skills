# PPT Creation Skills

一组精选的 PPT 创作 Agent Skills，输出都是可继续编辑的原生 `.pptx`。适用于 DeepSeek Harness、Claude Code、Codex、Cursor 以及其他支持 `SKILL.md` 的智能体。

三个技能互补，可按场景自动路由，也可以手动点名使用。

## 包含的 skills

| 目录 | Skill 名 | 适用场景 | 技术路线 | 许可证 |
| --- | --- | --- | --- | --- |
| `skills/pptx` | `pptx` | 通用 PPT 创建、编辑、读取、合并/拆分、模板与版式分析；任何涉及 `.pptx` / `.potx` 的任务 | PptxGenJS + OOXML + python-pptx，含结构化版式和渲染检查 | Apache-2.0 |
| `skills/mck-ppt-design` | `mck-ppt-design` | 商业/咨询风格汇报：战略汇报、季度复盘、董事会材料、项目路演、数据图表和原生化信息图 | MckEngine（python-pptx 封装），62 种原生版式，含 S3/S4 脚本质量门禁 | Apache-2.0 |
| `skills/research-report-cn` | `research-report-cn` | 中文学术汇报：论文精读、文献综述、组会汇报、研究方向梳理 | PptxGenJS 排版库，固定研究组视觉，自动裁配图、数据核对、排版检查 | MIT |

推荐用法：

- 不确定用哪个时，先用 `pptx`；它是通用基础能力。
- 需要“像咨询公司那样讲故事”时，用 `mck-ppt-design`。
- 要做中文组会/论文精读，并且需要固定学术版式时，用 `research-report-cn`。

## 安装

### DeepSeek Harness

DeepSeek Harness 会自动发现 `~/.dsh/skills/<skill-name>/SKILL.md`，新增或替换后无需重启。

PowerShell：

```powershell
$dst = Join-Path $HOME '.dsh\skills'
New-Item -ItemType Directory -Force $dst | Out-Null
Get-ChildItem .\skills -Directory | ForEach-Object {
    Copy-Item -LiteralPath $_.FullName -Destination $dst -Recurse -Force
}
```

macOS / Linux：

```bash
mkdir -p ~/.dsh/skills
cp -R skills/* ~/.dsh/skills/
```

安装完成后，在会话里直接说“用 pptx 做一份演示文稿”或“用 research-report-cn 做组会汇报”即可。技能目录里的 `SKILL.md` 会在需要时按需加载。

### 其他 agent

- Claude Code：复制到 `~/.claude/skills/`
- 通用方式：把 `skills/` 下的每个技能文件夹放到你的 agent 所扫描的 skills 目录中，保证该文件夹根部有 `SKILL.md`。

## 使用示例

```text
用 pptx 把这份 Markdown 大纲做成一版 16:9、可编辑的 PPT，完成后渲染检查版式。
用 mck-ppt-design 做一份 12 页的年度项目汇报：执行摘要、三章分析、需要决策的四件事。
用 research-report-cn 把这两篇论文做成 20 分钟组会精读 PPT，并生成逐页缩略图。
```

## 运行依赖

技能本体只是指令和脚本，真正生成文件还需要对应运行时。

| Skill | 必需 | 可选（用于预览/进阶图标） |
| --- | --- | --- |
| `pptx` | Node.js + `pptxgenjs`；Python 3 + `python-pptx`、`Pillow`、`defusedxml`、`lxml` | LibreOffice、Poppler（`pdftoppm`）；`sharp`、`react`、`react-dom`、`react-icons`（图标生成路线） |
| `mck-ppt-design` | Python 3.8+、`python-pptx`、`lxml`；本仓库已包含 `mck_ppt` 包代码 | LibreOffice（渲染 QA）；腾讯混元（可选的 AI 封面图） |
| `research-report-cn` | Node.js + `pptxgenjs`；Python 3 + `Pillow`；Poppler（`pdftotext`、`pdftoppm`） | LibreOffice（生成逐页预览，推荐） |

常见安装命令：

```bash
npm install -g pptxgenjs
npm install -g sharp react react-dom react-icons   # 可选，pptx 的图标路线
pip install python-pptx Pillow defusedxml lxml     # 其中 mck-ppt-design 只需要 python-pptx 和 lxml
pip install pillow                                 # research-report-cn 的裁图依赖
pip install -e ./skills/mck-ppt-design             # 可选，安装 MckEngine 包
```

LibreOffice 和 Poppler 建议通过系统包管理器安装。在 DeepSeek Harness 中，也可以使用内置的 Office 工具完成预览检查；技能自带的渲染脚本仍然需要本机的 LibreOffice/Poppler。

## 来源与许可

本仓库整理的是上游技能快照，未对第三方技能内容重新授权。每个技能文件夹保留其上游许可证与版权声明；具体固定版本和本地整理说明见 [UPSTREAM.md](UPSTREAM.md)。

- `pptx` — [anthropics/skills](https://github.com/anthropics/skills)，Apache-2.0
- `mck-ppt-design` — [likaku/Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill)，Apache-2.0
- `research-report-cn` — [codezzzsleep/research-ppt-skill](https://github.com/codezzzsleep/research-ppt-skill)，MIT
