<p align="center">
  <img src="assets/miosen-banner.svg" alt="Mint-Blue-Lemon · Miosen · Build the foundation. Focus on your business." width="100%" />
</p>

<p align="center">
  <strong>把基础能力做好，让业务开发更专注。</strong><br />
  Java / Spring Boot / Vue · 企业应用基础框架 · 开源共建
</p>

<p align="center">
  <a href="https://github.com/Mint-Blue-Lemon/miosen">后端源码</a> ·
  <a href="https://github.com/Mint-Blue-Lemon/miosen-vue">前端源码</a> ·
  <a href="https://github.com/Mint-Blue-Lemon/miosen/blob/main/docs/docker-quickstart.md">快速体验</a> ·
  <a href="https://qm.qq.com/q/nWTZdotTgc">加入共建群</a>
</p>

## 正在打磨：Miosen

我是 **Mint-Blue-Lemon**，目前专注于 Miosen 的开发与维护。项目由 **广州森见未来数字科技有限公司** 发起，前后端源码按 **Apache-2.0** 协议开放。

Miosen 是可以独立使用的企业管理基础框架：组织权限、动态菜单、接口授权、文件和通知都在基础层处理，业务模块按需扩展。

| 项目 | 内容 | 从这里开始 |
| --- | --- | --- |
| **[miosen](https://github.com/Mint-Blue-Lemon/miosen)** | Java 21 · Spring Boot 4 · Spring Cloud · MyBatis-Plus | [安装指南](https://github.com/Mint-Blue-Lemon/miosen/blob/main/docs/local-start.md) |
| **[miosen-vue](https://github.com/Mint-Blue-Lemon/miosen-vue)** | Vue 3 · TypeScript · Vite · Element Plus | [前端说明](https://github.com/Mint-Blue-Lemon/miosen-vue#readme) |

### 我们在意的几个细节

- **权限形成闭环**：接口自动登记，菜单关联接口，角色分配页面与按钮，后端校验实际访问权限。[了解动态授权](https://github.com/Mint-Blue-Lemon/miosen/blob/main/docs/dynamic-menu-api.md)
- **同一套模块，两种部署方式**：一个 JVM 启动完整后台，也可以拆成网关与微服务；Nacos 按需接入。[部署选择](https://github.com/Mint-Blue-Lemon/miosen#readme)
- **版本演进保留授权关系**：同路径不同版本共用逻辑接口，独立记录运行定义、结构差异与修订历史。[接口版本治理](https://github.com/Mint-Blue-Lemon/miosen/blob/main/docs/api-versioning.md)
- **从空库开始**：Liquibase 初始化结构与必要种子，首次安装创建管理员；单组织和租户模式可配置切换。
- **界面和流程一起验证**：明暗主题、DIY 配色、响应式表单与表格，使用单元测试和真实浏览器检查交互。[视觉验收记录](https://github.com/Mint-Blue-Lemon/miosen-vue/blob/main/docs/visual-regression-2026-12-07.md)

### 界面一览

<table>
  <tr>
    <td width="50%"><a href="https://github.com/Mint-Blue-Lemon/miosen-vue"><img src="assets/workbench-light.png" alt="Miosen 浅色管理工作台" width="100%" /></a></td>
    <td width="50%"><a href="https://github.com/Mint-Blue-Lemon/miosen-vue"><img src="assets/users-dark.png" alt="Miosen 深色用户管理与表格" width="100%" /></a></td>
  </tr>
  <tr><td align="center">浅色工作台</td><td align="center">深色管理界面</td></tr>
</table>

截图使用独立验收环境的数据。安装、功能范围与可选外部服务的配置要求，以两个仓库的说明为准。

## 一起把它做好

欢迎参与后端、前端、测试、文档和交互设计。可以从一个可复现的问题、一处文档修正或一个具体使用场景开始。

**[查看贡献指南](https://github.com/Mint-Blue-Lemon/miosen/blob/main/CONTRIBUTING.md)** · **[提交问题](https://github.com/Mint-Blue-Lemon/miosen/issues)** · **[加入「miosen流程群」](https://qm.qq.com/q/nWTZdotTgc)**

<p align="center"><sub>Maintained by 广州森见未来数字科技有限公司 · Mint-Blue-Lemon</sub></p>
