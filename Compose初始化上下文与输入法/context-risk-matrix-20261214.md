# Compose Context 风险矩阵真机复现报告

日期：2026-12-14

第一轮测试分支：Core / Sample 均为 `test/context-risk-matrix-20261214`

第二轮测试分支：Core / Sample 均为 `test/context-risk-embedded-ui-extension-20261214`

生产修复分支：保持原状，未修改、未重建、未提交

本次在输入法 `InputMethodExtensionContext` 之外，又增加了第二类非 `UIAbilityContext` 场景：
`ShareExtensionAbility` 提供的 `UIExtensionContext`。因此本报告现在覆盖两类真实扩展 Context：

| Context 场景 | 宿主 | 验证范围 |
| --- | --- | --- |
| 输入法 Context | `InputMethodExtensionContext` | R3–R8 |
| 分享扩展 Context | `UIExtensionContext` | R3–R8 |

## 1. 结论

本次从源分支创建独立测试分支，在当前在线设备上完成了场景类 Context 风险验证。

| 编号 | 场景 | 结果 | 结论 |
| --- | --- | --- | --- |
| R3 | `abilityInfo.bundleName` | **稳定崩溃** | 输入法初始化直接 TypeError，进程退出 |
| R4 | `WindowStage` 被当作必有对象 | **稳定崩溃** | 输入法 Panel 没有 WindowStage，调用 `undefined.on` 退出 |
| R5 | Density 依赖 `getContext(this)` | **触达旧路径，当前未崩溃** | 当前 IME Context 能读到配置，但来源仍是隐式全局 Context，属于潜伏耦合 |
| R6a | LocaleProvider `startAbility` | **当前设备成功** | 打开“选择打开方式”，原“必失败”假设不成立 |
| R6b | 剪贴板授权/降级 | **受限权限无法作为普通 HAP 安装验证** | 未声明权限时静默降级；未发现崩溃 |
| R7 | Share 保存并调用 `UIAbilityContext` | **输入法 Context 失败，普通 UIAbility 成功** | `ShareKit` 在 IME 下返回 202，对照 UIAbility 正常拉起分享面板 |
| R8 | Camera 使用全局 `getContext()` 强转 | **输入法 Context 失败，普通 UIAbility 成功** | IME 下相机枚举成功，但权限申请因 Context 类型转换失败；UIAbility 正常弹权限框 |

R7、R8 已通过同一 HAP、同一份 Core 代码、普通 `UIAbilityContext` 对照组排除设备或 API 普遍不可用的干扰。

## 2. 场景筛选口径

风险总览中的 R1/R2 是跨模块共同机制，R3–R8 是可直接触发或可观测的独立场景。

- R1“任意 Context 强转”和 R2“服务 API 固定 UIAbilityContext”是 R3–R8 的共同原因，不单列为独立用例。
- R9 是编译期类型边界问题，没有独立的用户操作路径。
- R10 是重复监听与生命周期收敛问题。
- R11 是销毁清理覆盖不完整问题。
- R12 是能力快照与业务预判问题。
- R13 是全局 `getContext()` fallback 的来源不唯一问题。

R10–R13 不属于本次“用户操作触发一个独立场景”的矩阵，未包装成伪场景；它们仍应在生命周期、并发和可观测性测试中单独覆盖。

## 3. 分支与代码

| 仓库 | 源基线 | 测试提交 |
| --- | --- | --- |
| Core | `develop-1.9.2-OH` / `ce1636abe6d38217d38802b87fbec00bdc63af9a` | `423cf3a1e612497e079fde183408b5b323146bf3` |
| Sample | `develop` / `a224386dbde5ea54289f5c843244944b212afbcd` | `3d4e652e003072f258f879973baaa1daffc266de` |

工作树：

```text
.worktrees/kmp-cmp-test-demo/compose-multiplatform-core
.worktrees/kmp-cmp-test-demo/context-risk-matrix-20261214
```

两个提交均为本地提交，未 push。

### Core 测试隔离

- R3：测试分支用 `applicationInfo.name` 绕过首个 `abilityInfo.bundleName` 崩溃，便于继续执行 R4–R8。
- R4：`WindowStageManager` 在启动、查询窗口、刷新率、销毁等路径增加空值保护。
- 新增 `ContextRiskTestBridge.ets`，从真实输入法 Context 触发 Density、Locale、Share、Camera 旧路径。

这些改动只用于复现，不是最终生产修复。

### Sample 测试入口

- 输入法面板增加 R5、R6a、R6b、R7、R8 按钮。
- 普通页面增加 `CTRL-R7`、`CTRL-R8` 对照组。
- 测试清单临时声明 CAMERA 权限。
- `READ_PASTEBOARD` 是受限权限，安装时报 `9568289 / grant request permissions failed`，因此未保留该权限声明。

## 4. 用户视角复现流程

```text
启动 com.tencent.compose
  -> 进入 keyboard-type 页面
  -> 点击用户名输入框
  -> CMP 输入法弹出
  -> 点击 R5 / R6a / R6b / R7 / R8

普通 UIAbility 对照：
  -> 返回 Compose 首页
  -> 点击 CTRL-R7 / CTRL-R8
```

当前设备为 1308×2880，自动化使用的主要坐标：

| 操作 | 坐标 |
| --- | --- |
| 首页 keyboard-type | `(220, 2080)` |
| 用户名输入框 | `(650, 542)` |
| R5 | `(140, 1942)` |
| R6a | `(397, 1942)` |
| R6b | `(654, 1942)` |
| R7 | `(911, 1942)` |
| R8 | `(1168, 1942)` |
| CTRL-R7 | `(725, 2250)` |
| CTRL-R8 | `(1067, 2250)` |

坐标只适用于当前屏幕尺寸，报告中的布局 JSON 可重新定位。

## 5. 真机结果

设备：HUAWEI Pura 90 Pro Max，`SCA-AL00 7.0.0.130`，序列号 `6WX0126131000878`。

包名：`com.tencent.compose`。

渲染后端：Skia。

构建模式：release。

### R3：`abilityInfo.bundleName`

输入法进程执行 Compose 初始化时出现：

```text
TypeError: Cannot read property bundleName of undefined
at init (.../ComposeMessengerServices.ts:100)
at onAppear (.../ComposeComponentHost.ts:175)
at aboutToAppear (.../skiarender/Compose.ts:402)
```

Faultlogger：

```text
Process name: com.tencent.compose:inputMethod
Reason: TypeError
Error message: Cannot read property bundleName of undefined
```

证据：

- `artifacts/reports/context-risk-matrix-20261214/fault-detail-r3.txt`
- `artifacts/reports/context-risk-matrix-20261214/r3-direct-extension-hilog.txt`
- HAP：`20261214003656_Context风险矩阵-基线-R3_release_E.hap`

### R4：`WindowStage`

绕过 R3 后，输入法继续进入旧窗口生命周期并出现：

```text
TypeError: Cannot read property on of undefined
at aboutToAppear (.../WindowStageManager.ts:196)
at startKeyboard (.../ComposeComponentHost.ts:229)
at aboutToAppear (.../skiarender/Compose.ts:425)
```

系统随后以 `Kill Reason:Js Error` 结束 `com.tencent.compose:inputMethod`。

证据：

- `artifacts/reports/context-risk-matrix-20261214/fault-detail-r4.txt`
- `artifacts/reports/context-risk-matrix-20261214/r4-trigger2-hilog.txt`
- HAP：`20261214004108_Context风险矩阵-R4-WindowStage_release_E.hap`

### R5：Density Context

输入法真实 Context 下触发 Density 查询：

```text
FONT getFontScale result: 1, source: context_config
FONT getFontWeightScale result: 1, source: context_config
R5 triggered fontScale=1 fontWeightScale=1 fontId= colorMode=1
```

结果：当前设备当前输入法 Context 能返回配置，没有形成崩溃或明显错误。

结论：R5 的“隐式全局 Context 来源”仍存在，但本次不能把“当前 IME 必失败”当作已复现事实。它仍应在多实例、PreCompose 和不同 Extension 宿主中继续覆盖。

证据：

- `artifacts/reports/context-risk-matrix-20261214/r5-density-hilog.txt`
- `artifacts/reports/context-risk-matrix-20261214/r5-density.jpeg`

### R6a：Locale / startAbility

输入法 Context 调用旧 `LocaleProvider.__global_openUri()`：

```text
ImsaKit: InputMethodExtensionContext OnStartAbility.
LocaleProvider: __global_openUri: Successfully opened URI
```

设备实际弹出“选择打开方式”。

结论：R6a 在当前系统版本没有复现 URI 启动失败。风险文档原先对 `startAbility` 的判断需要修正为“可能因系统版本和扩展类型不同而失败”，不能标为稳定缺陷。

### R6b：剪贴板权限与降级

`READ_PASTEBOARD` 为受限权限，测试签名安装直接失败：

```text
install failed due to grant request permissions failed.
PermissionName: ohos.permission.READ_PASTEBOARD
```

移除该权限后，旧 Locale 剪贴板路径正常执行并读取系统剪贴板，没有崩溃。当前状态属于“未声明时静默降级”。

证据：

- `artifacts/reports/context-risk-matrix-20261214/r6a-locale-startability-hilog.txt`
- `artifacts/reports/context-risk-matrix-20261214/r6b-clipboard-permission-hilog.txt`
- `artifacts/reports/context-risk-matrix-20261214/r6a-locale.jpeg`

### R7：Share

输入法 Context：

```text
SystemShareNapi: CheckAndParseShowParams 202,
Called by non-system application.
```

分享面板未出现。

普通 `UIAbilityContext` 对照：

```text
CheckAndParseShowParams 0, OK.
Startup# modal uiextension ... SystemShareModalAbility
```

系统分享面板正常显示。

结论：R7 已在输入法场景稳定复现，并证明同设备同代码在正常 UIAbility 下可用。

证据：

- 输入法：`r7-share-context-hilog.txt`
- UIAbility：`r7-share-uiability-control-hilog.txt`
- UIAbility 截图：`r7-share-uiability-control.jpeg`

### R8：Camera

输入法 Context 下，相机枚举成功：

```text
getAvailableCamerasInternal raw devices length=2
device/0: back
device/1: front
```

随后权限申请失败：

```text
ATM: [GetContext]Convert to ability context failed
ATM: [GetContext]Convert to ui extension context failed
CameraProxy: requestPermission failed:
Parameter Error. The type of "context" must be UIAbility or UIExtension Context.
```

普通 `UIAbilityContext` 对照：

```text
ATM: [GetContext]Get context success
ATM: RequestPermissionsFromUserExecute, Pop ui extension dialog
```

设备正常弹出相机权限框。

结论：R8 已稳定复现。相机枚举不依赖权限时能工作，但权限流程明确失败，部分能力可用会造成更强的“看似正常、后续失败”风险。

证据：

- 输入法：`r8-camera-context-hilog.txt`
- UIAbility：`r8-camera-uiability-control-retry-hilog.txt`
- UIAbility 截图：`r8-camera-uiability-control-retry.jpeg`

## 6. 构建与验证

最终 HAP：

```text
.worktrees/kmp-cmp-test-demo/context-risk-matrix-20261214/
harmonyApp/hap-archives/
20261214004759_Context风险矩阵-普通UIAbility对照组_release_D.hap
```

构建结果：Compose HAR、HAP、归档、安装、拉起全部成功。

ArkTS codelinter：

- Core 改动：所有文件 `defects=[]`
- Sample 改动：所有文件 `defects=[]`
- 当前 DevEco 6.0.0 standalone codelinter 同时提示 `HarmonyOS SDK is not found`，因此这组结果只能证明文件级规则未发现缺陷，不能替代完整的 SDK 语义 lint。
- 本机内部 `lint-check` 默认包装脚本仍指向已卸载的 DevEco 5.0.4；本次使用 DevEco 6.0.0 的兼容适配包装执行同一入口。
- 补充验证：release Skia HAP 的 ArkTS 编译、打包、签名、安装和启动均成功。

## 7. 对修复方案的直接影响

1. R3、R4 是初始化阻断项，必须优先保证可选能力探测。
2. R7、R8 不能仅靠“服务启动成功”判断可用，应在能力快照中声明 `share`、`cameraPermission` 等宿主能力。
3. R6a 证明不能简单按“IME 一定不支持 startAbility”写死；应按能力和错误结果分流。
4. R5 需要统一 ConfigurationProvider，避免继续通过隐式 `getContext(this)` 读取。
5. R10–R13 需要生命周期和可观测性专项验证，不适合混入本矩阵冒充独立用户场景。

## 8. 证据目录

```text
/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/reports/context-risk-matrix-20261214
```

目录内保留 hilog、Faultlogger、截图、布局 JSON 和对照组日志。生产 bugfix 工作树及用户已有未提交改动均未触碰。

## 9. 第二类非 UIAbility Context：`UIExtensionContext`

### 9.1 场景选择

本轮目标是用另一类真实扩展 Context 再次验证 R3–R8，而不是继续使用输入法个例。

| 候选场景 | 当前手机结果 | 是否采用 |
| --- | --- | --- |
| `EmbeddedUIExtensionAbility` | 手机不支持多进程嵌入式 UI，`EmbeddedComponent` 报 `100018`，AMS 报 `PreCheck error:22` | 否 |
| `ActionExtensionAbility` | 当前系统拒绝 `startAbilityByType("action")`，错误 `16000050` | 否 |
| `ShareExtensionAbility` | 继承 `UIExtensionAbility`，Context 为 `UIExtensionContext`，系统分享面板可实际拉起 | 是 |

最终选择 `ShareExtensionAbility`。它保留了两个关键条件：

- Compose 初始化发生在真正的非 `UIAbilityContext` 中。
- 入口来自另一个应用的真实用户操作，不依赖 `aa` 强拉扩展。

当前测试分支虽然名称保留了 `embedded-ui-extension`，但最终可用场景是
`ShareExtensionAbility + UIExtensionContext`。

### 9.2 分支、提交与工作树

| 仓库 | 基线 | 本轮本地提交 |
| --- | --- | --- |
| Core | `develop-1.9.2-OH` / `ce1636abe6d` | `ff676648411` |
| Sample | `develop` / `a224386db` | `526d3c92f` |

工作树：

```text
/Users/jinshuo/Desktop/Workspace/CPF_CMP/.worktrees/kmp-cmp-test-demo/
  embedded-ui-extension-20261214/compose-multiplatform-core
  embedded-ui-extension-20261214/sample
```

两个提交均只在本地，未 push。

### 9.3 用户路径与调用链

```text
打开系统“备忘录”
  -> 打开已有文本
  -> 更多 -> 分享 -> 分享为文本
  -> 系统 ShareKit 按 sendData + general.plain-text 查询分享扩展
  -> 选择 ComposeSample
  -> 启动 com.tencent.compose:share
  -> ComposeShareUiExtensionAbility.onCreate
  -> loadContent("pages/ShareUiExtensionIndex")
  -> 页面中的 Compose(...) 执行 aboutToAppear
  -> ComposeMessengerServices / WindowStageManager / AccessibilityStateManager 初始化
```

这里不能通过同应用首页直接分享来验证。当前系统会隐藏同应用的分享目标；
第一次仅声明 `type: "share"` 时，`bm dump` 中扩展的 `skills` 为空，也不会出现在
ShareKit 候选列表。补充纯文本匹配规则后，`ComposeSample` 才稳定出现在外部来源的
分享面板中。

### 9.4 R3：`abilityInfo.bundleName`

结果：**稳定崩溃**，与输入法场景一致。

实际进程：

```text
com.tencent.compose:share
```

Faultlogger：

```text
Reason: TypeError
Error message: Cannot read property bundleName of undefined
at init (.../ComposeMessengerServices.ts:100)
at onAppear (.../ComposeComponentHost.ts:178)
at aboutToAppear (.../skiarender/Compose.ts:402)
```

这证明问题不是输入法特有，而是“把任意扩展 Context 当成 `UIAbilityContext`”造成。

证据：

- `artifacts/reports/share-ui-context-matrix-20261214/r3-share-hilog.txt`
- `artifacts/reports/share-ui-context-matrix-20261214/r3-share-fault-detail.txt`
- `artifacts/reports/share-ui-context-matrix-20261214/r3-share.jpeg`

### 9.5 R4：WindowStage 被当作必有对象

为保持源分支口径，本轮只隔离 R3，并临时恢复源分支 `WindowStageManager`
对 `windowStage` 的必填实现。

结果：**稳定崩溃**。

```text
TypeError: Cannot read property on of undefined
at aboutToAppear (.../WindowStageManager.ts:196)
at startKeyboard (.../ComposeComponentHost.ts:232)
at aboutToAppear (.../skiarender/Compose.ts:425)
```

随后 `com.tencent.compose:share` 被系统以 JS Error 结束，ShareKit 收到扩展异常退出。

证据：

- `artifacts/reports/share-ui-context-matrix-20261214/r4-source2-hilog.txt`
- `artifacts/reports/share-ui-context-matrix-20261214/r4-source2-fault-detail.txt`
- `artifacts/reports/share-ui-context-matrix-20261214/r4-source2.jpeg`

### 9.6 R5–R8：能力型风险

R4 隔离后，测试面板可正常显示。逐项结果如下：

| 编号 | `UIExtensionContext` 结果 | 证据/说明 |
| --- | --- | --- |
| R5 Density | 触达旧路径，未崩溃 | `fontScale=1`、`fontWeightScale=1`、`colorMode=1` |
| R6a Locale/URI | 成功打开“选择打开方式” | 浏览器、WPS 均进入候选 |
| R6b Clipboard | 触达系统剪贴板服务，未崩溃 | 当前测试未声明受限读权限，不能据此证明完整读写能力 |
| R7 Share | **失败** | ShareKit 返回 `202 Called by non-system application` |
| R8 Camera | 枚举成功；CAMERA 已授权，权限请求返回 `[0]` | 与输入法 Context 的结果不同 |

关键日志：

```text
R5: R5 triggered fontScale=1 fontWeightScale=1 fontId= colorMode=1
R6a: __global_openUri: Successfully opened URI
R6b: R6 clipboard permission path triggered
R7: CheckAndParseShowParams 202, Called by non-system application.
R8: getAvailableCamerasInternal raw devices length=2
R8: requestPermission authResults=[0]
```

证据目录：

```text
artifacts/reports/share-ui-context-matrix-20261214/
  r5-share-*
  r6a-share-*
  r6b-share-*
  r7-share-*
  r8-share-*
```

### 9.7 两类扩展 Context 对比

| 风险 | 输入法 Context | 分享扩展 Context | 结论 |
| --- | --- | --- | --- |
| R3 `abilityInfo.bundleName` | 崩溃 | 崩溃 | 与具体扩展类型无关 |
| R4 WindowStage | 崩溃 | 崩溃 | 与具体扩展类型无关 |
| R5 Density | 可运行 | 可运行 | 隐式 Context 耦合仍存在 |
| R6a URI | 成功 | 成功 | 不能按扩展类型写死“不可用” |
| R6b Clipboard | 静默降级 | 未崩溃 | 需继续验证受限权限和真实数据 |
| R7 Share | 202 失败 | 202 失败 | 普通 UIAbility 才能稳定显示分享面板 |
| R8 Camera | Context 类型错误 | 成功 | `UIExtensionContext` 被相机权限 API 接受 |

最重要的结论是：不存在“输入法特殊分支”或“扩展统一都失败”的简单规则。
正确模型应是按宿主 Context 的实际能力逐项判定：

- 哪些能力是通用 Context 能力；
- 哪些能力只支持 `UIAbilityContext`；
- 哪些能力支持 `UIExtensionContext`；
- 哪些能力完全依赖具体扩展子类型或系统策略。

R8 的差异尤其说明不能按“IME / 非 IME”二分处理。`UIExtensionContext` 可以被相机枚举和
权限 API 使用，而 `InputMethodExtensionContext` 不能；两者的共同点是都不具备
`UIAbilityContext` 的完整能力。

### 9.8 测试代码改动

Core 测试支持：

- `ComposeMessengerServices.ets`：测试桥绑定，并以 `applicationInfo.name` 隔离 R3。
- `ComposeComponentHost.ets`、`ContextRiskTestBridge.ets`：暴露 Density、Locale、Share、Camera 旧路径。
- `WindowStageManager.ets`：隔离版支持无 WindowStage 宿主；R4 基线复现时临时恢复源实现。
- `skiarender/Compose.ets`：测试 R3 隔离。

Sample 测试入口：

- `ShareUiExtensionAbility.ets`：提供真实 `ShareExtensionAbility` 宿主。
- `ShareUiExtensionIndex.ets`：在 `UIExtensionContext` 中挂载 Compose，并提供 R5–R8 按钮。
- `module.json5`：注册 `type: "share"`，声明 `sendData + general.plain-text` 匹配规则。
- `Index.ets`：提供普通 UIAbility 打开 ShareKit 的测试入口。
- `main_pages.json`：注册分享扩展页面。

验证产物：

| 用途 | HAP |
| --- | --- |
| R3 基线 | `20261214015143_Share_UI_Context_R3_baseline_with_text_skill_release_E.hap` |
| R4 源分支基线 | `20261214015534_Share_UI_Context_R4_source_baseline_release_E.hap` |
| R5–R8 | `20261214015725_Share_UI_Context_R5-R8_probes_release_E.hap` |

### 9.9 检查结果

- Core 与 Sample 均为本地提交，未 push。
- `git diff --check` 通过。
- Core 测试提交已成功构建。
- Sample 的 ShareExtension 真机 HAP 构建、归档、安装和拉起均成功。
- Codelinter 对 `Index.ets`、`ShareUiExtensionAbility.ets`、`ShareUiExtensionIndex.ets`
  均返回 `defects=[]`。
- 当前 DevEco 6.0.0 standalone codelinter 仍提示 `HarmonyOS SDK is not found`，
  因此该结果只能证明文件级规则未发现缺陷，不能替代完整 SDK 语义 lint。
