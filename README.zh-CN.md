# AckPulse

[English](README.md)

AckPulse 将 Mac 上 Claude Code、Codex 和 OpenCode 的通知与权限审批发送到 iPhone 和 Apple Watch；agent 回复后，还能从 iPhone 或 Apple Watch 发送后续指令，并回答 Claude Code 和 OpenCode 的提问、Claude Code 的计划。

本仓库发布 Mac App 的版本。下载、帮助与推荐版本见官网 [ackpulse.cc](https://ackpulse.cc/zh-cn/)。

## 使用要求与下载

- macOS 14 或更高版本，支持 Apple 芯片和 Intel Mac。
- iOS 17 或更高版本；Apple Watch 可选，需要 watchOS 10 或更高版本。
- Mac 上已安装并至少运行过一次 Claude Code 或 Codex，或者有 OpenCode 2。不支持 OpenCode 1。
- Mac 与 iPhone 能相互访问的可信局域网。

从[官网](https://ackpulse.cc/zh-cn/)下载已签名并公证的 Mac App；[Releases](../../releases) 提供相同的 DMG 及其 SHA-256 校验值。iPhone App（含可选的 Apple Watch App）通过 App Store 分发，可用情况见官网。

Mac、iPhone 与 Apple Watch 上的 AckPulse 1.x 可以混用，新功能受较旧一端能力限制；发消息需要 iPhone 和 Mac 都是 1.1 或更高版本，回答提问和计划、端到端加密、粘贴配对信息需要两端都是 1.2 或更高版本。OpenCode 需要 Mac 是 1.3 或更高版本；iPhone 和 Apple Watch 还是 1.2 时也能配合它使用，只是名称显示为 `opencode`。Apple Watch 的“待回答”卡片需要 iPhone 和 Mac 都是 1.4 或更高版本，选项多于四个的提问需要 Mac 是 1.4 或更高版本。Mac 与 iPhone 的版本号不必相同，各自保持最新即可。0.1.x 测试版与 1.x 不兼容，请将所有设备更新到 1.x。

## 安装与连接

1. 打开 DMG，将 **AckPulse** 拖入“应用程序”，推出磁盘映像后从“应用程序”启动。不要直接在 DMG 内运行。
2. Mac 打开“设备 → 添加 iPhone”，点“生成配对码”。
3. iPhone 点“扫描二维码”，扫描 Mac 上显示的二维码。不方便扫码时，在 Mac 点“复制配对信息”，在 iPhone 点“粘贴配对信息”，粘贴后点“连接并配对”；粘贴需要两端都是 1.2 或更高版本。允许本地网络和通知权限；相机权限仅扫码时需要。
4. 在 Mac“项目”页添加工作文件夹，在“集成”页连接 Claude Code、Codex 或 OpenCode，保持“活跃会话与发送消息”开启，Claude Code 另外保持勾选“回答提问和确认计划”。Codex 还需按提示在 Codex 中审阅并信任 AckPulse Hook，再回到 AckPulse 检查状态。OpenCode 要先在 Mac 上启动 OpenCode 2，再打开“连接 OpenCode”；AckPulse 不在 OpenCode 里安装任何东西。
5. 在该文件夹中开始任务。当 agent 请求权限时，在 iPhone 或 Watch 选择“允许一次”或“拒绝”。允许可能让对应操作在 Mac 执行。
6. agent 回复后，在 iPhone 或 Watch 上打开这条回复，可以给它发一条消息，比如让它再跑一次测试。每条回复之后限时可发一条。
7. Claude Code 或 OpenCode 向你提问、Claude Code 提交计划时，在 iPhone 或 Watch 上回答：选择选项或在“其他”里自己写，点“批准计划”，或写下想改的地方后点“继续规划”。等你回答的提问和计划列在 iPhone 的“待处理”里，以及 Apple Watch 首页的“待回答”卡片里。

审批期间 Claude 的终端提示仍可回答，提问和计划也一样，先到的回答生效。Codex 会先等待远端回答，超时后交回其原有审批流程。Codex 的提问和计划需回到 Mac 上的 agent 作答。OpenCode 在 Mac 上的提示也照常可以回答，先到的回答生效。用 `--standalone` 启动或连接到其他服务器的 OpenCode 会话不会显示。

## 更新

1.1.1 及以后的版本每天检查一次新版本。发现新版本时，菜单栏面板和“概览”会出现提示；在“设置 → 版本与更新”点“安装更新”，App 下载、验证并安装后自动重新打开。也可以在那里或 AckPulse 菜单中选择“检查更新…”，或关掉“自动检查更新”。有等待中的审批时，App 等审批处理完再重启。

1.1.0 及更早的版本不能自己更新，需要手动安装一次 1.1.1 或更新的版本；App 内更新反复失败时也按这个步骤：先处理完等待中的审批，从菜单选择“退出 AckPulse”；关闭窗口不会退出服务。用新 DMG 中的 App 替换“应用程序”中的 AckPulse，推出映像后重新打开。两种方式都会保留配对、项目、偏好和历史。

更新后查看“集成”页的提示：Claude 点击“完成审批配置”；Codex 点击“完成 Codex 配置”，再在 Codex 中信任更新后的 Hook。如果 agent 仍指向另一份 AckPulse，Claude 使用“检查并修复…”，Codex 使用“修复 Codex 连接”。

从 1.3 升级到 1.4 不用重新设置。Apple Watch 首页的“待回答”卡片要 Mac 也升级到 1.4。

从 1.2 升级到 1.3 不用重新设置：Claude Code 和 Codex 照常工作，OpenCode 默认不连接，要用时打开“连接 OpenCode”。

Mac 从 1.2 之前的版本升级后，还要在“集成”页做两件事。原来开着 Claude Code“活跃会话与发送消息”的，把它关掉再打开，已经开着的 Claude Code 会话再运行 `/reload-plugins`，否则发不了消息。重新勾选“回答提问和确认计划”，否则收不到 Claude Code 提问和提交计划的提醒。iPhone 也升级到 1.2 或更高版本后，在 Mac 生成新的配对码，再到 iPhone 的“设置 → Mac”点“重新扫码以启用加密”，原有的配对才会加密。

如果提示版本不兼容，请按提示更新对应设备上的 AckPulse；重新配对或清空数据不能解决版本不兼容。

## 排障

- **无法连接：** 确认 Mac 上的 AckPulse 正在运行、iPhone 已允许本地网络，且两端在同一可信网络。访客 Wi-Fi、设备隔离、VPN 路由和防火墙都可能阻止连接。仍连不上时（比如 Mac 换过网络），在 Mac 生成新的配对码，再到 iPhone 的“设置 → Mac”重新配对。
- **端口被占用：** Mac 上的 AckPulse 提示端口已被其他应用占用时，退出那个应用（常见的是另一份 AckPulse），再重新打开 AckPulse。在这之前，AckPulse 收不到 agent 的事件，iPhone 也连不上。从 1.3 起，这种情况下 AckPulse 不再改用别的端口。
- **没有通知：** 允许通知并检查专注模式，再打开 iPhone App 重新连接；在 Mac“设备”页检查该 iPhone 的推送登记。
- **没有审批：** 检查项目与集成设置，确认 agent 确实正在请求权限；Codex 还需检查 Hook 信任状态及远程等待时间。OpenCode 只在它自己的规则要求时才请求权限，默认规则下几乎全部直接放行，所以很少或完全看不到审批是正常的。
- **发不了消息：** 消息只能发在会话最新一条回复上，每条回复之后限时一条。iPhone 与 Mac 都需要 1.1 或更高版本，并在“集成”页开启“活跃会话与发送消息”。Mac 版从 1.2 起，发给 Claude Code 的消息需要 Claude Code 2.1.302 或更高版本。提示“这个会话现在接收不了消息”时，先在这个会话里运行 `/reload-plugins`；Mac 是从更早的版本升级的，还要把“活跃会话与发送消息”关掉再打开一次。
- **回答不了提问或计划：** iPhone 与 Mac 都需要 1.2 或更高版本，并在“集成”页为 Claude Code 勾选“回答提问和确认计划”；Mac 从 1.2 之前的版本升级后要重新勾选。OpenCode 的提问需要 Mac 是 1.3 或更高版本，并在 OpenCode 下勾选“回答提问”；选项多于四个的提问要 Mac 是 1.4 或更高版本。有些提问只有提醒、没有选项，请回到 Mac 上回答。
- **更换 Mac：** 在 iPhone“设置 → Mac”更换或移除配对。“在本机忘记旧 Mac 并继续”只清除 iPhone 一侧；旧 Mac 可用时，请在其“设备”页移除该 iPhone。

iPhone 和 Mac 都是 1.2 或更高版本时，新建的配对端到端加密。更新前建立的配对重新扫码后才加密，任一端是旧版本时配对不加密，所以请只在可信网络配对和使用。加密不改变使用条件：详情、审批、消息和回答仍需要两端在同一局域网。通知受网络和系统投递影响；审批需要仍有效的请求及与配对 Mac 的连接，旧通知不能批准已结束请求。

## 支持与隐私

见 [AckPulse 支持](https://ackpulse.cc/zh-cn/support/)，或发邮件至 [hi@ackpulse.cc](mailto:hi@ackpulse.cc)。可复现的问题请在 [Issues](../../issues) 报告；Issues 公开可见，发布前请移除凭据和私密的项目、事件信息。

诊断保存在本地，只有主动复制并分享时才会离开设备，分享前请检查内容。为了检查更新，Mac App 每天向 `downloads.ackpulse.cc` 请求一次更新信息，你确认安装后才下载更新包；可以在设置里关掉自动检查。详见[隐私政策](https://ackpulse.cc/zh-cn/privacy/)（本仓库保留[副本](PRIVACY.zh-CN.md)）与[条款](https://ackpulse.cc/zh-cn/terms/)。
