# Compose 输入法 Context 崩溃修复改动文档

> 日期：2026-12-10
> Core 分支：`fix/keyboard-crash`
> Sample 分支：`develop`
> 当前 Core 单一提交：`b202695cac2c4c37dede3f6f9e51fafa4c4a08b1`
> Core 基线：`ce1636abe6d38217d38802b87fbec00bdc63af9a`
> 压缩后 Sample 提交：`a224386db`
> 状态：能力与真实服务已闭环；最终提交待重新构建和真机回归

> 阅读方式：先读每节文字说明，再看流程图辅助定位。图不是独立的规格，代码路径和边界以正文为准。

## 1. 修改前 / 修改后

### 1.1 修改前

修改前，每个服务把当前 Context 当成普通 `UIAbilityContext`，并分别调用 `getContext()` 或读取 `abilityInfo/windowStage`。输入法扩展缺少这些字段时，Density 和 Camera 会发生强转错误，Share/Launcher 可能静默失效；Skia 还会额外创建一套无障碍管理器。下面的图用于辅助展示这些问题的分布。

```mermaid
flowchart TD
    A["输入框获得焦点"] --> B["系统启动 IME Extension"]
    B --> C["创建 Compose Panel"]
    C --> D["各服务自行读取 getContext"]
    D --> E["Density 强转 UIAbilityContext"]
    D --> F["Camera 强转 UIAbilityContext"]
    D --> G["Share / Launcher 按 Ability 假设"]
    D --> H["Skia 再创建一个无障碍管理器"]
    E --> I["输入法环境 TypeError / 错误回退"]
    F --> J["错误 Context / 单例悬挂"]
    G --> K["静默功能缺失"]
    H --> L["重复监听 / 重复清理"]
```

### 1.2 修改后

修改后，IME 页面先创建 `ComposeHostAdapter`，再通过 `Compose({ hostAdapter })` 传入 Core。Adapter 经过 Fusion 或 Skia 透传后，由 `ComposeComponentHost` 创建统一 Environment。Environment 负责合并 Context 默认能力和 Adapter 声明，ArkTS 服务与 Kotlin API 都读取最终能力状态。`inputStart` 后绑定 `InputClient`，后续才能执行文字编辑。下面的图用于辅助定位整条链路。

```mermaid
flowchart TD
    M1["InputMethodIndex.ets<br/>new CmpInputMethodHostAdapter"] --> C1["Compose.ets<br/>hostAdapter 参数"]
    C1 --> R1{"backendId"}
    R1 -- "1" --> F1["fusionRenderer/Compose.ets<br/>FusionRendererCompose"]
    R1 -- "0" --> S1["skiarender/Compose.ets<br/>SkiaRenderCompose"]
    F1 --> H1["ComposeComponentHost.ets<br/>onAppear(hostAdapter)"]
    S1 --> H1
    H1 --> E1["ComposeHostEnvironment.ets<br/>createComposeHostEnvironment"]
    E1 --> E2["applyAdapterCapabilities<br/>初始 pending"]
    E2 --> E3["Capability Snapshot"]
    E3 --> A1["ArkTS 服务读取能力<br/>ComposeMessengerServices / Share / Camera"]
    E3 --> K1["Kotlin Compose State<br/>ArkUIViewController.kt"]
    K1 --> K2["ShareManager / Camera 前置门禁"]
    I1["InputMethodCrashService.ets<br/>inputStart"] --> I2["KeyboardSession.ets<br/>attach InputClient"]
    I2 -. "Sample 待接入订阅" .-> D1["Adapter 推送<br/>inputSession=supported"]
    D1 -.-> E3
    I2 --> I3["QWERTY Panel"]
    I3 --> I4["insertText / delete / enter"]
    I4 --> I5["宿主输入框"]
    E3 --> T1["能力测试 / Kotlin API 门禁"]
    I5 --> X1["统一销毁与 detach"]

    classDef host fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    classDef service fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    classDef ime fill:#ffedd5,stroke:#ea580c,stroke-width:2px
    classDef test fill:#f3e8ff,stroke:#9333ea,stroke-width:2px
    class M1,C1,R1,F1,S1,H1,E1,E2,E3 host
    class A1,K1,K2 service
    class I1,I2,I3,I4,I5,D1 ime
    class T1,X1 test
```

## 2. 提交压缩结果

### 2.1 Compose Core

压缩前：

```text
e525f074870 fix: 支持扩展上下文初始化 Compose
8582579e396 fix: 修正扩展上下文兼容 API 类型
55ea824ca3c fix: 使用显式 Configuration 类型
600015ea031 refactor: 统一 Compose 宿主 Context 能力
5891f0a190e fix: 收口宿主 Context 类型边界
923daca1b89 fix: 识别真实输入法宿主
84927c916d8 refactor: 使用宿主适配器声明 Compose 能力
```

当前最终：

```text
b202695cac2c fix(ohos): 闭环 Compose 宿主 Context 能力模型
```

Core 只保留一个基于 `ce1636abe6d3` 的普通提交，不再包含功能提交后的结构性 merge。

当前相对旧 `origin/fix/keyboard-crash` 显示 ahead 1 / behind 2，这是本地历史压缩后的预期结果。
用户已有的 `oh-package-lock.json5`、`CMakeLists.txt` 和
`.editorconfig` 改动仍未提交。

### 2.2 Sample

压缩前：

```text
f3805bf41 test: 增加输入法扩展崩溃复现入口
e5e68c3f6 test: 修正输入法复现页类型诊断
9ecc3b7d2 feat: 增加可输入 Compose 输入法键盘
40da983ca fix: 使用异步删除兼容键盘输入
363baa040 refactor: 输入法显式声明宿主能力
```

压缩后：

```text
a224386db feat: 增加可输入的 Compose 输入法示例
```

Sample 当前相对 `upstream/develop` 仅 ahead 1；本地构建/依赖用户改动未进入提交。

## 3. 阶段一：Host 能力模型

这一阶段解决的问题是：Core 不再根据具体 Context 类型猜测宿主有什么功能，而是先由宿主声明能力，再由统一环境把能力交给 ArkTS 服务和 Kotlin API 使用。

IME 的调用方是 `InputMethodIndex.ets`。该页面自己创建 `CmpInputMethodHostAdapter`，并通过普通组件参数 `Compose({ hostAdapter: this.hostAdapter })` 把它交给公共入口。这里没有自动发现，也没有全局注册接口。普通 UIAbility 不传这个参数，因此 `Compose.ets` 收到的是 `undefined`，后续继续使用 Context 字段探测。

收到参数后，`Compose.ets` 只负责根据 `backendId` 选择 Fusion 或 Skia，并把同一个 Adapter 原样传递。`FusionRendererCompose` 和 `SkiaRenderCompose` 都不解释 Adapter，只把它继续传给 `ComposeComponentHost.onAppear()`。到 `ComposeComponentHost.ets` 后，Context、UIContext、Controller 和 Adapter 才正式汇合，并调用 `createComposeHostEnvironment()`。

`ComposeHostEnvironment` 先读取当前 Context 能证明的能力，例如 Configuration、WindowStage、AbilityContext 和 `startAbility`，然后才调用 `applyAdapterCapabilities()` 应用宿主声明。此时 IME 的 `inputSession` 只是 `pending`，因为 Panel 页面已经存在，但系统还没有把当前输入框的 `InputClient` 交给它。

动态订阅解决的是后续状态变化。Adapter 可以实现 `subscribeCapabilityChanges()`，在 IME 的 `inputStart` 后把 `inputSession` 推送为 `supported`，在 `inputStop` 后恢复为 `pending`。Environment 收到变化后重新发布完整快照；Kotlin 将其解析为 Compose State，ArkTS 服务则在每次调用前读取最新能力。这样不会出现“页面启动时是 pending，后来实际已经可以输入，但 Core 永远不知道”的问题。

下面的流程图只是对上述文字做可视化定位，不是独立的信息来源：

```mermaid
flowchart TD
    A["InputMethodIndex.ets<br/>创建 CmpInputMethodHostAdapter<br/>原因：只有 IME 知道 InputClient 生命周期"] -->|"调用：Compose({ hostAdapter })<br/>把实例作为普通参数传入"| B["Compose.ets<br/>接收 public hostAdapter<br/>职责：不猜测宿主能力"]
    B --> C{"hostAdapter 是否为空？"}
    C -->|"否：IME/UIExtension"| D["Fusion/Skia Compose<br/>原样透传同一个 Adapter<br/>原因：后端切换不改变能力语义"]
    C -->|"是：普通 UIAbility"| E["ComposeHostEnvironment.ets<br/>根据 abilityInfo/windowStage/config<br/>兼容探测默认能力"]
    D --> F["ComposeComponentHost.ets<br/>onAppear() 汇合<br/>Context + UIContext + Adapter"]
    E --> F
    F -->|"createComposeHostEnvironment()"| G["ComposeHostEnvironment.ets<br/>applyAdapterCapabilities()<br/>应用初始能力并校验名称/依赖"]
    D -->|"subscribeCapabilityChanges()"| H["ComposeHostEnvironment.ets<br/>保存动态更新通道<br/>用途：pending → supported"]
    H --> G
    G --> I["Capability Snapshot<br/>ArkTS 服务与 Kotlin API<br/>共同读取的唯一功能状态"]
    I --> J["实际行为<br/>supported：执行功能<br/>pending/degraded/unsupported：阻止或降级"]

    classDef changed fill:#dbeafe,stroke:#2563eb,stroke-width:3px
    class A,B,C,D,E,F,G,H,I,J changed
```

IME 的接入代码可以直接概括为下面几行：

```typescript
class CmpInputMethodHostAdapter implements ComposeHostAdapter {
  capability(name: string): ComposeHostCapability | undefined {
    if (name === 'inputSession') {
      return new ComposeHostCapability(name, ComposeHostCapabilityState.PENDING);
    }
    return undefined;
  }
}

@Component
struct InputMethodIndex {
  private hostAdapter: ComposeHostAdapter = new CmpInputMethodHostAdapter();

  build() {
    Compose({
      controller: this.controller,
      hostAdapter: this.hostAdapter,
    })
  }
}
```

对应文件分别是：`InputMethodIndex.ets` 创建并传入 Adapter；`Compose.ets` 接收并按后端分发；`fusionRenderer/Compose.ets` 和 `skiarender/Compose.ets` 只负责透传；`ComposeComponentHost.ets` 创建 Environment；`ComposeHostEnvironment.ets` 应用初始能力并建立动态订阅。

> 当前 Core 的 `ComposeHostAdapter` 已支持动态订阅，但 IME 样例仍只实现了初始
> `inputSession=pending`。样例还需要在 `inputStart/inputStop` 时通过订阅回调推送
> `supported/pending`，否则样例本身会一直保持 pending。该适配属于 Sample 后续工作，
> 不影响 Core 接口和测试已经覆盖的动态更新能力。

### 3.1 阶段文件

| 文件 | 作用 |
| --- | --- |
| `compose/ui/ui-arkui/.../context/ComposeHostEnvironment.ets` | 新增 Host 环境、Adapter、能力和配置 Provider |
| `compose/ui/ui-arkui/.../compose/Compose.ets` | 公共入口增加可选 `hostAdapter` |
| `compose/ui/ui-arkui/.../compose/ComposeComponentHost.ets` | 创建 Host Environment 并注入服务 |
| `compose/ui/ui-arkui/.../fusionRenderer/Compose.ets` | Fusion 后端透传 Adapter |
| `compose/ui/ui-arkui/.../skiarender/Compose.ets` | Skia 后端透传 Adapter |
| `compose/ui/ui-arkui/.../compose/Index.ets` | 导出公共 Adapter/能力类型 |
| `compose/ui/ui-arkui/.../context/HostContext.ets` | 提供 bundleName、WindowStage、config 和 Ability 兼容探测 |
| `compose/ui/ui-arkui/.../appicon/AppIconProxy.ets` | 改为通用 `common.Context` |
| `compose/ui/ui-arkui/.../keyboard/KeyboardManager.ets` | WindowStage 缺失时跳过键盘监听 |
| `compose/ui/ui-arkui/.../window/WindowStageManager.ets` | 允许输入法没有普通 WindowStage |
| `.../test/HostContext.test.ets` | 验证扩展 Context 不暴露 Ability 专属能力 |
| `.../test/WindowStageManagerRecovery.test.ets` | 验证缺失 WindowStage 时窗口集成保持惰性 |
| `.../test/support/WindowStageManagerFixture.ets` | 支持可选 WindowStage 测试夹具 |

### 3.2 逐文件说明

#### `ComposeHostEnvironment.ets`

新增 `ComposeHostEnvironment`，统一保存：

- `common.Context`
- `UIContext`
- `bundleName`
- `ApplicationContext`
- `ConfigurationProvider`
- 可选 WindowStage/AbilityContext
- 能力快照

新增 `ComposeHostAdapter`，让 IME、UIExtension 等高级宿主显式声明能力。

关键注释声明了：

- 具体 Context 类型只停留在 Host 边界；
- `inputSession` 不由宿主类型推导；
- Adapter 只能覆盖已知能力名，返回对象中的名称必须与请求名一致；
- Adapter 声称 `supported` 但缺少 AbilityContext、WindowStage 等依赖时会自动降级；
- `inputSession` 可订阅更新，每次变化都重新发布完整快照。

#### `Compose.ets`

公共 `Compose` 增加可选 `hostAdapter`。普通 UIAbility 不传参数，继续使用原调用方式和自动探测；
输入法等高级宿主可以显式声明能力。注释强调 Adapter 必须同时传给 Fusion 和 Skia，
避免后端切换改变宿主能力语义。

#### `ComposeComponentHost.ets`

`onAppear` 在取得 `Context + UIContext` 后创建唯一 Host Environment。

中文注释分别说明：

- 为什么必须在 `aboutToAppear` 汇合后创建；
- 为什么 ApplicationContext 环境回调只能注册一次；
- 为什么 WindowStage 缺失是正常降级；
- 为什么销毁后要丢弃迟到环境回调；
- 为什么生命周期先清理 Window/Accessibility，再由服务集合清理其余资源。

#### `fusionRenderer/Compose.ets` 与 `skiarender/Compose.ets`

两个后端都增加相同 `hostAdapter` 字段并传给 Host。

注释说明：

- 后端只负责渲染差异；
- 宿主能力语义必须由同一 HostAdapter 契约表达；
- Skia 不再自行创建第二个无障碍管理器。

#### `Index.ets`

导出 `ComposeHostAdapter`、`ComposeHostCapability`、能力监听器类型和状态枚举。

注释说明内部端口不公开，只暴露宿主接入所需的最小公共面，防止业务方依赖内部服务实现。

#### `HostContext.ets`

最初崩溃修复将包名来源改为 `applicationInfo.name`，并把 `abilityInfo`、`windowStage`、
`config` 改为可选字段探测。该文件只作为 Host 边界的兼容探测，不对业务服务暴露具体类型。

#### `AppIconProxy.ets`

应用图标缓存只需要资源管理器和缓存目录，因此从 UIAbilityContext 放宽到通用 Context。

#### `KeyboardManager.ets`

输入法 Panel 没有普通 WindowStage。缺少 WindowStage 时跳过 `keyboardHeightChange`，
而不是把缺失当成错误。

#### `WindowStageManager.ets`

构造函数允许 WindowStage 为空。普通 Ability 继续等待主窗口，输入法宿主则保持窗口集成为惰性。

#### `HostContext.test.ets`

验证扩展 Context 能读取通用应用身份，同时不会被误判成 UIAbilityContext。

#### `WindowStageManagerRecovery.test.ets` 与 `WindowStageManagerFixture.ets`

扩展窗口测试夹具并覆盖“缺失 WindowStage 不崩溃”的行为。

## 4. 阶段二：服务改造与生命周期

```mermaid
flowchart TD
    A["HostEnvironment"] --> B["DensityManager<br/>ConfigurationProvider"]
    A --> C["CameraBridge / CameraProxy<br/>注入 common.Context"]
    A --> D["LocaleProvider<br/>通用权限 / 可选 startAbility"]
    A --> E["SystemShareProxy<br/>unsupported 语义"]
    A --> F["AccessibilityStateManager<br/>单实例 + 幂等销毁"]
    B --> G["ComposeMessengerServices"]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H["统一 onDestroy"]

    classDef changed fill:#dcfce7,stroke:#16a34a,stroke-width:3px
    class A,B,C,D,E,F,G,H changed
```

### 4.1 阶段文件

| 文件 | 改动 |
| --- | --- |
| `ComposeMessengerServices.ets` | 按能力创建 Window/Accessibility；发布快照；只释放自身资源 |
| `density/DensityManager.ets` | 删除全局 Context 强转，注入配置 Provider |
| `camera/CameraBridge.ets` | 绑定 Environment；Camera 能力不满足时快速报错 |
| `camera/CameraProxy.ets` | 保存并复用注入的 `common.Context` |
| `locale/LocaleProvider.ets` | `pasteboardPermission` 和 `launcher` 能力门禁 |
| `share/SystemShareProxy.ets` | 每次请求读取 `share` 能力，复用 Environment AbilityContext |
| `accessibility/AccessibilityStateManager.ets` | 生命周期单一 owner；保留幂等保护 |
| `camera/CameraManager.kt`、`CameraController.ohos.kt` | Kotlin 相机公开 API 前置检查 |
| `share/ShareManager.ohos.kt` | `isShareAvailable()` 与发起分享使用同一能力 |
| `ComposeComponentHost.ets` | 配置单次写入；Environment 退出时统一 dispose |

### 4.2 逐文件说明

#### `ComposeMessengerServices.ets`

服务工厂改为接收 `ComposeHostEnvironment`：

- Density 从 Host ConfigurationProvider 读配置；
- 只有 `window=supported` 才把真实 WindowStage 交给窗口管理器；
- 只有 `accessibility=supported` 才创建一个无障碍管理器；
- 分享和相机服务持有 Environment，每次执行前读取最新能力；
- 首帧前发布完整能力快照；
- Window/Accessibility 由 `ComponentLifecycle` 统一销毁，`onDestroy` 不再重复调用。

#### `DensityManager.ets`

移除了 7 处：

```text
getContext(this) as common.UIAbilityContext
```

字体比例、字重、字体 ID、颜色模式全部读取 Host Provider。

注释明确：配置缺失应使用默认值/降级，而不是读取全局 Context 或让输入法崩溃。

#### `CameraBridge.ets`

相机桥接保存 `boundEnvironment`，相机代理使用其中注入的 `common.Context`。

`releaseCameraProxy(expectedMessenger)` 只释放当前 Host 的相机代理，防止旧页面清掉新页面的实例。

`ensureCameraProxy()` 在复用已有代理之前检查 `camera` 能力。能力降级时主动释放旧代理并发送
`camera_capability_unavailable`，Kotlin 不会等待五秒 RPC 超时。

#### `CameraProxy.ets`

把原来的 `UIAbilityContext` 成员改为 `common.Context`。

相机、文件路径、媒体库和权限申请都复用该通用 Context；删除 `getContext()` 兜底。

#### `LocaleProvider.ets`

权限接口直接使用 `common.Context`。

剪贴板权限申请检查 `pasteboardPermission`，URI 启动检查 `launcher`。两者都从
ComposeHostEnvironment 注入，不再自行读取全局 Context。

#### `SystemShareProxy.ets`

分享处理器即使已经注册，每次 `show` 请求仍会读取最新 `share` 能力。不可用时返回：

```text
error: unsupported
reason: share_capability_unavailable
```

可用时直接复用 Environment 已解析的 `uiAbilityContext`，不再进行第二次 Context 强转。

#### `AccessibilityStateManager.ets`

保留 `disposed` 作为防御性幂等保护，但正常路径已改成 `ComponentLifecycle` 单一 owner；
MessengerServices 不再重复调用 `aboutToDisappear()`。

#### `ComposeComponentHost.ets`

环境配置和内存事件集中到 Host：

- 暴露 `dispatchEnvironmentConfigurationUpdate`；
- Host ConfigurationProvider更新一次；
- Density、Controller 和 backend callback 都消费同一份配置；
- 页面退出时在服务释放后调用 `ComposeHostEnvironment.dispose()`，解除 Adapter 动态订阅。

## 5. 阶段三：IME 输入会话与真实键盘

```mermaid
flowchart TD
    A["InputMethodExtensionAbility"] --> B["监听 inputStart"]
    B --> C["KeyboardSession.attach<br/>KeyboardController + InputClient"]
    C --> D["Panel.show"]
    D --> E["CmpInputMethodHostAdapter<br/>inputSession=pending"]
    E --> F["QWERTY Panel"]
    F --> G["字母 / 数字 / 空格"]
    F --> H["Shift / 删除 / 回车 / 收起"]
    G --> I["InputClient.insertText"]
    H --> J["deleteBackward / sendKeyFunction / hide"]
    K["inputStop / onDestroy"] --> L["KeyboardSession.detach"]

    classDef changed fill:#ffedd5,stroke:#ea580c,stroke-width:3px
    class A,B,C,D,E,F,G,H,I,J,K,L changed
```

### 5.1 阶段文件

| 文件 | 作用 |
| --- | --- |
| `InputMethodCrashService.ets` | 注册 IME 扩展，订阅 inputStart/inputStop，管理 Panel |
| `KeyboardSession.ets` | 持有 InputClient，执行文本编辑命令 |
| `InputMethodIndex.ets` | QWERTY 键盘 UI 和显式 IME HostAdapter |
| `module.json5` | 注册 InputMethodCrashService 扩展 |
| `input_method_config.json` | 输入法 subtype 配置 |
| `main_pages.json` | 注册 InputMethodIndex Panel 页面 |

### 5.2 逐文件说明

#### `InputMethodCrashService.ets`

- `onCreate` 先订阅 `inputStart/inputStop`，再异步创建 Panel，避免事件丢失；
- `inputStart` 把 `KeyboardController + InputClient` 交给 `KeyboardSession` 并显示 Panel；
- `inputStop` 解除会话并隐藏 Panel；
- `onDestroy` 对称注销监听和会话引用；
- Panel 高度从 600 调到 840，给 QWERTY 五行按键留出空间。

注释详细说明“Panel 只负责展示，InputMethodAbility 才拥有输入会话”这一职责边界。

#### `KeyboardSession.ets`

新增扩展进程内共享的输入会话：

- `attach` 保存最新输入客户端；
- `detach` 防止失焦后继续写入旧编辑器；
- `insertText` 使用同步插入，避免快速点击乱序；
- `deleteBackward` 使用 Promise API，并记录 handled 结果；
- `sendEnter` 读取当前编辑器 `enterKeyType`；
- `hide` 调用 KeyboardController 收起键盘。

#### `InputMethodIndex.ets`

Panel UI 由原来的 Compose 示例页改为真实 QWERTY：

- 数字行 `1-0`；
- 字母行 `QWERTY / ASDF / ZXCV`；
- Shift；
- 空格、逗号、句号、问号；
- 删除、回车、收起。

同时保留底层 Compose Host，透明度设为极低，仅用于继续覆盖真实 IME Context 初始化回归路径。

新增 `CmpInputMethodHostAdapter`：

- `inputSession=pending` 明确声明输入会话能力；
- Adapter 在 `inputStart` 后推送 `inputSession=supported`；
- 核心不再通过具体 Context 类型或 `hostKind` 决定功能。

#### IME 配置文件

`module.json5` 注册 `InputMethodCrashService`；
`input_method_config.json` 提供 subtype；
`main_pages.json` 注册 Panel 页面。

这三个文件保证系统能把示例识别为输入法，并能找到真实键盘 Panel。

## 6. 阶段四：测试、诊断与证据

```mermaid
flowchart TD
    A["HostAdapter / Environment 单元测试"] --> B["默认能力与状态语义"]
    A --> C["Adapter 名称校验与动态更新"]
    A --> D["默认能力与配置降级"]
    B --> E["Kotlin 快照解析 Compose State"]
    E --> F["HAP 安装 / IME 冷切换"]
    F --> G["Panel / 输入 / 删除日志"]
    G --> H["Faultlogger 无新增 crash"]

    classDef changed fill:#f3e8ff,stroke:#9333ea,stroke-width:3px
    class A,B,C,D,E,F,G,H changed
```

### 6.1 阶段文件

| 文件 | 作用 |
| --- | --- |
| `ComposeHostEnvironment.test.ets` | 验证默认能力、动态更新、错误 Adapter、快照和退订 |
| `List.test.ets` | 将 HostEnvironment 测试注册到 Hypium |
| `HostCapabilitySnapshotTest.kt` | 验证 Kotlin 防御式解析和状态语义 |
| `CameraManagerCapabilityTest.kt` | 验证相机能力前置检查 |
| `ArkUIViewController.kt` | 将快照解析为 Compose State |

### 6.2 逐文件说明

#### `ComposeHostEnvironment.test.ets`

覆盖：

- IME 的 `pasteboardPermission` 和 `camera` 默认是 unsupported；
- UIExtension 的交互式权限能力与 IME 分开；
- 显式 Adapter 才把 `inputSession` 改为 pending；
- `pending → supported` 会重新发布完整快照；
- Adapter 返回错误名称不会覆盖其它能力；
- `dispose()` 后 Adapter 更新不再发送；
- Configuration 缺失返回 degraded，而不是读取全局 Context；
- 快照包含完整 9 项能力。

#### `List.test.ets`

注册 `composeHostEnvironmentTest()`，保证测试进入统一套件入口。

#### `HostCapabilitySnapshotTest.kt` 与 `CameraManagerCapabilityTest.kt`

分别验证：

- 只有 `supported` 可执行，pending/degraded/unsupported 均关闭；
- 重复能力以后写为准，非法 JSON 失败关闭；
- CameraManager 在未注入检查器时保持兼容，注入后正确返回当前能力。

#### `ArkUIViewController.kt`

ArkTS 每次发布完整快照，Kotlin 解析后整体替换 `HostCapabilitySnapshot`，并保存在
`mutableStateOf` 中。`ShareManager.isShareAvailable()` 在组合中读取时可以随能力变化触发重组；
相机协程读取时会得到最近一次完整状态。

## 7. 真机与构建证据

> 以下证据来自当前提交之前的 Skia HostAdapter HAP。它证明 Context 崩溃路径和真实键盘基础链路，
> 但不代表 `b202695c` 已完成最终回归。当前提交新增的服务闭环、Kotlin 门禁和测试尚未进入 HAP。

| 项目 | 结果 |
| --- | --- |
| 前序 Core/Sample/HAP 构建 | 通过 |
| 前序 Skia HostAdapter 版本 | 通过 |
| IME Panel | 通过 |
| 字母输入 | 通过，输入框实际出现字符 |
| 删除 API | `handled=true` |
| EntryAbility 进程 | 存活 |
| IME 进程 | 存活 |
| 新增 crash | 未发现 |
| 真实键盘截图 | 已归档 |

已验证前序 HAP：

```text
/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/hap-archives/20261209221620_HostAdapter能力声明-Skia_release_AA.hap
sha256: 188d255bc471472291b1706bc493bc4c3e175591c5edbc61cdc3a23ac70cc3ca
```

证据：

- [HostAdapter 能力日志](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/host-adapter-hilog.txt)
- [真实键盘日志](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/real-keyboard-hilog.txt)
- [真实键盘截图](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/ime-adapter.jpeg)

![最终 IME 键盘](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/ime-adapter.jpeg)

## 8. 提交完整性检查

| 仓库 | 压缩后提交 | 相对基线 |
| --- | --- | --- |
| Compose Core | `b202695c` | 基于 `ce1636ab` 的单一提交 |
| Sample | `a224386db` | ahead 1 |

检查结果：

- Core `git diff --check`：通过；
- Sample `git diff --check`：通过；
- Core 当前提交包含 30 个文件，旧 `a7f18f93` 和 merge 提交已不再位于当前历史；
- 用户已有 Core build 配置改动未进入提交；
- 用户已有 Sample Gradle/HAP/依赖改动未进入提交；
- 未 push；
- 未改写远端分支；本地历史已重写。

## 9. 剩余风险

1. 当前提交尚未重新构建、安装和真机回归。
2. Sample 的 `InputMethodIndex.ets` 仍导入并声明 `ComposeHostKind`；Core 已删除该导出，Sample
   下一次使用新 HAR 构建前必须移除这段旧字段。
3. Sample Adapter 尚未实现 `subscribeCapabilityChanges` 回调，`inputSession` 在示例中仍会保持 pending。
4. UIExtension 专用 Adapter 尚未实现和真机验证。
5. Form/LiveForm 等 ArkUI 宿主未验证。
6. 当前键盘不含中文拼音和候选词。
7. `deleteBackward` 返回成功，但 Compose TextField 截图未立即回显删除。
8. 相机只完成能力门禁、Context 和生命周期重构，未做权限与采集端到端验证。
9. codelinter 未完成：旧包装指向不存在的 DevEco 5.0.4；DevEco 6.0 新 CLI 与 lint 脚本参数不兼容。
10. 当前提交尚未单独运行 API baseline。
11. 全仓 lint 仍报告 `ArkUIViewController.kt` 等既有格式和复杂度问题；新增 Kotlin 文件单独 ktlint 通过。
