# dsh-reject-message

DeepSeek Harness Web 插件: 接管原生提权窗口, 并在原生 plan 审查卡上补一个拒绝入口. 拒绝时可以填写描述, 模型会看到这段话.

> **本仓库是 `jiejunf/dsh-reject-message` fork。** 相对上游 `azazo1/dsh-reject-message@e059404` 加了三处
> “复核原因回传”。`0.2.2` 起运行期 `@deepseek-ai/schemastery` 改为 `peerDependencies`，由 DSH
> 运行时提供；`lib/` 已入库，安装和运行不需要插件的 `node_modules`，只有改 `src/` 时才需要
> `pnpm install && pnpm run check`。版本号 `0.2.2`：
>
> 1. **ask 路径预填**：审批的审计原因形如 `Auto review denied tool "<name>": <reason>` 时，
>    进入拒绝窗口会把 `<reason>` 预填进描述框（可修改、可清空；清空即普通拒绝）。用户确认后
>    随原有的 `rejectMessage/record` → `tools/post-execute` 通道进模型。其它审批原因
>    （例如沙箱提权）不预填。
> 2. **never 路径追加**：`AutoReviewDeniedError`（auto-review 在 `never` 策略 / 子进程里的最终
>    拒绝）的 `error.info.reason` 会被追加到工具结果正文：`Auto review denied this call: <reason>`。
>    这条路径**只追加 content，不挂 additionalContext**：`never` 没有用户可通知、也没有审批卡；
>    让子代理后续 review 看到历史拒绝原因的价值很弱（会话通常很短），而把系统自动决定包装成
>    user-role notice 语义上也多余。需要时补一条 context 只是几行代码。
> 3. **超时 / 取消路径**：审批还没被回答就被取消时（例如 PTC `run_code` 的预算到点），Host 在
>    `approval/request` 上记下 auto-review 的原因；内层工具的取消结果（`ABORTED` /
>    `ABORTED_BEFORE_DISPATCH`）按 `rootCallId` 归并到外层 `run_code`，外层失败结果追加
>    `Approval requests abandoned before a decision…` 一段。同时挂一条
>    `dsh-reject-message` additionalContext：内层的 notice 会被 PTC 桥接
>    (`exec.deferContext`) 转发到外层结果，因此模型在 `run_code` 失败后也能看到“为什么当时
>    在等审批”。没有捕获到原因时保持原文。
>
> 从本 fork 安装：
>
> ```shell
> dsh plugin --profile web add https://github.com/jiejunf/dsh-reject-message.git
> ```
>
> 与上游同步：本仓库 `origin` 指向 fork；`git remote add upstream https://github.com/azazo1/dsh-reject-message.git`
> 后 `git fetch upstream && git merge upstream/main`，改 TS 源码时再 `pnpm install && pnpm run check`。

原生审批点 "拒绝" 只会回一条固定的 `rejected`, 模型不知道为什么被拒. 本插件用同一张提权卡片接住这次询问, 点拒绝后切到同款拒绝窗口, 描述可选; 留空则不追加描述, 只受下面那条尾句改写影响.

plan 审查卡原生没有拒绝输入框. 本插件不重画这张卡: 卡片, 摘要, 右侧栏里的完整计划, "去聊天里说" / "确认执行" 都由原生渲染, 插件只在卡上多挂一个拒绝入口, 点开弹窗填写描述; 描述走 `exit_plan_mode` 的 Keep planning `custom`, 不是提权那条 post-execute.

## 效果

- 提权卡片的等待条, 标题, 工具详情, "拒绝" / "允许一次" 都用原生原子组件与原生窗口排布, Enter 允许一次, Escape 进入拒绝窗口.
- 点拒绝不会立刻结束审批, 而是进入拒绝窗口, 仍展示原来的原因和命令, 并多一个描述输入框.
- 确认拒绝后, Host 把描述追加到该次工具的错误结果, 并挂一条 plugin additionalContext.
- 提权被拒时宿主那句尾句写着 "it stays denied, so stop and explain instead of working around it", 插件把它换成可以重新阐述后再发起的表述, 前段的拒绝事实与目标档位原样保留. 这一步只看文本, 没填描述时同样生效; 宿主改了措辞就原样放行, 不猜它的新意思.
- 返回可以回到提权窗口. 允许一次仍直接放行.
- plan 审查卡外观完全跟随原生: 摘要, 完整计划预览, 侧栏自动打开都不受影响, 插件只在卡上多一个 "拒绝" 入口; 弹窗留空等于原生 Keep planning.

## 安装

Web 端装进 `web` profile:

```shell
dsh plugin --profile web add azazo1/dsh-reject-message
```

固定版本:

```shell
dsh plugin --profile web add azazo1/dsh-reject-message#v0.1.0
```

本地目录:

```shell
dsh plugin --profile web add "link:$(pwd)"
```

装完重启 `dsh web`, 浏览器里刷新一次页面. 卸载: `dsh plugin --profile web remove dsh-reject-message`.

桌面端装进 `desktop` profile. 它由 Electron 应用独占管理, `dsh plugin` 会拒绝 `--profile desktop`, 所以要用应用内的插件管理器: 在插件页的安装入口填上面命令里对应的包名或本地目录. 装上后重启应用, 窗口刷新一次.

引擎版本线要求 `@deepseek-ai/dsh-*` 不低于 `0.2.0-rc.1`, 且仍在 `0.4` 之前 (`peerDependencies` 写作 `>=0.2.0-rc.1 <0.4.0`; DSH 按 `includePrerelease` 匹配, 0.4.0-rc.1 满足该范围). 开发依赖跟随**当时验证过的线**: 目前钉在 `0.4.0-rc.1` 与 `@deepseek-ai/cordis ~4.3.0`、`@deepseek-ai/schemastery ^3.21.0` (`@deepseek-ai/dsh-error` 是 `dsh-typert-protocol` 的 peer, 一并写进 `devDependencies`). 升级 dsh 后先在子模块 `pnpm update` 再 `pnpm run check`. 更早的引擎线装不上这个版本.

`node_modules` 是**运行时必需**的, 不要删. 构建产物把 `@deepseek-ai/schemastery`、`@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-typert-protocol` 保留为外部依赖, `link:` 安装时 Host 按插件真实路径解析 (Node 默认解析 symlink), 删掉后下一次重启或重载插件页会 `ERR_MODULE_NOT_FOUND`. 需要重置时重新 `pnpm install`.

web 与 desktop 两个 profile 跑的是同一套 Web 应用, 桌面端只是多起一个 Host 子进程并给 `<html>` 打上平台标记, 所以同一份包在两边通用, 不需要分别构建.

开发检查: `just verify`.

## 配置

`cordis.patch.yml` 行配置:

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `maxLength` | `4000` | 拒绝描述最大字符数 |

## 详情页

Plugins 详情页读 `locale/*.json` 里的 `meta.detail`，展示 `docs/preview.svg`：原生审批卡 →
描述框已预填 auto-review 原因的拒绝窗口 → 模型侧收到的工具错误结果。SVG 既是图源也是产物，
不再保留 HTML mock / PNG。

## 实现

Client 以 `conversation.composer` 优先级 `-1` 只接管 `kind === 'approval'`; 遇到标准二选一的 `kind === 'plan-review'` 时先登记这次 pending, 再返回 `null` 让原生 `ui-user-questions` 渲染原生审查卡. 插件另注册 `conversation.plan-review.actions` 里的拒绝入口, 按卡片的 `requestKey` 取回 pending 提交答案. 提权拒绝走 Host `rejectMessage/record` 和 `tools/post-execute`; plan 拒绝把描述放进 questions 答案的 `custom`. 审批和审查生命周期仍由原生 waterfall 负责.
