# Compose 初始化 Context 风险与修复方案（两轮真机验证版）

> 分析基线：`develop-1.9.2-OH` / `ce1636abe6d`
>
> 修复对照：`b202695cac2c4c37dede3f6f9e51fafa4c4a08b1`
>
> 真机验证：输入法 `InputMethodExtensionContext`、分享扩展 `UIExtensionContext`
>
> 设备：HUAWEI Pura 90 Pro Max，`6WX0126131000878`

## 1. 结论

问题不是输入法专属兼容缺陷，而是 Compose 初始化把不同宿主统一当成
`UIAbilityContext`，随后读取只属于普通 UIAbility 的字段。

```text
任意宿主 Context
  -> as UIAbilityContext
  -> 服务读取 abilityInfo / windowStage
  -> 非 UIAbility 宿主初始化失败
```

通过输入法和分享扩展两个代表性的非 UIAbility 场景，真机验证确认：

1. **通用阻断**：读取 `bundleName`、强制使用 `WindowStage`，在输入法和分享扩展中均稳定崩溃。
2. **能力分化**：Density、URI、剪贴板、分享、相机并非全部失败，结果取决于实际 Context 能力。
3. **修复方向**：统一 Context 边界，用 Environment 描述宿主能力，由各服务按能力执行。

## 2. 风险列表

| 编号 | 风险 | 影响 | 验证结果 | 修复方向 |
| --- | --- | --- | --- | --- |
| R1 | 任意 Context 强转 `UIAbilityContext` | 错误假设扩散到全链路 | 由 R3/R4 在两类扩展中复现 | 入口使用 `common.Context` |
| R2 | Host/服务 API 固定接收 `UIAbilityContext` | 非 UIAbility 宿主被迫进入 Ability 模型 | 两类扩展均已验证 | 引入 `ComposeHostEnvironment` |
| R3 | 读取 `abilityInfo.bundleName` | 初始化立即 TypeError | IME、UIExtension 均崩溃 | 改读 `applicationInfo.name` |
| R4 | `WindowStage` 被当作必有对象 | 窗口监听直接崩溃 | IME、UIExtension 均崩溃 | 改为可空；不存在时标记 `window=unsupported` |
| R5 | Density 使用 `getContext(this)` | 配置和字体可能错误或静默回退 | 当前设备未崩，来源耦合仍在 | 统一 ConfigurationProvider |
| R6a | Locale 使用扩展 Context 打开 URI | 受扩展类型和系统策略限制 | 两类扩展均成功 | 通用 Context + launcher 能力 |
| R6b | 剪贴板权限按 UIAbility 设计 | 受限权限可能不可申请 | 未崩溃；受限权限待专项验证 | 独立 pasteboard 能力 |
| R7 | Share 保存并调用 `UIAbilityContext` | 分享面板不可用 | 两类扩展失败；UIAbility 成功 | `share` 能力门禁 |
| R8 | Camera 全局 Context 强转 | 相机权限或文件路径使用错误宿主 | IME 失败；UIExtension 成功 | 注入 Environment Context |
| R9 | AppIcon 类型约束过宽 | 只依赖基础能力却被限定为 UIAbility | 无独立用户场景，设计耦合 | 放宽为 `common.Context` |
| R10 | Accessibility/Environment 重复注册 | 重复监听和生命周期混乱 | 需专项生命周期验证 | 单实例、统一生命周期 |
| R11 | 销毁只清理部分服务 | Camera/Share/Window 等资源可能悬挂 | 需专项资源释放验证 | 统一 owner 和释放顺序 |
| R12 | 能力缺失没有统一结果 | 功能入口可见，调用时才失败 | Share/Camera 差异已印证 | Capability Snapshot |
| R13 | Context 来源和 fallback 不唯一 | 多实例可能绑定错误页面 | 风险降低但仍保留 | 统一 HostEnvironment，标记来源 |

## 3. Context 类型与分类

### 3.1 当前 SDK Context 清单

以下清单按当前 DevEco Studio 6.0.0 的 OpenHarmony 与 HMS 声明整理。它列出具体的
Context 类。

**基础与应用生命周期**

| Context 类型 | 父类 | 来源 | 说明 |
| --- | --- | --- | --- |
| `BaseContext` | 无 | OpenHarmony | 最基础上下文接口 |
| `Context` | `BaseContext` | OpenHarmony | 资源、目录、应用信息等公共能力 |
| `ApplicationContext` | `Context` | OpenHarmony | 应用级上下文 |
| `AbilityStageContext` | `Context` | OpenHarmony | AbilityStage 上下文 |

**UIAbility**

| Context 类型 | 父类 | 来源 | 说明 |
| --- | --- | --- | --- |
| `UIAbilityContext` | `Context` | OpenHarmony | 普通 Ability 页面上下文 |
| `EmbeddableUIAbilityContext` | `UIAbilityContext` | OpenHarmony | 可嵌入 UIAbility 上下文 |

**UI 扩展**

| Context 类型 | 父类 | 来源 | 说明 |
| --- | --- | --- | --- |
| `UIExtensionContext` | `ExtensionContext` | OpenHarmony | 带 UI 的扩展上下文；Share 使用此类型 |
| `FormEditExtensionContext` | `UIExtensionContext` | OpenHarmony | 表单编辑扩展上下文 |
| `VoIPExtensionContext` | `UIExtensionContext` | HMS | VoIP 扩展上下文 |

**其他扩展**

| Context 类型 | 父类 | 来源 | 说明 |
| --- | --- | --- | --- |
| `ExtensionContext` | `Context` | OpenHarmony | 各类扩展上下文公共基类 |
| `AccessibilityExtensionContext` | `ExtensionContext` | OpenHarmony | 无障碍扩展 |
| `AppServiceExtensionContext` | `ExtensionContext` | OpenHarmony | 应用服务扩展 |
| `DriverExtensionContext` | `ExtensionContext` | OpenHarmony | 驱动扩展 |
| `FormExtensionContext` | `ExtensionContext` | OpenHarmony | 卡片扩展 |
| `LiveFormExtensionContext` | `ExtensionContext` | OpenHarmony | 实时卡片扩展 |
| `PhotoEditorExtensionContext` | `ExtensionContext` | OpenHarmony | 图片编辑扩展 |
| `InputMethodExtensionContext` | `ExtensionContext` | OpenHarmony | 输入法扩展 |
| `VpnExtensionContext` | `ExtensionContext` | OpenHarmony | VPN 扩展 |
| `WorkSchedulerExtensionContext` | `ExtensionContext` | OpenHarmony | 延迟任务扩展 |
| `BackupExtensionContext` | `ExtensionContext` | OpenHarmony | 备份扩展 |
| `DistributedExtensionContext` | `ExtensionContext` | OpenHarmony | 分布式扩展 |
| `FenceExtensionContext` | `ExtensionContext` | OpenHarmony | 地理围栏扩展 |
| `LiveViewLockScreenExtensionContext` | `ExtensionContext` | HMS | 锁屏实时视图 |
| `PushExtensionContext` | `ExtensionContext` | HMS | Push 扩展 |
| `RemoteLocationExtensionContext` | `ExtensionContext` | HMS | 远程位置 |
| `RemoteNotificationExtensionContext` | `ExtensionContext` | HMS | 远程通知 |
| `AssetAccelerationExtensionContext` | `ExtensionContext` | HMS | 资源加速 |
| `CallerInfoQueryExtensionContext` | `ExtensionContext` | HMS | 来电信息查询 |
| `TimeGuardExtensionContext` | `ExtensionContext` | HMS | 屏幕时间管理 |

不是每个 ExtensionAbility 都有独立 Context 类。例如 `ShareExtensionAbility` 直接使用
`UIExtensionContext`，因此不存在 `ShareExtensionContext`。

### 3.2 四类归档

为便于 Compose 做能力分流，将上述类型归为四个大类：

| 大类 | 包含类型 | 关键特征 | Compose 处理原则 |
| --- | --- | --- | --- |
| 基础与应用生命周期 | `BaseContext`、`Context`、`ApplicationContext`、`AbilityStageContext` | 有公共 Context 能力，无 Ability 页面窗口 | 只使用公共能力，Ability 专属能力标记为 `unsupported` |
| UIAbility | `UIAbilityContext`、`EmbeddableUIAbilityContext` | 有 `abilityInfo`、通常有 `windowStage` | 可使用完整 Ability 能力 |
| UI 扩展 | `UIExtensionContext`、`FormEditExtensionContext`、`VoIPExtensionContext` | 有扩展信息与内容会话，无 Ability 窗口 | 按 Extension 能力快照逐项开放 |
| 其他扩展 | `ExtensionContext` 及其余具体子类 | 有扩展信息，能力随扩展类型变化 | 安全使用公共能力，特殊能力由 Adapter 声明 |

“其他扩展”包含：

- OpenHarmony：`ExtensionContext`、`AccessibilityExtensionContext`、
  `AppServiceExtensionContext`、`DriverExtensionContext`、`FormExtensionContext`、
  `LiveFormExtensionContext`、`PhotoEditorExtensionContext`、
  `InputMethodExtensionContext`、`VpnExtensionContext`、
  `WorkSchedulerExtensionContext`、`BackupExtensionContext`、
  `DistributedExtensionContext`、`FenceExtensionContext`
- HMS：`LiveViewLockScreenExtensionContext`、`PushExtensionContext`、
  `RemoteLocationExtensionContext`、`RemoteNotificationExtensionContext`、
  `AssetAccelerationExtensionContext`、`CallerInfoQueryExtensionContext`、
  `TimeGuardExtensionContext`

```mermaid
flowchart TD
    A["BaseContext"] --> B["Context"]
    B --> C["应用与生命周期<br/>ApplicationContext / AbilityStageContext"]
    B --> D["UIAbilityContext"]
    D --> D1["EmbeddableUIAbilityContext"]
    B --> E["ExtensionContext"]
    E --> F["UI 扩展<br/>UIExtensionContext"]
    F --> F1["FormEditExtensionContext"]
    F --> F2["VoIPExtensionContext"]
    E --> G["其他扩展<br/>IME / Form / PhotoEditor / ..."]

    C --> H["公共 Context<br/>Ability 能力 unsupported"]
    D --> I["完整 Ability 能力"]
    F --> J["扩展会话 + 能力门禁"]
    G --> K["扩展能力 + HostAdapter"]
```

### 3.3 统一入口与能力分流

3.2 按类型把 Context 分为四类，但 Compose 不需要为四类宿主分别写四套初始化流程。
四类 Context 先汇合到公共 `common.Context`，再通过能力快照区分可用功能。

业务执行层不按 Context 类型分支，统一遵循：

```text
能力存在 -> 执行对应操作
能力不存在 -> 跳过或返回 unsupported
```

```mermaid
flowchart TD
    A["任意 Context 子类"] --> B["Capability Resolver"]
    B --> C["Capability Snapshot"]
    C --> D["Density / Window / Share / Camera / ..."]
    D --> E{"请求的能力是否 supported？"}
    E -->|"是"| F["执行系统 API"]
    E -->|"否"| G["跳过或返回明确不可用"]
```

Context 分类只用于两件事：

1. 在 Resolver 建立初始能力快照时提供保守默认值；
2. 设计测试矩阵，确保四大类都有覆盖。

| 大类 | 分类阶段的默认规则 | 执行阶段 |
| --- | --- | --- |
| 基础与应用生命周期 | Ability 专属能力默认 `unsupported` | 只读取 Snapshot |
| UIAbility | 存在 `abilityInfo/windowStage` 时将对应能力映射为可用 | 只读取 Snapshot |
| UI 扩展 | 从扩展字段和权限能力形成 Snapshot | 只读取 Snapshot |
| 其他扩展 | 公共能力可用，特殊能力等待 Adapter 声明 | 只读取 Snapshot |

Density、Share、Camera 等服务不会判断“当前是不是 IME”或“当前是不是
UIExtensionContext”，只检查能力名称和状态。

少数能力无法仅凭方法是否存在来判断。例如
`requestPermissionsFromUser` 存在于多种 Context 上，但平台只接受特定类型。这类判断
只发生在 Capability Resolver 或 HostAdapter 内，不扩散到业务服务。

能力判定与处理策略如下：

| 上下文或能力条件 | 能力状态与处理 | 用户可见结果 |
| --- | --- | --- |
| Context 契约不提供 `abilityInfo` | `bundleName` 从 `applicationInfo.name` 读取；Share 等 Ability 专属能力标记为 `unsupported` | Compose 可启动；分享入口隐藏或禁用 |
| Context 契约不提供 `windowStage` | `window` 能力标记为 `unsupported`；不创建窗口监听 | Compose 页面、布局和触摸继续运行 |
| `UIAbilityContext` 当前尚未进入 WindowStage 生命周期 | 本次初始化按不可用处理；由生命周期或 Adapter 重新发布状态 | 不执行窗口相关功能 |
| 无 `config` 或配置字段不完整 | `configuration` 标记为 `degraded`，使用默认字体缩放、字重、颜色和平台密度 | 页面可运行，主题字体可能采用默认值 |
| Context 契约不提供 `startAbility` | `launcher` 标记为 `unsupported`；禁止进入 URI 启动路径 | URI 入口隐藏或明确返回不可用 |
| Context 不支持交互式权限 | `pasteboardPermission`、`camera` 标记为 unsupported；不弹出权限框 | 剪贴板走缓存或空值；相机入口禁用并返回明确错误 |
| 无 `inputSession` | 标记为 unsupported；只有 HostAdapter 能将其更新为 pending 或 supported | 输入法专属功能不执行，普通 Compose 页面继续工作 |
| 未知能力 | 统一标记为 unsupported，并携带 `reasonCode` | 不调用系统 API，不出现“入口可见、点击必然失败” |
| Adapter 动态变更 | 重新发布完整 Capability Snapshot；服务在每次请求前重新检查 | 入口与实时能力保持一致 |

能力状态统一为：

```text
supported    -> 执行系统调用
degraded     -> 使用默认值或降级实现
pending      -> 暂不执行，等待能力绑定
unsupported  -> 隐藏入口或返回明确不可用
```

### 3.4 统一模型如何落地

统一模型由四个机制组成：公共 Context 入口、字段探测、能力快照和可选 HostAdapter。

#### 3.4.1 入口接收 `common.Context`

`common.Context` 是所有 Stage Context 的公共基类。入口不再声明“必须是
`UIAbilityContext`”，因此普通 Ability、InputMethod、UIExtension、Form 等类型都能进入
同一初始化流程。

```text
任意 Context 子类
  -> 统一作为 common.Context 传入
  -> 不再执行 as UIAbilityContext
  -> 先完成 Compose 基础初始化
```

已知 Context 类型不提供某项 Ability 能力时，直接标记为 `unsupported`，而不是把对象
当成“能力不完整”。只有能力存在但只能使用默认值或替代路径时，才标记为 `degraded`。

#### 3.4.2 探测 `abilityInfo` / `windowStage`

进入 Host 后，代码检查对象是否真的提供这些字段，而不是根据类型名称猜测：

```typescript
abilityInfo 存在  -> 可以确认是 UIAbility 分支
windowStage 存在  -> 可以初始化窗口、旋转、键盘高度等能力
字段按类型契约不存在 -> 对应能力标记为 unsupported
```

例如没有 `windowStage` 时：

- 不调用 `windowStage.on(...)`；
- 不注册旋转和键盘高度监听；
- Compose 页面仍正常布局、绘制和接收触摸。

#### 3.4.3 生成、发布 Capability Snapshot

Capability Snapshot 是“当前宿主能做什么”的机器可读清单。

```text
configuration       配置读取
window              窗口能力
share               系统分享
launcher            启动其他 Ability
pasteboardPermission 剪贴板权限
camera              相机与相机权限
accessibility       无障碍
applicationEnvironment 应用环境回调
inputSession        输入法会话
```

每项包含四种状态：

| 状态 | 含义 | 实际行为 |
| --- | --- | --- |
| `supported` | 当前能力可用 | 执行系统 API |
| `degraded` | 只能部分使用 | 使用默认值或替代路径 |
| `pending` | 正在等待宿主绑定 | 暂不执行 |
| `unsupported` | 当前宿主没有该能力 | 隐藏入口或返回明确错误 |

ArkTS 服务在调用系统 API 前读取快照；Kotlin 业务层也会收到同一份快照。这样不会出现
“UI 显示分享按钮，点击后才发现分享不可用”的情况。

#### 3.4.4 使用可选 `HostAdapter`

有些能力无法仅从 Context 字段判断，例如输入法是否已经绑定 `InputClient`。这类能力由
真正管理它的宿主提供 Adapter：

```text
输入法宿主
  -> 实现 ComposeHostAdapter
  -> 声明 inputSession=pending
  -> InputClient 绑定后推送 supported
  -> Compose 和 InputSession 使用者收到更新
```

普通 UIAbility 不需要 Adapter；未知扩展即使不提供 Adapter，也能启动基础 Compose，
只是特殊能力默认不可用。这样不会因为缺少某个宿主扩展能力而阻断整个页面。

因此，方案不是仅覆盖输入法和分享，而是以 `Context` 基类作为统一入口，再按四大类及
具体能力分流。输入法与 Share 只在第 5 节作为验证样本出现。

## 4. 改动前的初始化链路

Fusion 和 Skia 都从 `getHostContext()` 或全局 `getContext()` 取得对象并强转，随后将
`UIAbilityContext` 继续传入 Host 和服务层。

```mermaid
flowchart TD
    A["普通 UIAbility / 输入法 / UIExtension"] --> B["getHostContext() 或 getContext()"]
    B --> C["as UIAbilityContext<br/>未做运行时能力验证"]
    C --> D["ComposeComponentHost"]
    D --> E["ComposeMessengerServices.init"]

    E --> F["读取 abilityInfo.bundleName"]
    F --> F1["TypeError<br/>进程退出"]

    E --> G["读取 windowStage"]
    G --> G1["TypeError<br/>进程退出"]

    H["Density.getContext(this)"] --> H1["Context 来源分裂"]
    I["Camera 全局 getContext()"] --> I1["可能绑定错误页面"]
    J["Share 保存 UIAbilityContext"] --> J1["入口可见，调用失败"]
```

三个结构性问题：

1. 类型断言代替能力证明；
2. 服务 API 默认要求完整 UIAbility 能力；
3. Context 存在多种获取来源，服务之间不一致。

## 5. 举例验证：两类非 UIAbility Context

### 5.1 验证样本

输入法和分享扩展不是 Context 的完整分类，也不代表只有这两类 Context 存在问题。
选择它们是为了从两个独立的系统入口构造非 `UIAbilityContext` 宿主，用同一套风险用例
验证问题是否具有普遍性。

```mermaid
flowchart LR
    A["点击输入框"] --> A1["CMP 输入法"]
    A1 --> A2["InputMethodExtensionContext"]

    B["备忘录分享文本"] --> B1["ComposeSample 分享扩展"]
    B1 --> B2["UIExtensionContext"]

    A2 --> C["同一套 Context 风险用例"]
    B2 --> C
    C --> D["普通 UIAbility 对照"]
```

| 轮次 | 宿主 Context | 用户入口 |
| --- | --- | --- |
| 第一轮 | `InputMethodExtensionContext` | 输入框拉起 Compose 输入法 |
| 第二轮 | `UIExtensionContext` | 备忘录分享给 ComposeSample |

其中，`UIExtensionContext` 是两个验证样本之一：

- 它由 `UIExtensionAbility` 使用，不属于 `UIAbilityContext`；
- 通过 `extensionAbilityInfo` 描述扩展身份，不提供 `abilityInfo`；
- 页面由扩展内容会话承载，不直接提供 `windowStage`；
- 正好可以验证 Compose 对 Ability 专属字段的错误依赖。

如果同一风险在这里和输入法中都能复现，就能证明它不是输入法个例，而是所有缺少
UIAbility 能力的 Context 共同面临的问题。

### 5.2 初始化阻断项

| 风险 | 输入法 Context | 分享扩展 Context | 结论 |
| --- | --- | --- | --- |
| 读取 `abilityInfo.bundleName`（R3） | 崩溃 | 崩溃 | 与扩展类型无关 |
| 强制使用 `WindowStage`（R4） | 崩溃 | 崩溃 | 与扩展类型无关 |

```text
R3:
TypeError: Cannot read property bundleName of undefined
ComposeMessengerServices -> ComposeComponentHost -> Skia Compose

R4:
TypeError: Cannot read property on of undefined
WindowStageManager -> ComposeComponentHost -> Skia Compose
```

两个不同系统入口、两个不同扩展进程停在同一初始化链，说明根因是 Compose 的 Context
协议错误，而不是输入法实现问题。

### 5.3 功能能力

| 用例 | 输入法 Context | UIExtensionContext | UIAbility 对照 |
| --- | --- | --- | --- |
| Density（R5） | 可运行 | 可运行 | 可运行 |
| URI/startAbility（R6a） | 成功 | 成功 | 成功 |
| Clipboard（R6b） | 静默降级 | 未崩溃 | 可用 |
| Share（R7） | 失败 `202` | 失败 `202` | 成功 |
| Camera（R8） | 权限失败 | 成功 | 成功 |

```mermaid
flowchart TD
    A["当前宿主 Context"] --> B{"实际能力"}
    B --> C["通用 Context 能力"]
    B --> D["仅 UIAbilityContext"]
    B --> E["部分 UIExtensionContext"]
    B --> F["扩展子类型或系统策略"]
    C --> G["资源、目录、配置"]
    D --> H["WindowStage、完整分享面板"]
    E --> I["相机权限、部分 startAbility"]
    F --> J["输入法权限、InputClient"]
```

结论：不能按“IME / 非 IME”二分，也不能按扩展类型写死能力。

## 6. 修复后的初始化模型

```mermaid
flowchart TD
    A["common.Context<br/>不再强转"] --> D["ComposeHostEnvironment"]
    B["UIContext"] --> D
    C["ComposeHostAdapter<br/>声明扩展特殊能力"] --> D

    D --> E["Capability Snapshot"]
    D --> F["ConfigurationProvider"]
    D --> G["WindowStage 可空"]
    D --> H["共享 Context"]

    E --> I["Density"]
    E --> J["Window / Keyboard"]
    E --> K["Share / Launcher"]
    E --> L["Camera / Permission"]
    E --> M["Accessibility"]
    E --> N["InputSession"]
```

### 6.1 Context 与窗口

- Fusion/Skia 只取得 `common.Context`。
- Host 和服务层不再接收 `UIAbilityContext`。
- `bundleName` 从 `context.applicationInfo.name` 读取。
- `windowStage` 改为可选；不存在时跳过窗口、旋转、inset 和键盘高度监听。

### 6.2 能力分流

Environment 维护统一能力快照：

```text
configuration
window
share
launcher
pasteboardPermission
camera
accessibility
applicationEnvironment
inputSession
```

服务执行前查询能力：`supported` 正常执行，`degraded` 使用默认值或替代路径，
`pending` 和 `unsupported` 不执行。

```mermaid
flowchart TD
    A["业务请求分享/相机/URI"] --> B{"Capability Snapshot"}
    B -->|"supported"| C["使用对应 Context 或对象执行"]
    B -->|"degraded"| D["使用默认值或替代路径"]
    B -->|"unsupported / pending"| E["隐藏入口或返回明确不可用结果"]
    C --> F["ArkTS 与 Kotlin 看到同一状态"]
    D --> F
    E --> F
```

### 6.3 生命周期

- Accessibility 只创建一份；
- ApplicationContext 环境回调只注册一处；
- Camera、Share、Window、Accessibility 由统一 owner 释放；
- Adapter 动态更新能力时发布完整快照，不只修改内部字段。

## 7. 已解决与待完成

| 状态 | 内容 |
| --- | --- |
| 已处理 | Context 放宽为 `common.Context` |
| 已处理 | bundleName 改读基础字段 |
| 已处理 | WindowStage、config、startAbility 可选化 |
| 已处理 | Density 改 ConfigurationProvider |
| 已处理 | Camera/Share/Launcher/Window/Accessibility 能力门禁 |
| 已处理 | ArkTS/Kotlin 统一能力快照与主要生命周期收敛 |
| 待验证 | 最终修复分支重新执行 IME + ShareExtension 全矩阵 |
| 待验证 | 剪贴板受限权限、无权限和已授权相机场景 |
| 待验证 | R10/R11 重复监听、销毁和多实例专项 |
| 待改进 | R13 全局 fallback 来源仍未被强制消除 |

## 8. 最终判断

Compose 初始化不能假设“所有宿主都是 UIAbility”。

最终方案不是增加一个空值判断，也不是按扩展类型增加分支，而是：

1. 入口统一接收 `common.Context`；
2. Host 将 Context 转换为带能力快照的 `ComposeHostEnvironment`；
3. 普通能力直接使用；
4. UIAbility、UIExtension、IME 的差异由可选 Adapter 声明；
5. 服务按能力执行，入口按能力展示。

两轮真机验证已经证明该问题跨宿主存在，并为后续修复分支的双场景回归提供了可复用测试矩阵。

## 9. 证据

| 内容 | 路径 |
| --- | --- |
| 两轮测试原始记录 | [context-risk-matrix-20261214.md](context-risk-matrix-20261214.md) |
| 重构后风险与修复方案 | [compose-init-context-risks-after-refactor-20261210.md](../analysis/compose-init-context-risks-after-refactor-20261210.md) |
| 输入法真机日志与截图 | `artifacts/reports/context-risk-matrix-20261214/` |
| 分享扩展真机日志与截图 | `artifacts/reports/share-ui-context-matrix-20261214/` |

测试分支：

```text
第一轮 Core / Sample：test/context-risk-matrix-20261214
第二轮 Core / Sample：test/context-risk-embedded-ui-extension-20261214
```

所有测试提交均保留在本地，未 push。
