# 脚本说明

本文介绍根目录 `package.json` 中的脚本及其用途。项目使用 pnpm workspace 和本地安装的 Vite+ CLI；命令示例统一使用 `pnpm exec vp`，无需全局安装 `vp`。

## 日常开发

| 命令                                 | 作用                                                              |
| ------------------------------------ | ----------------------------------------------------------------- |
| `pnpm exec vp run dev:app`           | 先运行 `ready` 门禁；全部检查通过后启动 React app 的开发服务器。  |
| `pnpm exec vp run build:app`         | 先运行 `ready` 门禁；通过后生成 production 构建产物。             |
| `pnpm exec vp run build:app:dev`     | 先运行 `ready` 门禁；通过后以 development 模式构建。              |
| `pnpm exec vp run build:app:staging` | 先运行 `ready` 门禁；通过后以 staging 模式构建。                  |
| `pnpm exec vp run preview:app`       | 启动 app preview 服务器，预览已构建产物；不隐式构建或运行 ready。 |

这些入口通过根目录 `--filter "./apps/website/admin"` 只作用于当前 React app。`--fail-if-no-match` 会在找不到匹配 app 时让命令失败，避免任务被静默跳过。

## 分层门禁

| 命令                              | 作用                                                                                                                                          |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `pnpm exec vp run check:business` | 通过 workspace filter 执行 `apps/**` 各 app 的 `check`，当前检查 app 源码、入口 HTML、Vite/TS 配置和 package manifest 的格式与 lint；不构建。 |
| `pnpm exec vp run check:infra`    | 严格 peer 安装、lint schema、根/tooling/共享包格式与 lint、共享包检查入口、solution references、根与 tooling 类型检查及 tooling 测试。        |
| `pnpm exec vp run ready`          | 顺序聚合 `check:business` 和 `check:infra`，不实现额外检查、不构建产物。                                                                      |

`ready` 是串联业务门禁和基建门禁的工作流入口，不负责实现具体检查，也不生成构建产物。`build:app*` 和 `dev:app` 先运行 `ready`，再执行各自的构建或开发动作；`preview:app` 只预览已有构建产物，不自动构建。

## 单项检查

| 命令                              | 作用                                                                         |
| --------------------------------- | ---------------------------------------------------------------------------- |
| `pnpm exec vp run fmt`            | 按 Oxfmt 配置格式化工作区文件并写回。                                        |
| `pnpm exec vp run check:business` | 只运行 `apps/**` 的 app 检查。                                               |
| `pnpm exec vp run check:infra`    | 只运行全局工程化基建检查。                                                   |
| `pnpm exec vp run lint:config`    | 校验 lint/formatter 配置中的规则名、级别和选项。                             |
| `pnpm exec vp run check:packages` | 校验 `packages/*` 的结构和检查入口，然后执行各包的 `check`。                 |
| `pnpm exec vp run check:tooling`  | 执行 TypeScript solution 检查和 tooling 测试。                               |
| `pnpm exec vp run typecheck`      | 先校验 tsconfig project references，再运行 `tsc -b tsconfig.solution.json`。 |
| `pnpm exec vp test --run tooling` | 单独运行 tooling 下的测试。                                                  |

### 类型检查关系

`check:tooling` 会先运行 `typecheck`，再运行 tooling 测试；`check:infra` 通过它覆盖类型检查和 tooling 测试。`check:business` 单独检查 apps 的格式、lint 和 TS 类型；根 solution 的全量类型检查仍属于 `check:infra`，所以 `ready` 会对 app TypeScript 项目进行一次额外的全量检查。

根 `tsconfig.solution.json` 汇总 app、根配置与 tooling 的 TypeScript 工程。新增 TypeScript 工程时，应按项目约定登记到 solution references。

## 根脚本与 tooling/scripts 的对应关系

根 `package.json` 负责定义命令编排，`tooling/scripts` 负责实现不能仅靠 `vp` 配置完成的工程约束。可以先记住这条关系：

```text
ready
├─ check:business
└─ check:infra
   ├─ deps:check:peers                 → pnpm install 严格依赖校验
   ├─ lint:config                      → validate-lint-config.mjs
   ├─ vp check tooling ...             → 根级格式与 lint
   ├─ check:packages                   → check-packages.mjs
   └─ check:tooling
      ├─ typecheck                     → validate-tsconfig-solution.mjs + tsc
      └─ vp test --run tooling         → tooling 下的测试
```

| 根脚本             | 实际调用的文件/命令                                                                | 这个脚本解决什么问题                                                                    |
| ------------------ | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `ready`            | `check:business` + `check:infra`                                                   | 全量门禁聚合器；不实现具体检查。                                                        |
| `check:business`   | `vp run --filter "./apps/**" --fail-if-no-match check`                             | 将业务检查委托给每个 app 自己的 `check` 脚本；不调用 `tooling/scripts`。                |
| `check:infra`      | `deps:check:peers`、`lint:config`、`vp check`、`check:packages`、`check:tooling`   | 全局工程化门禁的总编排器。                                                              |
| `deps:check:peers` | `pnpm install --frozen-lockfile --strict-peer-dependencies`                        | 验证 lockfile、依赖解析和 peer dependency；不修改依赖。                                 |
| `lint:config`      | `tooling/scripts/validate-lint-config.mjs`                                         | 读取当前 Vite+ 内置 Oxlint/Oxfmt schema，防止规则名或配置项升级后被静默忽略。           |
| `check:packages`   | `tooling/scripts/check-packages.mjs`，随后 filter 执行 `packages/*` 的 `check`     | 校验共享包的 `runtime`、`src`、`exports` 和真实静态检查入口；当前没有共享包时正常跳过。 |
| `check:tooling`    | `typecheck` + `vp test --run tooling`                                              | 检查全 workspace TypeScript 引用和类型，并运行 build/lint 校验器测试。                  |
| `typecheck`        | `tooling/scripts/validate-tsconfig-solution.mjs` + `tsc -b tsconfig.solution.json` | 先确认所有 tsconfig 都接入 solution，再执行 TypeScript project references。             |
| `fmt`              | `vp fmt`                                                                           | 调用根 [vite.config.ts](vite.config.ts) 中的 Oxfmt 配置，格式化工作区文件。             |

### `tooling/scripts` 文件职责

| 文件                                                                             | 被谁调用                                                              | 负责的边界                                                                                                                        |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [validate-lint-config.mjs](tooling/scripts/validate-lint-config.mjs)             | 根 `lint:config`                                                      | 验证根 `vite.config.ts` 的 fmt/lint 配置与当前安装的 Oxlint/Oxfmt schema 一致；它不执行 lint。                                    |
| [check-packages.mjs](tooling/scripts/check-packages.mjs)                         | 根 `check:packages`                                                   | 扫描 `packages/*`，检查共享包元数据和检查入口；它不检查 `apps/**`，也不构建共享包。                                               |
| [validate-tsconfig-solution.mjs](tooling/scripts/validate-tsconfig-solution.mjs) | 根 `typecheck`，间接由 `check:tooling` / `check:infra` / `ready` 调用 | 发现仓库中的 tsconfig，确认它们都位于 `tsconfig.solution.json` 的引用闭包内；它不做类型检查，类型检查由随后执行的 `tsc -b` 完成。 |
| [schema-validator.test.mjs](tooling/scripts/schema-validator.test.mjs)           | `vp test --run tooling`                                               | 测试 `validate-lint-config.mjs` 中的 schema 校验函数；它不是独立的根脚本。                                                        |

因此，修改工程化配置时通常按以下路径判断：

- 改 lint/fmt 规则或文件范围：看 [vite.config.ts](vite.config.ts) 和 [tooling/lint/](tooling/lint/)，然后运行 `lint:config` 与 `check:infra`。
- 新增或移动 TypeScript 工程：更新对应 `tsconfig.json` / `tsconfig.solution.json`，然后运行 `typecheck`；不要只运行 app 的 `check`。
- 新增共享包：先满足 `check-packages.mjs` 的 `runtime`、`src`、`exports` 和 `check` 约束，再运行 `check:packages`。
- 修改门禁顺序或增加命令：先改根 `package.json`，再同步本文件；`tooling/scripts` 只有在需要实现新的可执行校验时才增加脚本。

## 依赖管理

| 命令                                         | 作用                                                                                                             |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `pnpm exec vp run deps:check`                | 查看 workspace 中可更新的依赖，不主动执行升级。                                                                  |
| `pnpm exec vp run deps:check:peers`          | 通过 `pnpm install --frozen-lockfile --strict-peer-dependencies` 检查 lockfile 一致性和 peer dependency 兼容性。 |
| `pnpm exec vp run deps:add -- <package>`     | 为 React app 添加运行时依赖，并使用默认 catalog 管理版本。                                                       |
| `pnpm exec vp run deps:add:dev -- <package>` | 为 React app 添加开发依赖，并使用默认 catalog 管理版本。                                                         |
| `pnpm exec vp run deps:up`                   | 更新 workspace 依赖，遵循当前版本范围。                                                                          |
| `pnpm exec vp run deps:up:major`             | 交互式检查并允许升级到最新版本，可能包含 major 版本变更。                                                        |

添加依赖示例：

```bash
pnpm exec vp run deps:add -- axios
pnpm exec vp run deps:add:dev -- some-tool
```

添加依赖后，请检查 `package.json`、`pnpm-workspace.yaml` 和 `pnpm-lock.yaml` 的变更，并运行 `ready`。依赖版本由 workspace catalog 集中管理，通常不要手动在 app 的 `package.json` 中填写具体版本号。

## `vp` 命令说明

- `vp check`、`vp test` 是 Vite+ 内置命令。
- `vp run <name>` 用来执行根 `package.json` 中的脚本或 workspace 任务。
- `--filter` 用来限定要运行的 workspace 项目。

例如，`vp check` 直接调用 Vite+ 检查功能；`vp run check:tooling` 则运行本项目定义的 `check:tooling` 脚本。
