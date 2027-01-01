# Panda 开发指南

## 工作区

- `panda-admin/` 和 `panda-boot/` 是独立的 Git 子模块。构建和检查分别在各子模块目录执行。改动前检查对应仓库的状态和差异，保留已有改动。
- `panda-example/` 供参考。Panda 的模块、接口、端口和命令以当前子模块的源码及配置为准。

## 管理端

管理端使用 Vue 3、TypeScript 和 pnpm Workspace。Node.js 和 pnpm 版本以 [package.json](panda-admin/package.json) 的 `engines` 为准，当前要求 Node.js `>=24.0.0 <25` 和 pnpm `>=12.3.4 <13`。

| 路径 | 职责 |
| --- | --- |
| [apps/admin/](panda-admin/apps/admin/) | 宿主应用。入口在 `src/main.ts`，页面在 `src/views/`。宿主 CRUD 可参考 `src/views/(workspace)/system/position/`。 |
| [packages/framework/](panda-admin/packages/framework/) | 共享业务组件、路由、认证、请求客户端和系统 API。请求入口为 `src/service/request.ts`，系统 API 在 `src/service/api/system/`。 |
| [packages/ui/](panda-admin/packages/ui/) | 共享 UI 基础组件。 |
| [plugins/](panda-admin/plugins/) | 独立业务插件。插件页面和业务接口就近维护。 |

列表和表单优先复用现有 shadcn-vue 组件、TanStack Table 及共享组合式函数。界面文案同步维护中英文。页面、表格、权限引用及生成文件的细则见 [前端 AGENTS.md](panda-admin/AGENTS.md)。

在 `panda-admin/` 运行以下命令。

| 操作 | 命令 |
| --- | --- |
| 安装依赖 | `pnpm install --frozen-lockfile` |
| 启动开发服务 | `pnpm dev`（宿主默认端口 `3200`） |
| 类型检查 | `pnpm typecheck` |
| 代码检查 | `pnpm lint` |
| 构建 | `pnpm build`（含类型检查，宿主产物位于 `dist/`） |

## 后端

后端使用 Maven、JDK 27 toolchain、Spring Boot 和 MyBatis-Flex。启动、应用配置、测试和 Flyway 迁移集中在 [panda-bootstrap](panda-boot/panda-bootstrap/)。通用类型与工具归 `panda-common`，框架集成归 `panda-infrastructure`，系统、日志、文件和任务代码归 [panda-modules](panda-boot/panda-modules/) 下的对应领域。模块职责和依赖方向见 [ARCHITECTURE.md](panda-boot/ARCHITECTURE.md)。

- Controller 按 `StpSystem` 登录体系校验权限和请求 DTO。Service 承担业务规则、事务和查询。普通 CRUD 使用 MyBatis-Flex，复杂 SQL 放在与 Mapper 接口同包同名的 XML，并保持参数绑定一致。
- 跨域调用通过 API 模块的契约，例如 `LogAnalyticsApi`。业务错误沿用 `GlobalExceptionHandler` 和 `CommonResult`。HTTP 401 表示认证失败，HTTP 403 表示权限不足。
- 数据库变更新增版本更高的 [Flyway 迁移](panda-boot/panda-bootstrap/src/main/resources/db/migration/)，保留已应用脚本。菜单和权限变更一并核对后端注解、Flyway 种子和前端引用。

在 `panda-boot/` 运行以下命令。

| 操作 | 命令 |
| --- | --- |
| 打包并运行测试 | `mvn -pl panda-bootstrap -am clean package` |
| 启动 | `java -jar panda-bootstrap/target/panda-bootstrap-0.0.1-SNAPSHOT.jar`（默认端口 `8888`） |
| 定向验证模块依赖、接口路由和 Mapper | `mvn -pl panda-bootstrap -am "-Dtest=ModuleDependencyTest,SystemControllerRouteTest,MapperXmlContractTest" "-Dsurefire.failIfNoSpecifiedTests=false" test` |

默认使用 `local` profile。启动前为 MySQL 和 Redis 准备本地配置和专用开发实例。应用启动会执行 Flyway，开发库须先具备与当前迁移兼容的基础 schema。

## 前后端联调

- Vite 根据 `VITE_APP_BASE_API`（通常为 `/api`）匹配并去掉前缀，再转发到 `VITE_APP_BASE_URL`。联调 Panda 后端时确认目标为 `http://127.0.0.1:8888`，本机覆盖写在 `panda-admin/apps/admin/.env.development.local`。生产部署按实际部署路径配置转发。
- 对接每个接口时，核对前端 API 方法、Spring MVC 路由、权限码、请求 DTO 与响应 VO。例如当前用户列表前端调用 `POST /sys/user/page`，Panda 后端提供 `POST /system/users/page`。前端共享分页类型使用 `data` 保存列表。Panda 分页请求使用 `pageNo` 和 `pageSize`，响应使用 `{ records, total }`。对接时在对应 API 边界处理路径和数据结构差异。
- 普通 JSON 由共享请求客户端在 `CommonResult.code === 0` 时解包 `data`，下载走 Blob 接口。认证失败后的刷新和重放沿用共享客户端。界面权限用于控制操作显示，访问授权由后端校验。

## 验证

- 前端按影响范围执行类型检查、代码检查和构建，界面交互按 [前端 AGENTS.md](panda-admin/AGENTS.md) 的约定验证实际页面。
- 后端优先执行涉及的行为或契约测试，并检查 `panda-bootstrap/target/surefire-reports/` 确认所选测试执行。Mapper XML 契约测试可离线运行。需要外部服务的集成测试使用专用实例，Redis 集成测试通过 `-Dpanda.redis.integration.enabled=true` 显式启用。
