# CCB 材料（7.1 简化版）

## 问题 1：Ktor 3.3.3 Curl 将心跳应答识别为请求【一般】（潘阳）

| DTS | 关联问题 | 上报人 |
|---|---|---|
| [DTS2026122211342](https://dts-szv.clouddragon.huawei.com/DTSPortal/workspace/dealwith/DTS2026122211342) | [Ktor #48](https://gitcode.com/CPF-KMP-CMP/ktor/issues/48)　WSS 心跳保活失败 | 潘阳 |

### 1 议题

提请 CCB 按“非问题”处理：心跳应答类型错误来自我方低版本 Ktor 3.3.3（上游 3.3.3 的鸿蒙化版本）的 Curl 引擎，鸿蒙适配未引入该缺陷；我方新版本 3.5.1（上游 3.5.1 的鸿蒙化版本）已随上游修复解决。低版本不修改上游源码。

### 2 问题背景与现象

**问题背景**：在 Ktor 示例中打开“Curl WSS 需求场景”，进入“心跳保活”用例，点击“执行 4”。客户端通过加密的 WebSocket 连接（WSS）发送心跳请求 Ping，预期连续三轮收到内容相同的应答 Pong，以此确认连接存活。

**现象**：首轮收到的内容为 ping-0，帧类型却是 Ping，与预期不符，用例测试失败。

![原版首轮收到 Ping，内容仍为 ping-0](CCB材料-7.1-Arrow和Ktor/media/ktor-p04-original.png)

*图 1　鸿蒙示例首轮收到的内容是 ping-0，帧类型却是 Ping。*

### 3 根因分析

- 客户端通过 WSS 发送心跳请求 Ping（内容 ping-0），预期连续三轮收到内容相同的 Pong 应答；
- 正常流程：发 Ping → 收 Pong，内容一致，说明连接存活；
- 但 Ktor 3.3.3 的 Curl 引擎把应答帧类型误标成 Ping（内容仍是 ping-0），即“内容是 Pong 该有的、类型却是 Ping”；
- 后果：客户端靠“收到 Pong”来判断连接是否存活，收到的是 Ping 就会误判为超时，可能触发不必要的重连。

根因位于 Curl 引擎的心跳应答处理（[上游代码](https://github.com/ktorio/ktor/blob/3.3.3/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L68-L70)：`incoming.trySend(Frame.Ping(data = buffer))`），上游与鸿蒙分支（即上游对应版本的鸿蒙化）代码一致；3.5.1 已改为按应答类型返回 `Frame.Pong`。

**核心代码对比（修复前 / 修复后）**

修复前（Ktor 3.3.3，[源码](https://github.com/ktorio/ktor/blob/3.3.3/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L68-L70)）：

```kotlin
68 (flags and CURLWS_PONG != 0) -> {
69     _incoming.trySend(Frame.Ping(data = buffer))   // ← 误用请求帧类型，应返回应答帧 Pong
70 }
```

修复后（Ktor 3.5.1，[源码](https://github.com/ktorio/ktor/blob/3.5.1/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L121-L125)）：

```kotlin
123 (flags and CURLWS_PONG != 0) -> Frame.Pong(data)  // 按应答类型返回
```

### 4 影响分析

依赖 Pong 判断连接是否存活的客户端，可能将正常应答误判为超时、触发不必要的重连。本次只确认了应答类型错误，不能据此判断连接断开。

### 5 竞品对比（结论）

- 2026-11-18：同一台鸿蒙模拟器上，Kotlin 2.2 + Ktor 3.3.3 首轮失败，Kotlin 2.4 + Ktor 3.5.1 三轮通过。
- 2026-12-09：鸿蒙（3.3.3-1.1.0-07）与 macOS 官方 3.3.3 在 ARM64 环境跑同一用例，均首轮失败；仅改正应答类型后两端均通过三轮；恢复原版后均再次失败。
- 结论：成败只取决于应答帧类型，与鸿蒙适配无关，上游 3.3.3（我方 3.3.3 对标的上游版本）即存在该缺陷。

### 6 解决方案与处理申请

注：我方版本为上游版本的鸿蒙化（OH）适配版本，版本号与上游一一对标。

| 项目 | 版本 |
|---|---|
| 上游缺陷版本 | 上游 3.3.3 |
| 上游修复版本 | 上游 3.5.1（已包含上游修复，记录见 [KTOR-8767](https://youtrack.jetbrains.com/issue/KTOR-8767) / [PR #5274](https://github.com/ktorio/ktor/pull/5274/files)） |
| 我方低版本（存在缺陷） | Ktor 3.3.3（上游 3.3.3 的鸿蒙化版本） |
| 我方新版本（已解决） | Ktor 3.5.1（上游 3.5.1 的鸿蒙化版本，最新版；鸿蒙环境实测：Kotlin 2.4 + Ktor 3.5.1 三轮通过） |

**处理结论**：该缺陷存在于我方低版本 Ktor 3.3.3（上游 3.3.3 的鸿蒙化版本），我方新版本 3.5.1（上游 3.5.1 的鸿蒙化版本）已随上游修复解决，鸿蒙环境实测通过。低版本不修改上游源码，**申请按“非问题”处理**。在 README_OH 的“遗留问题”中说明并附上游修复记录（[KTOR-8767](https://youtrack.jetbrains.com/issue/KTOR-8767) / [PR #5274](https://github.com/ktorio/ktor/pull/5274/files)），供开发者按需自行修改；如需在低版本修复，可参照上游修复实现将心跳应答按 Pong 帧返回。

---

## 问题 2：Arrow 2.2.0 十项校验漏报第 1 项错误【一般】（潘阳）

| DTS | 关联问题 | 上报人 |
|---|---|---|
| [DTS2026120359986](https://dts-szv.clouddragon.huawei.com/DTSPortal/workspace/dealwith/DTS2026120359986) | [Arrow #27](https://gitcode.com/CPF-KMP-CMP/arrow/issues/27)　错误累积验证失败 | 潘阳 |

### 1 议题

提请 CCB 按“非问题”处理：漏报来自我方低版本 Arrow 2.2.0（上游 2.2.0 的鸿蒙化版本）的跨平台代码，鸿蒙适配未引入该缺陷；我方新版本 2.2.3（上游 2.2.3 的鸿蒙化版本）已随上游修复解决。低版本不修改上游源码。

### 2 问题背景与现象

**问题背景**：在 Arrow 示例的多项校验模块 arrow-core-high-arity 中，打开“场景 Demo6”，点击“执行 6”。用例将第 1、10 个字段设为无效（0），其余 8 个字段均有效，预期一次返回全部校验错误。

**现象**：实际只返回第 10 项错误（field-10），第 1 项错误（field-1）被漏报。

![鸿蒙示例执行场景 6 后显示“验证失败”](CCB材料-7.1-Arrow和Ktor/media/image1.jpeg)

*图 4　鸿蒙示例执行场景 6 后显示“验证失败”。*

### 3 根因分析

- 场景 Demo6 将第 1、10 个字段设为无效，预期一次返回全部校验错误；
- 正常流程：十项校验逐项执行，错误汇总到同一份列表，一次返回全部错误；
- 但 Arrow 2.2.0 的 `zipOrAccumulate` 分两层嵌套调用：内层（第 9、10 项）先报错返回，外层还没来得及把已记录的第 1 项错误汇总进去，导致漏报第 1 项；
- 后果：业务能识别校验失败，但只提示第 10 项；用户修正第 10 项再次提交后，才会看到第 1 项的错误。

根因位于 `zipOrAccumulate`（[上游](https://github.com/arrow-kt/arrow/blob/2.2.0/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L52-L68)与[鸿蒙分支](https://gitcode.com/CPF-KMP-CMP/arrow/blob/main-2.2.0-OH/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L52-L68)（即上游对应版本的鸿蒙化）代码一致）；2.2.3 改用 `accumulate` + `accumulating` 把十项校验放进同一份错误列表，逐项执行、失败即记录并继续，一次返回全部错误。

**核心代码对比（修复前 / 修复后）**

修复前（Arrow 2.2.0，[源码](https://github.com/arrow-kt/arrow/blob/2.2.0/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L52-L68)）：

```kotlin
52 zipOrAccumulate(                  // 外层：第 1~8 项
53     { a1 = action1() },
     …                                // 第 1 项错误已记下，但还没汇入结果
61     {
62         zipOrAccumulate(            // 内层：第 9、10 项，独立错误清单
63             { a9 = action9() },
64             { a10 = action10() },
65         ) { _, _ -> }               // 内层第 10 项报错即中断返回
66     }
)
```

修复后（Arrow 2.2.3，[源码](https://github.com/arrow-kt/arrow/blob/2.2.3/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L40-L53)）：

```kotlin
40 return accumulate {                 // 十项全部放进同一份错误列表
41     val a1 by accumulating { action1() }
     …                                  // 谁出错记谁，失败不中断，继续执行
48     val a8 by accumulating { action8() }
49     val a9 by accumulating { action9() }
50     val a10 by accumulating { action10() }
     …
52 }                                    // 最后一次性返回全部错误（field-1、field-10）
```

### 4 影响分析

使用十项校验一次汇总错误时，业务仍能识别校验失败，但可能只提示部分错误，用户需修正后再次提交才能看到遗漏项。

### 5 竞品对比（结论）

- 2026-12-29 三端复测：Android、iOS 使用官方 Arrow 2.2.0，与鸿蒙一样漏报第 1 项；仅替换十项校验实现后，三端均返回第 1、10 两项错误；恢复原版后均再次漏报。
- [上游 issue #3873](https://github.com/arrow-kt/arrow/issues/3873) 有同样漏报记录；鸿蒙示例使用 2.2.3 后通过场景 6。
- 结论：与鸿蒙适配无关，上游 2.2.0（我方 2.2.0 对标的上游版本）即存在该缺陷。

### 6 解决方案与处理申请

注：我方版本为上游版本的鸿蒙化（OH）适配版本，版本号与上游一一对标。

| 项目 | 版本 |
|---|---|
| 上游缺陷版本 | 上游 2.2.0 |
| 上游修复版本 | 上游 2.2.3（已包含上游修复，记录见 [PR #3874](https://github.com/arrow-kt/arrow/pull/3874/files) / [issue #3873](https://github.com/arrow-kt/arrow/issues/3873)） |
| 我方低版本（存在缺陷） | Arrow 2.2.0（上游 2.2.0 的鸿蒙化版本） |
| 我方新版本（已解决） | Arrow 2.2.3（上游 2.2.3 的鸿蒙化版本，鸿蒙示例实测通过场景 6） |

**处理结论**：该缺陷存在于我方低版本 Arrow 2.2.0（上游 2.2.0 的鸿蒙化版本），我方新版本 2.2.3（上游 2.2.3 的鸿蒙化版本）已随上游修复解决，鸿蒙示例实测通过。低版本不修改上游源码，**申请按“非问题”处理**。在 README_OH 的“遗留问题”中说明并附上游修复记录（[PR #3874](https://github.com/arrow-kt/arrow/pull/3874/files) / [issue #3873](https://github.com/arrow-kt/arrow/issues/3873)），供开发者按需自行修改；如需在低版本修复，可参照上游修复实现让十项校验共用同一份错误列表。

---

## 问题 3：Kmp三方库haze组件2.4分支编译的包点击组件内任一按钮均闪退【基本功能】（潘江）

**【KMP三方框架】【统一渲染】【版本号：7.1】【归属子系统：KMP三方库】【基本功能】Kmp三方库haze组件2.4分支编译的包点击组件内任一按钮均闪退**

| 编号 | 问题 | 上报人 |
|---|---|---|
| SR139-SR140 | Kmp三方库haze组件2.4分支编译的包点击组件内任一按钮均闪退 | 潘江 |

### 1 议题

### 1.1 问题背景与现象描述

**问题背景**：在统一渲染（fusion-renderer）后端下，运行基于 haze 组件 2.4 分支产物构建的 haze-demo（develop-2.4）。应用安装、启动正常，首页可显示；haze 模糊渲染能力由统一渲染后端的 Canvas / Paint / ImageFilter 管线承载。

**现象**：点击组件内任一测试按钮或场景按钮后，应用立即闪退，全部页面功能不可用；同一 demo 切换为 skia 后端则可正常运行。编译、打包阶段无报错，问题发生在运行期首次构建/绘制 haze 效果时，为统一渲染后端必现。

触发范围包括 haze 场景/API Demo、haze-blur 场景/API Demo、haze-materials 场景 Demo 等所有依赖模糊渲染的入口；haze-liquidglass 模块若集成同样受影响。

### 1.2 根因分析

- haze-demo 所有按钮最终都会执行 `hazeEffect { blurEffect { ... } }` 或 `liquidGlassEffect`，首次绘制即进入模糊渲染链；
- 正常流程：模糊效果经 Skia 的 RuntimeShader / ImageFilter 滤镜链完成渲染；
- 但鸿蒙 fusion-renderer 缺少 RuntimeEffect / RuntimeShaderBuilder，且 `ImageFilter.makeShader / makeBlend / makeCompose / makeRuntimeShader`、`Shader.makeFractalNoise` 等均为空实现；
- 而 haze 2.4 默认按完整 Skia 能力实现、能力探测恒为真（`blurEnabled()` 与 `isRuntimeShaderRenderEffectSupported()` 均恒返回 true），不会自动降级到 Scrim；
- 后果：首次绘制即调用受限 API → 命中空实现 → 应用闪退，表现为点击任一按钮均闪退。

**结论**：闪退不是 demo 业务逻辑或按钮事件的问题，而是“平台能力缺失 + 库侧未做能力探测与降级”叠加导致，属统一渲染后端能力边界问题，并非 haze 组件在 Android / iOS 上的通用缺陷。

**核心代码对比（修复前 / 修复后）**

修复前（haze 2.4，触发链路，示意）：

```kotlin
// haze-demo 所有按钮最终都会进入以下渲染链
Modifier.hazeEffect {
    blurEffect { ... }        // 默认噪声混合（noiseFactor 默认 0.15）
}
// 或
Modifier.liquidGlassEffect(...)

// 首次绘制即调用受限 API：
// ImageFilter.makeBlend / makeShader / makeRuntimeShader、
// Shader.makeFractalNoise、RuntimeShaderBuilder 等
// （fusion-renderer 中均为空实现）→ 运行期闪退
```

修复后（7.1，API 收敛，示意）：

```kotlin
// 统一渲染下会触发受限能力的公开 API 收敛为 internal，
// 下游编译期即不可见、不可调用
internal fun Modifier.blurEffect(...)   // 示意
internal class LiquidGlassVisualEffect  // 示意

// 下游误用受限 API 时在编译期即报错，不再产生运行期闪退；
// haze 核心 hazeSource / hazeEffect 与 Scrim 等非受限路径仍可用
```

### 1.3 影响分析

- 影响范围：haze-demo 全部场景、全部 API 测试与材质预设演示在统一渲染下均不可用；haze-blur 默认模糊路径（含 progressive、mask、TintBrush、colorEffects 等）、haze-liquidglass 全模块、haze-materials 实际渲染均受影响，下游任何使用上述能力的 HAP 同样受影响。
- 严重程度：点击任意按钮即闪退，属阻断性基本功能问题，统一渲染场景下无法验收、无法使用。
- 不受影响：haze 核心的 hazeSource / hazeEffect 区域捕获与图层绘制管线本身可用；显式关闭模糊（blurEnabled=false）走 Scrim 回退理论上可用，但当前 2.4 版本无后端能力探测，默认不会自动走该路径。

### 1.4 竞品对比（结论）

- Android（Skia / AGSL）与 iOS / macOS（Skia / Impeller）均完整支持模糊、ImageFilter 与 RuntimeShader，未出现此类闪退。
- 鸿蒙 fusion-renderer 仅提供基础 Canvas / Paint / Filter 能力，缺少 RuntimeEffect / RuntimeShaderBuilder，相关 ImageFilter / Shader 接口为空实现。
- 结论：属统一渲染后端能力边界问题，并非 haze 组件在 Android / iOS 上的通用缺陷。

### 1.5 解决方案与处理申请

| 项目 | 情况 |
|---|---|
| 平台能力版本 | 鸿蒙 fusion-renderer 当前缺少 RuntimeEffect / RuntimeShaderBuilder，相关 API 为空实现 |
| 我方低版本（存在缺陷） | haze 2.4 分支产物（统一渲染后端下点击任一按钮必现闪退） |
| 我方新版本（已解决） | 7.1：受限 API 统一收敛为 `internal`，编译期即拦截，规避运行期闪退 |
| 完整修复 | 待平台补齐 RuntimeShader / ImageFilter 能力后恢复完整模糊与液态玻璃能力 |

**处理结论**：该问题存在于低版本 haze 2.4 分支产物，由统一渲染后端能力缺失 + 库侧无能力探测/降级叠加导致，非 haze 组件在 Android / iOS 上的通用缺陷。我方新版本 7.1 已采用 API 收敛解决（规避），先行阻断闪退（涉及 blurEffect、BlurVisualEffect、HazeProgressive、HazeColorEffect.TintBrush、liquidGlassEffect 等；haze 核心 hazeSource / hazeEffect 与 Scrim 等非受限路径仍可用）；后续平台支持受限 API 后再逐步恢复完整能力。请评审确认该处理方案。

**注意事项**：API 收敛会收缩 haze-blur 与 haze-liquidglass 的公开渲染面，依赖这些能力的 demo 与下游需同步改造；haze-utils 中标注 `@InternalHazeApi` 的跨模块函数及接口 draw 重写方法暂无法直接改 internal，需单独说明或后续模块重构解决。

**伙伴意见：**

（待评审填写）

