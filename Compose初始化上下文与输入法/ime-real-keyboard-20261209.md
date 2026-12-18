# Compose IME 真实键盘改造报告

> 日期：2026-12-09
> 设备：`6WX0126131000878`
> Bundle：`com.tencent.compose`
> 结论：输入法 Panel 已从示例页改为可输入字符的 QWERTY 键盘
> 最新 Core：`b202695cac2c4c37dede3f6f9e51fafa4c4a08b1`（能力闭环；待重新构建）
> 提交压缩与完整逐文件说明：[Context Fix Change Report](./compose-host-context-fix-change-report-20261210.md)

> 阅读方式：本文用文字说明输入链路，流程图只用于辅助定位对应文件。

## 1. 问题

原 Panel 只加载 Compose 示例首页，没有接收输入连接，也没有把按键发送给宿主输入框。

用户聚焦输入框后，系统确实触发了 IME，但 Panel 显示的只是普通 Compose 示例，页面里没有 `InputClient`，所以点击这些示例内容不会产生文字。下面的流程图只用于辅助展示“系统已经启动输入法，但 UI 没有连接输入目标”这一情况。

```mermaid
flowchart TD
    A["输入框获得焦点"] --> B["IME inputStart"]
    B --> C["创建 Compose 示例 Panel"]
    C --> D["显示 dialog / switch / image 示例"]
    D --> E["没有 InputClient 按键通路"]
    E --> F["用户点击不到可用按键"]
```

修改前：

![修改前面板](../../artifacts/logs/context-host-refactor-20261209/fusion-panel.jpeg)

## 2. 根因

不是 Compose 渲染失败，而是 **Panel UI 与 IME 输入会话没有连接**。

`InputMethodExtensionAbility` 创建了 Panel，却没有持续监听 `inputStart/inputStop`，也没有保存系统传入的 `InputClient`。因此 QWERTY 按键即使存在，也没有 `insertText`、`deleteBackward` 或 `sendKeyFunction` 的目标。下面流程图辅助展示缺失的连接。

```mermaid
flowchart TD
    A["InputMethodExtensionAbility"] --> B["创建和显示 Panel"]
    A -. "缺失" .-> C["监听 inputStart / inputStop"]
    C -. "缺失" .-> D["持有 InputClient"]
    D -. "缺失" .-> E["insertText / deleteBackward / sendKeyFunction"]
    B --> F["只能展示内容，不能输入"]
```

## 3. 修改后

修改后，`InputMethodCrashService.onInputStart` 保存 `KeyboardController` 和 `InputClient`，再显示 Panel。用户点击字母、空格、删除、回车时，ArkUI 按键调用 `KeyboardSession`，由 `KeyboardSession` 通过 `InputClient` 修改宿主输入框；`inputStop/onDestroy` 时解除会话，避免继续写入旧编辑器。下面的流程图用于辅助定位这段顺序。

```mermaid
flowchart TD
    A["输入框获得焦点"] --> B["inputStart"]
    B --> C["KeyboardSession.attach<br/>保存 KeyboardController + InputClient"]
    C --> D["显示 CMP QWERTY Panel"]
    D --> E["字母 / 数字 / 空格按键"]
    D --> F["删除 / Shift / 回车 / 收起按键"]
    E --> G["InputClient.insertText"]
    F --> H["deleteBackward / sendKeyFunction / hide"]
    G --> I["宿主输入框内容更新"]
    H --> I
    J["inputStop / onDestroy"] --> K["KeyboardSession.detach<br/>隐藏并释放会话"]
```

现有 Compose Host 仍以极低透明度挂在键盘下方，用于继续覆盖输入法 Context 初始化回归路径；用户看到和操作的是 ArkUI 原生键盘。

宿主能力声明也已从具体类型判断中拆出：

输入法页面 `InputMethodIndex.ets` 创建 `CmpInputMethodHostAdapter`，并通过 `Compose({ hostAdapter: this.hostAdapter })` 把它传给公共入口。`Compose.ets` 接收后只负责选择 Fusion 或 Skia，两个后端继续把同一个对象传给 `ComposeComponentHost`，最后由 `ComposeHostEnvironment` 应用初始能力和建立动态订阅。页面的初始状态是 `inputSession=pending`；只有 `inputStart` 拿到 `InputClient` 后，Adapter 才应该推送 `supported`。下面流程图用于辅助确认这些文件之间的传递关系。

```mermaid
flowchart TD
    A["InputMethodIndex.ets<br/>创建 CmpInputMethodHostAdapter<br/>原因：输入法页面拥有 InputClient 生命周期"] -->|"Compose({ hostAdapter })"| B["Compose.ets<br/>接收公开 hostAdapter<br/>原因：提供统一宿主接入点"]
    B -->|"backendId 分流"| C["Fusion/Skia Compose<br/>只透传同一对象<br/>原因：渲染后端不改变输入能力"]
    C -->|"host.onAppear()"| D["ComposeComponentHost.ets<br/>创建 ComposeHostEnvironment"]
    D --> E["初始能力：inputSession=pending<br/>含义：Panel 已存在，但尚未绑定输入目标"]
    F["InputMethodCrashService inputStart<br/>系统交来 KeyboardController + InputClient"] -->|"attach()"| G["KeyboardSession.ets<br/>保存 InputClient"]
    G -. "Sample 待接入：Adapter 应推送 supported" .-> H["动态订阅更新 inputSession"]
    H -.-> E
    E --> I["Environment 重新发布完整 Snapshot"]
    I --> J["Kotlin Compose State 更新<br/>ArkTS/Kotlin 读取最新输入能力"]
```

这条链路分成“页面创建、Core 透传、Environment 应用”三段：

1. `InputMethodIndex.ets` 创建 `CmpInputMethodHostAdapter`，表示“我是输入法宿主”。
2. 调用 `Compose({ hostAdapter: this.hostAdapter })`，Adapter 作为普通参数进入公共入口。
3. Fusion/Skia 只负责继续传递，随后由 `ComposeComponentHost` 创建 Environment。
4. Environment 读取 Adapter 的初始值，因此页面启动后先是 `inputSession=pending`。
5. `inputStart` 拿到 `InputClient` 后才具备真实输入目标，此时 Adapter 应推送 supported。
6. Environment 重新发布快照，Kotlin 的 Compose State 和 ArkTS 服务读取最新结果。
7. 当前 Sample 只完成第 1～4 步；第 5～6 步的动态回调仍待接入。

`HostAdapter` 的传递不是自动注册，而是 IME 页面在创建 `Compose` 时作为普通参数传入：

| 顺序 | 文件 | 对应代码 |
| ---: | --- | --- |
| 1 | `InputMethodIndex.ets` | `new CmpInputMethodHostAdapter()` |
| 2 | `InputMethodIndex.ets` | `Compose({ hostAdapter: this.hostAdapter })` |
| 3 | Core `Compose.ets` | 接收 `public hostAdapter` 并按后端分发 |
| 4 | Core Fusion/Skia Compose | 透传给 `ComposeComponentHost.onAppear()` |
| 5 | Core `ComposeHostEnvironment.ets` | 应用初始能力并建立动态订阅 |

当前 Sample 只提供初始 `pending`，Core 的动态订阅已实现；Sample 还需要在
`InputMethodCrashService` 的 `inputStart/inputStop` 与 `KeyboardSession.attach/detach` 之间
把 `supported/pending` 推送给 Adapter。

修改后：

![修改后键盘](../../artifacts/logs/context-host-refactor-20261209/real-keyboard-final.jpeg)

## 4. 改动文件

| 模块 | 文件 | 改动 |
| --- | --- | --- |
| 输入会话 | `KeyboardSession.ets` | 新增 InputClient 会话、插入文本、删除、回车和隐藏 |
| IME 服务 | `InputMethodCrashService.ets` | 监听 `inputStart/inputStop`，显示/隐藏 Panel，Panel 高度改为 840 |
| Panel UI | `InputMethodIndex.ets` | 新增数字行、QWERTY 三行和功能键行；保留 Compose 宿主 |
| HostAdapter | `ComposeHostEnvironment.ets`、Core Compose 入口、Skia/Fusion 分发 | 可选 Adapter 注入；Core 支持动态更新，Sample 仍需补充回调 |

代码：

- [KeyboardSession.ets](/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/entry/src/main/ets/inputmethod/KeyboardSession.ets)
- [InputMethodCrashService.ets](/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/entry/src/main/ets/inputmethod/InputMethodCrashService.ets)
- [InputMethodIndex.ets](/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/entry/src/main/ets/inputmethod/pages/InputMethodIndex.ets)

本地提交：

```text
Core:
b202695cac2c fix(ohos): 闭环 Compose 宿主 Context 能力模型

Sample:
a224386db feat: 增加可输入的 Compose 输入法示例
```

Core 单一提交基于 `ce1636abe6d3`；未 push。

## 5. 真机验证

> 以下结果对应键盘改造和 HostAdapter 的前序 HAP。当前 Core 单一提交只收口能力与真实服务，
> 键盘源码未变，但尚未用最新 Core 重新构建和真机回归。

| 验证项 | 结果 |
| --- | --- |
| Skia Core/Sample/HAP 构建、安装 | 通过 |
| `inputStart` 回调 | 通过 |
| 键盘 Panel 显示 | 通过 |
| 数字键 | 通过 |
| 字母键输入 | 通过，搜索框实际出现 `aaa` |
| 删除键 | `deleteBackward handled=true` |
| 本轮新增 crash | 无 |
| EntryAbility 进程 | 存活 |
| IME 进程 | 存活 |

HAP：

```text
/Users/jinshuo/Desktop/Workspace/CPF_CMP/kmp-cmp-test-demo/harmonyApp/hap-archives/20261209221620_HostAdapter能力声明-Skia_release_AA.hap
sha256: 188d255bc471472291b1706bc493bc4c3e175591c5edbc61cdc3a23ac70cc3ca
```

日志：

- [真实键盘 hilog](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/real-keyboard-hilog.txt)
- [Faultlogger](/Users/jinshuo/Desktop/Workspace/CPF_CMP/artifacts/logs/context-host-refactor-20261209/real-keyboard-faultlogger.txt)

## 6. 边界

1. 当前只提供英文、数字、基础符号、空格、Shift、删除、回车和收起，不包含中文拼音候选。
2. `deleteBackward` 返回 `handled=true`，但当前 Compose TextField 截图里没有立即回显删除；这属于编辑器删除回显链路，后续应重点验证普通 ArkUI/Browser 输入框。
3. `InputMethodIndex.ets` 仍导入 `ComposeHostKind` 并声明 `hostKind`，与当前 Core 公共接口不一致；
   Sample 使用新 HAR 构建前必须删除。
4. Sample Adapter 尚未把 `inputStart/inputStop` 状态推回 Core，`inputSession` 会保持 pending。
5. 前序构建通过；codelinter 未完成：旧包装指向不存在的 DevEco 5.0.4，DevEco 6.0 新 CLI 又与当前 lint 脚本参数不兼容。
6. 当前最新 Core 提交尚未重新构建；前序 HAP 不能替代最终回归。
7. 本轮同时修改 Core HostAdapter API 与 Sample IME；既有用户改动未提交。
