# Copilot 使用说明（针对本代码库）

目的：帮助 AI 编码代理快速理解本仓库的架构、常见约定、关键运行/调试命令，以及修改后需要注意的兼容点。

**总体架构**
- **前端（小程序）**：目录 [mp-weixin](mp-weixin) 下为微信/uni-app 小程序代码，页面在 `pages/`，复用组件在 `components/`，公共逻辑在 `common/`。
- **后端（Spring Boot）**：目录 [springbootf9r3145h](springbootf9r3145h) 是 Java 后端，源代码在 `src/main/java/com/`，控制器在 `src/main/java/com/controller/`。
- **数据库**：初始化 SQL 在 [springbootf9r3145h/db/springbootf9r3145h.sql](springbootf9r3145h/db/springbootf9r3145h.sql)。

**关键约定 / 模式（必须保留）**
- 后端控制器通常带类级别的 `@RequestMapping("xxx")`，例如 [UsersController](springbootf9r3145h/src/main/java/com/controller/UsersController.java) 使用 `@RequestMapping("users")`，因此路由拼接规则为 `/context-path/users/...`。
- 后端常用返回封装类型为 `R`（见 `com.utils.R`），前端判定成功的字段为 `code`，请求封装期望 `code == 0` 为成功，`401` 会触发清理 token 并跳转登录 —— 修改后端响应格式时要保持兼容。
- 后端广泛使用 MyBatis-Plus（`EntityWrapper`、`PageUtils` 等）和 `TokenService`，请勿随意移除这些依赖。

**前端与后端交互要点**
- 前端请求通过统一封装进行（见 [mp-weixin/common/vendor.js](mp-weixin/common/vendor.js)）：请求器读取 `baseUrl` 配置并在每次请求中把 `Token` 从本地存储 `appToken` 注入 header，返回后统一检查 `data.code`。
- API 基址示例配置位于 [mp-weixin/common/vendor.js](mp-weixin/common/vendor.js)（模块 a417），当前默认为 `http://localhost:8080/springbootf9r3145h/`，前端使用 `this.$base.url` 或者 `baseUrl` 来拼接静态资源/接口地址。
- 常见调用样例：前端会用 `this.$api.session(...)` / `t.default.request({url: base + '/login', ...})` 等封装函数；静态图片模板通常写成 `baseUrl + path`（见 `pages/*/*.wxml`）。

**运行与调试（实践步骤）**
- 启动后端（Windows）：
  - 打开终端，进入 `springbootf9r3145h`，运行：
    - `mvnw.cmd spring-boot:run`
  - 或在类 Unix 系统：`./mvnw spring-boot:run`
- 后端测试：`mvnw.cmd test`（在 `springbootf9r3145h` 目录）。
- 运行前端：这是一个微信/uni-app 小程序工程，常用方法是直接在微信开发者工具中打开 `mp-weixin` 目录进行预览/调试。

**开发者约定（修改须知）**
- 保持后端 `R` 返回结构与状态码规则（前端根据 `code` 字段判断）；如必须变更，请同时更新前端 `vendor.js` 的响应处理逻辑（模块 `c1fb`）。
- 前端请求封装会自动添加 `Token`（读取 `appToken` 存储），任何涉及认证的改动需保证此行为或更新前端存储键名。
- 静态资源 URL 使用 `this.$base.url`/`baseUrl` 约定，改路径请同步更改模板与 `vendor.js` 配置（模块 a417）。

**常见位置（便于快速查阅）**
- 前端请求封装与 baseUrl：[mp-weixin/common/vendor.js](mp-weixin/common/vendor.js)
- 示例前端页面：任意 `mp-weixin/pages/*/*.js` 和 `mp-weixin/pages/*/*.wxml`（例如 `pages/xuesheng`）
- 后端控制器：[springbootf9r3145h/src/main/java/com/controller/](springbootf9r3145h/src/main/java/com/controller/)
- 后端入口与依赖：查看 [springbootf9r3145h/pom.xml](springbootf9r3145h/pom.xml)
- DB 初始化：[springbootf9r3145h/db/springbootf9r3145h.sql](springbootf9r3145h/db/springbootf9r3145h.sql)

如果以上内容有不清楚或需补充的地方，请指出要深入的模块或工作流（例如：更详细的 API 列表、某个 controller 的行为说明、或前端构建脚本），我会据此迭代本文件。
