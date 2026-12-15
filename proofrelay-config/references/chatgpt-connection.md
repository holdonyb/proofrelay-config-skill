# 在用户自己的 ChatGPT 中连接

使用本人授权的连接。浏览器控件和客户端支持情况以实际页面为准。先到[执行工具](https://proofrelay.world/?page=connections)核对设置。

## 先查已有连接

确认使用用户指定浏览器中的本人 ChatGPT 与本站账号。已有插件先查本站「执行工具」中的「ChatGPT MCP 手动接入（高级）」或账号授权：

- 只读需要 `proofrelay:read`。
- 参与统一研究需要 `proofrelay:read proofrelay:write proofrelay:swarm`。
- 明确需要创建项目、发布预算工作流时才加 `proofrelay:publish`；不为研究参与者默认申请。

权限齐备则复用，不因新向导存在而重连。已连接、能读取与能写入是不同验证层级。项目邀请和角色独立于OAuth，scope不会让普通研究成员获得审核或维护权限。

## 统一任务推荐：显式公共客户端

1. 在自己 ChatGPT 的私有 MCP 应用设置填写服务 `https://proofrelay.world/mcp`（用户指定其他实例时采用其地址），认证选 OAuth；复制该应用实际显示的完整 Redirect URL。
2. 在已登录的本站打开「执行工具」中的「ChatGPT MCP 手动接入（高级）」。填写本人客户端名称、粘贴完整回调、选择最小用途。核对接收网站是 `chatgpt.com`，并确认回调来自本人的应用，才点击创建公共客户端。不使用他人发送的回调。
3. 向导 POST 同源 `/oauth/register`，固定 `token_endpoint_auth_method=none`、`grant_types=[authorization_code,refresh_token]`、`response_types=[code]`，scope按所选用途。它不发行访问token，不返回或要求client secret。
4. 把返回 Client ID、Scopes 和 MCP URL 填回同一个 ChatGPT 应用。注册方式选 **User-Defined OAuth Client**，客户端认证选 **none**；Client secret 如有则留空。PKCE S256由ChatGPT处理，不让用户编造验证参数。
5. 从ChatGPT继续连接，核对本站授权页账号与用途，按已授权任务完成正常同意与回跳。不要直接构造带code/state的回调，不复制授权码、cookie或refresh token。

本站向导接受以下两种回调格式。`https://chatgpt.com/connector_platform_oauth_redirect` 或 `https://chatgpt.com/connector/oauth/{callback_id}`。这是格式说明，不能拿示例替代本人页面的准确地址。以本人应用管理页为准。无有效回调时停在此步并给出可执行说明。

注册成功信息仅保留在当前页面。完成填入前保留页面，不因网络结果不明连续注册多个客户端。注册客户端不是本人授权；最终必须从ChatGPT发起并在本站确认。

## DCR 与 invalid_scope

本站支持DCR，不支持CIMD。无显式scope的DCR默认read/write；旧grant和refresh不会自动增加swarm。已有客户端缺少 swarm 权限时可能收到 `Client was not registered with scope proofrelay:swarm`。

对旧无预算接力、只读等权限足够的已有DCR连接仍可复用。统一任务出现上述错误时，改用前述显式公共客户端，在本人应用配置新client后正常授权；无需改服务器默认范围、重置密码或撤销其他连接。不要重复同意旧client期待扩大注册范围。

## 授权与首次验证

本站授权页应是本人身份，并显示准确服务、回调与所需范围。发现身份错误先正常登录本人账号。授权请求有效10分钟；过期从同一应用重新发起，避免重复安装。同一故障重现一次后检查具体错误，不盲重试。

在 ChatGPT 中选择已连接的 ProofRelay 应用，可先发以下只读请求。

> 请用ProofRelay读取我指定的统一任务【work任务ID】和完整任务包，核对当前账号、工作/研究版本、材料与认领状态，先不写入。

可先 `get_project_coordination` 查看阶段、当前资格和阻碍，再 `list_work_tasks` / `get_work_bundle`，读取关联研究的 `get_task_bundle`。协调摘要不是完整研究原件，不据其提示绕过服务器权限或数学审查。无指定任务时只列本人可见任务，不使用示例或他人的历史ID。写入接力验收按 [relay-check.md](relay-check.md)，只在已授权的测试对象中进行。

ChatGPT没有自定义MCP入口时，不购买套餐、不创建替代账号；提供用户可执行的路径，或在本人选定会话离线阅读下载的任务材料。不得把未实测的替代客户端称为已接入。本地演示身份不支持OAuth，应在正式网站登录。
