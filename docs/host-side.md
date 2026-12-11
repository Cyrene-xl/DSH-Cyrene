# dsh-cyrene — 宿主半体，与两个会话级插件

## 核心还是那份预设

真正起作用的东西是 `preset/` 目录里的那份 agent 预设：它通过 `dsh-persona` 的
`complete: true` 装配路径**整份替换系统提示词**，从而达到"纯角色对话、不叠加编码
代理身份"的效果。

## 那为什么还会有宿主逻辑

因为预设正文引用了两个模板变量，而 DSH 的 `dsh-system-prompt` 只注册了
`provider` / `model` / `cwd` 三个。**引用未注册的变量会在装配期直接抛错** ——
表现不是预设加载失败，而是这个模式下**每一轮对话都报错**（见
`dsh-system-prompt` 里的 `unknown prompt variable "{{…}}"`）。

所以变量必须有人注册，这是无法回避的宿主逻辑：

| 变量 | 注册者 | 作用 |
| --- | --- | --- |
| `{{user_nickname}}` | `nickname.js` | 生效称呼：称呼偏好 > 昵称 > 默认「伙伴」 |
| `{{cyrene_memory}}` | `memory.js` | 长期记忆，外加 `remember` / `forget` 两个工具 |

### 这两块逻辑刻意挂在哪

挂在**预设里**（`preset/chat/agent.cordis.yml` 与 `preset/cyrene-work/agent.cordis.yml`
末尾的 `insert`），不是挂在包自己的 `cordis.patch.yml` 里。

因为 `systemPrompt.variable()` 与 `tools.register()` 都注册进**调用作用域**，
挂在哪个预设里，就只属于那个预设的会话 —— 内置的**标准模式**看不到它们，
也拿不到 `remember` / `forget`。若挂在 bundle 里，则会污染每一个模式（含标准模式）。

> ⚠️ 但**两个模式挂的东西并不完全相同**，别把"挂预设里"当成"两个模式都有"：
>
> | | `chat` | `cyrene-work` |
> |---|---|---|
> | `memory.js`（`{{cyrene_memory}}` + `remember` / `forget`） | ✅ | ✅ 共用同一份记忆文件 |
> | `worldbook/`（世界书注入） | ✅ | ✅ |
> | `nickname.js`（`{{user_nickname}}`） | ✅ | ❌ 不挂 —— work 那组人设正文没引用这个变量 |


### 为什么这里一处外部依赖都没有

`memory.js` 与 `nickname.js` 只用 `node:` 内置模块，**不 import
`@deepseek-ai/dsh-tools`**。原因很实际：

- 插件模块被解析时，Node 从它的**真实路径**往上逐级找 `node_modules`。
  用户把本包装进 profile 后，往上能碰到 `<DSH_HOME>/node_modules/@deepseek-ai`，
  所以 import 本来是能用的；
- 但开发时用 `link:` 安装，真实路径落在仓库目录，那里往上没有 `@deepseek-ai`，
  就会 `ERR_MODULE_NOT_FOUND`；
- 而 npm 上的 `@deepseek-ai/dsh-tools` 只有 `0.0.1-rc.1`，与运行时版本对不上，
  不能当依赖声明。

与其赌目录布局，不如不依赖：`defineTool` 做的事只是把参数 DSL 翻成 JSON Schema，
这里直接写描述符，交给 `tools.register()` 校验（它只要求 `output` 带 `schema` 与
`render`，并校验 schema 合法）。

## 包的主机半边

`index.js` 不只是可加载锚点：它还提供五个本机接口 —— `/cyrene-nickname-api`、
`/cyrene-scene-api`、`/cyrene-style-api`、`/cyrene-update-api`、`/cyrene-edit-api`，
外加一行启动日志（提示用户去装预设）。会话级插件的注册仍在上面那两个文件里。

## 预设的安装不在这里

DSH **没有公开的"安装预设"API**（`dsh-agent-presets` 只按
`~/.dsh/.agent-presets/<id>/` 目录扫描发现，不对外暴露写入接口）。

所以预设由 `scripts/install.*` 拷贝，而不是由本插件在运行时写入 ——
插件启动时去写 DSH 主目录属于越界行为，本项目不做。

> 注意：随包预设里的插件引用写的是 `dsh-cyrene/memory` 这样的**包名**，
> 这要求本包已经装进目标 profile（正常流程都是如此）。如果只手动拷了预设、
> 没装包，该模式下每一轮对话都会因变量未注册而报错。
