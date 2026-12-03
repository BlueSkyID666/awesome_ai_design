# 2026-12-03 收录 Claude 设计 Skills 榜单中的七个项目

来源：[用户提供的帖子](https://x.com/Lucy_love_AI/status/2128327631116595587)（2026-12-03，@Lucy_love_AI「露西的百宝箱」），标题为「GitHub 上按星数排的前 10 个 Claude 设计类 skills」。逐条核对仓库后：3 个已在合集内，7 个新增，合集 38 → 45 个项目。帖子的「前 10」是作者自己的榜单口径，本合集不做排名背书。

## 分诊结果

| 帖子条目 | 仓库 | 处理 |
| --- | --- | --- |
| 任意技术栈的 UI/UX 指南 | `nextlevelbuilder/ui-ux-pro-max-skill` | 已收录（skills），不重复 |
| 不像套模板的网页设计 | `Leonxlnx/taste-skill` | 新增 · skills |
| 想法直接生成架构图 | `tt-a1i/archify` | 新增 · diagrams |
| 45 种杂志风图表样式 | `cathrynlavery/diagram-design` | 已收录（diagrams），不重复 |
| 看不出是 AI 做的网站 | `Nutlope/hallmark` | 新增 · skills |
| 输入网址克隆网站 | `JCodesMore/ai-website-cloner-template` | 新增 · bridges |
| 用 HTML 做 PPT | `zarazhangrui/frontend-slides` | 新增 · presentations |
| 让界面更精致 | `jakubkrehel/skills` | 新增 · skills |
| 滚动像飞行的落地页 | `oso95/scroll-world` | 新增 · skills |
| Google Stitch 用的 skills | `google-labs-code/stitch-skills` | 已收录（design_systems，adjacent），不重复 |

帖子写「45 种杂志风图表样式」，`diagram-design` 条目沿用其固定提交证据，本次未因帖子数字改写既有记录。

## 新增条目与指标

| 仓库 | 分类 | Stars | 90 天提交 | 最后提交 | 许可 | 证据提交 |
| --- | --- | --- | --- | --- | --- | --- |
| `Leonxlnx/taste-skill` | skills | 124,788 | 167 | 2026-11-26 | MIT | `952435f63acece7d2fcb4b4d3c1786c1c43603e0` |
| `tt-a1i/archify` | diagrams | 102,620 | 2,845 | 2026-12-01 | Apache-2.0 + 历史 MIT | `3dccf81688933b5a019b2487c806ccf2c54e840b` |
| `Nutlope/hallmark` | skills | 65,420 | 146 | 2026-11-11 | MIT | `04977e15f3dfd6ee4b74c887dac3eb52665d6c92` |
| `JCodesMore/ai-website-cloner-template` | bridges | 40,389 | 21 | 2026-11-26 | MIT | `14085f8ba2a15b5e7f509c78dfc4017dbbfced6d` |
| `zarazhangrui/frontend-slides` | presentations | 33,564 | 0 | 2026-06-23 | MIT | `9906a34d640d2111f724544cbc50f7f130569ae1` |
| `jakubkrehel/skills` | skills | 13,321 | 85 | 2026-11-19 | MIT | `672ae44ace6aaed65b86cbb1e2fd6fbea0e79578` |
| `oso95/scroll-world` | skills | 11,360 | 0 | 2026-07-29 | MIT | `71cc36d3bb150248ae36a2c552f9cbf88802a79c` |

`frontend-slides` 与 `scroll-world` 近 90 天 0 提交，落在「91–365 天未提交」层；star 数不代表设计质量或成片效果。

## 逐条要点（写进 description / boundary，未实机安装）

- **taste-skill**：仓库现在只剩 `design-taste-frontend`（tasteskill 2.5.1），`high-end-visual-design`、`minimalist-ui`、imagegen 系列已迁到作者其他仓库、安装名不变（README L167）。需 Node 22+ 与本机 Chrome/Edge/Chromium，可选 ffmpeg；不装依赖、不需 API key；内置 Wikimedia Commons 照片可离线，另取素材要联网（L99）。自查在 1440/1024/768/390 四断点跑无头浏览器（L144）。「figma.com / x.ai 水准」是作者目标（L74），README 另有赞助商、TasteCode 桌面版推广与「无官方代币」声明。
- **archify**：10 图型 + 4 种一页答案 + 架构诊断 + 1080p 故事视频（L15），产物自包含 HTML、查看者无需安装（L212）。会 GET 固定 manifest 做可选更新提醒，约 24 小时一次、只暴露普通 HTTP 元数据、不下载不安装（L296）。许可 `custom`：现 Apache-2.0，转换前提交 `82c7e0f0…` 之前的 MIT 贡献与已发布版本保留原条款（NOTICE / LICENSE-MIT），DeepSeek Harness 适配器仍 MIT，且不授予商标使用权（L567）。README 含 PackyCode、Infistar 等 API 转售赞助商。
- **hallmark**：Together AI 出品，50 套材料化主题发三套，Floor/Reflex 分级闸门（L15）。需 Node 18+ 与本机浏览器做 `sloplint --render` 与截图（L91）。755 张照片只是 Wikimedia Commons 链接清单、仓库不含图片文件、各自许可与署名（L23、L114）。`/hallmark redesign` 会重写系统与布局，`audit` 只报告。
- **ai-website-cloner-template**：URL → Next.js 16 + shadcn/ui + Tailwind v4，四步 Map/Observe/Build/Compare（L89），需 Node 24+ 与浏览器访问（L77）。归 `bridges`，与 `abi/screenshot-to-code` 同类。README 的 Not Intended For 明确禁止钓鱼冒充、把他人设计据为己有、违反站点 ToS（L106–L108）；MIT 只覆盖模板与技能代码。赞助商为 Swiftproxy 住宅代理。
- **frontend-slides**：单文件内联 CSS/JS、零依赖（L25），PPTX 转网页（L27）。PPT 转换需 Python + python-pptx；PDF 导出用 Playwright 逐页 1920×1080 截图合成、动画不保留（L578、L586）。Bold 模板包来自作者另一仓库 `beautiful-html-templates`，许可另计。
- **jakubkrehel/skills**：16 个技能的合集（better-* 八项 + interface-review、explain-interface、break、build-design、state-machine、variant、afk、upskill）。同作者的 `make-interfaces-feel-better` 已单独收录、安装名不同，两条并存不合并。`afk` 会在你离开时自行改分支、`upskill` 会读历史 agent 会话提建议（L33），启用前需确认改动范围与数据边界。
- **scroll-world**：滚动驱动的无缝飞越落地页，素材由 AI 生成。**要花钱**：默认 Monid CLI（API key + 余额，Seedance 2.0 按片段计费，6 场景 1080p 约 $27，作者 2026-07-25 核验），Higgsfield 负责静帧与回退计费，另需 ffmpeg/ffprobe 与 Python+Pillow，可选 Codex CLI 走 ChatGPT 订阅（L49–L65）；手机版再渲一条 9:16 链、视频量翻倍；生成素材不随仓库分发（L116）。

## 校验

`python scripts/refresh_metrics.py` → 45/45；`python scripts/build.py` → 16 个生成文件、45 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` 幂等。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 `name`/`description`/`boundary`/`license_label`/`license_note`（`zh` 回落 `data/projects.json`）。
