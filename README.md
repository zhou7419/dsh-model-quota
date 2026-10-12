# dsh-model-quota

DSH（DeepSeek Harness）插件：在侧边栏底部显示 **DeepSeek 账户余额**。
Web 界面（`dsh web`）与官方桌面客户端（DSH Desktop / Electron）**通用**。

> **兼容性**：要求 **DSH ≥ 0.1.5**。该版本起第三方端点在 `ctx.connection.fetch`
> 上注册为精确 Fetch 路由（`/api/...`，位于 Connection 的鉴权围栏内），旧的
> `rpc.handle(channel, handler, { authority })` 自定义通道 API 已废弃。
>
> **DSH 0.2.0 起的 peer 兼容闸门**：宿主在 boot 阶段用 `evaluatePluginCompatibility`
> 校验插件的 `@deepseek-ai/dsh*` peer 范围（预发布版参与匹配），不匹配的 bundle 会被
> **静默跳过**——不报错、不改 manifest、界面上什么都没有。而 semver 对 `0.x` 的 caret
> 只允许 patch 位浮动，`^0.1.5-rc.1` 规范化后是 `>=0.1.5-rc.1 <0.2.0-0`，**会把整个
> 0.2 行排除在外**。本包已声明 `>=0.2.0-rc.1 <0.3.0-0`，覆盖 0.2.0-rc.1 / 0.2.0-rc.2
> 与 0.2.x（<0.3）。在桌面版上遇到"装完什么都不显示"时，通常就是这个原因；临时豁免
> 可用 `dsh plugin allow-version`，但正确做法是修 peer 范围。

## 功能特性

- **侧边栏底部余额徽标**（展开/收起自适应）：DeepSeek 官方鲸鱼 logo + 总余额，点击弹出明细
- **DeepSeek 官方余额**：调用 `GET {baseURL}/user/balance`，显示总余额（大字）/ 可用状态 / 赠金 / 充值
- **服务端拉取**：API Key 只存服务端，不下发浏览器
- **自动刷新**：服务端缓存 30s、浏览器轮询 60s；「刷新」按钮带 3 秒冷却，成功后显示绿色对勾
- **不依赖命令行工具**：纯 HTTPS + 凭据服务，桌面端（GUI 启动、PATH 极窄）同样可用

> v0.3.0 起移除了 Qwen Token Plan 余额查询（含控制台网关通道与 `qianwen` CLI 通道），
> 只保留 DeepSeek 官方余额。需要旧行为可从 git 历史取回 v0.2.x。

## 安装

### 桌面版（官方桌面客户端）请先看这一节

桌面版读的是 **`desktop` profile**（`%DSH_HOME%\profiles\desktop`），不是 `web`：
用 `dsh plugin --profile web add ...` 装进 web profile 的插件，**桌面版一个字都读不到**
（表现就是"装完什么都没有，也不报错"）。而 `dsh plugin --profile desktop` 会被 CLI 拒绝
（desktop profile 由 Electron 应用独占管理）。所以桌面版请用下面两种方式之一：

1. **在桌面版里让 DSH 自己装**（推荐）：直接对桌面端的会话说"把 dsh-model-quota 装上"，
   它会用内置的插件管理器装进当前 profile（desktop），需要固定版本/提交时给出安装规格即可。
2. **手工写进 desktop profile**：把包放到
   `%DSH_HOME%\profiles\desktop\node_modules\dsh-model-quota\`，并在
   `%DSH_HOME%\profiles\desktop\package.json` 里**同时**加上依赖与 bundle 声明：

   ```json
   {
     "dependencies": {
       "dsh-model-quota": "github:zhou7419/dsh-model-quota#<commit>"
     },
     "dsh": {
       "profile": {
         "bundles": ["dsh-model-quota"]
       }
     }
   }
   ```

   然后重启桌面版。**新装有时热生效，换版本必须重启**。

桌面端的凭证与 web 端共用同一份 `%DSH_HOME%\.credentials.yaml`（或在桌面端「设置 → Models」里存
`DEEPSEEK_API_KEY`）。

### 方式一：dsh plugin（DSH 0.1.5-rc 及以上，Web profile 推荐）

DSH 0.1.5 起自带 pnpm，插件按标准包管理安装。本插件自带 `cordis.patch.yml`
（通过 `dsh.bundle.patch` 声明），**装完自动插入额度条目，无需手工编辑 profile 配置**：

```bash
dsh plugin --profile web add github:zhou7419/dsh-model-quota
# 或本地目录 / npm 源：
dsh plugin --profile web add file:/path/to/dsh-model-quota
dsh plugin --profile web add dsh-model-quota
```

装好后重启 `dsh web`，侧边栏底部出现额度徽标。

> DSH 升级会重建 profile（清空手工复制的内容与用户的 patch 层），届时重新执行上面的命令即可。

### 方式二：一键脚本（旧版 DSH / 无 pnpm）

```powershell
git clone https://github.com/zhou7419/dsh-model-quota.git
cd dsh-model-quota
powershell -ExecutionPolicy Bypass -File install.ps1
```

脚本优先调用 `dsh plugin add`，不可用时回退为手工复制 + 写入 profile 的
`cordis.patch.yml` 入口（幂等，重复执行安全）。该脚本针对 `web` profile；
**桌面版请用上面的「桌面版」一节**。

### 方式三：完全手动

1. 把 `lib/`、`package.json`、`cordis.patch.yml` 复制到
   `%DSH_HOME%\profiles\web\node_modules\dsh-model-quota\`
2. 把插件的 `cordis.patch.yml` 内容（`- insert:` 条目）合并进
   `%DSH_HOME%\profiles\web\cordis.patch.yml`
3. 重启 `dsh web`，侧边栏底部（设置按钮旁）出现额度徽标

## 凭证配置

存储到 `%DSH_HOME%\.credentials.yaml`（或通过 Web/桌面端的 Models 页面）：

```yaml
version: 1
refs:
  DEEPSEEK_API_KEY: sk-xxxxx
```

| 凭证 | 用途 | 获取方式 |
| --- | --- | --- |
| `DEEPSEEK_API_KEY` | DeepSeek 官方余额 | Models 页面 / 环境变量 |

## 配置项（cordis.patch.yml 的 config 字段）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `apiKeyEnv` | `DEEPSEEK_API_KEY` | DeepSeek API Key 凭证引用 |
| `baseURL` | `https://api.deepseek.com` | DeepSeek API 地址 |
| `refreshIntervalMs` | `30000` | 服务端结果缓存窗口 |
| `requestTimeoutMs` | `10000` | 上游请求超时 |

## 开发与测试

```bash
node test/test-quota.mjs        # 服务端逻辑 + 真实 DeepSeek 余额（需本机凭证）
node test/test-client.mjs       # 客户端 bundle 结构 + 渲染
```

排查"插件没加载"时可用内置埋点：设 `DSH_MODEL_QUOTA_DEBUG=<日志文件路径>`，
启动后看该文件里有没有 `apply() called` / `fetch route registered OK`——
没有写入说明 bundle 在 boot 阶段就被兼容性闸门跳过了。

## 卸载

```bash
dsh plugin --profile web remove dsh-model-quota   # 需要 pnpm
```

没有 pnpm 时：删除 `%DSH_HOME%\profiles\web\node_modules\dsh-model-quota\`，
并从 `cordis.patch.yml` 删除对应 `insert` 条目，重启 `dsh web`。
桌面版：在桌面端的插件面板里卸载，或从 `%DSH_HOME%\profiles\desktop` 的
`dsh.profile.bundles` 与 `node_modules` 中移除，然后重启。

## 许可证

MIT
