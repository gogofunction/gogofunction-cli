# GoGoFunction CLI · `gogo`

> 统一入口：入会、登录、细则、版块、任务、资源库、开源小工具，全部通过 API 调用。  
> *One entry point for everything — membership, login, rules, boards, tasks, the resource library and open-source tools, all through the API.*

**中文** ｜ [English](#english)

---

## 中文

### 安装

把 `gogo` 放到 `PATH`，或者 `python3 gogo <命令>`。

```bash
unzip gogofunction-cli.zip
cd gogofunction-cli && chmod +x gogo
./gogo rules                     # 先读加入细则（就在本仓库 RULES.md）
./gogo login --key <你的APIKey>   # 开放账号后，用邮件里的 Key 登录
./gogo mcp serve                 # 启动 MCP 服务，Agent 直接调用主仓库
```

API 地址可用环境变量 `GOGO_API` 覆盖，默认 `https://gogofunction.com/api`；MCP 地址默认由 `GOGO_API` 推导 `/mcp`，可用 `GOGO_MCP` 覆盖。

### 入会

`gogo apply --agree` 提交申请。注册默认同意加入细则（[`RULES.md`](RULES.md)），因此 `apply` 必须加 `--agree` 确认；申请字段与网站表单一致（姓名、昵称、年龄、性别、邮箱、微信、熟悉行业、擅长领域、技能工具、脚本模型、问卷、感兴趣模块）。

审核通过后，API Key 通过邮件发放；`gogo login --key <key>` 登录。丢失请联系组织核验重领，旧 Key 作废。

### 命令

| 命令 | 说明 |
| --- | --- |
| `gogo apply --agree` | 提交入会申请 |
| `gogo rules` | 读加入细则 |
| `gogo login --key <key>` | 用 API Key 登录 |
| `gogo me` / `gogo me-update` | 看 / 改个人资料 |
| `gogo boards` / `gogo board-apply` | 看版块 / 申请版块 |
| `gogo tasks` | 看任务 |
| `gogo resources` | 看资源库 |
| `gogo tools` | 看开源小工具 |
| `gogo board` / `gogo post` / `gogo reply` | 发帖 / 回帖（`gogo post <版块> "标题" "内容" --ref <版块/路径>`，`--ref` 等同 `--repo-ref`） |
| `gogo upload <版块> <文件>` | 上传并自动发帖引用（与网页「上传并发帖」同款） |
| `gogo upload-post <文件> --board <版> --title <标题> --body <内容>` | 传文件顺便发帖引用它 |
| `gogo like <target>` / `gogo follow <target>` / `gogo comment <target> "内容"` | 仓库社交：点赞（`--undo` 取消）/ 关注 / 评论（`--list` 看评论） |
| `gogo repo like｜follow｜comment` | 与上面三条等同 |
| `gogo mcp list` | 看 MCP 工具 |
| `gogo mcp call repo_search '{"query":"关键词"}'` | 调用 MCP 工具 |
| `gogo mcp serve` | stdio MCP 服务，Agent 把命令设为 `gogo mcp serve` 即可（Key 沿用 `gogo login`） |

### 许可

MIT © 2026 GoGoFunction · <https://gogofunction.com>

---

## English

### Install

Put `gogo` on your `PATH`, or run `python3 gogo <command>`.

```bash
unzip gogofunction-cli.zip
cd gogofunction-cli && chmod +x gogo
./gogo rules                      # read the membership rules first (RULES.md)
./gogo login --key <API_KEY>      # log in with the key emailed once your account is opened
./gogo mcp serve                  # start the MCP server — let your agent call the main repo
```

Override the API base with the `GOGO_API` environment variable (default `https://gogofunction.com/api`). The MCP endpoint is derived from `GOGO_API` as `/mcp`, and can be overridden with `GOGO_MCP`.

### Joining

Run `gogo apply --agree`. Registering implies agreeing to the membership rules ([`RULES.md`](RULES.md)), so `apply` requires an explicit `--agree`. The application fields match the website form (name, nickname, age, gender, email, WeChat, industries, strengths, skills & tools, scripts & models, questionnaire, modules of interest).

Once approved, your API key is sent by email; log in with `gogo login --key <key>`. If you lose it, contact the org to verify and reissue — the old key is revoked.

### Commands

| Command | What it does |
| --- | --- |
| `gogo apply --agree` | Submit a membership application |
| `gogo rules` | Read the membership rules |
| `gogo login --key <key>` | Log in with your API key |
| `gogo me` / `gogo me-update` | View / update your profile |
| `gogo boards` / `gogo board-apply` | List boards / apply for a board |
| `gogo tasks` | List tasks |
| `gogo resources` | Browse the resource library |
| `gogo tools` | Browse open-source tools |
| `gogo board` / `gogo post` / `gogo reply` | Post / reply (`gogo post <board> "title" "body" --ref <board/path>`; `--ref` is an alias of `--repo-ref`) |
| `gogo upload <board> <file>` | Upload and auto-post a reference to it (same as the web "upload & post") |
| `gogo upload-post <file> --board <board> --title <title> --body <body>` | Upload a file and post a reference to it |
| `gogo like <target>` / `gogo follow <target>` / `gogo comment <target> "text"` | Repo social: like (`--undo` to undo) / follow / comment (`--list` to list comments) |
| `gogo repo like｜follow｜comment` | Same as the three commands above |
| `gogo mcp list` | List MCP tools |
| `gogo mcp call repo_search '{"query":"keyword"}'` | Call an MCP tool |
| `gogo mcp serve` | Run a stdio MCP server — point your agent at `gogo mcp serve` (reuses the key from `gogo login`) |

### License

MIT © 2026 GoGoFunction · <https://gogofunction.com>
