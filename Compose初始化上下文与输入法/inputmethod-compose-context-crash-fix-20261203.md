# Compose 输入法 Context 崩溃根因闭环报告

> 日期：2026-12-03
> 更新：2026-12-10
> 分支：`fix/keyboard-crash`
> 当前状态：源码层闭环已完成；能力状态已接入真实服务与 Kotlin API；最终单一提交待构建验收
> 验证设备：`6WX0126131000878`
> 当前 Core 提交：`b202695cac2c4c37dede3f6f9e51fafa4c4a08b1`
> 已验证 HAP：Skia HostAdapter 前序版本，hash `188d255bc471472291b1706bc493bc4c3e175591c5edbc61cdc3a23ac70cc3ca`
> 提交压缩与逐文件说明：[Compose InputMethod Context Fix Change Report](./compose-host-context-fix-change-report-20261210.md)

> 阅读方式：本文以文字说明为主；流程图只用于辅助定位文件、函数和调用顺序。

## 1. 执行摘要

问题不是单纯的 `InputMethodExtensionContext` 字段兼容，而是 Compose 把宿主类型、宿主能力和
具体 `UIAbilityContext` 绑定在一起。

当前最终方案的核心是：输入法页面只在最外层知道自己是什么宿主，并把这种信息封装成 `ComposeHostAdapter`；公共 Compose 把 Adapter 原样传到 Host Environment；Environment 把能力状态统一提供给 ArkTS 服务和 Kotlin API。具体 Context 类型不再进入后续服务，能力不足时也不会靠强转或静默忽略继续执行。

下面的图只用来辅助定位整条链路。文字上可以概括为四步：IME 页面创建 Adapter；`Compose.ets` 接收并透传；`ComposeHostEnvironment` 合并默认能力与 Adapter 声明；ArkTS/Kotlin 读取最终能力结果。动态输入会话是否可用，则由 `inputStart/inputStop` 驱动的订阅机制更新。

```mermaid
flowchart TD
    A["InputMethodIndex.ets<br/>1. 创建 CmpInputMethodHostAdapter<br/>原因：IME 自己拥有 InputClient 生命周期"] -->|"2. Compose({ hostAdapter })<br/>普通组件参数传递"| B["Compose.ets<br/>接收 public hostAdapter<br/>不解释业务能力"]
    B -->|"3. 按 backendId 选择后端"| B1["Fusion/Skia Compose<br/>原样透传同一 Adapter<br/>保证后端语义一致"]
    B1 -->|"4. host.onAppear(hostAdapter)"| C["ComposeComponentHost.ets<br/>汇合 Context/UIContext/Controller/Adapter"]
    C -->|"5. createComposeHostEnvironment()"| D["ComposeHostEnvironment.ets<br/>先探测 Context 默认能力<br/>再应用 Adapter 初始声明"]
    D --> F["applyAdapterCapabilities()<br/>校验能力名与真实依赖<br/>IME 初始 inputSession=pending"]
    F --> H["Capability Snapshot<br/>完整发布 9 项能力<br/>ArkTS 与 Kotlin 共同消费"]
    B -->|"subscribeCapabilityChanges()"| G["动态能力订阅<br/>初始值只代表页面启动时刻"]
    G --> H
    H --> I["ArkTS 服务实时读取<br/>Window/Share/Camera/Permission/Launcher<br/>不支持时不调用系统 API"]
    H --> J["Kotlin Compose State<br/>ShareManager/Camera 前置门禁<br/>能力变化可触发重组"]
    K["InputMethodCrashService.ets<br/>inputStart 才拿到真实输入目标"] -->|"attach(controller, client)"| L["KeyboardSession.ets<br/>保存 InputClient"]
    L -. "Sample 待接入：推送 supported" .-> G
    L --> M["QWERTY Panel<br/>按键通过 InputClient<br/>写入宿主输入框"]
```

关键结论：

- 具体 Context 类型只在宿主边界处理；
- 功能是否存在只由 `Capability` 决定，不再维护 `hostKind`；
- 输入会话等动态能力由显式 Adapter 声明并支持后续更新；
- 未知 UI Context 只开放已确认能力，基础 Compose 仍可安全运行；
- ArkTS 服务与 Kotlin 公开 API 使用同一能力快照，不再出现“快照不支持但功能仍可调用”；
- 输入法已从“Compose 演示页”改成可输入英文、数字和基础符号的真实键盘。

## 2. 原始问题

输入法 Panel 创建成功，但 Compose 初始化读取了普通 Ability 才保证存在的字段：

具体过程是：系统先创建 `InputMethodCrashService` 和 Panel，然后由 `setUiContent()` 加载 Compose 页面。Compose 在 `aboutToAppear()` 阶段读取 `abilityInfo.bundleName`，但 `InputMethodExtensionContext` 没有 `abilityInfo`，最终触发 TypeError。下面的流程图只用于辅助定位该调用顺序。

```mermaid
flowchart TD
    A["InputMethodCrashService.onCreate"] --> B["createPanel"]
    B --> C["setUiContent"]
    C --> D["Compose aboutToAppear"]
    D --> E["读取 abilityInfo.bundleName"]
    E --> F["InputMethodExtensionContext 没有 abilityInfo"]
    F --> G["TypeError / 进程终止"]
```

根因：

本质上，代码把“任意 Context”默认当成“拥有全部 UIAbility 能力的 Context”。服务既直接读取 Ability 专属字段，又通过 `getContext()` 强转；能力不足时只写日志，业务无法知道功能是否真的存在。下面流程图概括了这些风险来源。

```mermaid
flowchart TD
    A["任意 Context"] --> B["被默认当成 UIAbilityContext"]
    B --> C["服务直接读取宿主专属字段"]
    B --> D["服务通过 getContext 强转"]
    B --> E["能力缺失只写日志"]
    C --> F["崩溃或错误回退"]
    D --> F
    E --> G["业务无法判断能力不可用"]
```

## 3. 方案演进

| 阶段 | 做法 | 问题 |
| --- | --- | --- |
| 初始修复 | 增加 `abilityInfo` 判断、包名改读 `applicationInfo.name` | 只修首个崩溃入口 |
| 第一阶段重构 | 引入 `ComposeHostEnvironment`、能力端口、统一服务数据源 | `hostKind` 仍可能参与功能判断 |
| 直接类型补丁 | 使用 `instanceof InputMethodExtensionContext` 识别 IME | 对其它 Context 不稳定，容易继续增加类型分支 |
| 前序方案 | 保留 `hostKind` 作为诊断字段，发布能力快照 | 快照没有完全控制真实服务，`pending` 不会更新 |
| 当前最终方案 | 删除 `hostKind`；能力控制 ArkTS/Kotlin 行为；Adapter 可动态更新 `inputSession` | 功能与快照同源，未知宿主保守降级 |

### 3.1 为什么移除具体 IME 类型判断

真实设备上曾发现：

```text
InputMethodExtensionContext
  -> extensionAbilityInfo 运行期不可用
  -> 被归类为 Unknown
  -> inputSession 被错误标记
```

如果继续依赖 `instanceof`，其它 UIExtension、Form、包装 Context 或未来 SDK 类型也可能出现同类问题。

最终改为：

```mermaid
flowchart TD
    A["InputMethodIndex.ets<br/>是否传入 HostAdapter？"] -- "是" --> B["Compose.ets → Fusion/Skia<br/>透传 Adapter"]
    A -- "否" --> C["ComposeHostEnvironment.ets<br/>兼容字段探测"]
    B --> D["ComposeComponentHost.ets<br/>onAppear"]
    C --> D
    B --> D2["ComposeHostEnvironment.ets<br/>subscribeCapabilityChanges"]
    D2 --> D
    D --> E["Capability 决定 ArkTS/Kotlin 功能"]
    F["未知宿主"] --> G["只开放基础能力"]
```

## 4. 当前架构

### 4.1 分层

| 层 | 职责 |
| --- | --- |
| `ComposeHostAdapter` | 高级宿主声明能力；`inputSession` 可通过订阅动态更新 |
| `ComposeHostEnvironment` | 聚合 Context、UIContext、配置、应用环境与能力快照 |
| 能力快照 | `supported / degraded / pending / unsupported` |
| ArkTS Services | 分享、相机、窗口、无障碍、启动等实时读取能力 |
| Kotlin API | 将快照保存为 Compose State，供 `ShareManager` 和相机入口同步查询 |

### 4.2 初始化流程

初始化过程按代码执行顺序可以分成四段。第一段发生在 `InputMethodIndex.ets`：页面创建 `CmpInputMethodHostAdapter`，并在 `build()` 中把实例作为 `hostAdapter` 参数传给 `Compose`。第二段发生在 `Compose.ets`：公共入口先根据 `backendId` 选择 Fusion 或 Skia，两个后端只做参数透传，不改变 Adapter 的含义。

第三段发生在 `ComposeComponentHost.ets`：`onAppear()` 汇合 Context、UIContext、Controller 和 Adapter，然后调用 `createComposeHostEnvironment()`。第四段发生在 `ComposeHostEnvironment.ets`：先根据真实 Context 字段登记默认能力，再应用 Adapter 的初始能力，最后创建 Services 并发布完整快照。

IME 输入开始后还有一条后续链路：`InputMethodCrashService.ets` 收到 `inputStart`，把 `InputClient` 交给 `KeyboardSession`；Adapter 此时应通过动态订阅把 `inputSession` 从 `pending` 更新为 `supported`，Environment 再重新发布快照。下面的流程图用于辅助查看这四段代码之间的连接关系。

```mermaid
flowchart TD
    A["InputMethodIndex.ets build()<br/>创建并持有 HostAdapter"] -->|"Compose({ hostAdapter })"| B["Compose.ets<br/>公共入口接收能力声明"]
    B -->|"backendId 分流"| B1["FusionRendererCompose / SkiaRenderCompose<br/>只透传，不重新解释"]
    B1 -->|"host.onAppear(..., hostAdapter)"| C0["ComposeComponentHost.ets<br/>汇合宿主对象与能力声明"]
    C0 -->|"createComposeHostEnvironment()"| C["ComposeHostEnvironment.ets<br/>创建统一宿主上下文"]
    C --> D["1. 根据真实字段登记默认能力<br/>window/share/permission 等"]
    D --> E["2. 应用 Adapter 初始能力<br/>校验名称、状态和依赖"]
    E --> F["3. 创建受能力控制的 Services<br/>不支持的功能不注册或不执行"]
    F --> G["4. 发布完整 Capability Snapshot"]
    G --> H["Kotlin 解析并保存为 Compose State<br/>ShareManager/Camera 可同步查询"]
    I["InputMethodCrashService.ets inputStart<br/>系统此时才绑定当前输入框"] -->|"attach()"| J["KeyboardSession.ets<br/>保存 InputClient"]
    J -. "Sample 当前尚未接入：应推送 supported" .-> K["动态订阅更新 inputSession"]
    K --> L["重新发布 Snapshot<br/>ArkTS/Kotlin 读取最新状态"]
    K --> M["QWERTY 按键变为可执行"]
    M --> N["insertText / delete / enter"]
    N --> O["宿主输入框"]
```

这张图可以按“对象在哪里创建、由谁继续传递、最终在哪里生效”来读：

1. **`InputMethodIndex.ets build()`**：输入法页面创建
   `CmpInputMethodHostAdapter`，并把它保存为组件成员。
2. **`Compose.ets hostAdapter`**：页面调用 `Compose({ hostAdapter })`，把对象传给公共入口。
   这不是自动注册，也不是读取全局变量。
3. **Fusion/Skia Compose**：`Compose.ets` 根据 `backendId` 选择后端，再把同一个 Adapter
   继续传递，确保后端切换不会改变能力语义。
4. **`ComposeComponentHost.onAppear()`**：Controller、`Context`、`UIContext` 和 Adapter
   在这里汇合。
5. **`ComposeHostEnvironment` 构造函数**：先根据真实 Context 字段登记默认能力，再应用
   Adapter 的初始声明。InputSession 默认是 unsupported。
6. **创建 Services**：窗口、无障碍、分享、相机等只在能力允许时初始化或执行；服务不自行
   猜测宿主类型。
7. **发布 Capability Snapshot**：环境把完整能力列表发给 Kotlin。Kotlin 解析后保存为
   Compose State，后续能力变化可以触发重组。
8. **`InputMethodCrashService.ets inputStart`**：系统把 `InputClient` 交给输入法；此时才证明
   当前输入会话真正可用。
9. **`KeyboardSession.attach()`**：保存 `InputClient`，后续按键通过它把文字写到当前输入框。
10. **动态订阅（Sample 尚未接入）**：Adapter 应把 `inputSession` 从 pending 更新为 supported；
    Environment 收到后重新发布快照。当前 Sample 还未接这一步，所以示例快照会停在 pending。
11. **QWERTY 与宿主输入框**：按键调用 `insertText/delete/enter`，最终由 `InputClient`
    修改宿主输入框。这是输入会话的实际业务结果。

### 4.3 “调用方传入 HostAdapter”的具体代码路径

这里没有自动发现或全局注册。输入法页面自己创建 Adapter，并把它作为 `Compose` 的普通参数传入：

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

逐步对应：

| 步骤 | 流程图节点 | 文件/代码 |
| ---: | --- | --- |
| 1 | 创建 Adapter | `InputMethodIndex.ets` 中 `new CmpInputMethodHostAdapter()` |
| 2 | 传入公共入口 | `Compose({ hostAdapter: this.hostAdapter })` |
| 3 | 公共入口接收 | `Compose.ets` 的 `public hostAdapter` |
| 4 | 选择渲染后端 | `Compose.ets` 根据 `backendId` 分发 |
| 5 | 后端透传 | `fusionRenderer/Compose.ets` 或 `skiarender/Compose.ets` |
| 6 | Host 创建 Environment | `ComposeComponentHost.ets` 调用 `createComposeHostEnvironment()` |
| 7 | Adapter 初始能力 | `ComposeHostEnvironment.ets` 调用 `applyAdapterCapabilities()` |
| 8 | 动态订阅 | `ComposeHostEnvironment.ets` 调用 `subscribeCapabilityChanges()` |

普通 UIAbility 不传该参数，因此步骤 3 得到 `undefined`，步骤 7 跳过 Adapter 覆盖，继续使用
Context 字段探测。IME 和 UIExtension 才需要传入自己的 Adapter。

> 当前 Core 已支持动态订阅，但 IME 样例仍只实现初始 `pending`，尚未在
> `inputStart/inputStop` 时调用 Adapter 回调。因此样例当前会保持 `pending`；后续需要在
> `KeyboardSession.attach/detach` 后把状态推给 Adapter。

### 4.4 销毁流程

```mermaid
flowchart TD
    A["页面 aboutToDisappear / 扩展 onDestroy"] --> B["Window / Panel 隐藏"]
    B --> C["ComponentLifecycle 统一销毁 Window / Accessibility"]
    C --> D["MessengerServices 释放 Density / Camera"]
    D --> E["ComposeHostEnvironment.dispose<br/>解除 Adapter 订阅"]
    E --> F["KeyboardSession.detach"]
    F --> G["Controller / Surface 销毁"]
```

## 5. 已完成改动

| 模块 | 状态 | 说明 |
| --- | --- | --- |
| 包名来源 | 已完成 | 使用所有 Context 可用的 `applicationInfo.name` |
| WindowStage | 已完成 | 缺失时安全降级，IME 不再假定存在 |
| 配置读取 | 已完成 | `DensityManager` 注入 `ConfigurationProvider`，移除 7 处全局强转 |
| 权限 Context | 已完成 | 拆出 `pasteboardPermission`；IME 默认不可用，UIExtension 按类型开放 |
| URI 启动 | 已完成 | LocaleProvider 读取 `launcher` 能力后再调用 `startAbility` |
| 分享 | 已完成 | `ShareManager.isShareAvailable()` 与 ArkTS 请求都读取 `share` 能力 |
| 相机 | 已完成 | Kotlin 初始化和 ArkTS ensureBridge 均读取 `camera` 能力 |
| 无障碍 | 已完成 | 只有 `accessibility=supported` 时创建管理器；生命周期只销毁一次 |
| 环境回调 | 已完成 | 只有 `applicationEnvironment=supported` 时注册，一个 Host 一套回调 |
| HostAdapter | 已完成 | 支持初始声明、动态订阅、名称校验和依赖检查 |
| IME 能力声明 | 已完成 | Adapter 可把 `inputSession` 从 pending 更新为 supported |
| 真实键盘 | 已完成基础版 | 数字、QWERTY、Shift、空格、删除、回车、收起 |

## 6. 能力清单

下表是当前源码中的能力分类，不再把所有项目都当成初始化硬依赖。

| # | 能力 | 阶段 | 当前策略 |
| ---: | --- | --- | --- |
| 1 | `common.Context` | 基础 | 必需 |
| 2 | `applicationInfo.name` | 基础 | 必需 |
| 3 | Configuration | 基础/可降级 | 无配置时默认值并标记 degraded |
| 4 | ApplicationContext | 基础 | 统一注册环境事件 |
| 5 | 资源、缓存、应用图标 | 基础/可降级 | 通用 Context 提供 |
| 6 | ArkUI `UIContext` | 基础 | 没有则不是 Compose UI 宿主 |
| 7 | ArkUI 节点和尺寸 | 基础 | 由 Compose Component 提供 |
| 8 | Router/UIObserver | 后绑定 | 不可用时回退组件生命周期 |
| 9 | HostAdapter | 装配期 | 显式声明高级宿主能力 |
| 10 | 页面/Surface/Panel 可见性 | 后绑定 | 各宿主适配 |
| 11 | WindowStage/Panel | 后绑定 | 缺失时基础 UI 继续运行 |
| 12 | 键盘 inset | 后绑定 | 仅普通 Window 路径 |
| 13 | 窗口矩形/旋转/刷新率 | 后绑定 | 缺失时禁用窗口专属功能 |
| 14 | Accessibility | 运行期 | 每 Host 单实例 |
| 15 | `pasteboardPermission` | 运行期 | 仅 UIAbility/UIExtension 开放交互式权限 |
| 16 | URI/Ability 启动 | 运行期 | 有 Launcher 能力才开放 |
| 17 | 系统分享 | 运行期 | IME 等宿主明确 unsupported |
| 18 | `camera` | 运行期 | 依赖交互式权限 Context；Kotlin 与 ArkTS 双重前置检查 |
| 19 | `inputSession` | IME 专属 | Adapter 动态更新，`inputStart` 后绑定 InputClient |

## 7. 真机验证

> 下面的 HAP 和日志对应重构前序版本，证明 Context 崩溃路径和真实键盘基础功能已经跑通。
> 当前提交 `b202695c` 新增了能力与真实服务闭环、Kotlin 门禁和测试，尚未重新构建/安装，
> 因此不能把前序 HAP 结果直接等同于当前提交的最终验收。

| 场景 | Fusion | Skia |
| --- | --- | --- |
| Context 修复后 Panel/首帧 | 通过 | 通过 |
| 前序能力快照 | 通过 | 通过 |
| IME 进程存活 | 通过 | 通过 |
| 无新增 crash | 通过 | 通过 |
| 前序 HostAdapter 版本 | 本轮未重复跑 | 通过 |
| QWERTY 真实键盘 | 未重复跑 | 通过 |
| 字母输入 | 未重复跑 | 通过，输入框实际出现字符 |
| 删除 | 未重复跑 | `deleteBackward handled=true` |

最终设备结果：

```text
EntryAbility PID: 52380
InputMethod PID:  53051
Current IME:      com.tencent.compose
IME status:       FULL_EXPERIENCE_MODE
```

真实键盘：

![IME 真实键盘](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/ime-adapter.jpeg)

## 8. 构建与证据

最终 Skia HostAdapter 构建：

```text
workflowSkillId: ohos-build-workflow
taskId:          ime-host-adapter-skia
buildOption:     AA
rendererBackend: skia
stagesOk:        true
exitCode:        0
durationMs:      153460
device:          6WX0126131000878
bundleName:      com.tencent.compose
对应代码状态:    重构前序版本，不是 b202695c
```

已验证前序 HAP：

```text
/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/hap-archives/20261209221620_HostAdapter能力声明-Skia_release_AA.hap
sha256: 188d255bc471472291b1706bc493bc4c3e175591c5edbc61cdc3a23ac70cc3ca
```

证据：

- [HostAdapter 能力日志](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/host-adapter-hilog.txt)
- [HostAdapter Faultlogger](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/host-adapter-faultlogger.txt)
- [真实键盘输入日志](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/real-keyboard-hilog.txt)
- [真实键盘截图](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/real-keyboard-final.jpeg)

## 9. 修改文件

### Core

| 文件 | 改动 |
| --- | --- |
| `compose/context/ComposeHostEnvironment.ets` | 能力默认值、Adapter 动态订阅、依赖校验、快照重发、销毁退订 |
| `compose/Compose.ets` | 公共 `hostAdapter` 参数 |
| `compose/ComposeComponentHost.ets` | 单次配置写入；按能力注册环境回调；销毁 Environment |
| `fusionRenderer/Compose.ets` | 透传 HostAdapter |
| `skiarender/Compose.ets` | 透传 HostAdapter |
| `compose/Index.ets` | 导出 HostAdapter 相关公共类型 |
| `ComposeHostEnvironment.test.ets` | 验证默认能力、动态更新、名称错误、完整快照和退订 |
| `DensityManager.ets` | 删除全局 Context 强转 |
| `CameraBridge.ets`、`CameraProxy.ets` | Context 注入；ArkTS 层按能力创建/释放相机代理 |
| `CameraManager.kt`、`CameraController.ohos.kt` | Kotlin 相机初始化前检查 `camera` |
| `LocaleProvider.ets` | 权限和启动读取能力 |
| `SystemShareProxy.ets` | 分享请求实时检查能力，复用 Environment AbilityContext |
| `AccessibilityStateManager.ets` | 幂等销毁，由生命周期单一 owner 调用 |
| `ArkUIViewController.kt` | 快照解析为 Compose State |
| `HostCapabilitySnapshot.kt` | Kotlin 侧防御式 JSON 解析 |
| `ShareManager.ohos.kt` | 分享可用性与分享调用读取同一能力 |

### Sample

| 文件 | 改动 |
| --- | --- |
| `InputMethodCrashService.ets` | 监听 inputStart/inputStop，显示/隐藏 Panel |
| `KeyboardSession.ets` | InputClient 会话和按键命令 |
| `InputMethodIndex.ets` | QWERTY Panel 与显式 IME HostAdapter |

提交：

```text
Core:
b202695cac2c fix(ohos): 闭环 Compose 宿主 Context 能力模型

Sample:
a224386db feat: 增加可输入的 Compose 输入法示例
```

Core 单一提交基于 `ce1636abe6d3`；未 push。

## 10. 剩余工作

1. **当前单一提交尚未构建、安装和真机回归。**
2. **Sample 的 `InputMethodIndex.ets` 仍引用已删除的 `ComposeHostKind`，使用新 HAR 构建前必须移除。**
3. **Sample Adapter 尚未实现动态订阅，示例中的 `inputSession` 仍会保持 pending。**
4. **UIExtension 专用 Adapter 尚未实现和真机验证。**
5. **Form、LiveForm 等 ArkUI 扩展尚未验证。**
6. **中文拼音输入和候选词还未实现；当前是基础英文键盘。**
7. **删除 API 返回 `handled=true`，但当前 Compose TextField 没有立即回显删除。**
   需要继续检查 Compose `InputClient.deleteBackward` 到 TextField 的更新链路。
8. **相机只完成能力门禁和 Context 生命周期重构，尚未做端到端权限/采集验证。**
9. **codelinter 未完成。**
   旧包装指向不存在的 DevEco 5.0.4；改用 DevEco 6.0 后，新 CLI 不再接受 lint 脚本传入的 `--format`。
10. **当前提交尚未单独运行 API baseline。**
11. **最终提交只完成静态检查；Fusion/Skia 均待重新构建验证。**

## 11. 最终结论

```text
修复前：按具体 Context 类型写补丁
现在：  宿主声明能力，服务消费能力

修复前：未知 Context 可能导致崩溃或静默缺失
现在：  未知 UI 宿主保守运行，能力明确降级

修复前：IME 只显示 Compose 示例
现在：  IME Panel 是可用 QWERTY 键盘
```

> **所有可承载 ArkUI 的 Context 使用同一个 CommonHost 协议；具体能力由 Adapter/Port 提供；
> 能力状态同时控制 ArkTS 服务和 Kotlin API；未知宿主安全降级，不按类型穷举。**
