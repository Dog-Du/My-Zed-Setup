# My Zed Setup

个人 Zed 配置，使用 VS Code 基础键位并启用 Vim 模式。

## 面板焦点切换

- `Ctrl+h` 向左、`Ctrl+l` 向右，在相邻区域之间移动焦点。打开相关面板时，从左到右依次是会话侧栏、文件树或 Git 面板、代码区和 Agent 面板。
- 在代码区的 Vim Normal 模式和终端中，`Ctrl+k` 向上、`Ctrl+j` 向下切换焦点。

键位定义见 [keymap.json](keymap.json)。

## 本机设置与 SSH 连接

- 仓库通过 [settings.example.json](settings.example.json) 共享通用设置。首次配置时，可以把模板复制为 `~/.config/zed/settings.json`。已有本机设置时，可以按需合并模板中的选项。
- Zed 会把 SSH 连接和远程项目写入本机的 `settings.json`。该文件已加入 [.gitignore](.gitignore)，共享模板省略了 `ssh_connections`。
