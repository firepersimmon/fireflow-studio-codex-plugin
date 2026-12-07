# FireFlowStudio for Codex

在 Codex 中连接 FireFlowStudio 工作台，通过对话处理项目、资产、剧本和图片视频生成任务。具体可用操作以连接后提供的工具和你授予的权限为准。

- 插件名 `fireflow-studio-jp`
- Marketplace 名 `firepersimmon`
- 安装标识 `fireflow-studio-jp@firepersimmon`
- 版本 `0.1.0`
- [官方网站](https://www.persfireai.com)

## 安装

在终端添加 Marketplace，再安装插件。

```bash
codex plugin marketplace add https://github.com/firepersimmon/fireflow-studio-codex-plugin.git --ref jp
codex plugin add fireflow-studio-jp@firepersimmon
```

安装后重新加载插件或新建 Codex 任务。

## 连接账号

1. 在 Codex 的 MCP 连接管理中找到 `fireflow-studio-jp`，发起登录。
2. 在打开的浏览器页面中登录你的 FireFlowStudio 账号。
3. 选择要授权的租户和项目，并勾选允许应用使用的权限。
4. 点击同意授权，完成后返回 Codex 即可继续使用。

每位使用者使用自己的账号授权。你可以拒绝授权，也可以只选择需要的权限。应用实际可执行的操作仍受你在租户和项目中的业务权限限制。

## 使用

连接后，可以在对话中说明你要处理的项目和目标，例如：

- 查看或更新当前的登录授权信息。
- 查看并自由编辑当前无限画布。

## 更新

```bash
codex plugin marketplace upgrade firepersimmon
codex plugin add fireflow-studio-jp@firepersimmon
```

更新后重新加载插件或新建 Codex 任务。如果 Codex 提示需要登录，按页面提示重新连接账号。
