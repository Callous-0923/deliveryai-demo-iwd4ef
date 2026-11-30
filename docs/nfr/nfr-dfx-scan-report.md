# NFR / DFX 问题扫描报告

| 项 | 值 |
| --- | --- |
| 产品 | 沸点火锅点单与门店履约概念演示（`hdl-order-demo`） |
| 仓库 | `Callous-0923/deliveryai-demo-iwd4ef` |
| 扫描分支 / 提交 | `feat/nfr-dfx-issue-auto-scan-and-suggestion-7imb` @ `48e6da4`（与 `main` 无差异） |
| 扫描日期 | 2026-11-30 |
| 扫描模式 | L0 影子评审（无 spec）+ 全仓基线（full baseline） |
| 绑定 Skill | `nfr`（`nfr-dispatch` A0 + A1–A8 评审模式） |
| 结论 | **有条件通过**：演示用途可继续；1 个发布门禁 blocker 建议在对外演示前修复 |

## 0. 结论摘要

- **扫描覆盖**：测试（单测 / 集成）、可观测、可靠性、性能、发布/回滚、安全 6 个维度已执行；AI Agent 质量经核验无触点，跳过并留痕。
- **问题统计**：blocker 1 · major 10 · minor 10（另有 2 条补充观察，不计入 NFR 闭集词表）。其中 F01（发布门禁）与 F06（契约测试未进门禁）同根因，按两个维度分别留痕、整改合并。
- **验证证据**：`npm ci`、`npm run build`、`npm run lint`、`npx playwright test` 全部通过（E2E 18/18，49.8s）；`npm audit` 根仓库 331 依赖、`server/` 109 依赖均为 0 漏洞（本次快照）。
- **最高优先级风险**：
  1. **发布门禁只构建**：push 到 `main` 即全量部署，CI 不跑 lint / E2E，UI 回归可直接上线（blocker）。
  2. **核心状态机无单测、E2E 关键路径缺口**：`orderReducer` 13 个 action 仅被 2 条主流程 E2E 间接覆盖；购物车增减/删除、加菜、售罄、服务呼叫/响应、退菜、老人模式、语言切换、预览模式均无自动化用例（major）。
  3. **无错误兜底与可观测**：无 ErrorBoundary / 顶层错误处理，任一渲染异常即白屏且无任何诊断信息（major）。
  4. **首屏资源与第三方依赖**：约 1.03 MB 未优化图片 + 341 KB 单 bundle，无懒加载/尺寸声明；`@import` Google Fonts 为阻塞式第三方请求（major）。
- **验收建议**：演示用途可继续；对外正式演示/交付前至少修复 blocker 与 Top 3 major，并补齐 CI 门禁与核心路径用例。

## 1. 扫描范围与 A0 裁定

### 1.1 输入与模式

- `artifacts/_manifest.json` 为空，**无 spec / 需求文档**，因此按 `nfr-dispatch` 的「无 spec 分支」执行 **L0 影子评审**：不读取 §8 档位声明，纯触点证据裁定。
- 工作分支与 `main` 指向同一提交（`48e6da4`），无增量 diff；本次以「空树 → HEAD」全量 diff 作为 change set，覆盖 51 个受版本控制文件（排除二进制图片与 lockfile），等价于基线全量扫描。
- `review-scope.py` 的 `full` / `explicit` 模式要求上游显式 packet，本次以全量 diff 走 `incremental-impact` 生成 packet；**实际覆盖为全仓代码文件，不是 diff-only**。该工具约束在报告中显式记录，避免把工具模式标签误读为评审范围。
- 仓库未提供组织级 `tiers.yaml`；档位取 `org-standards/tiers.example.yaml` 的默认值作为**参考档位**，并结合「概念演示 / 内部工具」定位校准严重度（见 §1.4）。

### 1.2 A0 执行计划

确定性 MVP（`nfr-dispatch-plan.py`）基于全量 packet 的输出与人工校准如下：

| 维度 | Skill | 启用 | 参考档位 | 证据分级 | 裁定依据 |
| --- | --- | --- | --- | --- | --- |
| 单测 | `nfr-unit-test` | ✅ | T1 | machine | 30 个代码文件变更；`any_code_change` 命中 |
| 集成/契约 | `nfr-integration-test` | ✅（人工校准） | I1 | declared | 对外契约是 hash 路由 / `?preview=menu` / `GET /ping`（见 `knowledge/context/apis/hdl-order-demo.md`），非 HTTP API 目录，机判规则未命中 → `skip-rule-missed`，按公开契约证据激活 |
| 可观测 | `nfr-observability` | ✅ | O2 | machine | 全量代码路径；静态 SPA 无服务端运行面，取最低档 O2 |
| 可靠性 | `nfr-reliability` | ✅ | R2 | machine | `package.json` / `server/package.json` 依赖变更命中；核心链路无外部调用，取 R2 |
| 性能 | `nfr-performance` | ✅（人工校准） | P2 | declared | 基线扫描显式要求静态热点审查；P2 仅静态审查，成本低 |
| 发布/回滚 | `nfr-release` | ✅（人工校准） | G2 | declared | `.github/workflows/deploy-pages.yml` 在 push `main` 时全量部署；路径规则 `**/deploy/**` 未命中 `.github/workflows/deploy-pages.yml` → `skip-rule-missed`，按机器可验证的部署事实激活 |
| 安全 | `nfr-security` | ✅ | S2 | machine | 依赖清单变更 + 用户输入面（搜索框/弹窗选择）命中；无账号/支付/真实 PII，取 S2 |
| AI Agent 质量 | `nfr-agent-quality` | ⏭️ 跳过 | — | machine | 无 LLM SDK、prompt、tool schema、agent loop、RAG、eval、trace 触点；`skip-verified-no-touchpoint` |

> 确定性 MVP 原始输出：unit-test / reliability / security / observability 启用；performance 跳过（`skip-rule-missed`），integration-test / release / agent-quality 跳过（`skip-declared-signal-absent`）。上表已记录人工校准的三处激活与理由，供漏激活对账。

### 1.3 已扫描 / 跳过维度

| 维度 | 状态 | 说明 |
| --- | --- | --- |
| 测试（单测） | ✅ 已扫描 | 检查测试基建、核心模块覆盖、断言质量、测试可复现性 |
| 集成/契约 | ✅ 已扫描 | 检查 hash 路由、预览参数、`/ping` 契约覆盖与门禁 |
| 可观测 | ✅ 已扫描 | 检查错误兜底、错误上报、业务指标、日志脱敏（无日志） |
| 可靠性 | ✅ 已扫描 | 检查外部调用、异常处理、资源泄漏、可选服务生命周期 |
| 性能 | ✅ 已扫描 | 静态热点审查（资源体积、加载策略、第三方阻塞请求） |
| 发布/回滚 | ✅ 已扫描 | 检查门禁、灰度/推进、回滚、可追溯性、供应链 |
| 安全 | ✅ 已扫描 | 检查注入、越权、密钥、CVE、安全头、构建脚本 |
| AI Agent 质量 | ⏭️ 跳过 | 非 Agent 产品：无模型推理、prompt、tool calling、agent loop、RAG、memory、eval、trace 触点；已用依赖与关键词双重核验 |
| 数据变更 | ⏭️ 不适用 | 无 DB / schema / migration / 存量数据；业务状态仅在浏览器内存 |
| 负载/压测 | ⏭️ 不适用 | 无服务端业务接口；静态站点，P2 档仅做静态审查 |

### 1.4 严重度口径

- **blocker**：会导致错误内容直接上线、核心链路不可用或不可恢复，必须在发布前修复。
- **major**：用户可见的功能/质量缺口，或关键质量门禁缺失，需限期修复（建议 1 个迭代内）。
- **minor**：可维护性、体验或供应链优化项，可随迭代处理。
- 参考档位映射（`tiers.example.yaml`）用于交叉校验；本仓库未提供 `tiers.yaml`，且产品定位为「概念演示 / 内部工具」，因此对少数 finding 做了显式校准（逐条注明「映射→校准」），不做静默降级。

## 2. 验证证据

| 命令 | 结果 | 说明 |
| --- | --- | --- |
| `npm ci` | ✅ 通过 | 281 packages，4s |
| `npm run build`（`tsc -b && vite build`） | ✅ 通过 | `dist/`：JS 340.59 kB（gzip 107.60 kB）、CSS 26.79 kB（gzip 5.50 kB）、图片 4 张共约 1.03 MB |
| `npm run lint` | ✅ 通过 | ESLint 零警告 |
| `PLAYWRIGHT_CHROMIUM_PATH=/usr/local/bin/chromium npx playwright test` | ✅ 18/18 通过 | 49.8s；未使用默认 `/opt/chromium.org/chromium/chrome`（该路径在本环境不存在） |
| `npm audit`（根仓库） | ✅ 0 漏洞 | 331 依赖（prod 50 / dev 282 / optional 54） |
| `npm audit`（`server/`） | ✅ 0 漏洞 | 109 依赖 |
| 覆盖率 | ⚠️ 未测量 | 无单测框架、无 coverage 工具、CI 无覆盖率步骤 |
| `server/` 构建 / 启动 | ⚠️ 未执行 | 可选健康检查服务，不参与核心链路；`npm audit` 已执行 |

## 3. 问题清单

> 证据位置均为仓库相对路径；`file:line` 可点击。每条包含：现象 → 影响 → 建议 → 验证方式。

### 3.1 测试与发布门禁（跨测试 / 发布维度）

#### F01 · [blocker] 发布门禁只构建，不跑 lint / E2E，push `main` 即全量上线

- **维度**：发布/回滚（`release`）；同时决定测试门禁是否生效
- **位置**：`.github/workflows/deploy-pages.yml:29-30`；`package.json:6-10`
- **现象**：部署工作流仅执行 `npm ci` + `npm run build`；仓库没有 `test` 脚本，E2E 从未在 CI 运行。`npm run build` 含 `tsc -b`，能拦住类型错误，但拦不住 ESLint 违规与 UI/交互回归。
- **影响**：任何合并到 `main` 的提交会立即发布到 GitHub Pages；一次样式/文案/交互回归（例如超级辣风险提示弹窗失效、路由回退异常）可绕过全部 18 条 E2E 直接上线。
- **建议**：在 `deploy` job 前增加 `quality` job：`npm run lint` + `npx playwright test`（使用 `PLAYWRIGHT_CHROMIUM_PATH` 或 `npx playwright install --with-deps chromium`），`deploy` 设置 `needs: quality`；同时补充 `"test": "playwright test"` 脚本。
- **验证方式**：制造一个 lint 错误或删除风险提示按钮，确认 CI 失败且不部署。
- **参考档位映射**：G1 `missing-release-gate` → error；本报告按发布事实保留 blocker。

#### F02 · [major] 核心状态机与价格规则无单元测试

- **位置**：`src/state/orderReducer.ts:27`；`src/state/orderReducer.ts:5-16`；`src/components/CheckoutView.tsx:13-15`
- **现象**：仓库无任何 `*.test.*` / `*.spec.*` 单测文件，也无单测框架与脚本。`orderReducer` 的 13 个 action（`BIND_TABLE`、`ADD_CART`、`CHANGE_QTY`、`SUBMIT_ORDER`、`SET_STAGE`、`TOGGLE_SOLD_OUT`、`CALL_SERVICE`、`RESPOND_SERVICES`、`REQUEST_CANCEL`、`PAY`、`RESET`、`SET_MESSAGE`、`SET_VIEW`）没有直接测试；结账折扣规则 `subtotal >= 100 ? 30 : 0` 与半份价格系数 `0.58` 也只通过单条 E2E 间接覆盖。
- **影响**：价格、数量、加菜合并、售罄、退菜等纯函数逻辑的边界回归无法在秒级发现，只能依赖 30s 级 E2E 或人工点检。
- **建议**：引入 Vitest（与 Vite 同栈、零额外构建配置），为 reducer 每个 action 建表驱动用例，至少覆盖：同菜品同规格合并、数量减到 0 删除、空购物车提交不变、加菜保留已点项、支付后加菜重置 `paid`、折扣阈值 99/100/101、半份取整。用 `src/state/orderReducer.ts` 条目 ↔ 用例双向注释追溯。
- **验证方式**：`npx vitest run` 全绿；对 `orderReducer.ts` 做一次变异（如把 `>=` 改成 `>`）确认有用例失败。
- **参考档位映射**：T1 `untested-module` → warning（major）。

#### F03 · [major] E2E 关键路径缺口（购物车、加菜、售罄、服务、退菜、老人模式、语言、预览、空态）

- **位置**：`e2e/order-checkout.spec.ts:21`（唯一主流程用例）；`e2e/super-spicy.spec.ts`；`e2e/view-routing.spec.ts`；`src/App.tsx:144-155`（演示控制台）；`src/App.tsx:157-161`（购物车弹窗）
- **现象**：现有 18 条 E2E 覆盖「加一份牛肉 → 提交 → 结账 → 支付」、超级辣 11 条、路由 6 条。以下用户可见路径无自动化用例：
  - 购物车数量 +/− 与减到 0 删除（`src/components/CartPanel.tsx:45-47`）；
  - 加菜/追加订单（`SUBMIT_ORDER` 的 `orderItems.length` 分支，`src/state/orderReducer.ts:56`）；
  - 演示控制台售罄开关实时影响菜单（`src/components/DemoConsole.tsx:51`）；
  - 桌边服务呼叫 → 演示控制台批量响应（`src/components/ServiceSheet.tsx:29`、`src/components/DemoConsole.tsx:46`）；
  - 退菜申请（`src/components/OrderView.tsx:50`）；
  - 老人模式切换与持久化（`src/hooks/useElderlyMode.ts`）；
  - 中英文切换及英文文案（`src/App.tsx:81-83`，现有用例只断言中文）；
  - 预览模式 `/?preview=menu`（`src/App.tsx:28-38`，README 有对外说明）；
  - 结账空态 / 已支付态 / 深链接 `#/checkout` 空账单（`src/components/CheckoutView.tsx:17-30`）；
  - 可选服务 `GET /ping`（`server/src/index.ts:6-11`）。
- **影响**：这些是演示脚本中会被点到的路径；回归只能靠人工，且英文界面/老人模式属于演示卖点，风险最高。
- **建议**：按演示脚本顺序补 8–10 条 E2E；把「绑定桌台 → 进入点餐」与「加一份菜」收敛为 fixture/helper；为 i18n 增加一条 `locale=en` 的 project 或 `data-testid` 稳定定位；`?preview=menu` 与 `/ping` 各补 1 条契约用例。
- **验证方式**：`npx playwright test` 全量通过；删除任一被覆盖的按钮确认对应用例失败。
- **参考档位映射**：I1 `missing-critical-path-e2e` → warning（major）。

#### F04 · [major] Playwright 默认浏览器路径硬编码，干净环境不可复现

- **位置**：`playwright.config.ts:3`
- **现象**：默认 `executablePath` 为 `/opt/chromium.org/chromium/chrome`，本环境不存在；必须显式设置 `PLAYWRIGHT_CHROMIUM_PATH=/usr/local/bin/chromium` 才能运行。`docs/agent-testing.md` 已记录该 workaround，但默认配置仍是宿主特定假设，且 CI 从未验证过。
- **影响**：新环境/CI 上 `npx playwright test` 默认失败，测试可复现性依赖口头约定；容易把「环境问题」误判为「用例失败」。
- **建议**：默认值改为 `undefined`（交给 Playwright 自带浏览器），仅在显式设置 `PLAYWRIGHT_CHROMIUM_PATH` 时覆盖；CI 使用 `npx playwright install --with-deps chromium`；在 `playwright.config.ts` 注释中写明环境变量契约。
- **验证方式**：在干净容器中执行 `npm ci && npx playwright test`，不设置任何环境变量应可运行。
- **参考档位映射**：T1 `non-hermetic-test` → warning（major）。

#### F05 · [minor] 退菜 `approved` 状态不可达（死分支）

- **位置**：`src/types.ts:33`；`src/state/orderReducer.ts:84-89`；`src/components/OrderView.tsx:26`
- **现象**：`cancelState` 类型声明了 `'requested' | 'approved'`，但 `REQUEST_CANCEL` 只写入 `'requested'`，没有任何 action 会把它改为 `'approved'`；`OrderView` 的合计逻辑却专门排除 `'approved'`。
- **影响**：演示中退菜永远停留在「审核中」，合计金额不会扣除；类型与 UI 存在无法到达的分支，误导后续开发者。
- **建议**：要么补 `APPROVE_CANCEL` action 并在演示控制台暴露「通过退菜」；要么删除 `'approved'` 类型与对应合计分支，并在文案上明确「演示中不可审批」。二者选一，避免半实现状态。
- **验证方式**：为 reducer 补一条「申请退菜 → 审批通过 → 合计减少」的用例，或确认类型中不再出现 `'approved'`。
- **参考档位映射**：`uncatalogued-finding` 默认 warning；因仅影响演示中的不可达展示分支，校准为 minor。

### 3.2 集成 / 契约维度

#### F06 · [major] 契约测试（E2E）未进入发布门禁

- **位置**：`.github/workflows/deploy-pages.yml:30`
- **现象**：hash 路由契约（`#/home`…`#/checkout`）、非法地址纠正、超级辣风险提示均有 E2E，但 CI 只构建不执行测试；契约测试存在但未被门禁使用。
- **影响**：契约回归无法阻断发布；与 F01 同根因，但属于集成维度的独立义务（契约测试必须被门禁执行）。
- **建议**：与 F01 合并整改：`quality` job 运行 `npx playwright test`，`deploy` 依赖 `quality`；将 `test` 脚本加入 `package.json` 以便本地与 CI 一致。
- **验证方式**：同 F01；另确认 PR/分支场景也运行 E2E（可仅跑受影响 spec 以控制时长）。
- **参考档位映射**：I1 `contract-tests-not-gated` → warning（major）；与 F01 同根因，合并整改、不重复计数工时。

#### F07 · [minor] `?preview=menu` 与 `GET /ping` 契约无测试

- **位置**：`src/App.tsx:28-38`；`server/src/index.ts:6-11`；`README.md:85-91`
- **现象**：`?preview=menu` 是 README 对外说明的预览入口（预置 A08 桌与一条购物车），`GET /ping` 是可选服务的唯一契约，二者均无自动化用例。
- **影响**：预览入口回归会直接影响设计/截图评审流程；`/ping` 契约变更无人察觉（虽非核心链路）。
- **建议**：补 2 条轻量用例：`/?preview=menu` 断言桌台 A08 与预置购物车可见；`server/` 增加 `supertest` 单测或在 E2E 中 `request.get('/ping')`（若服务随 E2E 启动）。
- **验证方式**：删除预览预置数据或改坏 `/ping` 响应，确认用例失败。
- **参考档位映射**：I1 `missing-consumer-test` → warning；因非核心链路，校准为 minor。

### 3.3 可观测维度

#### F08 · [major] 无 ErrorBoundary / 顶层错误兜底，渲染异常即白屏且无诊断

- **位置**：`src/main.tsx:7-9`；`src/App.tsx:49`
- **现象**：应用直接 `createRoot(...).render(<StrictMode><App /></StrictMode>)`，没有 ErrorBoundary、`window.onerror`、`unhandledrejection` 兜底。任一组件渲染异常（例如未来新增数据字段缺失、i18n 资源键异常、第三方组件抛错）都会卸载整棵 React 树，页面只剩空白 `#root`。
- **影响**：演示现场一旦触发即整页白屏，无错误信息、无重试入口、无日志可回溯；属于「用户可见故障 + 零诊断」组合。
- **建议**：在 `main.tsx` 外包一层 ErrorBoundary，展示友好降级页（含「重置演示」按钮，调用 `localStorage.clear()` 后 reload）；同时注册 `window.onerror` / `unhandledrejection` 收集到统一 `reportError()`（见 F09）。
- **验证方式**：临时在某个 View 中 `throw new Error('boom')`，确认显示降级页而非白屏，并产生一条错误记录。
- **参考档位映射**：O2 `no-top-level-error-handler` → info；因白屏为用户可见且完全不可诊断，校准为 major。

#### F09 · [major] 无任何错误上报 / debug 通道，catch 静默吞错

- **位置**：`src/hooks/useElderlyMode.ts:26-28`、`:41-43`；`src/App.tsx:69-73`；`src/i18n.ts:503-505`；`index.html:15-17`
- **现象**：所有 `localStorage` 读写都用 `try/catch` 静默降级（注释说明「不报错不阻塞」），但没有任何 `console.warn`、debug 开关或上报通道；项目也没有 Sentry/自建埋点。控制台干净，但出问题时无法判断是「浏览器禁用了 storage」还是「写入配额满」。
- **影响**：用户反馈「老人模式不生效 / 语言不记住」时，开发无法复现与定位；可观测性为零。控制流本身是正确降级，问题在诊断面。
- **建议**：增加一个极轻量的 `reportError(scope, error)`（`import.meta.env.DEV` 时 `console.warn`，生产可接 Sentry/自建 endpoint 或至少 `console.warn`）；为 localStorage 降级加一次性提示（如顶部 toast「当前浏览器不支持本地保存」）。同步保留 reliability 侧的 `swallowed-exception` 语义：降级可接受，但必须可观测。
- **验证方式**：在 devtools 中禁用 localStorage 后切换老人模式，确认出现可定位的 warn/提示。
- **参考档位映射**：O2 `silent-error-path` → warning（major）；reliability `swallowed-exception`（R2 info）同源，不重复计一条。

#### F10 · [minor] 无核心业务指标（下单/支付/服务响应漏斗）

- **位置**：`src/state/orderReducer.ts:46-58`（`SUBMIT_ORDER`）；`:90-91`（`PAY`）；`:82-83`（`RESPOND_SERVICES`）
- **现象**：这些是天然的业务漏斗埋点，但没有任何 metric/trace；演示效果无法量化（例如「有多少观众走到支付成功」「服务呼叫响应时长」）。
- **影响**：产品/设计侧无法用数据评估演示转化与卡点；后续若接入真实埋点，缺少统一命名与埋点位置。
- **建议**：定义 3 个事件：`order_submitted`（含 item_count、total）、`payment_completed`、`service_call_responded`（含 latency）；先以 `console.info`/`dataLayer` 形式落地，再决定接哪个平台。
- **验证方式**：完成一次下单支付，确认 3 个事件按序产生且字段完整。
- **参考档位映射**：O2 `missing-business-metric` → info；校准为 minor（演示无运营看板）。

### 3.4 性能维度

#### F11 · [major] 首屏资源体积与图片加载策略缺失

- **位置**：`src/components/MenuView.tsx:94`；`src/data/menu.ts:1-4`；`src/components/HomeView.tsx:40`；`src/components/WelcomeView.tsx:26`；`src/components/CartPanel.tsx:38`；`src/components/OrderView.tsx:50`
- **现象**：4 张 JPEG 静态导入，构建后 171–408 KB，合计约 1.03 MB；所有 `<img>` 都没有 `loading="lazy"`、`width`/`height` 或 `srcSet`，菜单页一次性请求全部图片；JS 为单 chunk 340.59 KB（gzip 107.60 KB），无路由级代码分割。构建产物实测见 §2。
- **影响**：移动端弱网首屏需下载 >1 MB 图片，且无尺寸声明会造成布局抖动（CLS）；演示现场网络不佳时出现空白卡片/跳动。
- **建议**：图片转 WebP/AVIF 并压缩到合理尺寸（卡片图 ≤ 80 KB）；`<img>` 增加 `loading="lazy"`（首屏图除外）、`width`/`height` 或 `aspect-ratio`；用 Vite 动态 `import()` 对 `CheckoutView`/`DemoConsole` 做路由级懒加载；后续可在 CI 增加 bundle 体积预算（如 JS gzip < 120 KB、图片总量 < 400 KB）。
- **验证方式**：`npm run build` 查看产物体积；Lighthouse 移动端首屏 CLS < 0.1、LCP < 2.5s。
- **参考档位映射**：P2 `uncatalogued-finding`（建议短名 `oversized-static-assets`）→ warning（major）。

#### F12 · [major] `@import` Google Fonts：阻塞式第三方请求，境内可用性/隐私/供应链风险

- **位置**：`src/index.css:1`（构建后仍保留在 `dist/assets/index-*.css` 首行）
- **现象**：CSS 首行 `@import url('https://fonts.googleapis.com/css2?family=Inter...&family=Noto+Sans+SC...&display=swap')`。这是渲染阻塞请求；Google Fonts 在中国大陆网络通常不可达，失败后回退系统字体；同时会把访问者 IP 暴露给第三方，且 `@import` 无法附加 SRI。
- **影响**：境内演示时字体请求超时/失败会拖慢首屏并造成字体跳变；离线/内网演示完全失效；第三方供应链不可控。
- **建议**：改为自托管字体子集（`@fontsource/inter`、`@fontsource/noto-sans-sc`，仅保留实际使用的字重与字符集），或至少把 `@import` 改为 `<link rel="preconnect">` + `<link rel="stylesheet">` 并评估是否只保留 `Inter`；中文回退到系统字体栈。若保留外链，需在发布说明中声明网络前提。
- **验证方式**：断网/屏蔽 fonts.googleapis.com 后首屏无长时间白屏；构建产物 CSS 中不再出现外部 `@import`。
- **参考档位映射**：P2 `uncatalogued-finding`（建议短名 `blocking-third-party-font-import`）→ warning（major）；安全/隐私影响同条记录。

### 3.5 可靠性维度

#### F13 · [minor] 可选 `server/` 缺错误中间件、404、优雅停机与端口配置；`express` 4 与 `@types/express` 5 版本不匹配

- **位置**：`server/src/index.ts:3-15`；`server/package.json:14-16`
- **现象**：Express 应用只注册 `/ping`；无 404 handler、无错误中间件、无 `SIGTERM`/`SIGINT` 优雅停机；端口硬编码 `3001`；`express` 为 `^4.21.2` 而 `@types/express` 为 `^5.0.0`（主版本不匹配，类型与运行时行为可能漂移）。
- **影响**：该服务虽为可选健康检查，但部署后无法被优雅重启、异常请求无统一响应、端口冲突只能改代码；类型不匹配会给后续维护者埋坑。
- **建议**：端口改 `Number(process.env.PORT) || 3001`；补 `app.use((req,res)=>res.status(404).json(...))` 与错误中间件；监听 `SIGTERM`/`SIGINT` 调用 `server.close()`；将 `@types/express` 降到 `^4.17` 与运行时对齐。
- **验证方式**：`npm run build && npm start` 后请求不存在路径返回 404 JSON；发送 SIGTERM 进程在 1s 内退出。
- **参考档位映射**：R2 `uncatalogued-finding`（建议短名 `server-lifecycle-hardening`）→ warning；因非核心链路，校准为 minor。

### 3.6 安全维度

#### F14 · [major] CI 无依赖 CVE 门禁（本次手工审计 0 漏洞）

- **位置**：`.github/workflows/deploy-pages.yml:29-30`
- **现象**：仓库有 331 个依赖（含 dev/optional），CI 未执行 `npm audit` / SCA / Dependabot 检查；本次手工 `npm audit` 根仓库与 `server/` 均为 0 漏洞，但这是**当前快照**，不是持续保障。
- **影响**：新引入依赖或上游披露 CVE 时无法在发布前拦截；静态站点仍会加载第三方脚本/字体，供应链风险存在。
- **建议**：在 `quality` job 增加 `npm audit --audit-level=high`（或接入 Dependabot/renovate + `npm audit signatures`）；对 `server/` 单独执行；失败策略建议 high/critical 阻断、moderate 告警。
- **验证方式**：临时引入一个已知 high CVE 的依赖版本，确认 CI 失败。
- **参考档位映射**：S2 `missing-cve-gate` → warning（major）；若对外正式发布，建议升 S1（blocker）。

#### F15 · [minor] 无 CSP / Referrer-Policy 等安全响应头，`index.html` 含内联脚本

- **位置**：`index.html:3-19`
- **现象**：GitHub Pages 无法自定义响应头，仓库也未加 `<meta http-equiv="Content-Security-Policy">` 或 `Referrer-Policy`；`index.html:9-19` 有内联语言初始化脚本，未来若上严格 CSP 需要 hash/nonce 管理。
- **影响**：缺少点击劫持（frame-ancestors）、内容注入与 Referer 泄露的纵深防御；当前无用户数据/登录态，实际风险低。
- **建议**：增加最小可用 CSP meta（`default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; script-src 'self' '<inline-script-hash>'`；若保留 Google Fonts 需加 `fonts.googleapis.com`/`fonts.gstatic.com`）；加 `<meta name="referrer" content="strict-origin-when-cross-origin">`；把内联脚本改为外链 `src` 或记录其 SHA-256。
- **验证方式**：浏览器控制台无 CSP 违规；`curl -I` 无法验证 meta，改用 devtools 检查生效的 CSP。
- **参考档位映射**：S2 `uncatalogued-finding`（建议短名 `missing-security-headers`）→ warning；因无敏感数据，校准为 minor。

#### F16 · [minor] `pnpm-workspace.yaml` 开启 `dangerouslyAllowAllBuilds: true`

- **位置**：`pnpm-workspace.yaml:3`
- **现象**：该配置允许所有依赖的 install/postinstall 构建脚本无差别执行；若开发者使用 pnpm 安装，任意传递依赖的构建脚本都会运行。仓库同时保留 `package-lock.json` 与 `pnpm-lock.yaml`，存在双包管理器混用。
- **影响**：供应链攻击面扩大（恶意 postinstall）；与 npm/CI 路径不一致，问题难以复现。
- **建议**：删除 `dangerouslyAllowAllBuilds`，改用 pnpm 的 `onlyBuiltDependencies` 白名单（仅 `esbuild` 等确需构建的包）；明确唯一包管理器（建议 npm，与 CI/文档一致），删除另一套 lockfile 或加入 `.gitignore`。
- **验证方式**：`pnpm install` 时仅白名单包执行构建脚本；仓库只保留一种 lockfile。
- **参考档位映射**：S2 `uncatalogued-finding`（建议短名 `unrestricted-build-scripts`）→ warning；因当前 CI 使用 npm，校准为 minor。

### 3.7 发布 / 回滚维度

#### F17 · [major] 无回滚剧本与回滚验证

- **位置**：`docs/agent-release.md:32`（仅「完成条件」，无回滚章节）；`.github/workflows/deploy-pages.yml:35-36`
- **现象**：发布核验文档只覆盖「构建部署成功、站点可访问」，没有回滚步骤、回滚判据、回滚后验证；`deploy-pages` 只有前进通道。
- **影响**：线上出现 UI/文案/交互回归时，只能临时 revert 提交再等一次构建，缺少「多快回滚、回到哪个版本、如何验证」的可执行剧本；演示前发现问题的处置时间不可控。
- **建议**：在 `docs/agent-release.md` 增加回滚章节：GitHub Pages 回滚 = 对上一个绿色提交重跑 `workflow_dispatch` 或 revert 后重新部署；列出回滚判据（首页 200、`#/menu` 可渲染、关键文案存在）；回滚后执行 `docs/agent-release.md` 的 5 步核验；建议保留最近 3 次部署的 commit SHA。
- **验证方式**：在测试分支制造一次可回滚变更，按剧本执行并记录耗时与验证结果。
- **参考档位映射**：G2 `missing-rollback-playbook` → warning（major）。

#### F18 · [minor] 无人工推进：push `main` 即全量发布

- **位置**：`.github/workflows/deploy-pages.yml:3-6`
- **现象**：`push: branches: [main]` 直接触发全量部署，没有人工确认或环境审批（GitHub `environment` 仅用于展示 URL，未配置 required reviewers）。
- **影响**：演示前若有人合并非预期提交，会立即改变对外站点；缺少「最后一分钟」的发布控制。
- **建议**：为 `github-pages` environment 配置 required reviewers（或至少在演示前冻结 `main` 合并）；保留 `workflow_dispatch` 作为手动发布通道。
- **验证方式**：合并一个无害提交，确认部署进入 waiting/需审批状态。
- **参考档位映射**：G2 `no-manual-promotion` → info；校准为 minor（演示站点自动发布可接受）。

#### F19 · [minor] 版本不可追溯：产物无 build SHA / version 标记

- **位置**：`package.json:4`（`"version": "1.0.0"` 固定）；`dist/index.html` 无版本标记
- **现象**：站点不暴露构建版本或 commit SHA；`package.json` 版本长期不变。GitHub 部署记录虽能查到 SHA，但用户/演示者无法从页面判断当前版本。
- **影响**：反馈问题时难以确认线上版本；无法快速判断「修复是否已上线」。
- **建议**：构建时注入 `__APP_VERSION__`（`package.json` version + `git rev-parse --short HEAD`），在控制台或页面底部（隐藏信息）输出；发布核验时断言该版本号。
- **验证方式**：构建后页面/控制台可见版本号，且与部署 commit 一致。
- **参考档位映射**：G2 `version-untraceable` → warning；因演示可接受，校准为 minor。

#### F20 · [minor] GitHub Actions 仅按 tag 固定，未 pin commit SHA

- **位置**：`.github/workflows/deploy-pages.yml:24`、`:26`、`:31`、`:32`、`:36`
- **现象**：`actions/checkout@v4`、`actions/setup-node@v4`、`actions/configure-pages@v5`、`actions/upload-pages-artifact@v3`、`actions/deploy-pages@v4` 均使用可移动的 major tag。
- **影响**：上游 action 被劫持或强制推送时，CI 会执行非预期代码；供应链完整性不足。
- **建议**：pin 到完整 commit SHA（保留 tag 作为注释），并启用 Dependabot 的 `github-actions` 更新。
- **验证方式**：workflow 中所有 `uses:` 均为 40 位 SHA。
- **参考档位映射**：G2 `unpinned-dependency` → info；校准为 minor。

#### F21 · [minor] 双包管理器 / 双 lockfile + npmmirror registry 漂移

- **位置**：`.npmrc:1`；`package-lock.json`（331 条 `resolved` 全部指向 `registry.npmmirror.com`）；`pnpm-lock.yaml`；`pnpm-workspace.yaml`
- **现象**：CI 使用 npm + `package-lock.json`，但仓库同时提交 `pnpm-lock.yaml` 与 `pnpm-workspace.yaml`；lockfile 的下载地址全部固定到 npmmirror，而 GitHub Actions runner 位于境外，`npm ci` 需跨网访问镜像。
- **影响**：镜像不可达/限流时部署失败；npm 与 pnpm 两套解析结果可能漂移；本地与 CI 的依赖来源不一致。
- **建议**：确定唯一包管理器（建议 npm），删除 pnpm lockfile/workspace 或明确标注为实验；CI 可通过 `npm ci --registry=https://registry.npmjs.org` 或保留镜像并增加失败重试；在 `package.json` 增加 `engines.node`（与 CI 的 Node 20 对齐）。
- **验证方式**：删除 pnpm 文件后 CI 仍通过；断网镜像场景下部署失败可被识别为环境问题而非代码问题。
- **参考档位映射**：G2 `dependency-source-drift` → info；校准为 minor。

## 4. 补充观察（非 NFR 闭集，不计入统计）

### S1 · [minor] 图标按钮/搜索框缺少可访问名称

- **位置**：`src/components/MenuView.tsx:100`（仅 `Plus` 图标的加购按钮）；`:82`（搜索框仅 placeholder）
- **现象**：加购按钮没有 `aria-label`，屏幕阅读器只能读出「button」；搜索框没有关联 `<label>`，placeholder 不能替代可访问名称。
- **影响**：老人模式是产品卖点，但无障碍支持不完整；a11y 回归也无测试守护。
- **建议**：加购按钮补 `aria-label={t('menu.add_to_cart')}`；搜索框补 `aria-label` 或 `sr-only` label；可引入 `@axe-core/playwright` 在 E2E 中做一次扫描。

### S2 · [minor] 文档与实现漂移（测试文件/组件清单）

- **位置**：`AGENTS.md` 目录结构（只列 `e2e/super-spicy.spec.ts`、`e2e/view-routing.spec.ts`）；`README.md:65-83` 项目结构
- **现象**：未列出 `e2e/order-checkout.spec.ts`、`src/components/{CartPanel,DemoConsole,ServiceSheet,TopBar}.tsx`、`public/.nojekyll`；README 也未提及 `?preview=menu` 之外的预览细节。
- **影响**：新成员/Agent 探索时低估测试覆盖与组件边界，容易重复实现或漏跑用例。
- **建议**：按实际文件更新目录结构；在 `docs/agent-testing.md` 增加「E2E 用例清单」表（文件名 ↔ 覆盖需求编号）。

## 5. 修复优先级建议

| 优先级 | 事项 | 对应 finding | 建议责任方 |
| --- | --- | --- | --- |
| P0（发布前） | CI 增加 lint + E2E 质量门禁，deploy 依赖质量 job | F01 / F06 | 前端 + DevOps |
| P0（发布前） | 增加 ErrorBoundary + 顶层错误兜底与最小错误上报 | F08 / F09 | 前端 |
| P1（1 个迭代） | 补 reducer 单测（Vitest）与 8–10 条关键路径 E2E | F02 / F03 / F07 | 测试 + 前端 |
| P1（1 个迭代） | 图片压缩/懒加载/尺寸声明；移除或自托管 Google Fonts | F11 / F12 | 前端 |
| P1（1 个迭代） | 回滚剧本 + CI CVE 门禁 + Playwright 环境解耦 | F17 / F14 / F04 | DevOps + 测试 |
| P2（随迭代） | 退菜状态收敛、server 生命周期、安全头、版本/供应链治理 | F05 / F13 / F15 / F16 / F18 / F19 / F20 / F21 | 前端 + DevOps |
| P2（体验） | 可访问名称、文档同步 | S1 / S2 | 前端 + 文档 |

## 6. 未确认项与扫描限制

- **无 spec / 无需求文档**：本次为 L0 影子评审，无法核对「需求声明的 NFR 档位」与实现是否一致；若后续提供 spec §8，建议重跑 A0 做声明×触点对账。
- **无组织 `tiers.yaml`**：档位取示例默认值并做演示定位校准；severity 为评审判断，不是组织门禁的最终裁决。
- **覆盖率未测量**：仓库无单测框架/coverage 工具，无法给出变更行覆盖率数字；F02 的结论基于「无任何单测文件」这一事实。
- **未做真机/多浏览器**：E2E 仅在 Chromium 1280×720 下执行；移动端布局、Safari/WebView、老人模式字号放大后的溢出未验证。
- **未做压测/负载**：静态站点，P2 档仅静态审查；未测 CDN/Pages 首包时间与并发。
- **未做渗透/威胁建模**：S2 档仅做静态检查（注入/越权/密钥/CVE/安全头）；未做运行时安全测试。
- **线上未核验**：未访问 GitHub Pages 实际站点；发布核验结论以本地构建 + E2E 为准。
- **`npm audit` 为时间点快照**：0 漏洞不代表未来无 CVE；需持续门禁（F14）。
- **E2E 执行环境**：使用 `PLAYWRIGHT_CHROMIUM_PATH=/usr/local/bin/chromium` 覆盖默认路径；这本身是 F04 的证据。

## 7. 复现方式

```bash
# 在仓库根目录
npm ci
npm run build
npm run lint
PLAYWRIGHT_CHROMIUM_PATH=/usr/local/bin/chromium npx playwright test
npm audit --audit-level=high
(cd server && npm audit --audit-level=high)
```

A0 / 扫描元数据：

- review packet：由「空树 → HEAD」全量 diff 生成（`review-scope.py --mode incremental-impact --diff-file <baseline.diff>`），覆盖 51 个文件。
- 确定性 A0 计划：`nfr-dispatch-plan.py --packet <packet> --tiers org-standards/tiers.example.yaml --include-skips`；原始输出见同目录 `a0-dispatch-plan.json`（绝对路径已脱敏），人工校准见 §1.2。
- 机器可读 findings：见同目录 `findings.json`（JSON 数组，每项符合 `nfr/schemas/findings.schema.json` 单条 finding contract；已做闭集 code、档位 token、相对路径与 blocking 约束校验）。
