# ng Gate 0 真机验证清单

这份清单把 [bootstrap.md](bootstrap.md#gate-0-unverified) 的每条假设变成可执行的步骤。
每条都写明：怎么造场景、看什么输出、判据。验证记录不进仓库（放 `develop/tmp/`）。

前置条件（每条都假设这些成立，不成立先修）：

- 设备：目标 ROM（`com.sprd.engineermode` + `com.iflytek.mdmservice` + `com.iflytek.mdmstore` 齐全），
  SELinux Permissive，USB 调试允许，用户已解锁。
- host：Node.js 20+、adb 在 `PATH`；`ng/` 已构建出签名 release APK。
- `ng/` 下的 `boot/config/installer.json` 与 `boot/config/rewriter.json` 已按 `boot/config.example/` 建好。
- 一条贯穿全程的 logcat：
  `adb logcat -v threadtime | Select-String "tekit-adb|tekit-daemon|tekit-daemon-mdm|AppListSync|app.tekit"`。

| # | 假设 | 验证阶段 |
| --- | --- | --- |
| 0 | （新）`am start -W` 与 UiAutomation 能驱动 vendor 工程模式页面 | 安装前 |
| 1 | 工程模式 shell 里有 `content`，且页面以 uid 1000 跑 `/system/bin/sh /sdcard/tekit/row.sh` | bootstrap |
| 2 | `/sdcard/tekit` 对 helper 可写、对工程模式 shell 可读 | bootstrap |
| 3 | `content insert/update` 以 uid 1000（calling package 为 null）能写 `AppInfoProvider` | bootstrap |
| 4 | provider 拒绝 uid 2000 直写 | bootstrap 后 |
| 5 | 真实 `APP_INFO` 列名与类型和查询/更新名一致 | bootstrap 后 |
| 6 | shell 拥有的 PackageInstaller 会话在 whitelist 命中 tekit 时静默安装 | bootstrap |
| 7 | 先写行再装包，mdmservice 的 `PACKAGE_ADDED` 检查不会踢掉包 | bootstrap 后 |
| 8 | `mdmstore` 采纳 `APP_INFO` 行与白名单同步 | bootstrap 后 |
| 9 | shell 写的无障碍设置能让服务真的绑定，且自动化能到 vendor 页面 | 激活 |
| 10 | `cgroupDetach` 能把 daemon 移出 launcher 的 `pid_<pid>` 组 | 激活 |
| 11 | uid 1000 能调用 bridge 传过来的 `IPackageManager`/`IPackageInstaller` binder | 激活后 |
| 12 | `am start -W ... --es ...APP_CONFIG <base64>` 能把 64 KiB Base64 extra 送到 `MainActivity` | 安装 |
| 13 | 进程启动时 `app-state.json` 不存在可靠标识「全新安装」 | 安装 |
| 14 | `logcat -b all`、`dmesg`、`UsageStats` 前台事件、recents、`getInitialDisplayDensity` 行为如代码所用 | 运行期 |
| 15 | `/data/system_ce/0/snapshots/<id>_reduced.jpg` 对 uid 1000 可读 | 运行期 |
| 16 | （新）应用列表同步全链路：登录态、直连 V7、plan/apply、目录写入 | 运行期 |
| 17 | （新）系统策略 pass 真的落到系统：`允许 DocumentsUI` 开关改变包的 `enabled` 状态 | 运行期 |

---

## 阶段 A：安装前

### A0. 工程模式可被自动化驱动

**造场景**

```powershell
adb shell am start -W -n com.sprd.engineermode/.EngineerModeActivity
adb shell uiautomator dump /sdcard/ui.xml
adb pull /sdcard/ui.xml
```

**看什么**：`ui.xml` 里能否找到 [`EngineerModeNodes`](../activation/src/main/kotlin/app/tekit/activation/EngineerModeNodes.kt)
定位的五样东西：

| 需求 | 选择器依据 |
| --- | --- |
| `DEBUG&LOG` tab | 节点 class 以 `ActionBar$Tab` 结尾，且某个子节点 text 恰好是 `DEBUG&LOG` |
| `Adb shell` 行 | 存在 view id 以 `:id/text_layout` 结尾、text 为 `Adb shell` 的节点，且有 `:id/linearLayout` 祖先 |
| 命令输入框 | view id 以 `:id/adb_shell_cmd1` 结尾 |
| 运行按钮 | view id 以 `:id/start_btn1` 结尾 |
| 按钮标签 | 运行中为 `END`，空闲为 `START` |

**判据**：五个都能在 dump 里按上述规则定位到。任一不满足，先修 `EngineerModeNodes`，不要往下走。
注意 dump 里必须有 view id（UiAutomation 需要 `flagReportViewIds`），否则全部按 id 的查找都会落空。

---

## 阶段 B：bootstrap

一条命令跑完整条链：

```powershell
cd ng
node boot/installer/index.js --config boot/config/installer.json
```

失败时 CLI 会打印失败阶段、主错误、helper 输出和 logcat 尾巴，照下面的分项定位。

### B1 + B2. 脚本通道：`content` 存在、`/sdcard/tekit` 双向可读写

**假设 1、2。**

**看什么**

```powershell
adb shell ls -l /sdcard/tekit
adb shell cat /sdcard/tekit/row.started
adb shell cat /sdcard/tekit/row.status
adb shell cat /sdcard/tekit/row.log
adb shell cat /sdcard/tekit/row-check.log
```

**判据**

- `row.started` 存在，说明页面确实执行了脚本（假设 1 的一半）。
- `row.status` 内容匹配 `rc=0 present=yes`，即为**行命令成功**（假设 3 正面证据）。
- `row.log` 里没有 `content: not found` 或 `Permission denied`，说明 `content` 存在且 uid 1000
  可写 provider（假设 1、2 同时成立）。
- `row-check.log` 里含 `app.tekit`，说明从目录里能读回这一行。

**失败对照**

| 现象 | 含义 |
| --- | --- |
| `row.started` 不存在 | 页面没跑脚本。查 `row.sh` 是否存在、`Adb shell` 是否接受了命令（假设 1 反证） |
| `row.status` 是 `rc=1 present=no` | 行命令失败，看 `row.log` 的 `content` 报错（假设 3 反证） |
| `row.log` 里 `Permission denied` 读 `/sdcard/tekit/row.sh` | 假设 2 反证：`/sdcard` 权限或 SELinux 上下文不对 |

### B3. 写入的确来自 uid 1000 且 calling package 为 null

**假设 3 的关键部分。**

**看什么**：`row.log` 里 `content update` / `content insert` 的返回值与 stderr，以及同时刻的

```powershell
adb logcat -d -v threadtime | Select-String "AppInfoProvider|mdmservice"
```

**判据**：写入返回行数 ≥ 0 且无异常；`mdmservice` 侧日志显示请求来自 uid 1000。若 provider 要求
calling package 非空而拒绝，`content` 会明确报错，这条即反证。

### B4. provider 拒绝 uid 2000 直写

**假设 4。** 这是「为什么必须绕工程模式」的前提；它不成立不是 bug，但说明 helper 可以直接写，
与文档和实现不符。

```powershell
adb shell content update --uri content://com.iflytek.mdmservice.provider.AppInfoProvider/policy `
  --where "PACKAGE_NAME='app.tekit'" --bind RATING:s:5.0
```

**判据**：期望 `SecurityException` / `Permission Denial` / 返回 0 行。若居然成功写入，
记录实际行为——实现需要按真实约束调整。

实测这台 ROM 两种行为都要先知道：

- **引号必须在脚本文件里。** 经 `adb shell` 直接传 `--where "PACKAGE_NAME='app.tekit'"` 会被 vendor shell
  剥掉引号，报 `SQLiteException: no such column: app.tekit`。写一个 `.sh` push 到 `/data/local/tmp/`，
  用 `adb shell sh <脚本>` 跑，引号才保留。
- **写入被静默忽略，不抛异常。** uid 2000 的 `content update` 对同名行改 `MD5`/`RATING` 都返回 `rc=0`，
  之后 `content query` 读回的值完全没变。判据是「读回值未变」，不是「报错」。

### B5. `APP_INFO` 列名与类型

**假设 5。**

```powershell
adb shell content query --uri content://com.iflytek.mdmservice.provider.AppInfoProvider/policy --where "PACKAGE_NAME='app.tekit'"
```

**判据**：输出含 `APP_ID / NAME / PACKAGE_NAME / DOWNLOAD_URL / TYPE / APP_SIGNATURE / MD5 / SIZE /
VERSION_CODE / VERSION_NAME / RATING`，且 `APP_ID=1922656`。类型不符（例如 `VERSION_CODE` 存成字符串）
会让后续 upsert 静默丢字段。

### B6. shell 会话静默安装

**假设 6。**

**看什么**：installer 的 `install` 阶段输出，以及

```powershell
adb shell pm path app.tekit
adb shell dumpsys package app.tekit | Select-String "versionCode|versionName|installerPackageName"
adb shell settings get global install_whitelist
```

**判据**：`pm path` 有输出；`versionCode` 等于 APK 的 55；`install_whitelist` 含 `app.tekit`。
出现 `STATUS_PENDING_USER_ACTION` 即反证（说明装包弹了确认框）。

### B7 + B8. 行先于包、mdmstore 采纳

**假设 7、8。** 这两条是耦合的：行先写、包后装，若 mdmservice 的 `PACKAGE_ADDED` 检查把包踢掉，
App 会在几分钟内消失。

**看什么**

```powershell
# 装完立即、以及等待 5 分钟后再各查一次
adb shell pm path app.tekit
adb shell content query --uri content://com.iflytek.mdmservice.provider.AppInfoProvider/policy --where "PACKAGE_NAME='app.tekit'"
adb shell "run-as com.iflytek.mdmstore ls -l databases 2>/dev/null || true"
```

mdmstore 的数据库没法直接读（不同 UID），改看它的行为：

```powershell
adb shell dumpsys package com.iflytek.mdmstore | Select-String "lastUpdateTime"
```

**判据**

- 5 分钟后 `pm path app.tekit` 仍有输出，即假设 7 成立。
- 首页出现 tekit 或设备管理里能看到它，即假设 8 成立（这是 release blocker，不成立要停）。

### B9 + B11 + B12 + B13. 安装与首装配置

**假设 12、13。** 用一次干净安装验证：

```powershell
adb uninstall app.tekit
adb shell run-as app.tekit ls files 2>$null   # 确认 app-state.json 不存在
node boot/installer/index.js --config boot/config/installer.json
adb logcat -d -v threadtime | Select-String "ProductRuntime|MainActivity"
```

**判据**

- logcat 出现 `applying the installer appConfig`，说明假设 12、13 成立。
- 全新安装时 logcat 就出现 `ignoring installer appConfig: existing state`，说明假设 13 反证。
- 再跑一次 installer（不清数据），应出现 `ignoring installer appConfig: existing state`。

### B10. Binder 跨 uid 可用（安装阶段的一半）

**假设 11。** helper 自己装包就用 shell 会话，不经过 bridge；bridge 的
`IPackageManager`/`IPackageInstaller` 由 daemon 使用，见 D2。

---

## 阶段 C：激活

### C1. 无障碍服务真的绑定

**假设 9 的前半。**

```powershell
adb shell settings get secure enabled_accessibility_services
adb shell settings get secure accessibility_enabled
adb shell am start -n app.tekit/.MainActivity
adb logcat -d -v threadtime | Select-String "EngineerActivation|ActivationController"
```

**判据**：设置的值为 `app.tekit/app.tekit.EngineerModeActivationService` 且 `accessibility_enabled=1`
（这由 helper 写，见 bootstrap 第 8 步）；logcat 出现服务连接并开始激活。

### C2. 工程模式激活能拉起 daemon

**假设 9 的后半。**

**看什么**

```powershell
adb shell pidof tekit-daemon
adb shell cat /proc/$(adb shell pidof tekit-daemon)/cgroup
adb shell ps -A -o USER,PID,NAME | Select-String "tekit-daemon|engineermode"
adb logcat -d -v threadtime | Select-String "tekit-daemon"
```

**判据**

- `pidof` 有输出，且 `ps` 里 UID 是 `u0_a...`（即 1000，不是 shell），即激活成功。
- logcat 出现 `left cgroup ... for .../tekit-daemon`，即**假设 10 正面证据**（见 C3）。
- 60 秒内没出现 `pidof`，即激活失败，看 `EngineerActivation` 标签的自动化步骤日志。

### C3. cgroupDetach 生效

**假设 10。**

```powershell
$pid = adb shell pidof tekit-daemon
adb shell cat /proc/$pid/cgroup
```

**判据**：该 pid 不再位于 `.../pid_<n>` 组，而是位于 `.../tekit-daemon` 组。
即使失败也只是「daemon 跟随 launcher 生命周期」，所以还要验证**存活**：

```powershell
adb shell am force-stop com.sprd.engineermode
Start-Sleep 10
adb shell pidof tekit-daemon
```

**判据**：工程模式进程被杀 10 秒后 daemon 仍在，即假设 10 成立（这是它唯一要证明的东西）。

### C4. 工程模式任务被清理

**看什么**：`adb shell dumpsys activity recents | Select-String "engineermode"`

**判据**：激活完成后 recents 里没有 vendor 工程模式任务。

---

## 阶段 D：运行期

### D1. daemon 与 App 握手

```powershell
adb logcat -d -v threadtime | Select-String "tekit-daemon-bridge|DaemonRegistry|AppBridge"
```

**判据**：出现 attach 成功、session 建立、`system.hello` 的 `daemonVersionCode=55`。

握手成功的另一条可靠证据是 `ProductRuntime` 的 reconcile 摘要，它只在 attach 之后才打：

```
I ProductRuntime: mdm.reconcile: deleted 0, rows 80, missing 0
```

logcat 缓冲小、attach 记录已被冲掉时，用它判断。

### D2. uid 1000 调用 bridge 传过来的契约 Binder

**假设 11。**

**看什么**：只读方法，不写任何东西。

- `system.status` → 状态页显示 daemon/会话/版本。
- `ifly.login` → 状态页或应用列表入口能读到登录态。
- `tasks.recent` → 打开 Dock（长按 Home）能看到最近任务。

**判据**：三者任一报 `PERMISSION_DENIED` 或 `SecurityException`，即假设 11 反证；都能返回即成立。
装包用的 `IPackageInstaller` 属于写路径，放在 D5。

### D3. 应用列表同步全链路（新增）

**假设 16。** 这条是新加的，因为它串了三个未验证环节：登录态读取、直连 V7、plan/apply 写目录。

**步骤**

1. 确认设备已登录 OEM 账号：
   ```powershell
   adb shell content query --uri content://com.iflytek.iflylogin.userdata/cylogin.json
   ```
   应有 `schoolId` / `classId` / `userId` 等字段。为空或没有该 provider，说明假设 16 在第一步就断。

2. 打开 App →「应用」页 →「更新系统应用」卡片 → 点「获取并预览变更」。

3. 观察 logcat：
   ```powershell
   adb logcat -d -v threadtime | Select-String "AppListSync|tekit-daemon-mdm|ProductRuntime"
   ```
   期望出现 `OEM list: N entries, M dropped`
   （[`AppListSync.kt:74-77`](../app/src/main/kotlin/app/tekit/AppListSync.kt#L74-L77)）。

4. 期望弹出变更确认框，按新增/更新/删除分组，每条含版本变化。点「应用所选」。

5. 应用后，daemon 侧应出现
   `applied the application list: +N ~N -N of N uploaded, N planned`
   （[`AppListHandlers.kt:89-93`](../daemon/src/main/kotlin/app/tekit/daemon/mdm/AppListHandlers.kt#L89-L93)）。
   再查询目录确认写入：
   ```powershell
   adb shell content query --uri content://com.iflytek.mdmservice.provider.AppInfoProvider/policy
   ```

**判据**

| 检查点 | 期望 |
| --- | --- |
| 登录态读取 | `cylogin.json` 有 schoolId/classId |
| V7 直连 | logcat 有 `OEM list: N entries`，N > 0；无 TLS 错误 |
| plan 不写 | 变更确认框出现时，目录行数**没有**变化 |
| apply 写 | 应用后目录行数变化，且变化量与结果消息一致 |
| 黑名单 | 加入黑名单的包在确认框里默认不勾选、排在最后 |
| 取消 | 点取消后目录行数无变化，且出现「已取消」 |

**已知风险**：`MdmClient.BASE_URL = "https://api.changyan.com"`，直连不走 VPN/rewriter。
设备若把该域名解析到一台带 mock 的 proxy（`boot/config/rewriter.json` 的 `mocks.queryApplication`
默认对 `queryApplicationByConditionV7` 返回 403），这条会停在 `OEM 服务返回 HTTP 403: Forbidden`。
403 说明请求构建、签名和发送都成功，只是被 mock 拦下；要验 plan/apply 得关掉那条 mock 或换一张网。
连接层失败的表现是 `ConnectException: Failed to connect to ...`，与 403 区分开。

### D4. 日志收集

**假设 14 的一部分。**

1. 系统页 → 日志收集 → 开启，设触发方式为手动。
2. 点「立即采集」，等采集完成打开条目。

**判据**：`adb shell run-as app.tekit ls -R files/logs/items` 有 `<epochMs>-<seq>/` 目录，内含
`logcat.txt`、`dmesg.txt`、`meta.json`；`dmesg.txt` 非空（uid 1000 读 dmesg 是否受限）。

### D5. 安装/卸载走 IPackageInstaller

**假设 11 的写路径。**

1. 准备一个第三方 APK，应用页 →「安装 APK」→ 选择它。
2. 观察 logcat 与 `pm path`。

**判据**：安装成功且无需用户确认（说明 whitelist 与 uid 1000 的 `IPackageInstaller` 都生效）；
卸载同理。任一需要用户点确认，即假设 11 的写路径反证。

### D6. Dock 与缩略图

**假设 15。**

**看什么**：长按 Home 打开 Dock，观察是否有真实任务缩略图还是只有图标。

```powershell
adb shell run-as app.tekit ls /data/system_ce/0/snapshots 2>/dev/null
adb logcat -d -v threadtime | Select-String "Dock"
```

**判据**：出现缩略图，即假设 15 成立。只有图标且 logcat 有读取失败，即反证（这是文档已声明的降级路径，不算阻断）。

### D7. 显示密度

**假设 14 的一部分。**

1. 系统页 → 密度 → 调整 → 应用。
2. 10 秒确认框内点「保留」，再重复一次点「取消」。

**判据**：保留后密度保持；取消后恢复；中途杀 daemon 再重开 App，密度由恢复流程 settle 回原值。

### D8. 系统策略真的落到系统

**假设 17。** 策略 pass 只在 daemon 侧报错是不够的判据：`NoSuchMethodError` 曾经被吞成一条
warning，开关照旧显示「允许」而包其实是禁用状态。所以每条策略都查系统侧的真实值。

**看什么**

```powershell
# 关掉「允许 DocumentsUI」，等一个 pass（10 秒）
adb shell dumpsys package com.android.documentsui | Select-String "enabled="
# 再打开，再查一次
```

**判据**

- 「允许 DocumentsUI」关 → `enabled=0`（`pm list packages -d` 里出现 `com.android.documentsui`）。
- 打开 → `enabled=1`。
- 两者都跟随开关，即假设 17 成立。只有开关变化、系统值不动，说明 binder 调用失败但被吞掉了。
- `adb logcat -d -b all | Select-String "tekit-daemon-ensure"` 应为空：`Ensurer` 只在失败时打日志。

---

## 阶段 E：自更新与整体卸载

### E1. 自更新

```powershell
adb shell dumpsys package app.tekit | Select-String "versionCode"
```

App → 系统页 → 自更新 → 选新版本 APK。

**判据**：装完后 `versionCode` 变化，daemon 从新的 `sourceDir` 重启（logcat 有 restart 记录），
`app-state.json` 的 `update` 落到 `COMPLETE`。

### E2. 整体卸载

App → 系统页 → 卸载。

**判据**

- `uninstall_apps`：托管包全部消失。
- `mdm_rows`：目录里 tekit 和托管包的行消失。
- `mdm_policy`：`install_whitelist` 不再含 tekit。
- `system`：无障碍组件、always-on VPN、assistant、persistent app 列表恢复。
- `uninstall_self`：`apm path app.tekit` 无输出。

---

## 记录方式

每条记录 `假设编号 / 结果（成立/反证/无法验证）/ 证据（命令 + 关键输出）`。放
`develop/tmp/gate0-<日期>.md`，不提交。

反证的条目要么改实现、要么改文档承认现状——不要留一条「文档说这样、实际那样」的假设。

## 操作提示

- **点按坐标**：`adb shell input tap` 用的是屏幕当前方向的像素坐标。设备会自动转成横屏
  （`mCurrentRotation=ROTATION_90`），此时截图是 1920×1200、坐标和竖屏完全不同。先
  `adb shell settings put system accelerometer_rotation 0` + `settings put system user_rotation 0`
  固定竖屏，再按 1200×1920 截图取坐标；开关的真实 bounds 用 `uiautomator dump` 里的
  `checkable="true"` 节点读，别靠肉眼看截图估。
- **`uiautomator dump` 会失败**：有动画或持续日志时返回 `ERROR: could not get idle state` 或
  `null root node`。改用 `screencap -p` 拉图看，或重试一次。
- **`adb` 全路径**：这台机器上裸 `adb` 不在 `PATH`，用 `D:\Android Studio Sdk\platform-tools\adb.exe`。
  PowerShell 里也不要给 `$pid` 赋值——它是只读自动变量。
- **重启换新 APK**：重装后仍在跑的 daemon 是旧代码，shell（uid 2000）杀不掉 uid 1000 的进程。
  要么重启设备，要么让 App 自己退出 daemon。
