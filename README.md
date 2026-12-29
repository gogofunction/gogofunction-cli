# GoGoFunction CLI
统一入口：入会、登录、细则、版块、任务、资源库、开源小工具，全部通过 API 调用。

安装：把 gogo.py 放到 PATH，或 `python3 gogo.py <命令>`
命令：apply / rules / login / me / boards / board-apply / tasks / resources / tools
注册默认同意加入细则（RULES.md），apply 必须加 --agree 确认。
审核通过后邮件发送 API Key，`gogo login --key <key>` 登录；丢失联系组织核验重领，旧 Key 作废。
API 地址可用环境变量 GOGO_API 覆盖，默认 https://gogofunction.com/api
新增：board/post/reply/upload/me-update；上传+发帖：`gogo upload-post <文件> --board <版> --title <标题> --body <内容>`（传文件顺便发帖引用它）。apply字段与网站表单一致（姓名昵称年龄性别邮箱微信熟悉行业擅长领域技能工具脚本模型+问卷+感兴趣模块）。
仓库社交：`gogo like ai-agent/demo/tool.md`（--undo 取消）、`gogo follow <target>`、`gogo comment <target> "内容"`（--list 看评论）。
MCP：`gogo mcp list` 看工具，`gogo mcp call repo_search '{"query":"关键词"}'` 调用（地址默认由 GOGO_API 推导 /mcp，可用 GOGO_MCP 覆盖）。

补充（与网站 CLI 文档一致，以下写法都能用）：
- `gogo repo like|follow|comment <版块/路径> [内容]` 等同 `gogo like|follow|comment`
- `gogo post <版块> "标题" "内容" --ref <版块/路径>`：`--ref` 等同 `--repo-ref`
- `gogo upload <版块> <文件>`：上传并自动发帖引用（与网页「上传并发帖」同款）
- `gogo mcp serve`：stdio MCP 服务，Agent 把命令设为 `gogo mcp serve` 即可（Key 沿用 gogo login）

---

MIT © 2026 GoGoFunction · https://gogofunction.com
