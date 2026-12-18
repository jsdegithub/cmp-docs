# Compose Host Context 模块化重构报告

> 日期：2026-12-09
> 分支：`fix/keyboard-crash`
> 基线：`0d8a79b1940`
> 历史结论：前序方案的前序 HAP 已完成 Fusion/Skia 真机验证；最新单一提交待重新回归
> 当前设备：`6WX0126131000878`
> 最新对齐：2026-12-10，单一提交 `b202695cac2c4c37dede3f6f9e51fafa4c4a08b1`

> 阅读方式：以文字说明为主，流程图用于辅助查看模块和文件之间的连接。

> 说明：第 4、5 节的 HAP 和日志是 2026-12-09 前序架构的真机证据。最新提交删除了 `hostKind`，
> 将能力状态接入真实 ArkTS 服务和 Kotlin API，并补充动态更新和测试；最新提交尚未重新构建。

## 1. 问题与根因

原逻辑把 Compose 宿主默认为普通 `UIAbility`，服务层再通过全局 `getContext()` 强转补齐依赖。

```mermaid
flowchart TD
    A["InputMethodExtensionContext"] --> B["缺少 abilityInfo / windowStage"]
    B --> C["ComposeMessengerServices.init"]
    C --> D["读取 bundleName / 强转 UIAbilityContext"]
    D --> E["TypeError 或静默功能缺失"]
    E --> F["Panel 进程退出 / 首帧中断"]
```

更普遍的问题不是输入法本身，而是：

```mermaid
flowchart TD
    A["一个 Context 对象"] --> B["默认它拥有全部宿主能力"]
    B --> C["密度、窗口、相机反复读取全局 Context"]
    B --> D["不同服务各自强转"]
    B --> E["能力缺失只写日志"]
    C --> F["类型崩溃、错误 Context、生命周期悬挂"]
    D --> F
    E --> G["业务无法判断能力不可用"]
```

## 2. 修改前

```mermaid
flowchart TD
    A["Compose 页面 aboutToAppear"] --> B["Host / Services 各自读取 Context"]
    B --> C["DensityManager<br/>7 处 getContext(this) 强转"]
    B --> D["CameraBridge / CameraProxy<br/>getContext() 强转 + 进程级单例"]
    B --> E["Share / Locale<br/>按 UIAbility 能力直接分支"]
    B --> F["Skia 再创建一个 AccessibilityStateManager"]
    B --> G["onDestroy 主要只清理 DensityManager"]
    C --> H["输入法：配置读取失败或错误回退"]
    D --> I["错误 Context / 单例悬挂"]
    F --> J["重复监听与重复清理"]
    G --> K["服务释放不对称"]
```

## 3. 修改后

```mermaid
flowchart TD
    A["Compose 页面 aboutToAppear"] --> B["ComposeHostEnvironment<br/>在宿主边界统一创建"]
    B --> C["Common Host<br/>Context + UIContext + bundleName + ApplicationContext"]
    B --> D["ConfigurationProvider"]
    B --> E["Capability Snapshot<br/>supported / degraded / pending / unsupported"]
    C --> F["ComposeMessengerServices"]
    D --> G["DensityManager<br/>不再读取全局 Context"]
    F --> H["Camera 使用注入的 common.Context"]
    F --> I["Locale / Permission 使用通用 Context"]
    F --> J["Share 仅在 UIAbility 能力存在时启用"]
    F --> K["唯一 AccessibilityStateManager"]
    E --> L["Kotlin 首帧前记录能力快照"]
    F --> M["onDestroy 统一释放：窗口、无障碍、分享、相机、密度"]
```

关键变化：

- 具体 Context 类型只允许出现在 `ComposeHostEnvironment` 边界。
- 服务层不再依赖 `abilityInfo`、`windowStage` 或 `UIAbilityContext`。
- 能力缺失从“日志跳过”变为可查询状态。
- 输入法输入会话明确为 `pending`，不再被错误归入普通页面生命周期。

### 3.1 HostAdapter 最终收口

为避免继续通过具体 Context 类型决定功能，公共 `Compose` 增加了可选 `hostAdapter`。IME 的真实调用方是 `InputMethodIndex.ets`：页面自己创建 `CmpInputMethodHostAdapter`，再通过 `Compose({ hostAdapter: this.hostAdapter })` 传入。这里没有框架自动发现，也没有全局注册。

参数进入 `Compose.ets` 后，只按 `backendId` 分发到 Fusion 或 Skia。两个后端继续把同一个 Adapter 传给 `ComposeComponentHost.onAppear()`，随后 `createComposeHostEnvironment()` 创建统一环境。Environment 一方面调用 `applyAdapterCapabilities()` 读取初始能力，另一方面调用 `subscribeCapabilityChanges()` 建立动态更新通道。

普通 UIAbility 不传 Adapter，因此不会经过 Adapter 覆盖，而是由 Environment 根据 `abilityInfo`、`windowStage`、`config` 等真实字段登记能力。下面的流程图用于辅助查看这两条路径：

```mermaid
flowchart TD
    A["InputMethodIndex.ets<br/>创建 HostAdapter<br/>为什么：IME 知道自己拥有 InputClient"] -->|"Compose({ hostAdapter })<br/>直接作为参数传入"| B["Compose.ets<br/>接收 hostAdapter<br/>为什么：统一公共入口"]
    B --> C{"hostAdapter 是否存在？"}
    C -->|"是：IME/UIExtension"| D["Fusion/Skia Compose<br/>原样透传 Adapter<br/>为什么：后端不改变宿主能力"]
    C -->|"否：普通 UIAbility"| E["ComposeHostEnvironment.ets<br/>根据真实字段探测能力<br/>为什么：保持旧调用方式"]
    D --> F["ComposeComponentHost.ets<br/>onAppear 汇合所有宿主参数"]
    E --> F
    F -->|"createComposeHostEnvironment()"| G["ComposeHostEnvironment.ets<br/>合并默认能力与 Adapter 声明"]
    D -->|"subscribeCapabilityChanges()"| H["保存动态通道<br/>为什么：inputSession 会随输入框绑定变化"]
    H --> G
    G --> I["Capability Snapshot<br/>ArkTS 服务与 Kotlin API<br/>只消费这一份能力结果"]
```

图中有两条路径：

1. **显式 Adapter 路径**：`InputMethodIndex.ets` 创建 `CmpInputMethodHostAdapter`，通过
   `Compose({ hostAdapter })` 传给公共入口。`Compose.ets` 只负责选后端和继续透传；
   `ComposeComponentHost.ets` 最终调用 `createComposeHostEnvironment()`。
2. **普通兼容路径**：普通 UIAbility 不传 Adapter，`ComposeHostEnvironment` 根据
   `abilityInfo`、`windowStage`、`config` 等真实字段登记能力。

Adapter 进入 Environment 后会发生两件事：

- `applyAdapterCapabilities()` 读取初始能力，例如 IME 的 `inputSession=pending`；
- `subscribeCapabilityChanges()` 保存动态更新通道，后续才能从 pending 变成 supported。

最终所有这些状态汇总到 Capability，ArkTS 服务和 Kotlin 公开 API 都只消费这一份结果，而不是
各自重新判断 Context 类型。

- `hostKind` 已从源码和公开导出中删除。
- `inputSession` 默认是 `unsupported`，只有 Adapter 显式声明才会变成 `pending/supported`。
- IME 示例通过 `CmpInputMethodHostAdapter` 声明 `inputSession=pending`。
- Core 已支持订阅后的动态更新；Sample 仍待在 `inputStart/inputStop` 时把 `supported/pending`
  推回 Adapter，否则示例自身会一直保持 pending。
- 未知 UI 宿主仍可启动基础 Compose，不会因为枚举不到类型而崩溃。

具体传递链：

| 顺序 | 文件 | 代码动作 |
| ---: | --- | --- |
| 1 | `InputMethodIndex.ets` | `new CmpInputMethodHostAdapter()` |
| 2 | `InputMethodIndex.ets` | `Compose({ hostAdapter: this.hostAdapter })` |
| 3 | `Compose.ets` | 接收 `public hostAdapter` |
| 4 | `Compose.ets` | 按 `backendId` 分发到 Fusion/Skia |
| 5 | `fusionRenderer/Compose.ets`、`skiarender/Compose.ets` | 保存并传给 `host.onAppear()` |
| 6 | `ComposeComponentHost.ets` | `createComposeHostEnvironment(..., hostAdapter)` |
| 7 | `ComposeHostEnvironment.ets` | 应用初始能力并订阅动态能力 |

## 4. 真机结果

| 场景 | Fusion | Skia |
| --- | --- | --- |
| HAP 构建、签名、安装、拉起 | 通过 | 通过 |
| 输入法服务冷切换 | 通过 | 通过 |
| `InputMethodCrashService.onCreate` | 通过 | 通过 |
| `SetUIContentInner` / Compose 页面加载 | 通过 | 通过 |
| `InputMethodIndex.aboutToAppear` | 通过 | 通过 |
| ComposeHost 能力快照 | 通过 | 通过 |
| EntryAbility 进程存活 | 通过 | 通过 |
| IME 进程存活 | 通过 | 通过 |
| 本轮新增 Faultlogger crash | 无 | 无 |
| 输入框聚焦后 Compose IME Panel 可见 | 通过 | 未单独截图；IME 启动/首帧通过 |

输入法宿主能力快照：

```text
configuration       supported
window              unsupported  window_stage_unavailable
share               unsupported  requires_uiability_context
launcher            supported
pasteboardPermission unsupported  pasteboard_permission_requires_ui_context
camera              unsupported  camera_requires_interactive_permission_context
accessibility       supported
applicationEnvironment supported
inputSession        pending → supported
```

普通 Ability 能力快照：

```text
window / share / launcher / pasteboardPermission / camera / accessibility = supported
inputSession = unsupported（不是输入法宿主）
```

现场截图：

![Compose IME 面板](../../artifacts/logs/context-host-refactor-20261209/fusion-panel.jpeg)

## 5. 构建与证据

最终构建门禁：

| 后端 | 构建 | 选项 | 结果 | 关键产物 |
| --- | --- | --- | --- | --- |
| Fusion | `ohos-build-workflow` | `E` | `stagesOk=true`, exit `0`, 11.6s | HAP + 归档 |
| Skia | `ohos-build-workflow` | `C` | `stagesOk=true`, exit `0`, 415.3s | HAP + 归档 |
| Skia HostAdapter 前序最终版 | `ohos-build-workflow` | `AA` | `stagesOk=true`, exit `0`, 153.5s | HAP + 归档 |

HAP：

```text
Fusion:
/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/hap-archives/20261209174851_Context宿主能力统一重构-Fusion-v2_release_E.hap
sha256: 11dc7bd1f854210dcd8aed2e381ea952a1a6a1957f3f9281e4b5c225b3b1fd33

Skia:
/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/hap-archives/20261209183842_Context宿主能力统一重构-Skia_release_C.hap
sha256: 5e8ee3fbb7ae059c6d7d70bbc535dee5696f4395971394feb7260e86d141778d
```

日志：

- [Fusion 能力快照与 IME 启动](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/fusion-hilog.txt)
- [Fusion 输入框聚焦与 Panel 日志](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/fusion-panel-hilog.txt)
- [Skia 能力快照与 IME 启动](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/skia-hilog.txt)
- [Fusion Faultlogger](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/fusion-panel-faultlogger.txt)
- [Skia Faultlogger](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/skia-faultlogger.txt)

## 6. 文件归类

| 模块 | 文件 | 改动 |
| --- | --- | --- |
| Host 能力模型 | `ComposeHostEnvironment.ets` | 统一环境、默认能力、Adapter 校验、动态更新和快照重发 |
| HostAdapter | `ComposeHostEnvironment.ets`、`Compose.ets`、Fusion/Skia Compose | 可选 Adapter 注入；能力是唯一功能依据 |
| Host 测试 | `ComposeHostEnvironment.test.ets`、`List.test.ets` | 覆盖 IME/UIExtension/UIAbility、动态更新、错误名称、退订和完整快照 |
| Host 装配 | `ComposeComponentHost.ets` | 单次配置写入；按能力注册环境回调；销毁 Environment |
| 服务工厂 | `ComposeMessengerServices.ets` | 按能力创建 Window/Accessibility；分享、相机读取最新状态 |
| 密度配置 | `DensityManager.ets` | 删除 7 处全局 Context 强转，注入 ConfigurationProvider |
| 相机门禁 | `CameraBridge.ets`、`CameraProxy.ets`、`CameraManager.kt`、`CameraController.ohos.kt` | ArkTS/Kotlin 双重检查能力，能力降级时释放代理 |
| 启动/分享/权限 | `LocaleProvider.ets`、`SystemShareProxy.ets`、`ShareManager.ohos.kt` | 权限、启动和分享全部读取命名能力 |
| 无障碍生命周期 | `AccessibilityStateManager.ets`、`skiaRender/Compose.ets` | 生命周期单一 owner，删除重复销毁和 Skia 重复实例 |
| Kotlin 能力状态 | `ArkUIViewController.kt`、`HostCapabilitySnapshot.kt` | 防御式解析并保存为 Compose State |

本地提交：

```text
b202695cac2c fix(ohos): 闭环 Compose 宿主 Context 能力模型
a224386db feat: 增加可输入的 Compose 输入法示例
```

Core 单一提交基于 `ce1636abe6d3`；未 push。

## 7. 边界与后续

1. `inputSession` 在 IME 示例中由 Adapter 初始声明为 `pending`，`InputClient` 绑定后更新为 `supported`。当前英文键盘的字母输入验证来自前序 HAP。
2. 输入法 `camera` 和 `pasteboardPermission` 默认是 `unsupported`；普通 Ability/UIExtension 才按平台规则开放。
3. `share` 在 IME 中明确 `unsupported`，没有静默伪装为普通失败。
4. 最新提交尚未重新构建；前序 HAP 不能证明服务闭环和 Kotlin 门禁已在设备运行。
5. codelinter 仍受本机工具版本不兼容影响；全仓 lint 还存在既有大文件问题。
6. 工作区仍保留用户已有的 `oh-package-lock.json5`、`CMakeLists.txt` 和 `.editorconfig` 变更。

HostAdapter 前序版本 HAP：

```text
/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/hap-archives/20261209221620_HostAdapter能力声明-Skia_release_AA.hap
sha256: 188d255bc471472291b1706bc493bc4c3e175591c5edbc61cdc3a23ac70cc3ca
```

## 8. 结论

```text
以前：各服务找 Context
现在：一个 Host 提供能力，所有服务消费能力

以前：遇到不支持就跳过
现在：unsupported / pending / degraded 可查询

以前：创建和释放分散
现在：ComposeComponentHost 统一生命周期
```

输入法崩溃已从“字段级绕过”升级为模块级 Host Context 闭环；普通 Ability 保持原调用方式，输入法只在该边界完成识别和能力裁剪。
