# 八站检索手册 · Site Search Handbook

让能联网的 AI 助手按站点找原帖、读正文、核对评论。适用于 Claude Code、Codex、Mira 等支持技能的工具，也可以直接把手册交给其他 Agent 阅读。

一次小红书美食检索找到了 40 篇笔记，其中只打开了 8 篇正文。用这份手册，助手会说明推荐依据来自哪几篇、附上原帖，并把仅看过标题的结果和读过的正文分开。

## 3 步上手

1. **交给助手。** 在对话中附上 [SKILL.md](skills/site-search-handbook/SKILL.md)，让助手先读手册。想长期使用，可以按下表安装。
2. **试搜一次。** 复制下方任一示例。初次试用可选通常免登录的 Hacker News 和 V2EX。
3. **核对结果。** 点开一条原帖，检查日期、正文和引用的评论。确认助手说清了查了哪些站、读了多少条、哪些内容没能打开。

### 选择安装方式

下载仓库 ZIP 并解压，找到 [skills/site-search-handbook](./skills/site-search-handbook) 文件夹。按使用的工具选一行即可。

| 工具 | 项目内使用 |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | 把整个技能文件夹放进项目的 `.claude/skills/`。 |
| [Codex](https://developers.openai.com/codex/skills/) | 把整个技能文件夹放进项目的 `.agents/skills/`。 |
| Mira | 把整个技能文件夹放进工作区的 `.mirasim/skills/`。也可以在「设置 → 插件 → 添加 → 从 GitHub 装技能」中粘贴[技能目录](./skills/site-search-handbook)的网址（末尾为 `/tree/main/skills/site-search-handbook`）。 |
| 其他 Agent | 支持 `SKILL.md` 时按工具说明导入。也可以直接附上文件或粘贴其中一个站点的章节。 |

手册提供检索步骤。网页访问、浏览器操作和登录状态由使用的工具提供。安装后新开对话即可试用。

### RedBookSkills

[RedBookSkills 上游仓库](https://github.com/white0dew/XiaohongshuSkills) · [下载已核对版本 ZIP](https://github.com/white0dew/XiaohongshuSkills/archive/bef3b91bf2c43615e8e3af90df5974e8e89b3903.zip) · [查看技能说明](https://github.com/white0dew/XiaohongshuSkills/blob/bef3b91bf2c43615e8e3af90df5974e8e89b3903/SKILL.md)

仅用浏览器查笔记可以跳过安装。要使用搜索和详情命令，需另装这个第三方技能。仓库名为 `XiaohongshuSkills`，技能名为 `RedBookSkills`。本手册只使用只读检索功能。

1. 下载 ZIP，将解压后含有 `SKILL.md`、`requirements.txt` 和 `scripts/` 的整层文件夹改名为 `RedBookSkills`，放在与 `site-search-handbook` 同级的技能目录中。不要只复制单个 Markdown 文件。
2. 准备 Python 3.10+ 和 Google Chrome。在终端进入 `RedBookSkills` 目录，启用 Python 虚拟环境，执行 `python -m pip install -r requirements.txt`。
3. 执行 `python scripts/cdp_publish.py search-feeds --help`，看到 `--keyword` 和 `--sort-by` 说明搜索命令可用。首次检索若提示登录，请在工具打开的浏览器里自行完成。

### 两个可复制的例子

**查技术讨论**

> 请按 site-search-handbook 在 Hacker News 和 V2EX 查最近 7 天的 SQLite 讨论。按发帖时间从新到旧，每站最多 3 条。每条概括争议点，附时间、原帖链接和可见回复数。结果不足就按实际返回。

**查小红书美食笔记**

> 请按手册在小红书搜「福州美食」，优先看写清店名、位置和具体菜品的笔记，最多读 5 篇正文。按店名去重，列出推荐菜、原帖和有分歧的评价。把作者体验和评论区反馈分开，注明搜到几篇、读了几篇，没读评论就直说。

## 八个站怎么查

| 站点 | 从哪里开始 | 结果有哪些限制 |
| --- | --- | --- |
| 小红书 | 用网页或 [RedBookSkills](https://github.com/white0dew/XiaohongshuSkills) 搜笔记，筛选后逐篇核对正文，按需展开评论 | 游客搜索可能受限。分别统计找到的笔记、读过的正文和实际可见的评论。 |
| Hacker News | 用 Algolia 查主题或评论，再读原帖评论树 | 通常免登录。按相关度和按时间排序的结果可能不同。 |
| V2EX | 用公开接口看新帖、热帖，用 sov2ex 搜历史全文 | 公开帖通常免登录。第三方索引可能滞后，回原帖核对。 |
| X | 登录后切换「最新」「热门」，按时间和语言筛选 | 未登录时搜索和回复可能不全，单独报告实际读到的条数。 |
| Linux DO | 用 RSS 看新帖，站内搜索定位匹配楼层 | 公开订阅可直接读，站内搜索可能需要登录。区分发帖与最后回复时间。 |
| NodeSeek | 从 RSS 查近期帖，再按需翻页 | 翻页可能遇到验证，登录后的搜索范围待验证。 |
| HostLoc | 先用公开索引定位，再回站内阅读 | 游客可能只看到提示页，登录后入口待验证。 |
| Product Hunt | 从 Atom 找近期新品，再看发布页评论 | 分类过滤待验证。只读到订阅摘要时，无法判断用户评价。 |

需要登录或验证时，请在授权浏览器中自行完成。不要把密码、验证码或 Cookie 发给助手。各站检索语法、分页和停止条件见 [SKILL.md](skills/site-search-handbook/SKILL.md)。
