# nyaterm-bridge

> English: run AI commands in real NyaTerm terminal sessions, reusing the connections, groups and jump hosts already configured there, gated by a per-workspace allowlist.

让 AI 在 **NyaTerm 的真实终端会话**里执行命令（你能实时看到整个过程），并按**工作区**限制它可以用哪些 NyaTerm 分组和主机。

这是 dsh-remote 的互补件，不是替代品：

- **dsh-remote**：文件读写 / workspace 镜像 / SFTP 同步 → 继续用它。
- **nyaterm-bridge**：命令执行 → 走 NyaTerm。

## 为什么走 NyaTerm

命令不是丢进一个临时 shell，而是落在你已经在用的 NyaTerm 里，因此能直接复用它的资产、审批和留痕能力：

- **复用现成连接**：分组、跳板机、SSH / 串口 / SFTP、本地终端都是 NyaTerm 里已经配好的。AI 不用另维护一套连接配置，也不会绕开你现有的跳板链路。
- **真实终端、可观察可批准**：命令在 NyaTerm 标签页里执行，过程和输出实时可见；NyaTerm 的 External MCP 权限模式（`confirm` / `auto` / `full_access`）决定是否需要人工批准。
- **审计与回看**：MCP 调用会进入 NyaTerm 的审计日志；在 NyaTerm 里开启会话录制/保留后，AI 执行的每条命令和输出都留在会话记录里，事后可以查，适合复盘和审计。
- **白名单叠加**：工作区 allowlist 决定 AI 只能碰哪些分组、主机和连接，和 NyaTerm 自己的权限模型是两层独立的闸。

## 安装

需要 **NyaTerm 2.0.x（正式版）**，并在 NyaTerm 里打开 **设置 → External MCP**；DSH 侧建议 0.2.1 及以上。

- **插件市场**（`dshmarket`）：在 DSH 的 **插件 → 插件市场** 里搜索 `nyaterm-bridge`，一键安装。
- **从 GitHub 源码**：DSH 插件页 → **添加插件** → **安装第三方插件**，填 `github:visualcjy/nyaterm-bridge`；或

  ```sh
  dsh plugin --profile web add github:visualcjy/nyaterm-bridge
  ```

  普通 `dsh web` 把 `web` 换成自己的 profile；桌面端的 profile 由应用管理，请在界面里安装。
- 装好后打开 设置 → **NyaTerm 白名单**，确认「MCP 程序位置」指向本机的 `nyaterm-mcp`（通常自动检测即可）。

## 为什么不让 DSH 直接挂 NyaTerm 的 MCP

NyaTerm 自带 `nyaterm-mcp` 桥接。若用通用的 `@deepseek-ai/dsh-mcp-client` 挂它，它的原始工具会以 `mcp__nyaterm__*` 注册到 `ctx.tools`，**模型可以直接调用，绕过任何工作区校验**。

本插件因此**自己持有 MCP 连接**，只注册下面这套 `nt_*` 工具。原始工具永远不进工具表，**没有绕过面**。

## 工具

**会话与命令**

| 工具 | 作用 | 读/写 |
|---|---|---|
| `nt_connections` | 列出 NyaTerm 已保存连接与**分组路径** | 只读 |
| `nt_workspace` | 解释当前工作区的 allowlist 判定结果 | 只读 |
| `nt_sessions` | 列出会话、默认会话、所属连接（`sourceConnectionId`）与终端状态 | 只读 |
| `nt_status` | 诊断桥接/发现文件/权限模式/NyaTerm 版本/工具清单 | 只读 |
| `nt_open` | 从已保存连接**打开一个真实 NyaTerm 标签页**，可 `reuse_or_create` 复用已有标签页 | 写入 |
| `nt_exec` | **同步**执行命令并返回输出；给 `sessionId` 走现有会话，给 `connectionId` 则自动打开/复用该连接的可见标签页再执行 | 写入 |
| `nt_output` | 读取该会话最近的、已去 ANSI 的输出 | 只读 |

**异步任务（NyaTerm 2.0.x）**

| 工具 | 作用 | 读/写 |
|---|---|---|
| `nt_job_start` | 起一个后台任务：`connectionId` 默认 `mode="pty"` 在该连接的**可见标签页**里跑（可被录制），`mode="channel"` 走隔离的 `ssh_exec` 通道（无 tab、不录制、抗忙标签页）；`sessionId` 走现有终端。NyaTerm 2.0.6 起支持 `waitMs`（默认 ssh_exec 等 15s、inline 不等），等待结果会直接带回首批输出 | 写入 |
| `nt_job_poll` | 增量读取任务输出与状态（插件记住 offset，`eof` 不代表结束） | 只读 |
| `nt_job_stop` | 中断任务（`accepted` 不等于已退出，需再 poll 确认） | 写入 |

**远端文件（SFTP，NyaTerm 2.0.x）**

| 工具 | 作用 | 读/写 |
|---|---|---|
| `nt_fs_home` | 远端 home 目录 | 只读 |
| `nt_fs_list` | 列目录（类型/权限/属主/大小/时间） | 只读 |
| `nt_fs_stat` | 路径元数据 | 只读 |
| `nt_fs_read` | 读文本文件（单次上限 64 KiB，NyaTerm 不会截断超过上限的文件） | 只读 |
| `nt_fs_write` | 写文本文件（上限 1 MiB），支持 `expectedHash` / `expectedMtime` / `expectedSize` / `force` 冲突保护 | 写入 |
| `nt_fs_mkdir` / `nt_fs_rename` | 建目录 / 改名或移动 | 写入 |
| `nt_fs_delete` | 删除文件或目录（**必须 `confirm=true`**） | 写入 |
| `nt_fs_chmod` | 改权限 | 写入 |
| `nt_fs_upload` | 把 NyaTerm 主机上的一个本地文件**后台上传**到远端；默认本地源必须在当前会话工作区内，`allowUploadOutsideWorkspace` 可放开任意绝对路径；支持 `overwrite`、`idempotencyKey` | 写入 |
| `nt_fs_download` | 把远端一个普通文件**后台下载**到 NyaTerm 主机上的本地文件；默认本地目标必须在当前会话工作区内，`allowDownloadOutsideWorkspace` 可放开任意绝对路径；`overwrite` 默认 false，成功才替换目标 | 写入 |
| `nt_fs_read_image` | 读取远端 PNG/JPEG/WebP 图片并作为**内联图片**返回（≤1 MiB、≤16 MP）；需要模型支持图片输入 | 只读 |
| `nt_fs_transfer_status` | 上传/下载进度与最终状态（`completed` 才算完成，字节数不是完成证据） | 只读 |
| `nt_fs_transfer_cancel` | 取消上传或下载（上传可能残留部分远端文件；下载失败/取消保留原目标） | 写入 |

**大结果分页**

| 工具 | 作用 | 读/写 |
|---|---|---|
| `nt_output_read` | 按 `outputId` + `offset` 续读 NyaTerm 包装过的超大结果 | 只读 |

所有 `nt_fs_*` 与 `nt_job_start` 都接受 `sessionId`（已打开会话）或 `connectionId`（已保存连接，NyaTerm 走独立 `ssh_exec` 通道，不需要开 tab），二选一。

典型流程：

- 同步执行：`nt_connections` → `nt_open` → `nt_exec` → `nt_output`
- 长任务：`nt_job_start`（`connectionId`）→ 反复 `nt_job_poll` → 需要时 `nt_job_stop`
- 改远端文件：`nt_fs_read` → 修改 → `nt_fs_write`（带 `expectedHash`）→ 需要时 `nt_fs_stat` 复核

## 前置条件

1. **NyaTerm 2.0.x（正式版）→ 设置 → 打开 External MCP**。`nt_job_*` 与 `nt_fs_*` 需要 2.0.x 提供的 `terminal_start` / `sftp_*`；更老的 NyaTerm 上它们会失败，`nt_status` 会列出缺失的工具。插件靠 NyaTerm 写出的发现文档连接：
   - `~/.nyaterm-preview/mcp/discovery.json`（NyaTerm Preview）
   - `~/.nyaterm/mcp/discovery.json`（NyaTerm 正式版）
   - 也接受环境变量 `NYATERM_MCP_DISCOVERY` 或配置项 `discoveryFile`。
2. NyaTerm 里至少有一个 SSH 连接。
3. **NyaTerm 不能被锁屏/最小化**：批准提示落在 NyaTerm 窗口里，窗口不可用时命令会卡住或失败。

## 权限模型（三层）

1. **NyaTerm 侧**：External MCP 的 `permission_mode`（`confirm` 弹窗逐条批准 / `auto` 直接执行）与 `session_scope`。这是最后一道闸。
2. **allowlist**：本文件与插件配置里的「工作区 → 分组/主机」映射。**未列出的工作区默认拒绝**。
3. **守卫 `ctx.tools.guard()`**：对所有 `nt_*` 调用做**单调**同步复核，返回的拒绝无法被后续监听器翻盘。`observe: true` 的工作区还会顺带拦掉无关工具。

allowlist 的读写操作一律走**工具体内已 await 的校验**做主判，守卫只作兜底（守卫是同步的，拿不到连接列表）。

## 配置 allowlist

**首选在图形界面里改**：DSH 设置 → **NyaTerm 白名单**（客户端插件，页面左右栏与「远程工作区」同一位置）。它从 NyaTerm 实时拉取分组/连接，工作区从 DSH 的工作区列表里选，保存后立即生效。同一个页面里的「MCP 程序位置」用来指定 `nyaterm-mcp`（见下节）。

底层是一个 JSON 文件，位置由 `storeDir` 决定；为空时默认 **`<home>/.dsh/nyaterm-bridge/`**（全局、与任何工作区和进程 cwd 无关；每个用户落在自己的 home 下，Windows 同理。注意配置里的 `~` 不会被展开）。**不要在共享配置里写死某个用户的路径**：

```
~/.dsh/nyaterm-bridge/allowlist.json
```

**每次工具调用都重新读**，所以改完直接重试即可，无需重启。写入走 tmp + rename 原子替换。

```json
{
  "workspaces": {
    "/Users/you/project": {
      "connections": ["2bf46e9f-…"],          // 可读写
      "observeConnections": ["c4bb63a6-…"],   // 只读
      "groups": [], "hosts": [],
      "observeGroups": [], "observeHosts": [],
      "observe": false
    },
    "C:/work/lab-*": { "observe": true }
  }
}
```

- `groups` / `hosts` / `connections`：授予**可读写**；平行的 `observeGroups` / `observeHosts` / `observeConnections`：授予**只读**。
- **可写** = 能 `nt_open` 开会话、能 `nt_exec` 执行命令；**只读** = 能开会话、能 `nt_output` 读输出，但**不能执行命令**（想完全禁止就连这条规则都别给）。
- `observe: true`：整个工作区只读，覆盖上面所有授予。
- 优先级：**连接 id > 主机名 > 分组**；同一层级里「只读」赢。所以"汉腾整组只读、只给管理服务器37开读写"写一条规则即可。
- 匹配规则：`*` = 单层路径，`**` = 任意深度；**多个模式命中时长者优先**。反斜杠与 `/` 等价（Windows 路径可直接写），Windows 盘符大小写不敏感（统一大写）。
- 未列出 → **拒绝**（除非插件配置 `defaultObserveOnly: true`，那时降级为只读：可开会话/读输出，不能执行）。

## 设置 MCP 程序位置

`nyaterm-mcp` 和 NyaTerm 一起安装，路径随**安装方式**和**用户**变化：

- Windows 普通用户装载在各用户的 `%LOCALAPPDATA%\Programs\NyaTerm\nyaterm-mcp.exe`，管理员安装才在 `Program Files`；
- macOS 可能是 `/Applications/NyaTerm.app/…`，也可能是 `~/Applications/…`；
- Linux 走 PATH，AppImage 的挂载点每次运行都不同。

所以插件**不写死路径**，按下面的顺序解析：

1. **已保存设置** —— `allowlist.json` 里的 `bridgeExecutable`（最高优先级，每个用户各自保存）；
2. 插件配置里的 `bridgeExecutable`（部署级默认值）；
3. **自动检测** —— 平台候选路径（macOS `/Applications` + `~/Applications`；Windows `%LOCALAPPDATA%\Programs` + `%PROGRAMFILES%`；Linux `/usr/bin`、`/usr/local/bin`）→ PATH。

图形界面：DSH 设置 → **NyaTerm 白名单** → **MCP 程序位置**。

- 直接填完整路径（支持贴带引号的路径、`~`、`%LOCALAPPDATA%` 这类变量）；
- 「自动检测」扫描本机已安装的 `nyaterm-mcp`，点一下就能选用；
- 「恢复自动」清空覆盖，回到自动检测。

**保存后立即生效**：下一次 `nt_*` 调用会按新路径重新拉起 bridge，不需要重启 DSH。保存时会校验文件确实存在、是普通文件、可执行（Windows 只查存在），并且文件名必须是 `nyaterm-mcp` / `nyaterm-mcp.exe` —— 设置页因此不会变成“随便启动任意程序”的入口。

底层就是 allowlist 存储文件里的一个键（留空或删除 = 自动）：

```json
{
  "bridgeExecutable": "C:\\Users\\me\\AppData\\Local\\Programs\\NyaTerm\\nyaterm-mcp.exe",
  "workspaces": { "...": {} }
}
```

`nt_status` 会显示最终选中的路径、来源（saved setting / plugin config / auto-detect）以及路径校验结果。

## 插件配置（`cordis.patch.yml`）

```yaml
- insert:
    - id: nyaterm-bridge
      name: 'nyaterm-bridge'
      config:
        enabled: true
        enforceAllowlist: true
        defaultObserveOnly: false
        # 一般不用写：默认 <home>/.dsh/nyaterm-bridge（每个用户各自一份）。
        # 只有要挪位置时才填绝对路径；`~` 不会被展开。
        # storeDir: /home/you/.dsh/nyaterm-bridge
        # bridgeExecutable: 部署级默认路径；留空 = 自动检测（用户可在设置页覆盖）
        # discoveryFile: /home/you/.nyaterm/mcp/discovery.json
        # allowOtherTools: true
        # observeTools: []
        # workspaces: {}   # 内联 allowlist，优先级高于 allowlist.json
```

## 跨平台（macOS / Windows / Linux）

插件本身**不含原生模块**，宿主逻辑全部用 node 内置模块，客户端半是纯 DOM。平台差异集中在「找 bridge」和「路径匹配」两处，已做处理：

| 事项 | 做法 |
|---|---|
| bridge 定位 | 设置页的 `bridgeExecutable` → 插件配置的 `bridgeExecutable` → 平台候选表 → **PATH 查找**（`nyaterm-mcp[.exe]`）。候选表：macOS `/Applications` 与 `~/Applications` 两个 `.app`；Windows `%LOCALAPPDATA%\Programs\NyaTerm( Preview)\nyaterm-mcp.exe` 与 `%PROGRAMFILES%\…`；Linux `/usr/bin`、`/usr/local/bin`、`/opt/NyaTerm`、`~/.local/bin` |
| discovery 目录 | 用 `os.homedir()`（Windows GUI 进程通常没有 `HOME`），`~/.nyaterm` 与 `~/.nyaterm-preview`；bridge 路径里含 "Preview" 时优先 `~/.nyaterm-preview`，否则优先 `~/.nyaterm`（正式版） |
| PATH 上的 `.cmd/.bat` | Windows 上通过 `cmd.exe /d /s /c "…"` 启动；`.exe` 直连不经 shell（避免含空格路径被拆） |
| 工作区 glob | pattern 与 cwd 都归一化为 `/`、去掉尾部分隔符、Windows 盘符统一大写；`*` 不跨分隔符、`**` 跨任意层 |
| 大小写 | 匹配保持**大小写敏感**（文件系统不敏感时，大小写不符会变成拒绝而不是放行，是安全方向） |

**Windows / Linux 上不必提前知道安装路径**：默认按平台候选位置和 PATH 自动找；如果某个用户装在自定义目录（`D:\tools\NyaTerm\…`），让他打开 设置 → NyaTerm 白名单 → MCP 程序位置 填一次即可，该值只存在他自己的 `allowlist.json` 里。`nt_status` 会显示实际解析到的路径、来源与 discovery 位置。

```yaml
# 一般不用写：留空即自动检测；个别用户装在别处时，在 设置 → NyaTerm 白名单 → MCP 程序位置 里指定。
# macOS（示例）
# bridgeExecutable: /Applications/NyaTerm.app/Contents/MacOS/nyaterm-mcp
# Windows（每个用户不同，建议在设置页填）
# bridgeExecutable: C:\Users\<you>\AppData\Local\Programs\NyaTerm\nyaterm-mcp.exe
# Linux（AppImage 每次挂载点不同，留空走 PATH）
# bridgeExecutable: /usr/bin/nyaterm-mcp
```

## 可见性与录制

- **默认走标签页**：`nt_exec connectionId` 与 `nt_job_start connectionId`（`mode="pty"`）都会先打开/复用该连接的标签页，命令在真实终端里执行——看得见、会进入该 shell 自己的历史、也才有资格被 NyaTerm 的会话录制捕获。同一连接只保留一个标签页（NyaTerm 按连接复用）。
- **隔离通道**：`nt_job_start mode="channel"` 用 NyaTerm 的 `ssh_exec` 通道，不占标签页、不受"标签页里跑着全屏程序"影响，适合长时间无人值守任务；代价是**没有标签页、不会被会话录制**，也不继承交互 shell 的环境。把插件配置 `allowUnrecordedJobs` 设为 `false` 可以直接禁掉这条通道，让所有任务都只能走可录制的标签页。
- **默认策略**：连接目标默认 `mode="pty"`（标签页、可录制）；`mode="channel"` 只在**用户明确要求“无人值守 / 不录制”**时使用，工具描述里已写明。插件配置 `allowUnrecordedJobs` 默认 `true`；如需彻底禁掉这条通道，把它设为 `false`。
- **录制由 NyaTerm 的「自动录制新会话」开关决定**：标签页是前提；开关打开时（本机当前开启，`recording.auto_start: true`，保存到 `/Users/apple/Documents/Logs`），标签页里的命令会以 `[INPUT]` / `[OUTPUT]` 加时间戳落盘；`ssh_exec` 通道无论开关如何都不会有录制文件。
- **标签页会被复用**：`session_open` 用 `reuse_or_create`，同一连接重复调用不会堆出多个 tab；NyaTerm MCP 没有关闭会话的工具，标签页需要手动关闭。

## 已知限制

- **NyaTerm 的 MCP 不返回主机明细**（host/port/username 被刻意隐藏）。所以 allowlist 只能按分组路径、连接 id、连接名称来写。
- **NyaTerm 的 MCP 没有关闭会话的工具**，`nt_open` 开出来的标签页需要你手动关闭。
- **allowlist 生效时，`nt_exec` / `nt_job_start` / `nt_fs_*` 必须给出目标**：`sessionId`（已打开会话）或 `connectionId`（已保存 SSH 连接）。不给就无法判断目标连接，插件会拒绝——这是刻意的。
- **NyaTerm 2.0.x 的会话是 `send_only`**：命令进入现有标签页，cwd / 环境变量在多次调用间延续；如果标签页里正跑着全屏程序，`nt_exec` 会超时且没有输出。长任务请用 `nt_job_start` + `connectionId`（独立 `ssh_exec` 通道，不碰标签页）。
- **NyaTerm 的公共 MCP 执行模式设置会覆盖默认 backend**：NyaTerm 2.0.6 起，执行方式设为“后台”时 `nt_exec` 改走 SSH exec，**不再继承交互 shell 的 cwd/环境**；`nt_job_start` 也可以用 `waitMs`（0–30000，0 立即返回）控制等待首批输出的时长，实际 backend 以返回值为准。
- **中断内联终端里的任务**：`nt_job_stop` 会对 `inline_pty` 任务发中断，NyaTerm 可能把该终端标记为需要恢复（`recovery_required`），需要你在 NyaTerm 的标签页菜单里确认恢复后才能继续在那个会话执行。
- **SFTP 需要目标支持 SFTP**（SSH/SFTP 连接）。本地终端、串口连接用 `connectionId` 会被拒绝，请改用 `sessionId` 或换 SSH 连接；NyaTerm 侧也可能回 `permission_denied`。
- **组规则只能由工具主体校验**，守卫只认显式 connectionId。也就是说 `nt_open` 的越权拦截以主体为准。
- **上传会读取 NyaTerm 主机上的本地文件**：默认只允许当前会话工作区内的常规文件（解析符号链接后判断），配置 `allowUploadOutsideWorkspace: true` 才允许任意绝对路径；开启后请确认你接受“模型可读取本机任意可读文件并发送到允许的远端主机”。上传是后台上传，失败/取消可能留下部分远端文件，部署类场景建议先传临时文件名再改名。
- **下载会写 NyaTerm 主机上的本地文件**：默认只允许当前会话工作区内（解析父目录/已存在文件的符号链接），配置 `allowDownloadOutsideWorkspace: true` 才允许任意绝对路径；已有文件默认拒绝覆盖，只有完整成功才替换目标。
- **图片读取**需要 DSH 的 attachments 服务和当前模型声明支持图片输入（与内置 `read_image` 相同的门槛）；NyaTerm 需要 2.1.2+，下载需要 2.1.1+。
- **`jobId` / `outputId` / 上传 `jobId` 只在本次插件进程内有效**：插件重启后不再认领旧 id（无法再向 allowlist 证明它属于哪个连接），需要重新 `nt_job_start`。
- NyaTerm 重启后端口和 token 会变，插件会重新读发现文档并重连（同一路径下自动完成）。

## 更新记录

### 0.6.0

- 适配 NyaTerm 2.1.6（2.1.1–2.1.6 的 MCP 变更）：
  - 新增 `nt_fs_download`：远端文件 → NyaTerm 主机本地文件的后台下载（`overwrite` 默认 false、`idempotencyKey`、`jobId`）；默认本地目标限制在当前会话工作区内，新增配置 `allowDownloadOutsideWorkspace`（默认 `false`）放开任意绝对路径。
  - 新增 `nt_fs_read_image`：远端 PNG/JPEG/WebP 作为 DSH 内联图片返回；需要 attachments 服务与支持图片输入的模型路由（与内置 `read_image` 相同）。
  - `NyaTermMcpClient.callTool` 保留原始 content parts（含 `type:"image"`），不再只取 text。
  - `nt_fs_transfer_status` / `nt_fs_transfer_cancel` 同时适用于上传和下载；`nt_status` 增加 `downloads:` 行。
- 2.1.1 的 MCP 上传取消卡死修复（issue #1477）在 2.1.6 上已验证生效。

### 0.5.0

- 适配 NyaTerm MCP 2.1.0 新增的三个工具：
  - `nt_fs_upload`：NyaTerm 主机本地文件 → 远端文件的后台上传（`overwrite`、`idempotencyKey`、`jobId`）。
  - `nt_fs_transfer_status` / `nt_fs_transfer_cancel`：上传进度与取消，按插件签发的 `jobId` 校验归属。
  - 默认只允许上传**当前会话工作区内**的本地文件；新增配置 `allowUploadOutsideWorkspace`（默认 `false`）放开任意绝对路径。
- 上传按目标连接走 allowlist；`nt_status` 增加 `uploads:` 行，并列出桥接有、但插件未暴露的工具（当前无）。

### 0.4.0

- **执行路径改为“可见优先”**：
  - `nt_exec` 新增 `connectionId`：插件自动打开/复用该连接的标签页再执行，等价于 `nt_open` + `nt_exec`，不再需要模型先手动开会话。
  - `nt_job_start` 新增 `mode`（`pty` 默认 / `channel`）；连接目标默认在可见标签页里跑，`mode="channel"` 仍保留隔离的 `ssh_exec` 通道。插件配置新增 `jobMode`（默认 `pty`），可整体切回 `channel`。
  - 同一连接只复用同一个标签页（实测 `session_open reuse_or_create` 幂等）。
- `nt_status` 增加 `job execution` / `unrecorded jobs` 两行，说明当前策略与可录制性；`nt_job_start` 结果首行带 `backend=`，pty 还会带 `runs in tab sessionId=…`，被强制成 ssh_exec 时输出 WARNING。
- 策略：默认 pty；`mode="channel"` 仅限用户明确要求“无人值守 / 不录制”时使用（工具描述已写明），`allowUnrecordedJobs` 默认 `true`（可硬禁）。
- 文档补充“录制由 NyaTerm 的「自动录制新会话」开关决定；`ssh_exec` 通道永远没有录制文件”的说明（本机已开启，实测 pty 命令落盘、channel 命令不落盘）。

### 0.3.0

- 适配 NyaTerm MCP 2.0.6：
  - `nt_job_start` 支持 `waitMs`（0–30000，仅 2.0.6+ 会转发；老版本会明确报错），并把“等待型”返回里的首批输出直接呈现给模型，同时把 offset 记到 `nextOffset`，后续 `nt_job_poll` 不会重复。
  - `nt_job_start` 的说明更新：NyaTerm 的执行模式设置可能强制 inline/背景，实际 backend 以返回值 `backend` 为准。
  - `nt_exec` 的说明补充：执行模式设为“后台”时走 SSH exec，不继承交互 shell 的 cwd/环境。
  - `nt_status` 增加 `waitMs` 能力与执行模式说明；`terminal_start` 首次 `tools/list` 即为 19 个工具（2.0.6 修复了此前首次 16 个的怪癖）。
- 版本对齐：插件 0.3.0 仍兼容 NyaTerm 2.0.5（不传 `waitMs` 时行为不变）。

### 0.2.0

- 补齐 NyaTerm MCP 2.0.x 的全部工具面：
  - 异步任务：`nt_job_start` / `nt_job_poll` / `nt_job_stop`（`connectionId` 走 `ssh_exec`，`sessionId` 走 `inline_pty`）。
  - 远端文件：`nt_fs_home` / `nt_fs_list` / `nt_fs_stat` / `nt_fs_read` / `nt_fs_write` / `nt_fs_mkdir` / `nt_fs_rename` / `nt_fs_delete` / `nt_fs_chmod`。
  - 大结果分页：`nt_output_read`；`nt_output` 会自动解开 `outputId` 包装。
- `isError` 不再被忽略：NyaTerm 的 `{code, message}` 一律转成工具错误（`scope_denied` / `permission_denied` / `conflict` / `execution_failed` 等），`nt_open` 不会再在失败时报"已打开"。
- `resolveSession` 优先使用 NyaTerm 的 `sourceConnectionId`，用户手动打开的标签页也能精确校验；会话名匹配只作旧版本兜底。
- `nt_open` 支持 `mode=reuse_or_create` 与 `idempotencyKey`；`nt_exec` 支持 `idempotencyKey`。
- `nt_status` 增加 NyaTerm 版本、必需/可选工具清单，并修正了"命令不在标签页显示"的过期说明。
- `nt_sessions` 显示 `sourceConnectionId`、终端状态与任务状态。
- 安全约束：`jobId` / `outputId` 必须由插件自己签发并映射回允许的连接，未认领的 id 一律拒绝；`nt_fs_delete` 需 `confirm=true`；只读工作区会拦下所有任务与 SFTP 写操作。
