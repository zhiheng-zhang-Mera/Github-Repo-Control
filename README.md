# Github Repo Control · 本机 Runner 管理器设计

GRC-MANAGER-V1.1 描述一款面向 Windows 的桌面工具，供用户在一个 GitHub.com 账户下管理当前主机参与的仓库级自托管 Runner。仓库目前提供设计与施工规范，状态为 READY_FOR_IMPLEMENTATION。

## 设计中的操作流程

登录后刷新授权仓库，选择目标仓库并检查本机 Runner，勾选兼容角色后预览变更。用户确认后才执行注册或更新，并回读 GitHub 与本机状态，留存脱敏审计记录。角色配置不授予仓库写权限。

## 从哪里开始

产品读者从角色模型了解主机如何分工，开发者从架构、共享契约和验收清单核对实现范围。

- [设计总览](https://github.com/zhiheng-zhang-Mera/Github-Repo-Control/blob/main/design/README.md)
- [角色与冲突规则](https://github.com/zhiheng-zhang-Mera/Github-Repo-Control/blob/main/design/role-model.md)
- [核心与界面契约](https://github.com/zhiheng-zhang-Mera/Github-Repo-Control/blob/main/design/shared-contracts.md)
- [验收清单](https://github.com/zhiheng-zhang-Mera/Github-Repo-Control/blob/main/design/acceptance.md)

- [详细目录与参考资料（固定版本）](https://github.com/zhiheng-zhang-Mera/Github-Repo-Control/blob/0f4c44caa292e8ac099c2079156d3eac33a3874b/README.md)

[项目主页](https://github.com/zhiheng-zhang-Mera/Github-Repo-Control)
