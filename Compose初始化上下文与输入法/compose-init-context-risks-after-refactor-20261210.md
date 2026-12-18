# Compose 初始化 Context 能力风险与修复方案（重构后）

> 分析基线：`ce1636abe6d38217d38802b87fbec00bdc63af9a`
> 对照修复：`d8002b49a19359341a0a848f7c77f4e7a7846425`（`fix/keyboard-crash-2`）
> 配套样例：`30dc7d33fbc68325c3ee970cd8ff86e10158c00b`（`develop`）
> 日期：2026-12-18
> 范围：`Compose` 页面从 `aboutToAppear()` 到首帧前的宿主初始化、服务创建和 Controller 注册
> 验证边界：仅修复 Context 强转崩溃，不新增 Adapter 等宿主扩展 API；真机验证结果见第 7 章。

**文档结构**

- 第 1 章：结论；
- 第 2 章：Context 与 HostContext 的范围边界；
- 第 3 章：改动前的初始化链路、根因和风险总览；
- 第 4 章：13 项风险的旧逻辑、修复方案和新旧代码对照；
- 第 5 章：修复后的完整初始化和生命周期流程；
- 第 6 章：输入法、UIAbility、UIExtension 实例走查；
- 第 7 章：验证结果和仍存在的风险；
- 第 8 章：最终结论。

**流程图约定**

- 红色：旧方案的错误假设、失败路径或错误结果；
- 绿色：修复后的正常路径；
- 橙色：条件分支、降级或仍需关注的状态。

## 1. 结论

旧方案的问题不是单独缺少一个字段判断，而是 Compose 初始化链路只按
`UIAbilityContext` 建模：入口把所有宿主都断言成 `UIAbilityContext`，Host 和服务继续按这个
类型读取 `UIAbilityContext` 专属字段，部分模块还重新调用全局 `getContext()`。

这条链路一共有 13 类可识别风险。其中 R1-R5、R8 位于初始化主链路，可能直接中断输入法、
UIExtension 等宿主的初始化，也可能让配置、字体或 Context 绑定出现错误；其余 7 类主要造成
功能行为不一致、重复监听、资源释放不完整或问题被静默吞掉。

最危险的链路是：

```text
Fusion/Skia 的 getUIAbilityContext()
  → 把 getUIContext().getHostContext() 或 getContext() 强转成 UIAbilityContext
  → ComposeComponentHost.onAppear() 继续接受 UIAbilityContext
  → ComposeMessengerServices.init() 读取 abilityInfo/windowStage
  → Accessibility 读取 abilityInfo.bundleName
  → 缺少 UIAbilityContext 字段时 TypeError
```

修复方向不是让所有 Context 都拥有 `UIAbilityContext` 的能力，而是把初始化方式从“按 Context 类型判断”
改为“按真实能力判断”：入口只保留 `common.Context`，由 `ComposeHostEnvironment` 统一探测和
管理能力，统一生成能力状态并发布为能力快照（Capability Snapshot），服务只消费经过验证的
能力状态。

```mermaid
flowchart TD
    A["旧方案：Compose 初始化只按 UIAbilityContext 建模"] --> B["IME / Share 等 UI 扩展进入同一入口"]
    B --> C["类型断言不改变真实对象"]
    C --> D["下游直接读取 UIAbilityContext 字段或重新获取 Context"]
    D --> E["初始化崩溃、错误绑定或功能静默失败"]
    E -. "问题暴露后重新设计" .-> F["新架构：入口保留 common.Context"]
    F --> G["Environment 安全探测字段和平台契约"]
    G --> H["生成统一 Capability Snapshot"]
    H --> I["服务按能力执行<br/>不存在的入口提前禁用"]

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class B,C,D,E danger
    class F,G,H,I fixed
```

## 2. Context 与 HostContext 边界

### 2.1 `getHostContext()` 返回的是什么

`UIContext.getHostContext()` 的声明是：

```typescript
getHostContext(): Context | undefined
```

它返回“承载当前 ArkUI 页面的 Ability 或 Extension 所使用的 Context”，不是任意
`ApplicationContext`。在 Compose 中，这个对象代表当前 Compose 页面的宿主，因此叫作
HostContext。

同一个 Compose 组件可能运行在普通页面、输入法 Panel、分享扩展页面等位置，所以
HostContext 的具体子类型并不固定。

### 2.2 哪些 Context 可以承载 UI

按项目当前使用的 DevEco API 20 SDK，可以承载 ArkUI 页面的 HostContext 如下：

| 承载 UI 的 Ability | 对应的 HostContext | 旧 Compose | 当前 Environment |
| --- | --- | --- | --- |
| `UIAbility` | `UIAbilityContext` | 只正式支持这一类 | 自动探测能力，已纳入修复 |
| `EmbeddableUIAbility` | `EmbeddableUIAbilityContext`，`UIAbilityContext` 的子类 | 因继承而兼容，但没有单独建模 | 按 `UIAbilityContext` 能力处理 |
| `UIExtensionAbility`、`ShareExtensionAbility`、`ActionExtensionAbility`、`EmbeddedUIExtensionAbility` | `UIExtensionContext` | 未支持，进入旧入口会被错误强转 | 按通用 Context 接入；Share 旧风险已真机验证，最终重构未复验 |
| `FormEditExtensionAbility` | `FormEditExtensionContext`，`UIExtensionContext` 的子类 | 未支持 | 按扩展 Context 接入，专属能力尚未验证 |
| `InputMethodExtensionAbility` | `InputMethodExtensionContext` | 未支持，是本次崩溃场景 | Context 安全初始化已接入；不扩展输入法专属能力 |
| `PhotoEditorExtensionAbility` | `PhotoEditorExtensionContext` | 未支持 | Environment 可由 `common.Context` 接收，尚未适配和验证 |
| `LiveFormExtensionAbility` | `LiveFormExtensionContext` | 未支持 | Environment 可由 `common.Context` 接收，尚未适配和验证 |

按继承关系概括：

```text
平台可承载 ArkUI 页面的 HostContext
├── UIAbilityContext
│   └── EmbeddableUIAbilityContext
├── UIExtensionContext
│   ├── FormEditExtensionContext
│   └── Share / Action / Embedded UI 等运行时扩展
├── InputMethodExtensionContext
├── PhotoEditorExtensionContext
└── LiveFormExtensionContext
```

判断一个 Context 能否作为 Compose UI HostContext 的核心条件，是它背后是否存在可承载
ArkUI 页面的 Ability 或 Extension：

```mermaid
flowchart TD
    A["Compose 组件已存在于 ArkUI 页面树"] --> B["UIContext.getHostContext()"]
    B --> C{"当前页面由谁承载？"}
    C -->|"普通应用页面"| D["UIAbilityContext"]
    C -->|"UI 扩展页面"| E["UIExtensionContext"]
    C -->|"输入法 Panel"| F["InputMethodExtensionContext"]
    C -->|"图片编辑页面"| G["PhotoEditorExtensionContext"]
    C -->|"实时卡片页面"| H["LiveFormExtensionContext"]
    D --> I["合法的 UI HostContext"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["继续探测具体能力<br/>不能假设能力全部相同"]

    K["ApplicationContext / 后台服务扩展"] --> L["没有 ArkUI 页面载体"]
    L --> M["不能作为 Compose UI HostContext"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class D,E,F,G,H,I,J fixed
    class L,M danger
```

以下 Context 不直接承载 Compose 页面，不应该作为 Compose 的 UI HostContext：

```text
ApplicationContext
AbilityStageContext
AppServiceExtensionContext
BackupExtensionContext / DistributedExtensionContext
WorkSchedulerExtensionContext / AccessibilityExtensionContext
DriverExtensionContext / VpnExtensionContext / FenceExtensionContext
FormExtensionContext（FormExtensionAbility 负责卡片数据和事件，不直接加载 Compose 页面）
```

后续平台新增 UI 承载能力时，仍需按实际 SDK 和真机行为补入分类；不能因为类型名带
Extension，就默认它能承载 Compose 页面。

### 2.3 旧 Compose 的真实支持范围

查看重构前基线源码可以确认：Compose 入口、Host 和 MessengerServices 的参数都声明为
`common.UIAbilityContext`，没有 `common.Context` 抽象，也没有针对 `UIExtensionContext`、
`InputMethodExtensionContext` 或 `extensionAbilityInfo` 的适配分支。`getContext()` 虽然是通用
入口，但取到对象后仍会执行 `as common.UIAbilityContext`。

因此需要明确区分：

- **旧 Compose 的支持范围**：只有 UIAbility；
- **平台支持范围**：多种 UI Ability 和 UI Extension 都能承载 ArkUI 页面；
- **当前架构的覆盖范围**：入口可以接收所有可承载 UI 的 `common.Context`，但并非每一种
  平台的专属能力都已经完成适配和真机验证。

旧代码的根源是：

> Compose 的初始化链路只按 UIAbility 宿主建模；它没有处理其它 UI HostContext，也没有在入口
> 明确拒绝这些 Context，而是强行断言成 UIAbilityContext，让差异在后续服务中暴露。

这不是说“非 UIAbility 在平台上都不支持”，也不是说它们的所有能力本来都不存在。旧方案没有
对支持范围做运行时校验；当输入法或 Share 等 UI 扩展进入同一入口时，未适配的能力差异就变成
了强转后的运行期崩溃。

## 3. 改动前的初始化与风险总览

### 3.1 改动前的初始化流程

Fusion 和 Skia 先在各自 `aboutToAppear()` 中调用 `getUIAbilityContext()`。该方法只检查 Context 是否存在，不检查它是否真的拥有 `abilityInfo` 等 `UIAbilityContext` 字段，随后直接使用 `as common.UIAbilityContext`。

取得 Context 后，`ComposeComponentHost.onAppear()` 的形参和内部保存字段仍然是 `common.UIAbilityContext`。这意味着后续所有服务在类型层面都被要求按 `UIAbilityContext` 工作。

`ComposeMessengerServices.init()` 收到同一个对象后，直接读取 `abilityCtx.windowStage` 和 `abilityCtx.abilityInfo.bundleName`，并把这些依赖传给 WindowStage、Accessibility、Share 和 AppIcon 等服务。

与此同时，Density、Camera 和 Locale 等模块没有继续使用 `onAppear()` 参数，而是又通过 `getContext(this)` 或全局 `getContext()` 重新获取 Context，再强转成 `UIAbilityContext`。因此 Context 来源被分裂成多份：入口传进来的 Context、组件全局 Context、模块全局 Context 和 UIContext 反向取得的 HostContext。

旧链路可以概括为：

```mermaid
flowchart TD
    A["Compose 页面 aboutToAppear"] --> B["getUIAbilityContext()"]
    B --> C["getHostContext() 或全局 getContext()"]
    C --> D["as UIAbilityContext<br/>仅修改编译期类型"]
    D --> E["Host / MessengerServices<br/>继续按 UIAbilityContext 建模"]
    E --> F["读取 abilityInfo.bundleName<br/>非 UIAbility Context 崩溃"]
    E --> G["读取 windowStage<br/>无窗口宿主后续调用失败"]
    E --> H["部分服务重新 getContext()<br/>可能拿到错误页面 Context"]
    E --> I["把同一 Context 直接传给 Share / AppIcon<br/>服务默认其能力完整"]
    F --> J["Panel / 扩展在初始化阶段退出"]
    G --> J
    H --> K["配置、权限、目录和分享行为不一致"]
    I --> K

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class C,D,E,F,G,H,I,J,K danger
```

### 3.2 风险总览

| 编号 | 风险 | 触发宿主 | 主要后果 | 严重度 | 后来是否处理 |
| --- | --- | --- | --- | --- | --- |
| R1 | 任意 Context 被强转为 `UIAbilityContext` | IME、UIExtension | 类型假设错误，后续字段访问失败 | 高 | 已改为 `common.Context` + Environment |
| R2 | Host 和服务 API 固定接收 `UIAbilityContext` | 所有非 UIAbility Context | 错误类型扩散到整个服务层 | 高 | 已改为 HostEnvironment |
| R3 | 直接读取 `abilityInfo.bundleName` | IME、Extension | 立即 TypeError / Panel 进程退出 | 高 | 已改用 `applicationInfo.name` |
| R4 | WindowStage 被当作必有对象 | IME、Panel、部分 Extension | Window/旋转/键盘初始化异常 | 高 | 已改为可选并标记 unsupported |
| R5 | Density 多处 `getContext(this) as UIAbilityContext` | 非普通组件宿主 | 配置、字体、颜色读取错误或静默回退 | 高 | 已改为 ConfigurationProvider |
| R6 | Locale/权限/启动按 UIAbility 设计 | IME、部分 Extension | 权限申请失败、URI 启动失败 | 中高 | 已改为通用 Context + 能力门禁 |
| R7 | Share 服务保存并调用 `UIAbilityContext` | IME、Extension | 分享入口可展示但调用必失败 | 中高 | 已加入 `share` 能力门禁 |
| R8 | Camera 通过全局 `getContext()` 强转 | IME、多实例页面 | 错误宿主、相机权限/文件路径失败 | 高 | 已改为注入 HostEnvironment |
| R9 | AppIcon 只依赖基础字段却限定 UIAbilityContext | Extension、IME | 设计耦合，错误使用全局/子类型 Context | 中 | 已放宽为 `common.Context` |
| R10 | Skia 重复创建 Accessibility，环境回调重复注册 | Skia、所有宿主 | 重复监听、重复事件、生命周期混乱 | 中高 | 已统一生命周期和单实例 |
| R11 | 销毁只清理部分服务 | 所有宿主 | Camera/Share/Window 等资源可能悬挂 | 中高 | 已补统一释放 |
| R12 | 能力缺失只写日志，业务无法预判 | 所有非完整 Ability 宿主 | UI 展示入口后调用才失败 | 中高 | 已增加 Capability Snapshot |
| R13 | `getHostContext` 失败后退回全局 `getContext()` | 多实例、PreCompose、复杂页面 | 可能绑定到错误页面 Context | 中 | 风险降低，但保留兼容回退 |

### 3.3 为什么问题会集中在初始化阶段

初始化代码会一次性创建 Density、WindowStage、Accessibility、Share、Camera 等基础服务。
它们在 `onAppear()` 中连续构造，并立即读取 `windowStage`、`abilityInfo` 或重新获取 Context。

因此，入口的错误类型不会只影响一个功能：第一个 `abilityInfo.bundleName` 就可能中断输入法
Panel 初始化；绕过之后，WindowStage、Density 和 Camera 又会继续触发同类问题。

这类故障不是“某个 API 偶发失败”，而是初始化协议错误：所有服务都被假定拥有
`UIAbilityContext` 的完整能力。

## 4. 风险与修复详情

风险编号沿用分析时的 R1-R13，便于和基线报告对照；详细顺序按影响归类：

- 4.1 是贯穿全局的根因 R1；
- 4.2-4.6 是会直接破坏初始化的入口、字段和对象问题；
- 4.7-4.11 是功能、监听和生命周期问题；
- 4.12-4.13 是服务依赖边界和 Context 来源问题。

本章代码均为对应提交的源码摘录：“改动前代码”取自 `ce1636abe6d3`，新架构代码取自
`d8002b49a193`。代码块中的注释会标明省略的日志或无关分支；关键判断、参数、调用顺序和失败
处理均与源码保持一致。

### 4.1 R1：入口强转不代表运行时检查

改动前 Fusion 和 Skia 都通过 `getUIAbilityContext()` 取得宿主对象。代码先调用 `getUIContext().getHostContext()`，再直接 `as common.UIAbilityContext`；如果 HostContext 为空，则退回全局 `getContext()` 后继续强转。

`as` 只是类型断言。输入法 Context 在运行时不会被转换成 UIAbilityContext，错误对象会原样传到下一层。真正的问题会在后续读取 `abilityInfo` 或 `windowStage` 时暴露。

风险点是 Context 身份没有被证明。只要对象不是普通 UIAbilityContext，入口层就已经把错误带进了整个初始化链路。

#### 4.1.1 旧方案的缺陷

- **类型断言无法证明真实能力**：`as UIAbilityContext` 只影响编译期类型，不会把
  `InputMethodExtensionContext` 或 `UIExtensionContext` 变成 UIAbility。
- **下游服务被迫继承错误假设**：Density、Window、Accessibility、Share、Camera 等服务仍直接
  访问 `UIAbilityContext` 专属字段；入口一旦传入错误对象，问题会扩散到整个初始化链路。
- **能力缺失没有统一结果**：字段不存在时，有的位置直接崩溃，有的位置吞掉异常并写日志，
  调用方无法提前知道当前宿主支持什么。
- **扩展成本高**：接入一种新的 Context 类型时，需要继续增加类型判断或修改多个服务。
  即使补上个别 `abilityInfo` 判断，也只是打补丁，不能阻止下一种 Context 再次遗漏。
- **Context 来源不唯一**：入口 Context、`getContext(this)` 和模块级 `getContext()` 混用，
  同一个 Compose 实例可能让不同服务拿到不同的宿主对象。

#### 4.1.2 问题场景与旧代码

- 在普通页面输入框中拉起 CMP 输入法时，`getHostContext()` 返回的是 `InputMethodExtensionContext`。
- `getUIAbilityContext()` 只检查对象非空便执行 `as UIAbilityContext`，因此错误对象继续传下去。
- 在 ShareExtension 中从外部应用分享文本给 ComposeSample 时，返回的是 `UIExtensionContext`，同样会进入错误链路。

**改动前代码**

文件：`fusionRenderer/Compose.ets`、`skiarender/Compose.ets`

```typescript
private getUIAbilityContext(): common.UIAbilityContext {
  const hostContext = this.getUIContext()?.getHostContext?.();
  if (hostContext) {
    return hostContext as common.UIAbilityContext;
  }
  return getContext() as common.UIAbilityContext;
}
```

修复前流程：

```mermaid
flowchart TD
    A["输入法 / ShareExtension 加载 Compose 页面"] --> B["Fusion/Skia.aboutToAppear<br/>调用 getUIAbilityContext()"]
    B --> C["优先执行 getUIContext().getHostContext()"]
    C --> D{"是否取得 HostContext？"}
    D -->|"取得"| E["仅在编译期执行<br/>as UIAbilityContext"]
    D -->|"为空"| F["兼容路径调用全局 getContext()"]
    F --> E
    E --> G["真实对象未改变<br/>仍是 InputMethodExtensionContext 或 UIExtensionContext"]
    G --> H["ComposeComponentHost.onAppear<br/>形参继续声明为 UIAbilityContext"]
    H --> I["Density / Window / Accessibility 等服务<br/>继承同一错误假设"]
    I --> J["入口不立即失败<br/>错误延后到 abilityInfo/windowStage 访问"]
    J --> K["最终触发 TypeError 或错误 Context 行为"]

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class E,G,J,K danger
```

#### 4.1.3 修复方案与流程

Fusion 和 Skia 不再通过 `getUIAbilityContext()` 强转宿主，而是把
`UIContext.getHostContext()` 返回的原始对象作为 `common.Context` 交给
`ComposeHostEnvironment`。

Environment 在唯一入口完成两件事：

1. 用 `HostContext` 安全读取基础字段，并按真实运行时契约判断平台能力；
2. 将固定的核心能力状态生成统一 Capability Snapshot，ArkTS 服务、Kotlin 业务和 UI 都读取
   同一份状态。

当前版本不增加对外声明特殊能力的公共 Adapter 接口。输入法自己的 `InputClient` 仍由 IMEKit
和样例的 `KeyboardSession` 管理；Compose 只解决初始化阶段的安全问题。

修复后流程：

```mermaid
flowchart TD
    A["输入法 / ShareExtension 加载 Compose 页面"] --> B["Fusion/Skia.aboutToAppear"]
    B --> C["getHostContext(): common.Context<br/>不执行 UIAbilityContext 强转"]
    C --> D{"HostContext 是否可用？"}
    D -->|"可用"| E["作为当前 Host 的唯一 Context"]
    D -->|"为空"| F["兼容回退：getContext()<br/>并保留来源风险标记"]
    E --> G["createComposeHostEnvironment()"]
    F --> G
    G --> H["HostContext 安全探测<br/>基础字段与平台能力契约"]
    H --> K["生成固定 8 项能力状态<br/>supported / degraded / unsupported"]
    K --> N["发布统一 Capability Snapshot"]
    N --> L["ArkTS 服务只查询能力<br/>不再读取类型专属字段"]
    N --> M["Kotlin 与 UI 读取同一份状态<br/>入口展示与实际调用保持一致"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class C,E,G,H,K,L,M,N fixed
```

#### 4.1.4 新旧架构的优缺点

| 对比维度 | 原方案优点 | 原方案缺点 | Environment 优点 | Environment 的限制与代价 |
| --- | --- | --- | --- | --- |
| Context 边界 | 只支持单一 UIAbility 时链路短，服务拿到对象即可使用，没有额外抽象层 | `as` 不验证真实类型；多个模块还会重新获取 Context，错误对象会扩散到全部下游 | 入口只保留真实 `common.Context`；基础字段和专属对象统一探测，由 Environment 管理 | 初始化多一层对象；兼容 `getContext()` 回退仍然存在，Context 来源风险没有彻底消失 |
| 能力判断 | 在能力固定、对象类型明确的 UIAbility 中无需额外判断，代码直接 | 缺失字段往往到具体服务访问时才暴露；无法提前区分不支持、就绪和调用失败 | 用显式状态和 `reasonCode` 描述能力；按字段和平台契约探测，例如交互式权限可覆盖全部 UI 扩展类型 | 需要维护能力规则；探测结果只证明调用前提满足，系统仍要做最终校验 |
| 服务依赖 | 服务直接调用 Context API，样板代码少，调试路径直观 | 服务强耦合 `UIAbilityContext`，一种新 Context 可能要修改多个服务，也难以用替身测试 | 服务依赖 Environment 和能力，弱化 Context 类型耦合；ArkTS、Kotlin 和 UI 使用同一状态 | 每次执行前都要读取最新能力，不能长期缓存；服务必须遵守 `supported` 等状态约定，否则门禁会失效 |
| 非核心能力 | 不需要额外接口，旧代码只按 UIAbility 假设调用 | 输入法、扩展专属能力无法通过统一协议进入快照 | 只暴露固定 8 项核心能力，不增加公共接入 API | 新增宿主专属能力时仍需单独设计；当前版本明确不提供这类扩展能力 |
| 动态变化 | Context 生命周期稳定且能力不变时没有额外订阅和消息开销 | 旧方案没有统一的能力降级回写 | 配置变化和监听注册失败可以在内部更新能力并重发快照 | 不再提供 Adapter 驱动的动态状态；若后续需要，应作为独立特性设计 |
| 失败处理 | 只记录日志的实现简单，不会因能力状态更新影响主流程 | 失败被静默吞掉；UI 仍展示入口，用户点击后才发现不可用，问题排查只能翻日志 | 注册失败会回写 `degraded`、`reasonCode` 并重发快照，业务可以立即禁用入口 | 增加状态和协议复杂度；调用方必须真正检查状态；回写状态只能暴露问题，不能自动恢复缺失能力 |

#### 4.1.5 核心代码对照

下面逐项给出代码，目的不是证明“新代码更长就更正确”，而是看清每个取舍对应的实现：

1. 先给出原方案的核心代码；
2. 再给出新架构的核心代码；
3. 最后说明旧方案保留了哪些简单性、付出了什么代价，新架构获得了什么、又增加了哪些成本。

示例省略了日志和与对比无关的分支。

**1. Context 边界：入口只传 `common.Context`，由 Environment 统一持有**

原方案在入口使用 `as common.UIAbilityContext`，所有下游都继承这个错误类型。新方案保留真实
Context，并分别探测可选对象：

原方案核心代码（`fusionRenderer/Compose.ets`、`ComposeComponentHost.ets`）：

```typescript
private getUIAbilityContext(): common.UIAbilityContext {
  const hostContext = this.getUIContext()?.getHostContext?.();
  if (hostContext) {
    return hostContext as common.UIAbilityContext;
  }
  return getContext() as common.UIAbilityContext;
}

onAppear(
  componentId: string,
  ctrl: InternalArkUIViewController,
  uiCtx: UIContext,
  abilityCtx: common.UIAbilityContext,
  onBackPressed: (() => boolean) | undefined,
  onTextToolbarUpdate: (params: TextToolbarParams) => void,
  onTextToolbarReset: () => void,
  preComposed: boolean = false,
  resolveRouterPageInfo?: () => observer.RouterPageInfo | undefined
): void {
  // 下游收到的是“被断言成 UIAbilityContext”的错误对象
  this.msgService.init(ctrl, uiCtx, abilityCtx, this.lifecycle, onBackPressed, onTextToolbarUpdate, onTextToolbarReset);
}
```

新架构核心代码（`ComposeComponentHost.ets`、`ComposeHostEnvironment.ets`）：

```typescript
// ComposeComponentHost.ets
const environment = createComposeHostEnvironment(abilityCtx, uiCtx);

// ComposeHostEnvironment.ets
readonly context: common.Context;

this.context = context;
this.windowStage = getWindowStage(context);
this.abilityContext = asUIAbilityContext(context);
```

这样 `context` 始终是平台传进来的真实对象；没有某项 Ability 能力时只得到
`undefined`，不会强行转换成 `UIAbilityContext`。

**取舍**：原方案在“只运行于 UIAbility”时更直接、代码更少，但它把校验成本推迟到了运行期；
Environment 提前校验并隔离 Context，代价是多一层边界对象。由于兼容回退仍保留，新方案
降低但没有彻底消除 Context 来源风险。

**2. 能力判断：按真实字段和平台契约判断，不按 Context 名称猜**

这句话可以拆成三部分理解：

> 判断能力时，看“当前对象实际具备什么结构”，并对照平台 API 的调用规则，而不是根据 Context 的类名或名称猜它能做什么。

##### 1. 按真实字段判断

拿到 `common.Context` 后，直接检查对象上实际存在的字段，例如：

```typescript
capabilities.abilityInfo !== undefined
capabilities.extensionAbilityInfo !== undefined
```

在代码中：

```typescript
const capabilities =
  context as Object as InteractivePermissionContextCapabilities;
```

这里的强制转换只是让编译器允许读取这些可选字段，不会改变运行时对象。

##### 2. 按平台契约判断

平台 API `requestPermissionsFromUser()` 明确规定：

> 只接受 `UIAbilityContext` 或 `UIExtensionContext`。

代码据此检查：

```typescript
// UIAbilityContext 特征
capabilities.abilityInfo !== undefined

// UIExtensionContext 特征
capabilities.extensionAbilityInfo !== undefined &&
typeof capabilities.startAbilityForResult === 'function' &&
typeof capabilities.terminateSelfWithResult === 'function'
```

这组字段和方法不是随便选的，它们对应平台真实类型所公开的接口。

例如：

| 对象 | 实际存在的能力 | 判断结果 |
| --- | --- | --- |
| `UIAbilityContext` | `abilityInfo` | 支持交互式权限 |
| `UIExtensionContext` | `extensionAbilityInfo`、两个 UI 结果方法 | 支持交互式权限 |
| `InputMethodExtensionContext` | 有 `extensionAbilityInfo`，但没有两个结果方法 | 不支持交互式权限 |
| `ApplicationContext` | 没有这些字段 | 不支持 |

##### 3. 不按 Context 名称猜

不能写成：

```typescript
// 不推荐
if (context.constructor.name.includes('UIExtension')) {
  return true;
}
```

也不能简单判断：

```typescript
// 不充分：InputMethodExtensionContext 也有 extensionAbilityInfo
if (context.extensionAbilityInfo !== undefined) {
  return true;
}
```

原因是：

- 类名在编译、包装或跨版本时不一定稳定；
- 只要名字里带 `Extension`，不代表它就是 `UIExtensionContext`；
- 输入法也属于 `ExtensionContext`，但它不能使用交互式权限弹窗；
- 用有限的 `extensionAbilityType` 枚举逐个判断，以后新增 UI 扩展时容易遗漏。

所以这里采用“结构判断”：

> 不只问对象叫什么，而是检查它是否体现了平台允许调用该 API 的字段和行为。

需要注意：该方法返回 `true` 只表示“当前 Context 满足调用交互式权限 API 的前提”，不表示用户已经授权，也不表示应用已经声明对应权限。真正调用时仍会检查权限声明、授权状态和设备能力。

例如交互式权限不维护有限的扩展类型枚举，而是检查平台稳定契约：

原方案核心代码（`LocaleProvider.ets`）：

```typescript
// 权限申请直接要求 UIAbilityContext，没有查询当前 Context 是否支持交互式权限
function requestPasteboardPermissionIfNeeded(
  ctx: common.UIAbilityContext | undefined,
  messenger?: Messenger | null,
): void {
  if (!ctx) {
    return;
  }
  if (!isPasteboardReadPermissionDeclared()) {
    return;
  }
  if (!needsPasteboardPermissionFromUser(ctx)) {
    ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: already granted, skip');
    return;
  }
  if (pasteboardPermissionUserDenied) {
    ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: user denied earlier, skip');
    return;
  }
  try {
    messenger?.send(MSG_PROACTIVE_CLEAR_FOCUS_BEFORE_PASTEBOARD_PERMISSION, '');
  } catch (e) {
    const msg = e instanceof Error ? e.message : String(e);
    ComposeLogger.w(TAG, `requestPasteboardPermissionIfNeeded: proactiveClearFocus send failed: ${msg}`);
  }
  try {
    const atManager = abilityAccessCtrl.createAtManager();
    const permissions: Permissions[] = [READ_PASTEBOARD_PERMISSION];
    atManager.requestPermissionsFromUser(ctx, permissions).then((result: PermissionRequestResult) => {
      const authResults: number[] = result.authResults ?? [];
      if (authResults.length > 0 &&
        authResults.some((value) => value !== abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED)) {
        pasteboardPermissionUserDenied = true;
        ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: user denied, suppress further requests');
      } else {
        ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: permission request completed');
      }
    }).catch((e: Object) => {
      const msg = e instanceof Error ? e.message : String(e);
      ComposeLogger.w(TAG, `requestPasteboardPermissionIfNeeded: request failed: ${msg}`);
    });
  } catch (e) {
    const msg = e instanceof Error ? e.message : String(e);
    ComposeLogger.w(TAG, `requestPasteboardPermissionIfNeeded: ${msg}`);
  }
}
```

新架构核心代码（`HostContext.ets`、`ComposeHostEnvironment.ets`）：

```typescript
// HostContext.ets
export function supportsInteractivePermission(
  context: common.Context | undefined,
): boolean {
  if (context === undefined) {
    return false;
  }
  const capabilities = context as Object as InteractivePermissionContextCapabilities;
  try {
    if (capabilities.abilityInfo !== undefined) {
      return true;
    }
    return capabilities.extensionAbilityInfo !== undefined &&
      typeof capabilities.startAbilityForResult === 'function' &&
      typeof capabilities.terminateSelfWithResult === 'function';
  } catch (_e) {
    return false;
  }
}

// ComposeHostEnvironment.ets
const canRequestPermission = supportsInteractivePermission(context);
this.setCapability(
  'pasteboardPermission',
  canRequestPermission
    ? ComposeHostCapabilityState.SUPPORTED
    : ComposeHostCapabilityState.UNSUPPORTED,
  canRequestPermission ? '' : 'pasteboard_permission_requires_ui_context',
);
this.setCapability(
  'camera',
  canRequestPermission
    ? ComposeHostCapabilityState.SUPPORTED
    : ComposeHostCapabilityState.UNSUPPORTED,
  canRequestPermission ? '' : 'camera_requires_interactive_permission_context',
);
```

`UIAbilityContext` 和所有继承 `UIExtensionContext` 的类型都能通过；输入法等普通扩展不会
误报为支持。

**取舍**：原方案不为能力判断付出成本，但只能建立在“所有宿主都是完整 UIAbility”这一错误前提上；
新方案能提前暴露缺失能力，代价是要维护探测规则，而且探测不等于系统最终授权。

**3. 服务依赖：服务读取能力，不读取 Context 的具体类型**

Window、Accessibility 等服务不再声明自己必须收到 `UIAbilityContext`，而是向 Environment
查询能力，再决定是否创建对应对象：

原方案核心代码（`ComposeMessengerServices.ets`）：

```typescript
init(
  ctrl: InternalArkUIViewController,
  uiCtx: UIContext,
  abilityCtx: common.UIAbilityContext,
  lifecycle: ComponentLifecycleImpl,
  // 其余回调参数省略
): void {
  this.windowStateManager =
    new WindowStageManager(abilityCtx.windowStage, this.messenger, lifecycle);
  this.accessibilityStateManager = new AccessibilityStateManager(this.messenger, lifecycle, abilityCtx.abilityInfo.bundleName);
}
```

新架构核心代码（`ComposeMessengerServices.ets`）：

```typescript
const windowStage = environment.isCapabilitySupported('window')
  ? environment.windowStage
  : undefined;
this.windowStateManager = new WindowStageManager(windowStage, this.messenger, lifecycle);

if (environment.isCapabilitySupported('accessibility')) {
  this.accessibilityStateManager = new AccessibilityStateManager(
    this.messenger,
    lifecycle,
    environment.bundleName,
    (): void => {
      environment.updateCapability(
        'accessibility',
        ComposeHostCapabilityState.DEGRADED,
        'accessibility_listener_registration_failed',
      );
    },
  );
}
```

因此服务只关心“当前有没有这项能力”；Context 是 UIAbility、IME 还是 Share，不再影响服务
的初始化代码。

**取舍**：原服务直接访问 Context，调用路径短，但每增加一种宿主类型都可能修改服务；新架构让
服务依赖能力，便于复用和测试，代价是每次执行前都要读取最新状态，并保证状态与真实服务同步。

**4. 特殊能力扩展：当前版本不新增公共 Adapter API**

旧方案没有统一的能力声明协议。入口拿到 `abilityCtx` 后，只把它当成
`UIAbilityContext`，再通过函数参数传给各个服务。服务保存同一个对象引用，之后直接读取字段
或调用方法；如果对象不是完整 UIAbilityContext，问题会在具体调用时暴露。

原方案核心代码（`ComposeComponentHost.ets`、`ComposeMessengerServices.ets`）：

```typescript
// 入口只接受 UIAbilityContext，特殊能力没有扩展协议
this.systemShareProxy = new SystemShareProxy(this.messenger);
this.systemShareProxy.initContext(abilityCtx);
this.appIconProxy = new AppIconProxy(this.messenger, abilityCtx);
```

当前版本不再引入 `ComposeHostAdapter` 等公共扩展接口，也不接受宿主自定义能力名。原因是：

- 修复 Context 强转崩溃只需要安全读取现有字段，不需要业务方新增接入契约；
- 输入法的 `InputClient` 生命周期属于 IMEKit，仍由输入法扩展和 `KeyboardSession` 管理；
- 新增公共 Adapter 会扩大 API 面，并改变普通输入法业务需要接入的 API。

当前方案只暴露固定的 8 项核心能力，由 Compose 从当前 Context 自动判断：

```typescript
const CORE_HOST_CAPABILITY_NAMES: string[] = [
  'configuration',
  'window',
  'share',
  'launcher',
  'pasteboardPermission',
  'camera',
  'accessibility',
  'applicationEnvironment',
];
```

例如：

```typescript
this.setCapability(
  'window',
  this.windowStage !== undefined
    ? ComposeHostCapabilityState.SUPPORTED
    : ComposeHostCapabilityState.UNSUPPORTED,
  this.windowStage !== undefined ? '' : 'window_stage_unavailable',
);
```

因此当前边界是：

```text
InputMethodExtensionContext
  ↳ Compose 能安全完成 UI 初始化
  ↳ InputClient/KeyboardController 继续由 KeyboardSession 使用
  ↳ Compose 不声明 inputSession，也不接管文字输入
```

```mermaid
flowchart TD
    A["任意 UI HostContext"] --> B["安全读取基础字段"]
    B --> C["按平台契约判断固定 8 项能力"]
    C --> D["生成 Capability Snapshot"]
    D --> E["ArkTS 服务按能力执行"]
    D --> F["Kotlin 读取能力状态"]
    G["输入法 KeyboardSession"] --> H["IMEKit InputClient"]
    H -. "不经过 Compose" .-> G

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef caution fill:#FFF4E5,stroke:#EF6C00,color:#8A4B08
    class A,B,C,D,E,F fixed
    class G,H caution
```

**取舍**：当前方案不新增业务 API，能更小范围地修复崩溃；代价是 Compose 不感知输入法
`InputClient`、扩展专属能力等非核心能力。如果以后确实需要这些能力，应作为独立特性设计，
再单独讨论公开接口和版本兼容。

**5. 运行期变化：保留内部配置与失败回写**

旧基线没有统一的能力状态更新入口。当前版本不提供 Adapter 动态订阅，只在 Compose 自身能够
确定的内部变化发生时更新能力：

1. `updateConfiguration()` 更新 `configuration`；
2. Accessibility、ApplicationEnvironment、WindowStage 监听注册失败时回写 `degraded`；
3. 已绑定的 Messenger 会收到重新序列化的完整快照。

```typescript
updateConfiguration(config: Configuration): void {
  this.configurationProvider.update(config);
  this.setCapability('configuration', ComposeHostCapabilityState.SUPPORTED);
}

updateCapability(name: string, state: ComposeHostCapabilityState, reasonCode: string = ''): void {
  if (!this.isKnownCapabilityName(name)) {
    return;
  }
  this.setCapability(name, state, reasonCode);
}
```

```mermaid
flowchart TD
    A["能力初始化完成"] --> B["绑定 Messenger"]
    B --> C["发送完整 Capability Snapshot"]
    D["配置更新或监听失败"] --> E["更新 Environment 内部固定能力"]
    E --> C
    C --> F["ArkTS 服务读取 Environment"]
    C --> G["Kotlin 更新 HostCapabilitySnapshot"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class A,B,C,D,E,F,G fixed
```

**取舍**：取消 Adapter 后，Compose 不再能接收宿主自定义的动态能力，但 API 面保持封闭、
业务接入成本更低；输入法真实输入仍由 `KeyboardSession` 直接完成，不依赖 Compose 能力系统。

**6. 失败处理：注册或执行失败时回写能力状态**

原方案只记录日志，调用方无法知道能力已经不完整。新方案会把失败写回 Environment：

原方案核心代码（`ComposeComponentHost.ets`）：

```typescript
try {
  const appCtx = abilityCtx.getApplicationContext();
  this.environmentCallback = new ComposeEnvironmentCallbackImpl(this);
  this.environmentCallbackId =
    appCtx.on('environment', this.environmentCallback);
} catch (e) {
  // 只写日志，能力快照和业务层完全不知道注册失败
  ComposeLogger.w(
    'ComposeComponentHost',
    `ApplicationContext environment register failed: ${e}`,
  );
}
```

新架构核心代码（`ComposeComponentHost.ets`）：

```typescript
try {
  if (environment.isCapabilitySupported('applicationEnvironment')) {
    const appCtx = environment.applicationContext;
    if (appCtx === undefined) {
      environment.updateCapability(
        'applicationEnvironment',
        ComposeHostCapabilityState.UNSUPPORTED,
        'application_context_unavailable',
      );
    } else {
      this.environmentCallback = new ComposeEnvironmentCallbackImpl(this);
      this.environmentCallbackId =
        appCtx.on('environment', this.environmentCallback);
    }
  }
} catch (e) {
  environment.updateCapability(
    'applicationEnvironment',
    ComposeHostCapabilityState.DEGRADED,
    'application_environment_listener_registration_failed',
  );
}
```

Accessibility 监听失败和 WindowStage 监听失败也使用同一方式分别回写
`accessibility=degraded`、`window=degraded`。状态变化会重新发布快照，UI 可以据此隐藏或禁用
入口，而不是等到用户点击后才发现失败。

**取舍**：原方案只写日志，代码简单且不阻断启动，但属于静默失败；新方案增加状态回写，让 UI 和
调用方能提前处理，代价是更多状态分支和消费方约束。能力被标记为 `degraded` 只表示“部分失败
已被看见”，并不会自动恢复缺失能力。

因此不能说原方案一无是处：**如果 Compose 永远只运行在能力完整的 UIAbility 中，原方案更短、
更直接、运行时开销更小。** 但当前 Compose 要运行在输入法、UI 扩展、共享扩展和未来包装
Context 中，原有前提已经不成立，原方案的简单性是用“隐藏的类型假设和运行期崩溃风险”换来的。

新方案的核心也不是“把 `UIAbilityContext` 改名为 `common.Context`”，而是把原来的
**类型驱动初始化**改成**能力驱动初始化**：Context 的具体类型停留在入口边界，下游只消费
经过验证的能力。它带来的收益是安全边界、可扩展性和可观测性，付出的代价是 Environment、
能力协议和状态同步的复杂度；在当前多 Context 和动态能力场景下，这个取舍比原方案更合理。

### 4.2 R2：错误类型扩散到全部服务

`ComposeComponentHost.onAppear()` 和 `ComposeMessengerServices.init()` 都声明接收 `common.UIAbilityContext`。这会让 Density、Window、Accessibility、Share、AppIcon 等服务天然依赖 Ability 类型。

这种设计的问题不是某一个服务写错，而是整个模块边界要求所有宿主都具备 `UIAbilityContext` 能力。
输入法、普通 Extension、UIExtension 和未来包装 Context 都被迫套入同一个错误模型。

**问题场景**

- 输入法 Panel 通过 `ComposeComponentHost.onAppear()` 启动 Compose 时，后续 Density、Window、Accessibility 等服务都收到 `UIAbilityContext` 类型。
- ShareExtension、EmbeddedUIExtension 等 UI 扩展也会进入相同的页面初始化入口，但它们没有
  UIAbility 的完整窗口模型。
- 因此一个宿主类型错误会同时影响窗口、配置、无障碍、分享、相机等多个服务，而不是只影响单个功能。

**改动前代码**

文件：`compose/ComposeComponentHost.ets`、`compose/ComposeMessengerServices.ets`

```typescript
onAppear(
  componentId: string,
  ctrl: InternalArkUIViewController,
  uiCtx: UIContext,
  abilityCtx: common.UIAbilityContext,
  onBackPressed: (() => boolean) | undefined,
  onTextToolbarUpdate: (params: TextToolbarParams) => void,
  onTextToolbarReset: () => void,
  preComposed: boolean = false,
  resolveRouterPageInfo?: () => observer.RouterPageInfo | undefined
): void {
  // 其余初始化步骤省略
  this.msgService.init(ctrl, uiCtx, abilityCtx, this.lifecycle, onBackPressed, onTextToolbarUpdate, onTextToolbarReset);
}

init(
  ctrl: InternalArkUIViewController,
  uiCtx: UIContext,
  abilityCtx: common.UIAbilityContext,
  lifecycle: ComponentLifecycleImpl,
  onBackPressed: (() => boolean) | undefined,
  onTextToolbarUpdate: (params: TextToolbarParams) => void,
  onTextToolbarReset: () => void
): void {
  // 后续所有服务都从这里取得 Ability Context
}
```

修复前流程：

```mermaid
flowchart TD
    A["实际宿主<br/>UIAbility / IME / ShareExtension / Embedded UI"] --> B["入口将对象断言为 UIAbilityContext"]
    B --> C["ComposeComponentHost.onAppear<br/>参数类型：UIAbilityContext"]
    C --> D["ComposeMessengerServices.init<br/>参数类型：UIAbilityContext"]
    D --> E["DensityManager<br/>假设 config 和 ApplicationContext 可用"]
    D --> F["WindowStageManager<br/>假设 windowStage 非空"]
    D --> G["AccessibilityStateManager<br/>假设 abilityInfo.bundleName 存在"]
    D --> H["SystemShareProxy<br/>假设可调用 UIAbility ShareKit"]
    E --> I["非 UIAbility 宿主：配置来源可能错误"]
    F --> J["非 UIAbility 宿主：窗口初始化崩溃"]
    G --> K["非 UIAbility 宿主：bundleName 读取崩溃"]
    H --> L["非 UIAbility 宿主：分享调用失败"]
    I --> M["一个入口类型错误扩散为多个服务问题"]
    J --> M
    K --> M
    L --> M

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class B,C,D,F,G,I,J,K,L,M danger
```

**修复方案**

`ComposeHostEnvironment` 成为唯一宿主描述对象。`ComposeComponentHost.onAppear()` 接收
`common.Context`，然后创建 Environment；`ComposeMessengerServices` 不再接收
`UIAbilityContext`，只接收 Environment。共享 Context 保留在 Environment 中，窗口、分享、
相机和配置分别通过能力或专用对象获取。

修复后流程：

```mermaid
flowchart TD
    A["任意宿主 Context<br/>统一为 common.Context"] --> D["createComposeHostEnvironment()"]
    B["UIContext<br/>页面与节点操作"] --> D
    D --> E["共享 Context<br/>resourceManager / 目录 / applicationInfo"]
    D --> F["ConfigurationProvider<br/>配置统一入口"]
    D --> G["windowStage 和 abilityContext<br/>可选字段"]
    D --> H["Capability Snapshot<br/>supported / degraded / unsupported"]
    E --> I["AppIcon / 通用 Context 服务"]
    F --> J["Density"]
    G --> K["Window / Keyboard / Share"]
    H --> L["Camera / Launcher / Permission / Accessibility"]
    I --> M["服务只读取 Environment，不再接收 UIAbilityContext"]
    J --> M
    K --> M
    L --> M

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class D,E,F,G,H,M fixed
```

### 4.3 R3：`abilityInfo.bundleName` 是直接崩溃点

`ComposeMessengerServices.init()` 直接读取 `abilityCtx.abilityInfo.bundleName` 创建 AccessibilityStateManager。Skia 后端随后又读取一次同样的字段。

InputMethodExtensionContext 没有 `abilityInfo`。一旦执行到这里，`abilityCtx.abilityInfo` 为 undefined，访问 `.bundleName` 会触发 TypeError。该问题会直接中断 Panel 初始化，是最明确的崩溃根因。

**问题场景**

- 用户点击输入框拉起 CMP 输入法，`InputMethodExtensionContext.abilityInfo` 不存在。
- `ComposeMessengerServices.init()` 创建 AccessibilityStateManager 时读取 `.bundleName`，输入法进程立即退出。
- 用户从系统备忘录分享文本给 ComposeSample 时，`UIExtensionContext` 同样不提供 `abilityInfo`，在分享扩展进程中复现相同崩溃。

**改动前代码**

文件：`compose/ComposeMessengerServices.ets`、`skiarender/Compose.ets`

```typescript
this.accessibilityStateManager = new AccessibilityStateManager(this.messenger, lifecycle, abilityCtx.abilityInfo.bundleName);

// Skia 后端随后又创建了第二份
this.accessibilityStateManager = new AccessibilityStateManager(this.host.msgService.messenger, this.host.lifecycle, abilityCtx.abilityInfo.bundleName);
```

修复前流程：

```mermaid
flowchart TD
    A["点击输入框拉起 CMP 输入法<br/>或从备忘录分享给 ComposeSample"] --> B["实际 Context<br/>InputMethodExtensionContext / UIExtensionContext"]
    B --> C["ComposeMessengerServices.init()"]
    C --> D["创建 AccessibilityStateManager"]
    D --> E["直接读取 abilityCtx.abilityInfo.bundleName"]
    E --> F{"abilityInfo 是否存在？"}
    F -->|"UIAbilityContext"| G["取得 bundleName<br/>无障碍初始化继续"]
    F -->|"IME / ShareExtension"| H["abilityInfo 属性不存在<br/>读取结果为 undefined"]
    H --> I["继续执行 undefined.bundleName"]
    I --> J["TypeError<br/>Cannot read property bundleName of undefined"]
    J --> K["Compose 初始化停在 aboutToAppear 阶段"]
    K --> L["输入法 Panel 或分享扩展进程退出"]
    C -. "Skia aboutToAppear 再次创建" .-> D

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class E,H,I,J,K,L danger
```

**修复方案**

bundleName 改由 `HostContext.getApplicationBundleName()` 从
`context.applicationInfo.name` 安全读取。若包装 Context 缺少字段或读取抛错，则返回空字符串，不再中断
Environment 构造；此时 `accessibility` 明确标为 `unsupported`，其他不依赖 bundleName 的服务仍可初始化。
`ApplicationContext` 也按同样原则安全读取，缺失时只关闭 `applicationEnvironment` 能力。

修复后流程：

```mermaid
flowchart TD
    A["InputMethodExtensionContext / UIExtensionContext"] --> B["HostContext 安全读取<br/>applicationInfo.name"]
    B --> C{"bundleName 非空？"}
    C -->|"是"| D["Environment 保存 bundleName<br/>accessibility = supported"]
    C -->|"缺失或读取失败"| E["Environment 保存空字符串<br/>accessibility = unsupported"]
    D --> F["AccessibilityStateManager<br/>只接收 bundleName 字符串"]
    F --> G["IME / ShareExtension 正常创建无障碍服务"]
    E --> H["跳过无障碍初始化<br/>Compose 其余能力继续"]
    B -. "旧路径" .-> I["读取 abilityInfo.bundleName"]
    I -. "已移除" .-> J["不再访问 undefined.bundleName"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef caution fill:#FFF4E5,stroke:#EF6C00,color:#8A4B08
    class B,D,F,G,H fixed
    class C,E caution
```

### 4.4 R4：WindowStage 不是所有宿主的必有能力

`ComposeMessengerServices.init()` 直接把 `abilityCtx.windowStage` 传给 WindowStageManager，而 WindowStageManager 字段和构造函数都要求非空 `WindowStage`。后续 `aboutToAppear()` 会调用 `windowStage.on(...)` 和 `getMainWindow()`。

IME 使用 Panel，没有普通 UIAbility WindowStage。即使类型断言没有立刻失败，后续窗口监听也会在 undefined 上调用方法。ComposeComponentHost 注册前景提示时也直接读取 `abilityCtx.windowStage`，没有能力判断。

**问题场景**

- 绕过 R3 后，输入法 Panel 继续初始化 WindowStageManager。
- Panel 没有普通 `UIAbilityContext.windowStage`，因此 `windowStage` 实际为 `undefined`。
- 生命周期进入 `WindowStageManager.aboutToAppear()` 后调用 `undefined.on(...)`，输入法进程再次退出。
- ShareExtension 同样不直接提供 WindowStage，因此在独立基线 HAP 中也复现了相同问题。

**改动前代码**

文件：`compose/ComposeMessengerServices.ets`、`compose/window/WindowStageManager.ets`、`compose/ComposeComponentHost.ets`

```typescript
// 缺少 windowStage 时仍把它传给非空构造参数
this.windowStateManager = new WindowStageManager(
  abilityCtx.windowStage,
  this.messenger,
  lifecycle,
);

private windowStage: window.WindowStage

aboutToAppear(): void {
  if (this.disposed) {
    return
  }
  if (!this.appeared) {
    this.appeared = true
    this.windowStage.on("windowStageEvent", this.windowStageEventCallback)
  }
  this.ensureWindowReady()
}

// ComposeComponentHost.registerWindowStageForegroundHint()
const ws = abilityCtx.windowStage;
ws.on('windowStageEvent', cb);
```

修复前流程：

```mermaid
flowchart TD
    A["输入法 Panel 或 ShareExtension<br/>绕过 R3 后继续初始化"] --> B["ComposeMessengerServices.init()"]
    B --> C["读取 abilityCtx.windowStage"]
    C --> D{"实际 Context 是否提供 WindowStage？"}
    D -->|"普通 UIAbility"| E["得到有效 WindowStage"]
    E --> F["WindowStageManager 注册窗口事件"]
    F --> G["窗口、旋转、键盘高度功能继续"]
    D -->|"IME Panel / ShareExtension"| H["windowStage 实际为 undefined"]
    H --> I["仍构造 WindowStageManager<br/>字段类型声明为非空"]
    I --> J["生命周期调用 aboutToAppear()"]
    J --> K["执行 windowStage.on('windowStageEvent', callback)"]
    K --> L["TypeError<br/>Cannot read property on of undefined"]
    L --> M["Compose 生命周期中断<br/>扩展进程退出"]

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class H,I,J,K,L,M danger
```

**修复方案**

`HostContext.getWindowStage()` 以可选字段读取，Environment 把结果保存为 `WindowStage | undefined`。能力状态根据对象是否存在标记 supported 或 unsupported。WindowStageManager 构造函数和全部访问点都接受 undefined；没有窗口时直接跳过监听。KeyboardManager 和前景提示也复用相同判断。

修复后流程：

```mermaid
flowchart TD
    A["任意 Host 创建 ComposeHostEnvironment"] --> B["getWindowStage(context)<br/>读取可选 windowStage"]
    B --> C{"windowStage 是否存在？"}
    C -->|"存在"| D["Capability Snapshot<br/>window = supported"]
    D --> E["WindowStageManager 注册窗口事件"]
    E --> F["KeyboardManager 监听高度"]
    E --> G["Fusion 注册前景提示"]
    F --> H["窗口相关功能可用"]
    G --> H
    C -->|"不存在"| I["Capability Snapshot<br/>window = unsupported"]
    I --> J["WindowStageManager 不注册监听"]
    J --> K["跳过旋转、inset、键盘高度和前景提示"]
    K --> L["Compose 布局、绘制、触摸和首帧继续运行"]
    H --> M["用户无窗口能力时入口按 Snapshot 禁用"]
    L --> M

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class B,D,I,J,L,M fixed
```

### 4.5 R5：Density 直接依赖全局 Context

改动前 DensityManager 有 7 处类似代码：

```typescript
getContext(this) as common.UIAbilityContext
```

这些调用分布在初始字体、Environment 回调、字体缩放、字重、字体 ID、颜色模式和销毁阶段。`getContext(this)` 在独立管理类中可能取不到预期页面，也可能取到当前顶层页面而不是目标 Compose 实例。

如果强转失败或 `.config` 不存在，读取会进入 catch，但错误往往只写日志。结果不是每次都会崩溃，而是字体、颜色、密度等功能静默错误，更难发现。

**问题场景**

- 在输入法 Panel 中，DensityManager 作为独立管理对象再次调用 `getContext(this)`，该值不保证等于当前 Compose Host 的 Context。
- 多个 Compose 页面或 PreCompose 同时存在时，页面切换、配置回调或延迟销毁可能取到当前顶层页面，而不是发起调用的 Compose 实例。
- 当前设备上的输入法路径能够返回配置，没有崩溃，但字体、颜色和密度仍依赖隐式 Context 来源，属于潜伏耦合。

**改动前代码**

文件：`compose/density/DensityManager.ets`

```typescript
// 构造函数前部
const that = this

// 初始字体（外层 try/catch 省略）
const context = getContext(this) as common.UIAbilityContext
const initialFontId = (context.config as ConfigurationWithWeight).fontId ?? ''
requestSystemThemeFontPath(initialFontId)

// Environment 回调（外层 try/catch 省略）
const context = getContext(this) as common.UIAbilityContext
this.environmentCallbackId = context.getApplicationContext().on('environment', {
  onConfigurationUpdated(config: Configuration) {
    that.updateConfig(config)
    that.notifyDensityChanged('environment')
  },
  onMemoryLevel(level: number) {}
})

// 运行时配置读取
const context = getContext(this) as common.UIAbilityContext
config = context.config as ConfigurationWithWeight
```

修复前流程：

```mermaid
flowchart TD
    A["CMP 输入法 / 多实例页面 / PreCompose<br/>需要读取密度配置"] --> B["DensityManager 的 7 个调用点"]
    B --> C["各自执行 getContext(this)"]
    C --> D["直接 as UIAbilityContext"]
    D --> E{"取得的 Context 是否目标 Compose 宿主？"}
    E -->|"是"| F["读取 context.config"]
    F --> G["读取 getApplicationContext().on('environment')"]
    G --> H["字体缩放 / 字重 / 颜色模式正常"]
    E -->|"否：页面切换、顶层页面或包装 Context"| I["Context 来源与目标实例不一致"]
    E -->|"否：非 UIAbility Context"| J["config 或 ApplicationContext 不可用"]
    I --> K["进入 catch 或静默回退"]
    J --> K
    K --> L["字体、颜色、密度与目标页面不一致"]
    L --> M["页面可能显示正常，但主题配置错误且难定位"]

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class C,D,I,J,K,L,M danger
```

**修复方案**

Environment 在构造时只读取一次 `context.config`，并保存到 `ComposeHostConfigurationProvider`。DensityManager 接收 Environment，不再调用 `getContext(this)`。后续配置变化统一由 ComposeComponentHost 写入 Provider；Density 自己只维护派生缓存。缺少 Configuration 时使用宿主默认值、`fp/vp` 比值和平台颜色回退。

修复后流程：

```mermaid
flowchart TD
    A["ComposeHostEnvironment 构造"] --> B["从当前 Host Context 只读取一次 config"]
    B --> C["ComposeHostConfigurationProvider"]
    D["ComposeComponentHost.onConfigurationUpdate"] -->|"配置变化统一写入"| C
    C --> E["DensityManager 读取统一 Provider"]
    E --> F["getFontScale / getFontWeightScale"]
    E --> G["getFontId / getColorMode"]
    F --> H{"配置字段是否完整？"}
    G --> H
    H -->|"完整"| I["使用当前 Host 的真实配置"]
    H -->|"缺失或 degraded"| J["fp2px/vp2px ratio<br/>fontScale=1 / colorMode=-1"]
    I --> K["所有 Compose 实例使用各自 Environment"]
    J --> K
    L["旧 getContext(this)<br/>7 个隐式来源"] -. "已移除" .-> E

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class B,C,D,E,I,J,K fixed
```

### 4.6 R8：Camera 使用全局 Context

CameraBridge 的 `resolveAbilityContext()` 使用全局 `getContext()` 强转。CameraProxy 创建时把这个对象保存为 `uiAbilityContext`，之后用于：

- 相机管理器；
- 权限申请；
- 照片写入媒体库；
- 录像文件目录；
- 路径和媒体相关 API。

相机代理虽然按需创建，但一旦多实例页面或 IME 调用，就可能绑定到错误 Context。错误会在真正打开相机、保存文件或申请权限时出现，排查成本高。

**问题场景**

- 输入法通过 `compose.camera:ensureBridge` 初始化相机时，CameraBridge 使用全局 `getContext()` 并强转 `UIAbilityContext`。
- 输入法 Context 下相机枚举可以成功，但相机权限申请会因 Context 类型不匹配失败。
- 多实例 Compose 或 PreCompose 页面中，全局 `getContext()` 还可能指向当前顶层页面，而不是发起相机请求的实例，导致权限、媒体库或文件目录绑定错误。
- 同一设备上的普通 `UIAbilityContext` 对照组可以正常申请相机权限，排除了设备能力问题。

**改动前代码**

文件：`compose/camera/CameraBridge.ets`、`compose/camera/CameraProxy.ets`

```typescript
function resolveAbilityContext(): common.UIAbilityContext {
  return getContext() as common.UIAbilityContext
}

const abilityCtx = resolveAbilityContext()
const proxy = new CameraProxy(messenger)
proxy.initUIContext(abilityCtx)

private getAbilityContext(): common.UIAbilityContext {
  return this.uiAbilityContext ??
    (getContext() as common.UIAbilityContext)
}
```

修复前流程：

```mermaid
flowchart TD
    A["用户打开相机或请求可用相机"] --> B["Kotlin CameraController.initialize / availableCameras"]
    B --> C["发送 compose.camera:ensureBridge"]
    C --> D["ArkTS CameraBridge.ensureBridge"]
    D --> E["resolveAbilityContext()"]
    E --> F["全局 getContext() as UIAbilityContext"]
    F --> G["CameraProxy 保存 uiAbilityContext"]
    G --> H["创建 CameraManager"]
    G --> I["申请相机权限"]
    G --> J["计算媒体库和录像文件目录"]
    H --> K{"实际 Context 是否属于目标宿主？"}
    I --> K
    J --> K
    K -->|"普通 UIAbility 且页面绑定正确"| L["枚举、权限、保存流程正常"]
    K -->|"IME Context"| M["枚举可能成功<br/>权限 API 拒绝 InputMethodExtensionContext"]
    K -->|"多实例 / 顶层页面 / 其他扩展"| N["绑定到错误页面 Context"]
    M --> O["requestPermission 失败<br/>相机入口无法继续"]
    N --> P["文件目录错误或异步 EVENT_ERROR"]
    O --> Q["Kotlin 收到失败结果或等待回调"]
    P --> Q

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class E,F,G,K,M,N,O,P,Q danger
```

**修复方案**

CameraBridge 改为绑定 `ComposeHostEnvironment`，不再调用全局 `getContext()`。`ensureCameraProxy()` 在创建或复用代理前检查 `camera` 能力；不支持时主动释放旧代理并返回 `camera_capability_unavailable`。CameraProxy 使用 Environment 中注入的 `common.Context`。Kotlin 侧由 `CameraManager.isHostCapabilitySupported()` 提供能力查询；`CameraException` 属于 `ui-adaptive` 层，因此由 `availableCameras()` 和 `OhosCameraController.initialize()` 在发送 RPC 前读取结果并抛出 `camera-unsupported`，避免 `ui` 模块反向依赖上层异常类型。

修复后流程：

```mermaid
flowchart TD
    A["用户打开相机或请求可用相机"] --> B["Kotlin CameraController.initialize / availableCameras"]
    B --> C{"HostCapabilitySnapshot<br/>camera = supported？"}
    C -->|"否"| D["不发送 ensureBridge"]
    D --> E["立即返回 camera-unsupported<br/>UI 入口隐藏或禁用"]
    C -->|"是"| F["发送 compose.camera:ensureBridge"]
    F --> G["ArkTS CameraBridge 再次检查 Environment"]
    G --> H{"Environment.camera 仍为 supported？"}
    H -->|"否，状态已变化"| I["释放旧 CameraProxy<br/>发送 camera_capability_unavailable"]
    I --> J["Kotlin 返回明确失败原因"]
    H -->|"是"| K["new CameraProxy(messenger, environment.context)"]
    K --> L["权限申请使用当前 Host Context"]
    K --> M["相机枚举、媒体库、文件目录使用同一 Context"]
    L --> N["请求结果与 Camera Snapshot 保持一致"]
    M --> N

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class C,D,E,F,G,H,I,J,K,L,M,N fixed
```

**功能与生命周期类风险（R6、R7、R10-R12）**

### 4.7 R6：Locale、权限和启动能力被默认成 UIAbility

改动前 LocaleProvider 的参数类型、权限查询、权限申请和 `startAbility` 都按 `UIAbilityContext` 设计。

其中 `applicationInfo.accessTokenId` 和 pasteboard 本身并不需要 AbilityContext，但代码签名仍然要求 UIAbilityContext。输入法或普通 Extension 即使拥有类似字段，也会被错误模型限制。

`requestPermissionsFromUser()` 在不同 Context 类型上的支持范围不同。输入法 Context 不支持交互式权限时，代码通常只会进入 catch 或 Promise reject，调用方无法提前知道该能力不可用。

**改动前代码**

文件：`compose/locale/LocaleProvider.ets`

```typescript
function isPasteboardReadPermissionGranted(
  ctx: common.UIAbilityContext,
): boolean {
  try {
    const atManager = abilityAccessCtrl.createAtManager();
    const tokenId = ctx.applicationInfo.accessTokenId;
    const status = atManager.checkAccessTokenSync(tokenId, READ_PASTEBOARD_PERMISSION);
    return status === abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED;
  } catch (e) {
    const msg = e instanceof Error ? e.message : String(e);
    ComposeLogger.w(TAG, `isPasteboardReadPermissionGranted: ${msg}`);
    return false;
  }
}

function requestPasteboardPermissionIfNeeded(
  ctx: common.UIAbilityContext | undefined,
  messenger?: Messenger | null,
): void {
  if (!ctx) {
    return;
  }
  if (!isPasteboardReadPermissionDeclared()) {
    return;
  }
  if (!needsPasteboardPermissionFromUser(ctx)) {
    ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: already granted, skip');
    return;
  }
  if (pasteboardPermissionUserDenied) {
    ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: user denied earlier, skip');
    return;
  }
  try {
    messenger?.send(MSG_PROACTIVE_CLEAR_FOCUS_BEFORE_PASTEBOARD_PERMISSION, '');
  } catch (e) {
    const msg = e instanceof Error ? e.message : String(e);
    ComposeLogger.w(TAG, `requestPasteboardPermissionIfNeeded: proactiveClearFocus send failed: ${msg}`);
  }
  try {
    const atManager = abilityAccessCtrl.createAtManager();
    const permissions: Permissions[] = [READ_PASTEBOARD_PERMISSION];
    atManager.requestPermissionsFromUser(ctx, permissions).then((result: PermissionRequestResult) => {
      const authResults: number[] = result.authResults ?? [];
      if (authResults.length > 0 &&
        authResults.some((value) => value !== abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED)) {
        pasteboardPermissionUserDenied = true;
        ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: user denied, suppress further requests');
      } else {
        ComposeLogger.d(TAG, 'requestPasteboardPermissionIfNeeded: permission request completed');
      }
    }).catch((e: Object) => {
      const msg = e instanceof Error ? e.message : String(e);
      ComposeLogger.w(TAG, `requestPasteboardPermissionIfNeeded: request failed: ${msg}`);
    });
  } catch (e) {
    const msg = e instanceof Error ? e.message : String(e);
    ComposeLogger.w(TAG, `requestPasteboardPermissionIfNeeded: ${msg}`);
  }
}
```

修复前流程：

```mermaid
flowchart TD
    A["用户读取剪贴板或打开 URI"] --> B["LocaleProvider<br/>参数类型固定为 UIAbilityContext"]
    B --> C["没有查询宿主能力<br/>直接准备调用系统 API"]
    C --> D{"实际宿主是否满足调用条件？"}
    D -->|"普通 UIAbility"| E["requestPermissionsFromUser / startAbility"]
    E --> F["能力满足时调用成功"]
    D -->|"输入法等普通扩展"| G["交互式权限不受支持"]
    D -->|"缺少 startAbility 的 Context"| H["URI 启动方法不存在"]
    G --> I["Promise reject 或进入 catch"]
    H --> J["调用失败"]
    I --> K["只写日志<br/>业务无法提前隐藏入口"]
    J --> K

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class B,C,D,G,H,I,J,K danger
```

**修复方案**

LocaleProvider 的参数改为 `common.Context`，并增加能力查询回调。剪贴板权限使用独立的
`pasteboardPermission`，URI 启动使用 `launcher`。交互式权限不再枚举少量
`extensionAbilityType`：HostContext 识别 `abilityInfo`，或识别“存在 `extensionAbilityInfo`
且同时具备 `startAbilityForResult` / `terminateSelfWithResult`”的完整平台契约。这样 Share、
Embed、FormEdit 以及未来继承 `UIExtensionContext` 的类型都会正确放开；输入法等普通
ExtensionContext 仍标为 `unsupported`。URI 启动仍要求真实的 `startAbility` 方法。

修复后流程：

```mermaid
flowchart TD
    A["LocaleProvider.init"] --> B["注入 HostEnvironment 能力查询"]
    B --> C{"操作类型"}
    C -->|"读取剪贴板"| D{"pasteboardPermission"}
    D -->|"unsupported"| E["跳过交互式申请<br/>使用进程内缓存"]
    D -->|"supported"| F["checkAccessToken / requestPermissionsFromUser"]
    F -. "前提：UIAbility 或完整 UI 扩展契约" .-> J["不再依赖有限的 extensionType 枚举"]
    C -->|"打开 URI"| G{"launcher + startAbility"}
    G -->|"否"| H["记录 unsupported，不调用"]
    G -->|"是"| I["startAbility(want)"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class B,C,D,E,F,G,H,I,J fixed
```

### 4.8 R7：Share 没有能力判断

SystemShareProxy 在初始化时只接收 `UIAbilityContext` 并保存。没有 `abilityInfo` 的宿主仍需经过类型断言才能传进来。

当用户触发分享时，代码才检查 `this.context` 是否为空。如果不是普通 UIAbility，可能出现“分享入口仍存在，但 ShareKit 调用失败”的问题。初始化阶段没有告诉业务分享能力是否存在。

**改动前代码**

文件：`compose/share/SystemShareProxy.ets`、`compose/ComposeMessengerServices.ets`

```typescript
export class SystemShareProxy {
  private context: common.UIAbilityContext | null = null;

  initContext(ctx: common.UIAbilityContext): void {
    this.context = ctx;
  }

  private handleShow(message: string): void {
    // message 解析、req/items 校验以及 SharedData / options / controller 构造省略
    if (!this.context) {
      hilog.error(DOMAIN, TAG, 'handleShow: context is null');
      this.messenger.send("compose.share:failed",
        JSON.stringify({
          callbackId: req.callbackId,
          error: 'context is null'
        }));
      return;
    }
    // 后续构造 SharedData、options、controller 后调用
    controller.show(this.context, options);
  }
}

// 初始化阶段没有能力判断
this.systemShareProxy.initContext(abilityCtx);
```

修复前流程：

```mermaid
flowchart TD
    A["用户看到分享入口并点击分享"] --> B["ShareManager 发送 compose.share:show"]
    B --> C["SystemShareProxy 使用初始化时保存的 Context"]
    C --> D{"context 是否为空？"}
    D -->|"为空"| E["调用时返回 context is null"]
    D -->|"非空"| F["不再检查 share 能力或 Context 类型"]
    F --> G["controller.show(this.context, options)"]
    G --> H["非 UIAbility Context 调用失败"]
    H --> I["通过异步失败事件返回<br/>初始化阶段的 UI 无法预判"]
    E --> I

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class C,F,G,H,I danger
```

**修复方案**

SystemShareProxy 改为接收 Environment。每次 `compose.share:show` 都重新读取 `share` 能力；只有 supported 时才使用 Environment 已解析的 `abilityContext`。Kotlin ShareManager 的 `isShareAvailable()` 和 `shareMultiple()` 也读取同一能力快照，因此 UI 和实际调用不会分叉。

修复后流程：

```mermaid
flowchart TD
    A["ShareManager.isShareAvailable()"] --> B{"Kotlin 快照 share=supported？"}
    B -->|"否"| C["隐藏或禁用分享入口"]
    C --> D["shareMultiple 直接返回 share_unsupported"]
    B -->|"是"| E["发送 compose.share:show"]
    E --> F["SystemShareProxy 再次检查 Environment"]
    F -->|"否"| G["返回 share_capability_unavailable"]
    F -->|"是"| H["使用 Environment.abilityContext 调用 ShareKit"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class A,B,C,D,E,F,G,H fixed
```

### 4.9 R10：Accessibility 和环境回调重复

ComposeMessengerServices 已经创建一个 AccessibilityStateManager。Skia 后端又在 `aboutToAppear()` 中额外创建一个，使 Skia 页面存在两套 Accessibility 监听和两套销毁逻辑。

ApplicationContext 的 `environment` 回调也有两条来源：DensityManager 自己注册一条，ComposeComponentHost 再注册一条。配置变化可能触发多次刷新，监听和退订责任也不清晰。

**改动前代码**

文件：`compose/ComposeMessengerServices.ets`、`skiarender/Compose.ets`、`compose/ComposeComponentHost.ets`、`compose/density/DensityManager.ets`

```typescript
// MessengerServices 创建一份
this.accessibilityStateManager = new AccessibilityStateManager(this.messenger, lifecycle, abilityCtx.abilityInfo.bundleName);

// Skia 又创建一份
this.accessibilityStateManager = new AccessibilityStateManager(this.host.msgService.messenger, this.host.lifecycle, abilityCtx.abilityInfo.bundleName);

// Host 注册 environment
const appCtx = abilityCtx.getApplicationContext();
this.environmentCallbackId = appCtx.on('environment', this.environmentCallback);

// Density 内部再次注册 environment（构造函数前部已定义 const that = this）
const context = getContext(this) as common.UIAbilityContext
context.getApplicationContext().on('environment', {
  onConfigurationUpdated(config: Configuration) {
    hilog.info(DOMAIN, TAG, 'FONT DensityManager receive onConfigurationUpdated from ApplicationContext');
    that.updateConfig(config)
    that.notifyDensityChanged('environment')
  },
  onMemoryLevel(level: number) {}
})
```

修复前流程：

```mermaid
flowchart TD
    A["Compose Host 初始化"] --> B["MessengerServices 创建<br/>第 1 个 AccessibilityStateManager"]
    A --> C["Skia aboutToAppear 再创建<br/>第 2 个 AccessibilityStateManager"]
    A --> D["ComposeComponentHost 注册<br/>第 1 个 ApplicationContext.environment"]
    A --> E["DensityManager 再注册<br/>第 2 个 ApplicationContext.environment"]
    B --> F["同一页面注册多套无障碍监听"]
    C --> F
    D --> G["同一次配置变化触发多次刷新"]
    E --> G
    F --> H["事件重复或重复发送"]
    G --> I["刷新顺序和监听归属不清晰"]
    H --> J["多个所有者分别维护释放逻辑"]
    I --> J
    J --> K["出现遗漏、重复退订或旧实例残留"]

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class B,C,D,E,F,G,H,I,J,K danger
```

**修复方案**

Skia 不再自行创建 AccessibilityStateManager。`ComposeMessengerServices` 在每个 Host 中只创建一个实例，并且只在 `accessibility=supported` 时创建。WindowStage 和 Accessibility 都注册到同一个 ComponentLifecycle，由 lifecycle 统一调用销毁；MessengerServices 不再重复调用 `aboutToDisappear()`。ApplicationContext 的 `environment` 回调也只由 ComposeComponentHost 注册一次。

注册失败也不再只写日志：Accessibility 主监听注册失败时回写
`accessibility=degraded`；ApplicationContext 的 `environment` 注册失败时回写
`applicationEnvironment=degraded`。两项都会带 `reasonCode` 并重发快照，业务不会把“部分可用”
误认为完整可用。

修复后流程：

```mermaid
flowchart TD
    A["ComposeComponentHost"] --> B["ComposeMessengerServices"]
    B --> C["单个 AccessibilityStateManager"]
    B --> D["单个 WindowStageManager"]
    A --> E["单个 ApplicationContext.environment 回调"]
    C --> F["ComponentLifecycle.aboutToDisappear"]
    D --> F
    E --> G["Host.onDisappear 统一退订"]
    F --> H["服务只置空引用，不重复销毁"]
    C -. "注册失败" .-> I["accessibility = degraded<br/>重发快照"]
    E -. "注册失败" .-> J["applicationEnvironment = degraded<br/>重发快照"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef caution fill:#FFF4E5,stroke:#EF6C00,color:#8A4B08
    class A,B,C,D,E,F,G,H fixed
    class I,J caution
```

### 4.10 R11：销毁只覆盖部分服务

`ComposeMessengerServices.onDestroy()` 改动前只销毁 DensityManager 并清空 Controller，没有显式处理 Camera、Share、WindowStage 和 Accessibility 持有的资源。

生命周期层会调用部分 observer 的 `aboutToDisappear()`，但 Camera 的进程级代理、Share 保存的 Context 等对象没有明确清理。页面切换或多实例场景下可能出现单例悬挂、重复监听或旧 Context 残留。

**改动前代码**

文件：`compose/ComposeMessengerServices.ets`

```typescript
onDestroy(): void {
  this.densityManager?.onDestroy();
  this.densityManager = null;
  this.controller = null;
}
```

Camera、Share、WindowStage、Accessibility 和 DragAndDrop 等对象都没有在同一个所有者中显式释放。

修复前流程：

```mermaid
flowchart TD
    A["Compose 页面退出"] --> B["调用 onDisappear"] --> C["lifecycle 清理部分 observer"]
    C --> D["MessengerServices.onDestroy()"]
    D --> E["只销毁 DensityManager"]
    E --> F["Camera 进程级代理未释放"]
    E --> G["Share 保存的旧 Context 未清空"]
    E --> H["WindowStage / Accessibility 可能残留"]
    F --> I["页面切换或多实例时发生悬挂或串用"]
    G --> I
    H --> I

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class E,F,G,H,I danger
```

**修复方案**

销毁分成三个明确阶段。首先由 ComponentLifecycle 调用 WindowStage 和 Accessibility 的 `aboutToDisappear()`；然后 ComposeMessengerServices 释放 Density、Camera，并清空服务引用；最后 `ComposeHostEnvironment.dispose()` 清空 Messenger 引用。Camera 释放时校验代理所属的 Messenger，避免旧页面清理新页面代理。

修复后流程：

```mermaid
flowchart TD
    A["Host.onDisappear"] --> B["lifecycle.aboutToDisappear()"]
    B --> C["WindowStage / Accessibility 注销监听"]
    A --> D["MessengerServices.onDestroy()"]
    D --> E["Density.onDestroy"]
    D --> F["releaseCameraProxy(expectedMessenger)"]
    D --> G["清空 Share/AppIcon/Drag 等引用"]
    A --> H["HostEnvironment.dispose()"]
    H --> I["Messenger 引用置空"]
    C --> J["Host 资源完成单一所有者清理"]
    E --> J
    F --> J
    G --> J
    I --> J

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class A,B,C,D,E,F,G,H,I,J fixed
```

### 4.11 R12：能力缺失没有统一结果

改动前很多能力缺失路径只记录日志：

- WindowStage 缺失时部分路径继续；
- UIObserver 注册失败只写日志；
- Accessibility 注册失败只写日志；
- Share 调用失败通过异步消息返回错误字符串；
- Camera 错误通过异步事件返回；
- Density 失败后使用默认值。

各模块的实现方式不同，业务方无法在创建 UI 前查询“当前宿主支持什么”。这会导致入口展示与实际能力不一致，也会使问题定位依赖日志。

这里需要区分业务能力和页面观测增强：`UIObserver` 注册用于路由可见性同步，它不能决定某个
Compose 业务入口是否存在。最终修复把业务能力统一进 Snapshot，但 `UIObserver` 仍保持
尽力执行（best-effort），不新增独立 capability。

**改动前代码**

文件：`compose/ComposeComponentHost.ets`、`compose/density/DensityManager.ets`、`compose/share/SystemShareProxy.ets`

```typescript
// ComposeComponentHost.ets
try {
  uiCtx.getUIObserver().on('routerPageUpdate', this.pageStateListener);
  this.syncRouterPage();
  ComposeLogger.i('ComposeComponentHost', `UIObserver routerPageUpdate registered`);
} catch (e) {
  ComposeLogger.w('ComposeComponentHost', `UIObserver not supported or failed: ${e}`);
}

// DensityManager.ets
// 构造函数前部已定义 const that = this
try {
  const context = getContext(this) as common.UIAbilityContext
  this.environmentCallbackId = context.getApplicationContext().on('environment', {
    onConfigurationUpdated(config: Configuration) {
      that.updateConfig(config)
      that.notifyDensityChanged('environment')
    },
    onMemoryLevel(level: number) {}
  })
} catch (e) {
  hilog.error(DOMAIN, TAG, 'FONT DensityManager subscribe environment error');
}

// SystemShareProxy.ets
if (!this.context) {
  hilog.error(DOMAIN, TAG, 'handleShow: context is null');
  this.messenger.send("compose.share:failed",
    JSON.stringify({
      callbackId: req.callbackId,
      error: 'context is null'
    }));
  return;
}
```

修复前流程：

```mermaid
flowchart TD
    A["Host 初始化"] --> B["各服务分别探测或直接调用"]
    B --> C["WindowStage 缺失<br/>部分路径继续运行"]
    B --> D["UIObserver / Accessibility 注册失败<br/>只写日志"]
    B --> E["Share / Camera 失败<br/>通过异步字符串或事件返回"]
    C --> F["没有统一结果"]
    D --> F
    E --> F
    F --> G["UI 不知道开放哪些入口"]
    G --> H["用户点击后才发现能力不可用"]
    H --> I["排查依赖日志，无法提前判断"]

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class B,C,D,E,F,G,H,I danger
```

**修复方案**

ComposeHostEnvironment 维护统一的固定能力快照，共 8 项：

```text
核心能力（固定 8 项）
configuration
window
share
launcher
pasteboardPermission
camera
accessibility
applicationEnvironment
```

ArkTS 服务在真正执行前查询 Environment；Kotlin 解析完整快照并保存为 Compose State。
`supported` 正常执行，`degraded` 使用默认值或替代路径，`unsupported` 不执行。Environment
只允许配置更新和监听失败回写内部已知能力，不接受宿主自定义名称。

能力快照覆盖 Window、Share、Camera、Accessibility、ApplicationEnvironment、Locale 等业务能力；
`UIObserver` 仍只影响页面生命周期辅助同步，失败时继续记录日志，不冒充窗口或页面能力。

修复后流程：

```mermaid
flowchart TD
    A["Context 默认探测"] --> C["Capability Snapshot<br/>固定 8 项核心能力"]
    D["配置更新或监听失败回写"] --> V{"核心能力名称？"}
    V -->|"是"| C
    V -->|"否"| X["丢弃"]
    C --> E["ArkTS 服务按请求实时读取"]
    C --> F["Kotlin HostCapabilitySnapshot"]
    F --> G["mutableStateOf 保存"]
    G --> H["ShareManager / Camera 查询"]
    C --> I["测试解析完整快照"]
    E --> J["功能入口和系统调用保持一致"]
    H --> J

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class A,C,D,E,F,G,H,I,J fixed
    class X danger
```

**设计边界类风险（R9、R13）**

### 4.12 R9：服务依赖过宽

AppIconProxy 实际只使用 `cacheDir`、`applicationInfo.iconId` 和 `resourceManager`，这些都属于 Context 基础能力，但改动前仍要求 `UIAbilityContext`。

这说明代码中的类型不是按真实依赖声明，而是按“当前只支持 `UIAbilityContext`”声明。即使代码逻辑没有立刻出错，也会阻止 Extension 复用和测试替换。

**改动前代码**

文件：`compose/appicon/AppIconProxy.ets`

```typescript
export class AppIconProxy {
  private context: common.UIAbilityContext;

  constructor(
    messenger: Messenger,
    context: common.UIAbilityContext,
  ) {
    this.context = context;
    this.registerHandlers();
    this.startWarmUpIconCache();
  }
}
```

修复前流程：

```mermaid
flowchart TD
    A["AppIconProxy 只需要基础 Context 字段"] --> B["构造参数却限定为 UIAbilityContext"]
    B --> C{"真实宿主是否为 UIAbility？"}
    C -->|"是"| D["可以构造，但依赖范围被错误放大"]
    C -->|"否"| E["输入法 / 扩展无法直接复用"]
    E --> F["只能先强转或绕开类型边界"]
    F --> G["测试替身和轻量包装同样难以注入"]
    D --> H["其他服务也沿用同一过宽依赖"]
    G --> H

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class B,E,F,G,H danger
```

**修复方案**

AppIconProxy 的构造参数已从 `UIAbilityContext` 放宽为 `common.Context`，因为它只需要 `cacheDir`、`applicationInfo.iconId` 和 `resourceManager`。初始化时仍然会启动后台 warm-up，但所有失败都被捕获，不会中断 Host 创建。后续更理想的处理是把 warm-up 延迟到第一次请求图标时，并增加独立 `appIcon` 能力。

修复后流程：

```mermaid
flowchart TD
    A["ComposeHostEnvironment.context<br/>common.Context"] --> B["AppIconProxy"]
    B --> C["读取 cacheDir"]
    B --> D["读取 applicationInfo.iconId"]
    B --> E["读取 resourceManager"]
    C --> F["后台 warm-up"]
    D --> F
    E --> F
    F -->|"成功"| G["生成图标缓存"]
    F -->|"失败"| H["记录错误，不阻止 Compose 初始化"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef caution fill:#FFF4E5,stroke:#EF6C00,color:#8A4B08
    class A,B,C,D,E,F,G fixed
    class H caution
```

### 4.13 R13：Context 来源不唯一

改动前同时存在：

- `onAppear()` 传入的 AbilityContext；
- `getContext(this)`；
- 模块全局 `getContext()`；
- `UIContext.getHostContext()`。

同一个初始化过程可能有四种 Context 来源。多实例页面、嵌套 Compose、PreCompose 或 IME Panel 中，哪一种代表“当前宿主”并不明确。即使某一次没有崩溃，也可能操作到错误 Window、错误文件目录或错误应用配置。

**改动前代码**

文件：`fusionRenderer/Compose.ets`、`skiarender/Compose.ets`、`compose/density/DensityManager.ets`、`compose/camera/CameraBridge.ets`

```typescript
// 来源一：UIContext 反查后强转
const hostContext = this.getUIContext()?.getHostContext?.();
return hostContext as common.UIAbilityContext;

// 来源二：getHostContext() 为空时，Compose 组件作用域的兼容回退
return getContext() as common.UIAbilityContext;

// 来源三：Density 在独立类中重新获取
const context = getContext(this) as common.UIAbilityContext;

// 来源四：Camera 模块级全局 Context
function resolveAbilityContext(): common.UIAbilityContext {
  return getContext() as common.UIAbilityContext;
}
```

修复前流程：

```mermaid
flowchart TD
    A["同一个 Compose 页面开始初始化"] --> B["onAppear 传入 AbilityContext"]
    A --> C["组件内调用 getContext(this)"]
    A --> D["模块级调用全局 getContext()"]
    A --> E["UIContext.getHostContext()"]
    B --> F["多个服务各自保存 Context"]
    C --> F
    D --> F
    E --> F
    F --> G["实例切换或 PreCompose 后<br/>各来源不一定指向同一宿主"]
    G --> H["Window / 配置 / 文件目录 / 权限绑定错位"]

    classDef danger fill:#FDE2E1,stroke:#C62828,color:#7F1D1D
    class B,C,D,E,F,G,H danger
```

**修复方案**

主路径已经优先使用 `getUIContext().getHostContext()`，并只把结果当作 `common.Context`，不再强转 UIAbilityContext。取得后保存到 ComposeHostEnvironment，后续服务不再重复调用全局 `getContext()`。当前仍保留 `getContext()` 作为旧环境兼容回退；要完全消除多实例风险，下一步可以把 Context 作为 Compose 组件的显式输入。

修复后流程：

```mermaid
flowchart TD
    A["UIContext.getHostContext()"] --> B{"返回有效 Context？"}
    B -->|"是"| C["作为唯一 Host Context"]
    B -->|"否"| D["兼容回退：getContext()"]
    D --> E["保留残余风险标记"]
    C --> F["ComposeHostEnvironment 保存"]
    E --> F
    F --> G["Density/Window/Camera/Share 复用同一对象"]
    G --> H["下游不再出现 getContext(this) 或模块全局 getContext"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef caution fill:#FFF4E5,stroke:#EF6C00,color:#8A4B08
    class A,B,C,F,G,H fixed
    class D,E caution
```

## 5. 修复后的整体架构

上述风险修复最终收敛为四个约束：

1. Fusion 和 Skia 只向 Host 提供一个真实的 `common.Context`；
2. `ComposeHostEnvironment` 根据当前 Context 自动探测固定的 8 项能力；
3. ArkTS 服务和 Kotlin/UI 按能力执行，不再按 Context 类型分支；
4. 配置变化、监听注册失败和服务销毁都经过同一个 Environment 生命周期。

旧方案与新实现逐项代码对照见 4.1.5；本章从整体链路说明这些改动如何组合运行。

### 5.1 初始化：收集宿主信息并生成能力快照

```mermaid
flowchart TD
    A["Compose 页面 aboutToAppear"] --> B["this.getUIContext()"]
    B --> C["uiContext.getHostContext(): common.Context"]
    C --> D{"HostContext 是否为空？"}
    D -->|"有效"| E["作为 common.Context 交由 Host"]
    D -->|"为空"| F["兼容回退：getContext()<br/>记录 Context 来源风险"]
    F --> E
    E --> G["createComposeHostEnvironment()"]
    G --> H["安全提取基础字段<br/>bundleName / applicationContext / windowStage / config"]
    G --> I["按平台契约判断<br/>share / launcher / 权限 / camera / accessibility"]
    H --> K["生成固定 8 项能力状态<br/>supported / degraded / unsupported"]
    I --> K
    K --> L["创建 ComposeHostEnvironment"]
    L --> M["初始化 ComposeMessengerServices"]
    M --> N["发布 Capability Snapshot"]

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef caution fill:#FFF4E5,stroke:#EF6C00,color:#8A4B08
    class E,G,H,I,K,L,M,N fixed
    class F caution
```

### 5.2 运行期：能力门禁、内部更新与失败回写

当前版本没有公开 Adapter 动态能力协议。运行期更新仅来自 Compose 自身可确认的变化：
`updateConfiguration()` 和学习/注册失败回写。

```mermaid
flowchart TD
    A["Environment 初始化结果"] --> B["绑定 Messenger"]
    B --> C["发布完整 Capability Snapshot"]
    C --> D["ArkTS 服务读取 Environment"]
    C --> E["Kotlin 解析 HostCapabilitySnapshot"]

    D --> F{"请求的能力状态"}
    E --> F
    F -->|"supported"| G["执行系统 API<br/>系统仍做最终权限校验"]
    F -->|"degraded"| H["使用默认值、缓存或替代路径"]
    F -->|"unsupported"| I["不执行<br/>跳过或返回明确不可用"]

    J["配置变化或监听注册失败"] --> K["Environment.updateCapability()"]
    K --> L["替换固定能力状态"]
    L --> M["重新发布完整 Snapshot"]
    M --> C

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef caution fill:#FFF4E5,stroke:#EF6C00,color:#8A4B08
    class B,C,D,E,G,H,K,L,M fixed
    class J caution
```

能力状态只有三种：

- `supported`：当前宿主满足调用前提，可以进入正常路径；
- `degraded`：已有能力不完整，只能走默认值或替代路径；
- `unsupported`：当前 Context 不具备该能力，不能调用。

`supported` 也不代表权限已授予，系统仍会检查权限声明和用户授权。

### 5.3 销毁：集中释放监听和服务

```mermaid
flowchart TD
    A["ComposeComponentHost.onDisappear"] --> B["停止页面级回调"]
    A --> C["lifecycle.aboutToDisappear()"]
    A --> D["msgService.onDestroy()"]
    A --> E["hostEnvironment.dispose()"]
    C --> F["注销 WindowStage / Accessibility 监听"]
    D --> G["释放 Density / Camera"]
    D --> H["清空 Share / AppIcon / Drag 等引用"]
    E --> J["清空 Messenger 引用"]
    F --> K["Host 资源释放完成"]
    G --> K
    H --> K
    J --> K

    classDef fixed fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    class A,C,D,E,F,G,H,J,K fixed
```

## 6. 典型场景走查

### 6.1 输入法实例走查

```text
1. 用户点击输入框，系统拉起 CMP 输入法 Panel。
2. getHostContext() 返回 InputMethodExtensionContext。
3. createComposeHostEnvironment 安全读取 applicationInfo、applicationContext、config：
   - windowStage = undefined
   - abilityContext = undefined
4. 生成能力状态：
   - configuration = supported
   - window = unsupported
   - share = unsupported
   - launcher = supported
   - pasteboardPermission = unsupported
   - camera = unsupported
   - accessibility / applicationEnvironment：有基础对象时 supported，否则 unsupported
5. Compose 服务跳过 WindowStage、分享、权限和相机路径，页面仍可完成布局和绘制。
6. 输入法按键继续通过 KeyboardSession → InputClient 完成，不经过 Compose 能力快照。
```

### 6.2 普通 UIAbility 实例走查

```text
1. EntryAbility 创建窗口并加载 Compose 页面。
2. getHostContext() 返回 UIAbilityContext。
3. Environment 安全读取 windowStage、abilityContext、config。
4. 生成能力状态：
   - configuration = supported
   - window = supported
   - share = supported
   - launcher = supported
   - pasteboardPermission / camera = supported
   - accessibility / applicationEnvironment = supported
5. Snapshot 发布给 ArkTS 和 Kotlin：
   - WindowStageManager 注册窗口事件
   - KeyboardManager 监听键盘高度
   - Share 入口和调用保持一致
```

两种宿主的 Snapshot 对比：

| 能力 | 输入法 Panel | 普通 UIAbility |
| --- | --- | --- |
| `configuration` | supported | supported |
| `window` | unsupported | supported |
| `share` | unsupported | supported |
| `launcher` | supported | supported |
| `pasteboardPermission` | unsupported | supported |
| `camera` | unsupported | supported |
| `accessibility` | 取决于 bundleName | supported |
| `applicationEnvironment` | 取决于 ApplicationContext | supported |

### 6.3 `UIExtensionContext` 实例走查：Share 扩展

```text
1. ShareExtensionAbility 打开 Compose 页面。
2. getHostContext() 返回 UIExtensionContext。
3. Environment 读取 applicationInfo、config，并探测 UIExtension 平台契约：
   - windowStage 不存在，abilityInfo 不存在
   - extensionAbilityInfo + startAbilityForResult / terminateSelfWithResult 存在
   - startAbility 存在
4. 生成能力状态：
   - configuration = supported
   - window = unsupported
   - share（Compose 作为 UIAbility 发起系统分享）= unsupported
   - launcher / pasteboardPermission / camera = supported
   - accessibility / applicationEnvironment = supported
5. Compose 仍能完成布局、绘制和触摸；不存在的 UIAbility 能力按状态跳过。
```

这里的 `pasteboardPermission`、`camera` 表示平台契约允许调用交互式权限流程，不表示用户已经
授权；实际调用仍要检查权限声明、授权状态和设备能力。

这证明问题不是“输入法特例”：同一组 UIAbilityContext 专属假设同样会影响 Share、Embedded UI、
FormEdit 等 UIExtensionContext。区别只在于每类宿主真正具备的平台能力不同，最终由能力状态
决定，而不是由 Context 名称决定。

### 6.4 输入法特殊能力与 Compose 的边界

当前版本不解决“Compose 管理输入法会话”这个新特性，只解决 Compose 在输入法 Context 中初始化
崩溃的问题。因此：

- Compose 不暴露 `ComposeHostAdapter`；
- Compose 不声明 `inputSession`；
- 输入法不通过 `extension.*` 向 Compose 注册新能力；
- `KeyboardSession` 仍直接保存 `InputClient`、`KeyboardController`，按键仍直接调用 IMEKit。

后续如果确实需要“Compose 根据 InputClient 是否绑定来控制 UI”，应作为独立功能重新设计，而不是
混入本次崩溃修复。

## 7. 验证结果与剩余风险

### 7.1 最终验证结果

最终修复提交为 `d8002b49a19359341a0a848f7c77f4e7a7846425`，样例提交为
`30dc7d33fbc68325c3ee970cd8ff86e10158c00b`。本次只保留 Context 崩溃修复所需的内部能力模型，
不再导出或透传公共 Adapter API。

**Adapter 清理范围**

| 范围 | 文件 | 最终状态 |
| --- | --- | --- |
| 公共入口 | `Index.ets`、`Compose.ets`、Fusion/Skia 的 `Compose.ets` | 删除 Adapter 类型导出、`hostAdapter` 参数及后端透传 |
| 能力模型 | `ComposeHostEnvironment.ets` | 删除 Adapter、订阅、`inputSession`、`extension.*` 和 pending 状态；固定为 8 项核心能力 |
| 服务与说明 | Compose Host、Camera Bridge、Locale、Share 及 Kotlin 注释 | 清理 Adapter/pending 描述，保留真实能力门禁 |
| 样例 | `InputMethodIndex.ets` | 删除 Adapter import、实现类、字段和 `Compose` 传参 |
| 构建修正 | `CameraManager.kt`、`CameraController.ohos.kt` | `ui` 层只查询能力，`ui-adaptive` 层抛出自身定义的 `CameraException` |

**构建结果**

| 验证项 | 结果 | 说明 |
| --- | --- | --- |
| ArkTS/HAR | 成功 | `E` / release / skia；构建 `compose.har` 7 秒，安装 HAR 1 秒，HAP 安装启动 14 秒 |
| 最终 Kotlin/Native 与 HAP | 成功 | `A` / release / skia；总耗时 137 秒，其中 Core 发布 123 秒、Platform 2 秒、Sample 4 秒、HAP/安装/启动 8 秒 |
| HAP | 通过 | `release`，Skia；包名 `com.tencent.compose` |
| 最终 HAP 校验 | 通过 | `20261218162819_最终无_Adapter_输入法_Context_崩溃修复_release_A.hap`，SHA-256 `ce2251e13e1e2ab90ae68ca7d3ec46f9843ab3b885e5045160f20b224d7ca416` |

**静态检查**

- Core 与 sample 的 `git diff --check` 通过。
- `lint-check.js` 的 `ktlint` 对最终改动文件无报错。
- `detekt` 仍返回仓库既有问题（大类、函数数量、返回个数和魔法数字），本次没有新增函数或规则项。
- 本机 `codelinter` 包装脚本指向不存在的 DevEco 5.0.4，未完成该项；对应 ArkTS 源码已由
  `hvigor` 实际构建 `compose.har` 和 HAP 验证。

**真机验证**

- 设备：`6WX0126131000878`；应用包名：`com.tencent.compose`；渲染管线：Skia。
- 用户路径：启用并切换到 CMP 输入法 → 冷启动 demo → 打开 `keyboard-type` → 点击“用户名”
  输入框 → 显示 CMP 键盘 Panel → 点击 `q` → 输入框出现 `q`。
- 最终 Panel 截图：[final-panel.jpeg](../../artifacts/reports/context-refactor-no-adapter-20261218/final-panel.jpeg)；
  按键输入截图：[final-typed.jpeg](../../artifacts/reports/context-refactor-no-adapter-20261218/final-typed.jpeg)。
- 关键日志顺序见 [final-hilog-panel.txt](../../artifacts/reports/context-refactor-no-adapter-20261218/final-hilog-panel.txt)：

```text
InputMethodCrashService onCreate
createPanel start
inputStart
createPanel succeeded
resize succeeded, loading Compose page
setUiContent succeeded
InputMethodIndex aboutToAppear hostContextAvailable=true
capabilities updated（固定 8 项）
```

输入法 Panel 的能力快照为：

```text
configuration          supported
window                 unsupported
share                  unsupported
launcher               supported
pasteboardPermission   unsupported
camera                 unsupported
accessibility          supported
applicationEnvironment supported
```

点击按键后，输入框真实显示 `q`；主进程与 `com.tencent.compose:inputMethod` 进程都保持存活。
[final-faultlogger-before.txt](../../artifacts/reports/context-refactor-no-adapter-20261218/final-faultlogger-before.txt)
与
[final-faultlogger-after.txt](../../artifacts/reports/context-refactor-no-adapter-20261218/final-faultlogger-after.txt)
的差集为空，没有新增 `jscrash-com.tencent.compose` 或类型强转异常。验证结束后设备已切回
`com.huawei.hmos.inputmethod`，CMP 输入法已恢复为禁用状态。

### 7.2 仍存在的风险

- 模块级 `resourceManager` 仍没有等价替代；
- AppIcon warm-up 仍在初始化时立即启动；
- IME 交互式权限、系统分享和 `InputClient` 不能由普通 Context 替代；
- 当前能力集合固定为 8 项，不提供宿主自定义能力声明；后续若需要输入会话等动态能力，应作为
  独立特性设计；
- `PhotoEditorExtensionContext`、`LiveFormExtensionContext` 等已确认可以承载 ArkUI 页面，但尚未接入 Compose 适配并做真机验证；
- 后续平台若新增 UI HostContext，需要更新平台分类并验证，不能假设现有能力自动适用；
- 输入法按键仍只由样例的 `KeyboardSession` 和 IMEKit 处理，Compose 不感知输入会话。

## 8. 最终结论

改动前的初始化逻辑不是“只补一个 `abilityInfo` 判断就能彻底解决”。它存在三个结构性问题：

1. 入口使用类型断言而不是运行时能力证明；
2. 服务层按 UIAbilityContext 设计，并混用多种 Context 获取方式；
3. 能力缺失没有统一状态，错误要么直接崩溃，要么被日志吞掉。

本次修复同时调整了 Context 类型边界、服务初始化参数、可选能力判断和生命周期所有权，把原来的
**类型驱动初始化**改成基于固定核心能力的初始化。这样从代码路径上消除了输入法和 Share 扩展
的强转崩溃，同时不增加面向业务的公共 Adapter API。最终运行效果以第 7 章的真机验证结果为准。
