---
name: whoami
description: 查看 fireflow-studio-jp 当前通过 OAuth 授权的账号，以及已授予的租户和项目权限。用户询问当前授权身份、授权范围或 MCP 是否已连接时使用。
---

# 查看 fireflow-studio-jp 当前授权

调用 `fireflow-studio-jp` MCP 服务器的 `whoami` 工具，传入空对象 `{}`。

成功时报告账号的 `displayName` 和 `accountId`。展示 `tenants` 和 `projects` 中每个已授权对象的名称、ID 和 `permissions`。项目有 `tenantId` 时一并展示所属租户 ID。名称为空时用该对象的 ID 标识。

租户权限使用 `tenant:read`、`tenant:write`，项目权限使用 `project:read`、`project:write`。读写 scope 独立，以每个对象返回的 `permissions` 为准。这些值表示当前 OAuth 授权范围，FireFlow 执行业务操作时还会检查账号的当前权限。

工具要求登录时，请用户在 Codex 中为 `fireflow-studio-jp` 完成 OAuth 授权，确认后再重试。工具不可用或调用失败时，报告实际收到的错误。
