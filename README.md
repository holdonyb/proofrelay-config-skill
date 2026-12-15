# ProofRelay 用户接入技能

帮助用户把自己的 [ProofRelay](https://proofrelay.world) 账号接入研究工具：注册或登录、加入伙伴的项目、连接本人 ChatGPT 的 MCP/OAuth，并验证研究接力。

本仓库开源的是用户接入技能。网站的部署、研究数据和用户凭据不包含在本仓库中。

[下载技能包](https://github.com/holdonyb/proofrelay-config-skill/releases/latest/download/proofrelay-config-skill.zip) · [校验清单](https://github.com/holdonyb/proofrelay-config-skill/releases/latest/download/proofrelay-config-skill.manifest.json) · [站内使用指南](https://proofrelay.world/guide.html#config-skill)

## 安装

下载仓库或 Release 中的技能包，把完整 `proofrelay-config` 文件夹放入支持技能的助手的技能目录，保留 `agents/` 和 `references/`。

Codex 默认目录为 `~/.codex/skills/`；设置了 `CODEX_HOME` 时使用 `$CODEX_HOME/skills/`。其他客户端按其技能安装说明处理。

如果助手支持从 GitHub 安装技能，也可直接给它这个目录：

https://github.com/holdonyb/proofrelay-config-skill/tree/main/proofrelay-config

## 使用

安装后向助手说：

> 使用 $proofrelay-config 帮我接入 ProofRelay。我已有账号，要连接自己的 Edge ChatGPT 并参加伙伴的项目。

或者：

> 使用 $proofrelay-config 帮我注册 ProofRelay，并连接我自己的 ChatGPT，验证读取和保存检查点。

已有账号和连接会优先复用。没有浏览器控制工具的助手会提供用户自己操作所需的页面指引，不会把指引当作真实接入已完成。

## 能帮助配置什么

- 本站账号注册、登录与恢复码保存。
- 按完整用户名加入指定私有项目。
- 本人 ChatGPT 的私有 MCP/OAuth 连接，按用途配置读取或接力读写权限。
- 首次真实任务读取、原件与检查点保存、认领释放。
- 两位成员按准确版本和父检查点继续工作，再由第一位成员读回。

网站：[proofrelay.world](https://proofrelay.world)  
MCP服务地址：`https://proofrelay.world/mcp`

安装技能不会自动授予项目权限或创建 ChatGPT 连接，用户仍需本人账号授权。接力验收只验证软件流程，研究成果的接受遵循平台审查与合并流程。

## 内容

- [SKILL.md](proofrelay-config/SKILL.md)：使用入口与必要约束。
- [ChatGPT连接](proofrelay-config/references/chatgpt-connection.md)：私有插件、OAuth、过期重连与首次使用。
- [接力验收](proofrelay-config/references/relay-check.md)：准确版本、原件、父链、幂等键与双账号读回。
- `proofrelay-config/agents/openai.yaml`：技能界面名称与调用提示。

首次验证默认只读，查看已有分派不需要重新领取。预算任务的领取和交付需要 `proofrelay:swarm` 权限，保存研究原件还需要 `proofrelay:write`。请在[执行工具](https://proofrelay.world/?page=connections)检查本人授权。

## 其他独立技能

从一个目标开始可用[通用研究](https://github.com/holdonyb/proofrelay-skill)。有分派的研究或审核任务可用[自动接力](https://github.com/holdonyb/proofrelay-swarm-skill)。

## License

[MIT](LICENSE).
