# Repository Guidelines

## Project Overview

Panda 是后台管理系统：`panda-admin/` 是 Vue 管理端，`panda-boot/` 是 Spring Boot 模块化后端，覆盖用户、权限、字典、日志、文件和任务管理。两端分别构建，无根级构建命令。`panda-example/` 仅供参考；不要把示例的模块名、端口、数据库或构建命令当成本项目约定，也不要默认修改它。

## Architecture & Data Flow

- 前端从 `panda-admin/src/main.ts` 进入 `bootstrap.ts`，安装 Pinia、i18n、适配器和路由。认证 store 保存会话状态；路由守卫根据后端菜单生成可访问路由，前端权限码只控制界面，不能代替服务端鉴权。
- 页面 → `src/api/` 类型化接口 → `src/api/request.ts` 拼接 `/api/system` → Vite 去掉 `/api` → Spring MVC `/system/**`。普通 JSON 请求只在 `CommonResult.code === 0` 时解包 `data`；文件下载使用 Blob 响应，不套普通成功数据的解包。共享客户端处理 HTTP 401 的并发刷新与重放，业务页面不要再实现一套。
- 后端由 `panda-bootstrap` 装配。Controller 使用 `StpSystem` 对应的权限检查，校验 DTO 后委托 Service；Service 负责业务规则、事务和查询，Mapper 通过 MyBatis-Flex 访问 MySQL。跨域通过窄契约（如 `LogAnalyticsApi`），不引用其他域的 Mapper 或实现类。
- 示例：`panda-admin/src/api/system/user.ts` 发出 `/users/page` 请求，`SystemUserController` 接收 `POST /system/users/page`；同步修改请求 DTO、响应 VO 和前端类型，分页保持 `pageNo`/`pageSize` 与 `{ records, total }` 契约。

## Key Directories

| 路径 | 从这里开始 |
| --- | --- |
| `panda-admin/src/views/system/`、`panda-admin/src/api/system/` | 管理页面与接口；`role/` 和 `user/` 可参考现有 CRUD。 |
| `panda-admin/src/store/`、`panda-admin/src/router/`、`panda-admin/src/lib/` | 会话与导航、共享表单/请求/UI、主题和皮肤。 |
| `panda-boot/panda-modules/` | `panda-system-core`、`panda-log-api`/`panda-log-core`、`panda-file`、`panda-job`；按职责归属修改。 |
| `panda-boot/panda-common/`、`panda-boot/panda-infrastructure/` | 公共类型与工具、共享 Web/安全/缓存等框架集成。 |
| `panda-boot/panda-bootstrap/` | 启动、应用配置、Flyway 迁移、测试与可执行 JAR。 |

## Development Commands

| 工作目录 | 操作 | 命令 |
| --- | --- | --- |
| `panda-admin/` | 安装、开发 | `pnpm install --frozen-lockfile`，然后 `pnpm dev`（默认 5999） |
| `panda-admin/` | 构建、检查 | `pnpm build`（输出 `dist/`）、`pnpm typecheck`、`pnpm lint` |
| `panda-admin/` | 单测、皮肤预览 | `pnpm test:unit`、`pnpm dev:skin-lab` |
| `panda-boot/` | 打包 | `mvn -pl panda-bootstrap -am clean package`（默认运行测试） |
| `panda-boot/` | 启动 | `java -jar panda-bootstrap/target/panda-bootstrap-0.0.1-SNAPSHOT.jar`（默认 8888） |

## Code Conventions & Common Patterns

- 前端优先沿用 TypeScript 与 Vue Composition API。页面组合共享表格与表单适配器；参考角色页面的 `index.vue`、`data.ts` 和 `modules/form.vue` 分工。保持 API 类型在 `src/api/`、权限码在 `src/views/system/shared/permission-codes.ts`，界面文案经 i18n。用 ESLint/Oxfmt 现有规则，避免全项目格式化无关文件。
- 后端使用 `com.panda` 根包，按领域组织，沿用构造器注入。普通 CRUD 用 MyBatis-Flex API；复杂或数据库特定 SQL 使用同包 Mapper XML，并维护参数绑定契约。业务错误沿用 `GlobalExceptionHandler` 和 `CommonResult`；保留 HTTP 401（认证）与 403（权限）的区别。
- Flyway 迁移位于 bootstrap 的 `src/main/resources/db/migration/`。添加更高版本的迁移，不改已应用的脚本。菜单/权限变更同时核对后端注解、迁移和前端权限码。

## Important Files

- `panda-admin/package.json`、`panda-admin/vite.config.ts`、`panda-admin/vitest.config.ts`：脚本、开发代理和测试配置；测试沿用 Vite 的别名配置。
- `panda-admin/src/api/request.ts`、`panda-admin/src/router/guard.ts`：请求契约与导航入口；主题与皮肤见 `panda-admin/README.md`。
- `panda-boot/pom.xml`、`panda-boot/panda-bootstrap/src/main/java/com/panda/PandaBootApplication.java`：Maven reactor 和后端入口。
- `panda-boot/panda-bootstrap/src/main/resources/application.yaml`、同目录 `application-local.yaml`：基础及本地配置。模块边界与依赖方向见 `panda-boot/ARCHITECTURE.md`。

## Runtime/Tooling Preferences

- 前端用 Node.js `26.14.0`（引擎 `^26.14.0`）和 pnpm `12.26.0`（manifest pin）；不用 npm 或 Bun 替代 lockfile 对应工具。默认开发模式不启用 mock：`/api` 去前缀转发到 `localhost:8888`，`/ws` 原样转发。生产部署需单独配置转发；旧 Docker helper 仍引用不适用的 workspace 路径，不作为当前构建入口。
- 后端用 Maven 与 JDK 27 toolchain，从 `panda-boot/` 启动。默认 `local` 使用 MySQL（`localhost:3306/panda`）及 Redis（`127.0.0.1:6379`）。启动会执行 Flyway；使用专用开发库，并先准备兼容的基础 schema，现有迁移不是空库完整安装脚本。

## Testing & QA

- 前端使用 Vitest + Happy DOM；优先运行改动涉及的 `*.test.ts`，例如 `pnpm test:unit src/api/system/user.test.ts`。浏览器交互变更另验证实际页面。
- 后端测试集中在 `panda-bootstrap`，使用 JUnit、Spring Boot Test 和 ArchUnit。定向示例：`mvn -pl panda-bootstrap -am "-Dtest=ModuleDependencyTest,SystemControllerRouteTest,MapperXmlContractTest" "-Dsurefire.failIfNoSpecifiedTests=false" test`。`-am` 构建依赖模块；用 Surefire 报告确认所选测试确实执行。Mapper XML 契约测试不连接 MySQL；需要外部服务的集成测试使用专用测试实例，Redis opt-in 测试需显式开启。
- 两端均未配置数字覆盖率门槛。优先验证改动涉及的行为和契约，不把构建成功视为功能验证。
