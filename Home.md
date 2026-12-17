# XYL · Minecraft 启动器与自研 Yggdrasil 服务端

XYL 是一个**自包含的 Minecraft 外置登录方案**：一个 C++/CEF 启动器，加一个自己实现的
Yggdrasil / authlib-injector 服务端，附带一个 37 个功能的内置 Web 管理面板。

不需要 Mojang 账号，不需要第三方登录服务——账号体系、皮肤、元数据代理、管理面板全部在你自己的机器上。

---

## 文档导航

- **[Getting Started](Getting-Started)** —— 构建、运行、目录布局、Win7 注意事项
- **[Client](Client)** —— 启动器架构、模块拆分、`/xyl/*` 命令、UI 五区
- **[Server](Server)** —— 服务端结构、`server.json` 全部配置项
- **[Panel Features](Panel-Features)** —— 面板功能索引（按用途分组）
- **[API](API)** —— 对外协议：`/api/v1/*` 与 Yggdrasil `/api/yggdrasil/*`
- **[Security & Deployment](Security-and-Deployment)** —— 密码哈希、TLS、反向代理、自检清单
- **[Troubleshooting](Troubleshooting)** —— 常见故障与坑（含 Win7 特有）
- **[Development](Development)** —— 如何新增一个面板功能、测试怎么写

完整首页内容正在迁入。