# Compose 初始化 Context 能力风险分析（重构前）

> 分析基线：`ce1636abe6d38217d38802b87fbec00bdc63af9a`
> 对照修复：`b202695cac2c4c37dede3f6f9e51fafa4c4a08b1`
> 日期：2026-12-10
> 范围：`Compose` 页面从 `aboutToAppear()` 到首帧前的宿主初始化、服务创建和 Controller 注册

## 1. 结论

改动前的主要问题不是单独某个字段缺失，而是初始化入口先把当前对象统一当成 `UIAbilityContext`，后续服务再基于这个错误假设连续读取 Ability 专属字段和使用全局 `getContext()`。

这条链路一共有 13 类可识别风险，其中 6 类会直接或高概率导致输入法、UIExtension 等非普通 Ability 宿主初始化失败，另外 7 类主要造成功能错误、重复监听、资源释放不完整或问题被静默吞掉。

最危险的链路是：

```text
Fusion/Skia 的 getUIAbilityContext()
  → 把 getUIContext().getHostContext() 或 getContext() 强转成 UIAbilityContext
  → ComposeComponentHost.onAppear() 继续接受 UIAbilityContext
  → ComposeMessengerServices.init() 读取 abilityInfo/windowStage
  → Accessibility 读取 abilityInfo.bundleName
  → 缺少 Ability 字段时 TypeError
```

## 2. 改动前的初始化过程

Fusion 和 Skia 先在各自 `aboutToAppear()` 中调用 `getUIAbilityContext()`。该方法只检查 Context 是否存在，不检查它是否真的拥有 `abilityInfo` 等 UIAbility 字段，随后直接使用 `as common.UIAbilityContext`。

取得 Context 后，`ComposeComponentHost.onAppear()` 的形参和内部保存字段仍然是 `common.UIAbilityContext`。这意味着后续所有服务在类型层面都被要求按普通 Ability 工作。

`ComposeMessengerServices.init()` 收到同一个对象后，直接读取 `abilityCtx.windowStage` 和 `abilityCtx.abilityInfo.bundleName`，并把这些依赖传给 WindowStage、Accessibility、Share 和 AppIcon 等服务。

与此同时，Density、Camera 和 Locale 等模块没有继续使用 `onAppear()` 参数，而是又通过 `getContext(this)` 或全局 `getContext()` 重新获取 Context，再强转成 `UIAbilityContext`。因此 Context 来源被分裂成多份：入口传进来的 Context、组件全局 Context、模块全局 Context 和 UIContext 反向取得的 HostContext。

## 3. 风险总览

| 编号 | 风险 | 触发宿主 | 主要后果 | 严重度 | 后来是否处理 |
| --- | --- | --- | --- | --- | --- |
| R1 | 任意 Context 被强转为 `UIAbilityContext` | IME、UIExtension | 类型假设错误，后续字段访问失败 | 高 | 已改为 `common.Context` |
| R2 | Host 和服务 API 固定接收 `UIAbilityContext` | 所有非 UIAbility Context | 错误类型扩散到整个服务层 | 高 | 已改为 HostEnvironment |
| R3 | 直接读取 `abilityInfo.bundleName` | IME、Extension | 立即 TypeError / Panel 进程退出 | 高 | 已改用 `applicationInfo.name` |
| R4 | WindowStage 被当作必有对象 | IME、Panel、部分 Extension | Window/旋转/键盘初始化异常 | 高 | 已改为可选并降级 |
| R5 | Density 多处 `getContext(this) as UIAbilityContext` | 非普通组件宿主 | 配置、字体、颜色读取错误或静默回退 | 高 | 已改为 ConfigurationProvider |
| R6 | Locale/权限/启动按 UIAbility 设计 | IME、部分 Extension | 权限申请失败、URI 启动失败 | 中高 | 已改为通用 Context + 能力门禁 |
| R7 | Share 服务保存并调用 `UIAbilityContext` | IME、Extension | 分享入口可展示但调用必失败 | 中高 | 已加入 `share` 能力门禁 |
| R8 | Camera 通过全局 `getContext()` 强转 | IME、多实例页面 | 错误宿主、相机权限/文件路径失败 | 高 | 已改为注入 HostEnvironment |
| R9 | AppIcon 只依赖基础字段却限定 UIAbilityContext | Extension、IME | 设计耦合，错误使用全局/子类型 Context | 中 | 已放宽为 `common.Context` |
| R10 | Skia 重复创建 Accessibility，环境回调重复注册 | Skia、所有宿主 | 重复监听、重复事件、生命周期混乱 | 中高 | 已统一生命周期和单实例 |
| R11 | 销毁只清理部分服务 | 所有宿主 | Camera/Share/Window 等资源可能悬挂 | 中高 | 已补统一释放 |
| R12 | 能力缺失只写日志，业务无法预判 | 所有非完整 Ability 宿主 | UI 展示入口后调用才失败 | 中高 | 已增加 Capability Snapshot |
| R13 | `getHostContext` 失败后退回全局 `getContext()` | 多实例、PreCompose、复杂页面 | 可能绑定到错误页面 Context | 中 | 风险降低，但仍保留 fallback |

## 4. 会直接破坏初始化的风险

### 4.1 R1：入口强转不代表运行时检查

改动前 Fusion 和 Skia 都通过 `getUIAbilityContext()` 取得宿主对象。代码先调用 `getUIContext().getHostContext()`，再直接 `as common.UIAbilityContext`；如果 HostContext 为空，则退回全局 `getContext()` 后继续强转。

`as` 只是类型断言。输入法 Context 在运行时不会被转换成 UIAbilityContext，错误对象会原样传到下一层。真正的问题会在后续读取 `abilityInfo` 或 `windowStage` 时暴露。

风险点是 Context 身份没有被证明。只要对象不是普通 UIAbilityContext，入口层就已经把错误带进了整个初始化链路。

### 4.2 R2：错误类型扩散到全部服务

`ComposeComponentHost.onAppear()` 和 `ComposeMessengerServices.init()` 都声明接收 `common.UIAbilityContext`。这会让 Density、Window、Accessibility、Share、AppIcon 等服务天然依赖 Ability 类型。

这种设计的问题不是某一个服务写错，而是整个模块边界要求所有宿主都具备 UIAbility 能力。IME、Form、普通 Extension 和未来包装 Context 都被迫套入同一个错误模型。

### 4.3 R3：`abilityInfo.bundleName` 是直接崩溃点

`ComposeMessengerServices.init()` 直接读取 `abilityCtx.abilityInfo.bundleName` 创建 AccessibilityStateManager。Skia 后端随后又读取一次同样的字段。

InputMethodExtensionContext 没有 `abilityInfo`。一旦执行到这里，`abilityCtx.abilityInfo` 为 undefined，访问 `.bundleName` 会触发 TypeError。该问题会直接中断 Panel 初始化，是最明确的崩溃根因。

### 4.4 R4：WindowStage 不是所有宿主的必有能力

`ComposeMessengerServices.init()` 直接把 `abilityCtx.windowStage` 传给 WindowStageManager，而 WindowStageManager 字段和构造函数都要求非空 `WindowStage`。后续 `aboutToAppear()` 会调用 `windowStage.on(...)` 和 `getMainWindow()`。

IME 使用 Panel，没有普通 UIAbility WindowStage。即使类型断言没有立刻失败，后续窗口监听也会在 undefined 上调用方法。ComposeComponentHost 注册前景提示时也直接读取 `abilityCtx.windowStage`，没有能力判断。

### 4.5 R5：Density 直接依赖全局 Context

改动前 DensityManager 有 7 处类似代码：

```typescript
getContext(this) as common.UIAbilityContext
```

这些调用分布在初始字体、Environment 回调、字体缩放、字重、字体 ID、颜色模式和销毁阶段。`getContext(this)` 在独立管理类中可能取不到预期页面，也可能取到当前顶层页面而不是目标 Compose 实例。

如果强转失败或 `.config` 不存在，读取会进入 catch，但错误往往只写日志。结果不是每次都会崩溃，而是字体、颜色、密度等功能静默错误，更难发现。

### 4.6 R8：Camera 使用全局 Context

CameraBridge 的 `resolveAbilityContext()` 使用全局 `getContext()` 强转。CameraProxy 创建时把这个对象保存为 `uiAbilityContext`，之后用于：

- 相机管理器；
- 权限申请；
- 照片写入媒体库；
- 录像文件目录；
- 路径和媒体相关 API。

相机代理虽然按需创建，但一旦多实例页面或 IME 调用，就可能绑定到错误 Context。错误会在真正打开相机、保存文件或申请权限时出现，排查成本高。

## 5. 会造成功能错误或生命周期的风险

### 5.1 R6：Locale、权限和启动能力被默认成 UIAbility

改动前 LocaleProvider 的参数类型、权限查询、权限申请和 `startAbility` 都按 `UIAbilityContext` 设计。

其中 `applicationInfo.accessTokenId` 和 pasteboard 本身并不需要 AbilityContext，但代码签名仍然要求 UIAbilityContext。输入法或普通 Extension 即使拥有类似字段，也会被错误模型限制。

`requestPermissionsFromUser()` 在不同 Context 类型上的支持范围不同。输入法 Context 不支持交互式权限时，代码通常只会进入 catch 或 Promise reject，调用方无法提前知道该能力不可用。

### 5.2 R7：Share 没有能力判断

SystemShareProxy 在初始化时只接收 `UIAbilityContext` 并保存。没有 `abilityInfo` 的宿主仍需经过类型断言才能传进来。

当用户触发分享时，代码才检查 `this.context` 是否为空。如果不是普通 UIAbility，可能出现“分享入口仍存在，但 ShareKit 调用失败”的问题。初始化阶段没有告诉业务分享能力是否存在。

### 5.3 R10：Accessibility 和环境回调重复

ComposeMessengerServices 已经创建一个 AccessibilityStateManager。Skia 后端又在 `aboutToAppear()` 中额外创建一个，使 Skia 页面存在两套 Accessibility 监听和两套销毁逻辑。

ApplicationContext 的 `environment` 回调也有两条来源：DensityManager 自己注册一条，ComposeComponentHost 再注册一条。配置变化可能触发多次刷新，监听和退订责任也不清晰。

### 5.4 R11：销毁只覆盖部分服务

`ComposeMessengerServices.onDestroy()` 改动前只销毁 DensityManager 并清空 Controller，没有显式处理 Camera、Share、WindowStage 和 Accessibility 持有的资源。

生命周期层会调用部分 observer 的 `aboutToDisappear()`，但 Camera 的进程级代理、Share 保存的 Context 等对象没有明确清理。页面切换或多实例场景下可能出现单例悬挂、重复监听或旧 Context 残留。

### 5.5 R12：能力缺失没有统一结果

改动前很多能力缺失路径只记录日志：

- WindowStage 缺失时部分路径继续；
- UIObserver 注册失败只写日志；
- Accessibility 注册失败只写日志；
- Share 调用失败返回字符串；
- Camera 错误通过异步事件返回；
- Density 失败后使用默认值。

各模块的实现方式不同，业务方无法在创建 UI 前查询“当前宿主支持什么”。这会导致入口展示与实际能力不一致，也会使问题定位依赖日志。

## 6. 设计层风险

### 6.1 R9：服务依赖过宽

AppIconProxy 实际只使用 `cacheDir`、`applicationInfo.iconId` 和 `resourceManager`，这些都属于 Context 基础能力，但改动前仍要求 `UIAbilityContext`。

这说明代码中的类型不是按真实依赖声明，而是按“当前只支持普通 Ability”声明。即使代码逻辑没有立刻出错，也会阻止 Extension 复用和测试替换。

### 6.2 R13：Context 来源不唯一

改动前同时存在：

- `onAppear()` 传入的 AbilityContext；
- `getContext(this)`；
- 模块全局 `getContext()`；
- `UIContext.getHostContext()`。

同一个初始化过程可能有四种 Context 来源。多实例页面、嵌套 Compose、PreCompose 或 IME Panel 中，哪一种代表“当前宿主”并不明确。即使某一次没有崩溃，也可能操作到错误 Window、错误文件目录或错误应用配置。

## 7. 风险为什么会集中出现在初始化

初始化代码会一次性创建所有基础服务。Density、WindowStage、Accessibility 等虽然不都是首帧绘制必需，但它们的构造和首次监听都发生在 `onAppear()` 内。

因此一个错误类型会迅速扩展到多个服务。例如入口把 IME Context 当成 UIAbilityContext 后，第一个 `abilityInfo.bundleName` 就可能在后一个服务初始化时崩溃；WindowStage 的问题也会在生命周期 `aboutToAppear()` 继续展开。

这类错误不是“某个 API 偶发失败”，而是初始化协议错误：所有服务都被假定拥有普通 Ability 的全部能力。

## 8. 修复后的主要变化

当前 `b202695c` 已处理以下高风险点：

- Fusion/Skia 改为取得 `common.Context`；
- Host 使用 `ComposeHostEnvironment` 隔离具体 Context；
- `bundleName` 改读 `applicationInfo.name`；
- WindowStage、config、abilityInfo、startAbility 改为可选探测；
- Density 通过 ConfigurationProvider 读取配置；
- Camera 使用注入的 Environment Context；
- Share、Camera、Launcher、Window、Accessibility 增加能力门禁；
- 能力快照同时提供给 ArkTS 和 Kotlin；
- Accessibility 和环境回调收敛到统一生命周期；
- 增加 HostContext、WindowStage、能力状态和动态更新测试。

仍然存在的风险：

- `applicationInfo` 和 `getApplicationContext()` 在 Environment 构造时仍是直接读取；
- 模块级 `resourceManager` 仍没有等价替代；
- AppIcon warm-up 仍在初始化时立即启动；
- IME 交互式权限、系统分享和 `InputClient` 不能由普通 Context 替代；
- Sample 仍引用已删除的 `ComposeHostKind`，且尚未接入 `inputSession` 动态推送。

## 9. 辅助流程图

下面的图不是独立规格，节点中直接写明风险原因和失败结果：

```mermaid
flowchart TD
    A["Fusion/Skia aboutToAppear<br/>getUIAbilityContext()"] -->|"问题：as 只是类型断言<br/>没有验证 abilityInfo"| B["ComposeComponentHost.onAppear<br/>参数仍为 UIAbilityContext"]
    B --> C["ComposeMessengerServices.init<br/>所有服务继续按 Ability 假设工作"]
    C --> D["读取 abilityCtx.abilityInfo.bundleName<br/>风险：IME 没有 abilityInfo"]
    D --> D1["TypeError<br/>Panel 初始化中断"]
    C --> E["传递 abilityCtx.windowStage<br/>风险：IME 使用 Panel，没有 WindowStage"]
    E --> E1["WindowStageManager 在 undefined 上注册监听"]
    F["DensityManager<br/>getContext(this) as UIAbilityContext"] -->|"问题：Context 来源分裂"| F1["配置/字体/颜色错误<br/>可能只写日志后静默回退"]
    G["CameraBridge<br/>全局 getContext() 强转"] -->|"问题：可能绑定错误页面"| G1["相机、权限、文件目录使用错误 Context"]
    H["LocaleProvider<br/>UIAbilityContext 签名"] -->|"问题：权限能力不通用"| H1["IME 权限申请/URI 启动失败"]
    C --> I["Skia 额外创建 Accessibility<br/>Host 和 Density 各注册 Environment"]
    I --> I1["重复监听、重复刷新、生命周期不一致"]
    C --> J["onDestroy 只清理 Density"]
    J --> J1["Camera/Share/Window 等资源可能悬挂"]
    C --> K["能力缺失只记日志<br/>没有统一能力结果"]
    K --> K1["业务无法提前隐藏或禁用入口"]
```

## 10. 最终判断

改动前的初始化逻辑不是“只要补一个 `abilityInfo` 判断就能彻底解决”。它存在三个结构性问题：

1. 入口使用类型断言而不是运行时能力证明；
2. 服务层按 UIAbilityContext 设计，并混用多种 Context 获取方式；
3. 能力缺失没有统一状态，错误要么直接崩溃，要么被日志吞掉。

因此后续修复必须同时调整 Context 类型边界、服务初始化参数、可选能力判断和生命周期所有权。只修某一个 `abilityInfo` 字段，只能解决最先触发的那一个崩溃。
