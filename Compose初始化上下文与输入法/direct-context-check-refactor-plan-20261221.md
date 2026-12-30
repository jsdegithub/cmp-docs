# Compose 初始化崩溃修复修改计划（调用点即时判断版）

> 源分支：`develop-1.9.2-OH`（`ce1636abe6d38217d38802b87fbec00bdc63af9a`）
> 工作分支：`fix/keyboard-crash-direct-check`
> 当前提交：`695c36e48fbace155421d0a6a2a864690c033a57`
> 状态：代码已实施，已完成构建、安装和真机输入法 Panel 验证
> 目标：当前文档只解决 Compose 初始化阶段的 Context 强转崩溃，不新增 Adapter 等公共 API

## 1. 目标与边界

### 1.1 要解决的问题

输入法 Panel 通过 `InputMethodExtensionContext` 承载 Compose 页面。旧 Compose 入口、Host 和服务默认把
所有宿主都当成 `common.UIAbilityContext`，并在下游直接读取 `abilityInfo`、`windowStage`
等 UIAbility 专属字段，导致输入法等非 UIAbility 宿主在初始化时抛出 `TypeError`。

本次修改要让同一个初始化入口能够安全处理所有可承载 ArkUI 页面的
`common.Context`：

- 普通 `UIAbilityContext`
- `InputMethodExtensionContext`
- `UIExtensionContext`
- 其它继承 `common.Context` 的 UI 扩展 Context
- 字段不完整的包装 Context 或测试替身

### 1.2 不再采用的方案

不再引入 `ComposeHostEnvironment`，也不把 Context、WindowStage、配置等对象集中包装成一个
全服务共享的环境对象。

具体约束：

- 不新增 `ComposeHostAdapter`、`hostAdapter` 或其它公共 API。
- 不增加 `ComposeHostKind`、`inputSession`、`pending` 状态。
- 不在入口处把 Context 转成 `UIAbilityContext` 后再传给全部服务。
- 不让服务从 Environment 获取能力结论后决定是否执行；服务在实际调用点自行判断。

### 1.3 核心设计

```text
入口只获取一次真实 HostContext，并保留 common.Context 类型
  → 服务接收同一个 common.Context
  → 真正调用某个系统能力前，在该调用点即时检查
  → 具备条件就调用，缺少条件就跳过或返回不可用
```

目标流程：

```mermaid
flowchart TD
    A["Fusion / Skia aboutToAppear"] --> B["UIContext.getHostContext()<br/>返回真实 common.Context"]
    B --> C["ComposeComponentHost<br/>持有同一个 common.Context"]
    C --> D["ComposeMessengerServices<br/>把 Context 直接传给各服务"]

    D --> E1["DensityManager<br/>读取配置；缺失时使用 fp/vp 回退"]
    D --> E2["Window / Keyboard<br/>调用前检查 windowStage"]
    D --> E3["Accessibility<br/>调用前检查 bundleName"]
    D --> E4["LocaleProvider<br/>权限前检查权限契约<br/>URI 前检查 startAbility"]
    D --> E5["SystemShareProxy<br/>分享前检查 UIAbility 契约并局部 as"]
    D --> E6["CameraBridge / CameraProxy<br/>权限前检查契约<br/>其余直接使用 common.Context"]
    D --> E7["AppIconProxy<br/>直接使用基础 Context 字段"]

    E1 --> F["Compose 首帧完成"]
    E2 --> F
    E3 --> F
    E4 --> F
    E5 --> F
    E6 --> F
    E7 --> F

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class A,B,C,D,E1,E2,E3,E4,E5,E6,E7,F fixed
```

## 2. 统一规则

### 2.1 Context 只获取一次

入口使用：

```typescript
const hostContext: common.Context | undefined =
  this.getUIContext()?.getHostContext?.() ?? getContext()
```

`getHostContext()` 优先；为空时保留 `getContext()` 兼容回退，但回退结果也保持
`common.Context`，不能再次断言为 `UIAbilityContext`。

同一页面后续所有服务必须使用这一份 `hostContext`，禁止各服务重新调用
`getContext(this)` 或全局 `getContext()`。

### 2.2 服务参数直接使用 `common.Context`

以下入口和构造参数全部放宽为 `common.Context`，不再声明具体子类型：

```text
ComposeComponentHost.onAppear()
ComposeComponentHost.startKeyboard()
ComposeMessengerServices.init()
DensityManager
KeyboardManager
AppIconProxy
LocaleProvider
SystemShareProxy
CameraBridge / CameraProxy
```

只有确实需要某个具体对象的系统调用，才在该调用点局部收窄类型。

### 2.3 只允许在受保护的调用点使用 `as`

`as` 只用于“已经确认平台契约、马上调用具体 API”的局部范围，不允许：

- 在 Fusion/Skia 入口把 HostContext 直接断言成 `UIAbilityContext`；
- 把 `as` 后的对象存进 Host 字段、服务字段或公共参数；
- 把 `as` 后的对象继续传给其它服务；
- 仅凭调用方约定、类名或“应该是某种宿主”直接强转。

允许的局部形式：

```typescript
const candidate = context as Object as { abilityInfo?: Object }
if (candidate.abilityInfo !== undefined) {
  // 只在本函数内满足某个系统 API 的参数类型要求
  const uiAbilityContext = context as Object as common.UIAbilityContext
  controller.show(uiAbilityContext, options)
}
```

`as` 不承担运行期检查职责；前面的契约判断才是检查，`as` 只完成调用点的类型收窄。

### 2.4 无能力时不阻断 Compose 基础页面

某项能力前置条件不存在时：

1. 跳过该可选服务的监听或系统调用；
2. 对调用方返回明确错误、空结果或默认值；
3. 继续完成 Compose 的布局、绘制和触摸初始化；
4. 不能因为跳过某项能力而让整个 Panel 失败。

## 3. 各能力的即时判断位置

| 能力 | 判断位置 | 即时检查 | 不满足时的处理 |
| --- | --- | --- | --- |
| Context 入口 | Fusion/Skia 的 `aboutToAppear` | 先取 `getHostContext()`，取不到再看全局 `getContext()` | 不执行 UIAbility 强转，交后续服务按缺失处理 |
| `configuration` | Density 读取配置时、配置更新回调中 | 从当前 `common.Context` 安全读取可选 `config` | 使用 `fp/vp`、`fontScale=1`、`colorMode=-1` 等保守值 |
| `window` | `WindowStageManager` 创建前、前景/键盘监听注册前 | 安全读取 `windowStage`，确认不是 `undefined` 或 `null` | 跳过窗口、旋转、键盘高度监听 |
| `share` | `SystemShareProxy.handleShow()` | 检查对象是否存在 `abilityInfo` 等 UIAbility 契约 | 返回 `share_unsupported`，不调用 `ShareController.show()` |
| `launcher` | `LocaleProvider` 打开 URI 前 | 检查对象是否真的暴露 `startAbility` 方法 | 跳过 URI 启动并记录原因 |
| `pasteboardPermission` | `LocaleProvider` 请求剪贴板权限前 | 检查对象是 UIAbility，或满足完整 UIExtension 权限契约 | 不弹出权限框，走缓存或空值回退 |
| `camera` | `CameraBridge` 初始化或权限请求前 | 检查相机 Context 是否支持交互式权限；相机 API 本身接收 `Context` | 返回 `camera-unsupported`，不创建无效的 CameraProxy 状态 |
| `accessibility` | Accessibility 初始化前 | 从 `applicationInfo.name` 安全读取非空 bundleName | 不创建无障碍状态监听 |
| `applicationEnvironment` | 注册 ApplicationContext 回调前 | 安全读取 `applicationContext`，确认存在 `on('environment')` | 跳过环境回调注册 |

其中交互式权限的“完整 UIExtension 契约”按平台稳定字段判断，不维护易遗漏的扩展类型枚举：

```text
UIAbility：存在 abilityInfo
UIExtension：存在 extensionAbilityInfo，
             且存在 startAbilityForResult / terminateSelfWithResult
普通输入法扩展：不满足上述契约
```

## 4. 分组修改计划

### 4.1 入口与 Host

#### 修改文件

- `fusionRenderer/Compose.ets`
- `skiarender/Compose.ets`
- `compose/PreCompose.ets`
- `compose/ComposeComponentHost.ets`

#### 修改内容

1. Fusion/Skia 删除 `getUIAbilityContext()`，改为返回 `common.Context | undefined` 的
   `getHostContext()`；不在这里强转具体类型。
2. `ComposeComponentHost.onAppear()`、`ComposeComponentHost.startKeyboard()` 及内部字段改为
   接收和保存 `common.Context`，字段名改为 `hostContext`。
3. `PreCompose.ets` 去掉 `as Context` 的入口假设，改为使用基类 Context。
4. `initLocaleAndStringProviders()`、`ctrl.initContext()`、`ComposeMessengerServices.init()`
   全部接收基类 Context。
5. ApplicationContext 环境回调只在安全取得 ApplicationContext 后注册；回调中把
   `Configuration` 直接交给 Density/Controller 链路。
6. WindowStage 前景提示监听在注册前即时读取 `windowStage`；不存在时直接跳过。
7. `onDisappear()` 对称清理应用环境回调、键盘、物理键盘、窗口和 Accessibility 监听。

### 4.2 服务初始化与 Context 直传

#### 修改文件

- `compose/ComposeMessengerServices.ets`

#### 修改内容

1. `init()` 参数由 `common.UIAbilityContext` 改为 `common.Context`。
2. 不再由 Host 创建统一 Environment，而是把同一个 `hostContext` 直接交给所需服务。
3. `DensityManager` 不再自行订阅 ApplicationContext 的配置回调；由 Host 的单一环境回调
   统一把配置更新交给 `ComposeMessengerServices` 和 Density。
4. `WindowStageManager` 仅当 WindowStage 探测成功时创建；其余调用点使用空值检查。
5. `AccessibilityStateManager` 仅当可安全取得非空 bundleName 时创建。
6. `SystemShareProxy` 和 `CameraBridge` 接收同一个 `hostContext`，不再接收强转后的类型。
7. `onDestroy()` 释放 Density、Camera、Share、Window、Accessibility 等由本 Host 创建的资源。

### 4.3 按调用点修改的服务

| 文件 | 旧逻辑 | 新逻辑 |
| --- | --- | --- |
| `density/DensityManager.ets` | 7 处 `getContext(this) as UIAbilityContext`，并自行注册环境回调 | 构造时接收 `common.Context`；读取配置时安全访问可选 `config`，缺失走默认计算；配置变化由 Host 统一驱动 |
| `window/WindowStageManager.ets` | 构造函数强制要求 `window.WindowStage` | 构造前检查 WindowStage；无可选窗口时不创建；调用方全部空值安全 |
| `keyboard/KeyboardManager.ets` | 字段和构造参数为 `UIAbilityContext`，直接读取 `context.windowStage` | 接收 `common.Context`；注册/注销监听前即时读取可选 WindowStage，缺失直接跳过 |
| `accessibility/AccessibilityStateManager.ets` | 调用方直接读取 `abilityCtx.abilityInfo.bundleName` | 调用前由安全函数读取 `applicationInfo.name`；为空则不创建监听；删除 Skia 重复创建路径 |
| `share/SystemShareProxy.ets` | 保存 `UIAbilityContext`，`handleShow()` 才检查非空 | 保存 `common.Context`；每次 `handleShow()` 检查 UIAbility 契约，在本次调用内局部 `as` 后调用 Share API |
| `locale/LocaleProvider.ets` | 所有参数和回调接收 `UIAbilityContext`，直接调用权限与 `startAbility` | 全部改为 `common.Context`；权限请求前判断交互式权限契约，URI 启动前判断 `startAbility` 是否存在；未满足时跳过 |
| `camera/CameraBridge.ets`、`camera/CameraProxy.ets` | `resolveAbilityContext()` 使用全局 `getContext()` 强转；代理保存 UIAbilityContext | 由 `ComposeMessengerServices` 注入同一 `common.Context`；权限请求前即时检查交互式权限契约；`camera.getCameraManager()`、目录和媒体写入使用基类 Context |
| `appicon/AppIconProxy.ets` | 参数限定为 `UIAbilityContext` | 参数改为 `common.Context`，直接使用 `cacheDir`、`applicationInfo`、`resourceManager` |

### 4.4 本地类型判断工具

新增一个**无状态**的 Context 判断工具，例如：

```text
compose/context/ContextChecks.ets
```

其中每个函数只做一次局部读取或判断，不保存 Context、不管理生命周期、不被作为服务依赖注入：

```text
getHostContext(uiContext)                  -> common.Context | undefined
getWindowStage(context)                    -> window.WindowStage | undefined
getApplicationBundleName(context)          -> string
getHostConfiguration(context)              -> Configuration | undefined
supportsInteractivePermission(context)     -> boolean
hasStartAbility(context)                   -> boolean
hasUIAbilityContract(context)              -> boolean
```

工具只返回探测结果或基础字段；对于“调用 API 需要 `UIAbilityContext`”的局部收窄，放在实际
调用该 API 的函数内完成，不在工具中返回并缓存 `UIAbilityContext`。

### 4.5 不保留能力快照

本次不保留 Capability Snapshot，也不增加 `HostCapabilitySnapshot` 或 Controller 能力状态。
判断只发生在 ArkTS 真正调用系统能力的位置；Kotlin 不从 UI 层反向判断 ArkTS Context。

这意味着：

- UI 可能展示分享、相机等入口，但调用后如果当前宿主不支持，会收到明确失败；
- `ShareManager.isShareAvailable()` 保持旧的兼容行为，实际分享时由 `SystemShareProxy`
  现场判断 UIAbility 契约并返回 `share_unsupported`；
- `CameraManager.ensureBridge()` 保持原有无返回值签名，同时读取 ArkTS 同步返回码；不支持
  交互式权限时在调用点抛出异常，由 `CameraController.initialize()` 转为
  `camera-unsupported` 业务错误，不再标记初始化成功；
- 权限申请、URI 启动、WindowStage、无障碍等能力没有快照可供 UI 预判，统一在调用点跳过或
  返回失败；
- 不再发送 `compose.ui:Host.capabilities` 消息，也不再维护 `supported/unsupported` 快照状态。

这是本次选择的简化边界：**优先保证不崩溃、不误执行，不承诺在用户操作前隐藏不支持的入口。**

## 5. 实施顺序

1. **先改 Context 入口和参数类型**
   - 去掉 Fusion/Skia 的 `getUIAbilityContext()`。
   - Host、MessengerServices 和服务参数全部改为 `common.Context`。
   - 先保证不因 Context 类型不同而在初始化时崩溃。

2. **补齐调用点检查**
   - WindowStage、bundleName、Configuration、ApplicationContext、Accessibility。
   - Share、Permission、URI 启动、Camera 的特殊判断点。
   - 所有 `as` 只保留在对应 API 调用函数内部。

3. **移除重复 Context 获取**
   - 删除 Density、Camera 里的 `getContext()` 强转。
   - 删除 Skia 重复创建的 AccessibilityStateManager。
   - 保证每页只持有一份 `hostContext`。

4. **补齐生命周期清理**
   - 统一注销 ApplicationContext、WindowStage、Accessibility 和键盘监听。
   - 在 Host 销毁时释放 Camera/Share/Window 相关资源。

5. **明确调用失败语义**
   - 不增加能力快照或 Kotlin 能力状态。
   - 分享调用返回 `share_unsupported`。
   - 相机 `ensureBridge()` 在 ArkTS 返回失败码时于调用点抛出异常，
     `CameraController.initialize()` 捕获并抛出 `camera-unsupported`。
   - 其它 ArkTS 能力在实际调用点跳过并记录日志，不让失败扩散成初始化崩溃。

6. **补测试和真机验证**
   - 先完成静态检查和单测，再构建 HAP。
   - 输入法 Panel、普通 UIAbility、UIExtension 三类宿主分别回归。

## 6. 验证计划

### 6.1 源码级检查

- 入口中不存在 `getUIAbilityContext()` 和把 `getHostContext()` 直接 `as UIAbilityContext` 的代码。
- 服务构造参数中不存在裸 `common.UIAbilityContext`。
- 服务中没有重新调用全局 `getContext()` 的路径。
- 所有 `as common.UIAbilityContext` 都位于已检查 UIAbility 契约的局部函数内。
- `grep` 不出现 `ComposeHostEnvironment`、`ComposeHostAdapter`、`hostAdapter`、
  `inputSession`、`pending`。

### 6.2 单元测试

| 用例 | 输入 Context | 验证点 |
| --- | --- | --- |
| 输入法 Panel | 无 `abilityInfo`、无 `windowStage` 的 `InputMethodExtensionContext` 替身 | 初始化不抛异常；Share/相机/权限跳过；Compose 基础初始化继续 |
| 普通 UIAbility | 有 `abilityInfo` 和 `windowStage` 的 `UIAbilityContext` 替身 | 窗口、分享、权限、启动能力正常 |
| Share/UIExtension | 有 `extensionAbilityInfo` 和结果方法的 UIExtensionContext 替身 | 交互式权限契约成立；分享仍按 UIAbility 契约判断为不可用 |
| 包装 Context | 缺少 `config`、`applicationInfo` 或 `getApplicationContext` | 只走默认回退，不读取不存在的字段，不崩溃 |
| 入口回退 | `getHostContext()` 返回空 | 回退到 `getContext()` 后仍保持 `common.Context`，不执行 UIAbility 强转 |

### 6.3 构建与真机

1. Core 发布和 sample 构建：使用项目约定的 `ohos-build-workflow`，不要直接猜 Gradle/Hvigor 命令。
2. 在线真机启用并切换到 CMP 输入法，点击输入框触发 Panel：
   - `aboutToAppear()` 完成；
   - Panel 显示；
   - 按键能写入输入框；
   - Faultlogger 无新增 `com.tencent.compose` 崩溃。
3. 打开普通 UIAbility 的 Compose 页面，验证原有行为没有退化。
4. 有条件时使用 Share/UIExtension 样本验证非 UIAbility 扩展：
   - 不因 `windowStage` 或 `abilityInfo` 初始化失败；
   - 不支持的能力只跳过，不导致整个页面退出。

## 7. 风险与规避

| 风险 | 规避方式 |
| --- | --- |
| 各服务重复写判断条件，后续判断口径分叉 | 将可复用的字段和平台契约判断收敛到无状态 `ContextChecks`；每次调用仍重新执行，不缓存结果 |
| `as` 使用在没有验证的对象上 | 约定 `as` 只能在字段/方法判断成功后、同一函数内调用系统 API 时使用；代码评审逐处检查 |
| 调用点判断后状态又变化 | 保留异常处理和系统 API 失败回退；每次真正调用时重新判断 |
| `getContext()` 回退拿到错误页面 | 优先 `getHostContext()`；回退只保持 `common.Context` 不假设 UIAbility；多实例场景作为已知剩余风险记录 |
| UI 无法提前隐藏不支持的能力入口 | 本次接受“调用时失败”；分享和相机返回明确错误，后续如确需预判，再单独设计 UI 能力查询接口 |
| 旧代码重复监听 | Accessibility 只在统一生命周期创建一次；Density 不再重复订阅 ApplicationContext |

## 8. 验收标准

- 输入法 `InputMethodExtensionContext` 初始化不再因为 `abilityInfo` 或 `windowStage` 缺失而
  崩溃。
- 普通 UIAbility 的窗口、密度、无障碍、分享、相机、URI 启动行为不退化。
- UIExtensionContext 和字段不完整的包装 Context 只跳过确实不支持的能力，不阻断 Compose
  基础页面。
- 不存在 `ComposeHostEnvironment` 这一层宿主包装，也没有新增公共 Adapter API。
- 上下文类型收窄只在受保护的局部调用点使用 `as`，不向其它服务传播。
- 构建、ArkTS/Kotlin 单测和在线真机输入法 Panel 回归通过；若网络/构建环境阻塞，
  在结果中明确记录失败阶段，不把未执行视为通过。

## 9. 构建与真机验证结果

### 9.1 已完成改动

- 已新增无状态 `ContextChecks`，集中提供字段和平台契约判断，不保存 Context。
- 已将入口、Host 和全部相关服务改为直接接收 `common.Context`。
- 已移除 Density、Camera 中的全局 `getContext()` 强转和 Skia 重复 Accessibility 创建。
- 分享、权限、URI 启动、WindowStage、无障碍和配置均改为在实际调用点判断。
- 已彻底移除能力快照与 Kotlin 能力状态，失败语义落在真实调用点。
- 已补充输入法、UIAbility、UIExtension 和包装 Context 的契约测试。
- 已补充 `CameraManagerBridgeTest`，覆盖相机桥接成功、宿主不支持和无响应三种调用结果。

### 9.2 构建结果

- 提交：`695c36e48fbace155421d0a6a2a864690c033a57`
- 构建选项：`AA`；前三个阶段成功后，修正 Hvigor 环境并从 compose HAR 阶段用 `E` 接续
- 构建模式：`debug`
- 渲染管线：`skia`
- 目标设备：`6WX0126131000878`
- 应用包名：`com.tencent.compose`
- 最终 HAP：`kmp-cmp-test-demo/harmonyApp/hap-archives/20261223162441_Context调用点即时判断无快照修复_debug_E.hap`
- HAP 清单：`kmp-cmp-test-demo/harmonyApp/hap-archives/20261223162441_Context调用点即时判断无快照修复_debug_E.json`
- HAP SHA-256：`84f97a012f1d159cd53812aa16191eab6495dfa7e0a09fc1917344b9bc6af7bf`
- 阶段耗时：Core 173 秒、platform 23 秒、sample 189 秒、compose HAR 8 秒、
  HAR 替换 0 秒、HAP 构建/归档/安装/拉起 17 秒
- 最终结果：`stages_ok=true`、`exit=0`，HAP 安装成功并拉起 `EntryAbility`

构建环境需要显式提供完整 JDK 17（含 `jlink`）、
`DEVECO_SDK_HOME=/Applications/DevEco-Studio-6.0.0.app/Contents/sdk`、
`OHOS_SDK_HOME=/Applications/DevEco-Studio-6.0.0.app/Contents/sdk/default/openharmony`
以及 DevEco 6 的 `hvigorw/hdc/ohpm`。这些只影响本地构建环境，不属于源码改动。

### 9.3 真机验证

- 验证前设备当前输入法已经是 `com.tencent.compose`（`FULL_EXPERIENCE_MODE`），验证后保持不变。
- 用户路径：冷启动 demo → 打开 `keyboard-type` → 点击“用户名”输入框 →
  显示 CMP 键盘 Panel → 点击 `q` → 输入框显示 `q`。
- 关键日志链路：

```text
InputMethodCrashService onCreate
createPanel start
inputStart
input client attached
createPanel succeeded
setUiContent succeeded
InputMethodIndex aboutToAppear hostContextAvailable=true
WindowStage unavailable for host context, skip foreground hint listener
windowStage unavailable, skip keyboardHeightChange register
InsertText,start
OnSelectionChange(0/0/1/1)
```

- `windowStage` 缺失时按预期跳过窗口监听，没有触发类型强转或初始化异常。
- 不再出现旧能力快照的 `capabilities updated` 发布日志，符合“不保留快照”的实现。
- Panel 阶段和输入后的 `com.tencent.compose`、`com.tencent.compose:inputMethod`
  两个进程都保持存活。
- Faultlogger 验证前后内容完全一致，没有新增 `com.tencent.compose` 崩溃记录。
- 证据：
  - [Panel 截图](../../artifacts/reports/keyboard-crash-direct-check-20261223/panel.jpeg)
  - [输入 q 后截图](../../artifacts/reports/keyboard-crash-direct-check-20261223/typed.jpeg)
  - [hilog](../../artifacts/reports/keyboard-crash-direct-check-20261223/hilog.txt)
  - [Faultlogger 验证前](../../artifacts/reports/keyboard-crash-direct-check-20261223/faultlogger-before.txt)
  - [Faultlogger 验证后](../../artifacts/reports/keyboard-crash-direct-check-20261223/faultlogger-after.txt)
  - [进程状态](../../artifacts/reports/keyboard-crash-direct-check-20261223/processes-after-typing.txt)

### 9.4 本轮未覆盖项

- 本轮未单独运行 ArkTS/Kotlin 单元测试套件；新增测试用例尚未执行通过。
- 真机验证覆盖 `debug + skia + InputMethodExtensionContext`；Fusion、
  Share/UIExtension 以及其它 Context 类型未在本轮重新做真机回归。
- `git diff --check` 通过；`ktlint`/`detekt` 整体仍被仓库既有问题阻断，
  `codelinter` 仍因本机包装脚本指向不存在的 DevEco 版本未完成。
