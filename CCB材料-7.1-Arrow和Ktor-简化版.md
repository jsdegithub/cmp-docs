# 问题 1：Ktor 3.3.3 Curl 将心跳应答识别为请求【一般】（潘阳）

| DTS | 关联问题 | 上报人 |
|---|---|---|
| [DTS2026122211342](https://dts-szv.clouddragon.huawei.com/DTSPortal/workspace/dealwith/DTS2026122211342) | [Ktor #48](https://gitcode.com/CPF-KMP-CMP/ktor/issues/48)　WSS 心跳保活失败 | 潘阳 |

## 1 议题

提请 CCB 按“非问题”处理：心跳应答类型错误来自我方低版本 Ktor 3.3.3（上游 3.3.3 的鸿蒙化版本）的 Curl 引擎，鸿蒙适配未引入该缺陷；我方新版本 3.5.1（上游 3.5.1 的鸿蒙化版本）已随上游修复解决。低版本不修改上游源码。

## 2 问题背景与现象

**问题背景**：在 Ktor 示例中打开“Curl WSS 需求场景”，进入“心跳保活”用例，点击“执行 4”。客户端通过加密的 WebSocket 连接（WSS）发送心跳请求 Ping，预期连续三轮收到内容相同的应答 Pong，以此确认连接存活。

**现象**：首轮收到的内容为 ping-0，帧类型却是 Ping，与预期不符，用例测试失败。

![原版首轮收到 Ping，内容仍为 ping-0](CCB材料-7.1-Arrow和Ktor/media/ktor-p04-original.png)

*图 1　鸿蒙示例首轮收到的内容是 ping-0，帧类型却是 Ping。*

## 3 根因分析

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

## 4 影响分析

依赖 Pong 判断连接是否存活的客户端，可能将正常应答误判为超时、触发不必要的重连。本次只确认了应答类型错误，不能据此判断连接断开。

## 5 竞品对比（结论）

- 2026-11-18：同一台鸿蒙模拟器上，Kotlin 2.2 + Ktor 3.3.3 首轮失败，Kotlin 2.4 + Ktor 3.5.1 三轮通过。
- 2026-12-09：鸿蒙（3.3.3-1.1.0-07）与 macOS 官方 3.3.3 在 ARM64 环境跑同一用例，均首轮失败；仅改正应答类型后两端均通过三轮；恢复原版后均再次失败。
- 结论：成败只取决于应答帧类型，与鸿蒙适配无关，上游 3.3.3（我方 3.3.3 对标的上游版本）即存在该缺陷。

## 6 解决方案与处理申请

注：我方版本为上游版本的鸿蒙化（OH）适配版本，版本号与上游一一对标。

| 项目 | 版本 |
|---|---|
| 上游缺陷版本 | 上游 3.3.3 |
| 上游修复版本 | 上游 3.5.1（已包含上游修复，记录见 [KTOR-8767](https://youtrack.jetbrains.com/issue/KTOR-8767) / [PR #5274](https://github.com/ktorio/ktor/pull/5274/files)） |
| 我方低版本（存在缺陷） | Ktor 3.3.3（上游 3.3.3 的鸿蒙化版本） |
| 我方新版本（已解决） | Ktor 3.5.1（上游 3.5.1 的鸿蒙化版本，最新版；鸿蒙环境实测：Kotlin 2.4 + Ktor 3.5.1 三轮通过） |

**处理结论**：该缺陷存在于我方低版本 Ktor 3.3.3（上游 3.3.3 的鸿蒙化版本），我方新版本 3.5.1（上游 3.5.1 的鸿蒙化版本）已随上游修复解决，鸿蒙环境实测通过。低版本不修改上游源码，**申请按“非问题”处理**。在 README_OH 的“遗留问题”中说明并附上游修复记录（[KTOR-8767](https://youtrack.jetbrains.com/issue/KTOR-8767) / [PR #5274](https://github.com/ktorio/ktor/pull/5274/files)），供开发者按需自行修改；如需在低版本修复，可参照上游修复实现将心跳应答按 Pong 帧返回。

---

# 问题 2：Arrow 2.2.0 十项校验漏报第 1 项错误【一般】（潘阳）

| DTS | 关联问题 | 上报人 |
|---|---|---|
| [DTS2026120359986](https://dts-szv.clouddragon.huawei.com/DTSPortal/workspace/dealwith/DTS2026120359986) | [Arrow #27](https://gitcode.com/CPF-KMP-CMP/arrow/issues/27)　错误累积验证失败 | 潘阳 |

## 1 议题

提请 CCB 按“非问题”处理：漏报来自我方低版本 Arrow 2.2.0（上游 2.2.0 的鸿蒙化版本）的跨平台代码，鸿蒙适配未引入该缺陷；我方新版本 2.2.3（上游 2.2.3 的鸿蒙化版本）已随上游修复解决。低版本不修改上游源码。

## 2 问题背景与现象

**问题背景**：在 Arrow 示例的多项校验模块 arrow-core-high-arity 中，打开“场景 Demo6”，点击“执行 6”。用例将第 1、10 个字段设为无效（0），其余 8 个字段均有效，预期一次返回全部校验错误。

**现象**：实际只返回第 10 项错误（field-10），第 1 项错误（field-1）被漏报。

![鸿蒙示例执行场景 6 后显示“验证失败”](CCB材料-7.1-Arrow和Ktor/media/image1.jpeg)

*图 4　鸿蒙示例执行场景 6 后显示“验证失败”。*

## 3 根因分析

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

## 4 影响分析

使用十项校验一次汇总错误时，业务仍能识别校验失败，但可能只提示部分错误，用户需修正后再次提交才能看到遗漏项。

## 5 竞品对比（结论）

- 2026-12-29 三端复测：Android、iOS 使用官方 Arrow 2.2.0，与鸿蒙一样漏报第 1 项；仅替换十项校验实现后，三端均返回第 1、10 两项错误；恢复原版后均再次漏报。
- [上游 issue #3873](https://github.com/arrow-kt/arrow/issues/3873) 有同样漏报记录；鸿蒙示例使用 2.2.3 后通过场景 6。
- 结论：与鸿蒙适配无关，上游 2.2.0（我方 2.2.0 对标的上游版本）即存在该缺陷。

## 6 解决方案与处理申请

注：我方版本为上游版本的鸿蒙化（OH）适配版本，版本号与上游一一对标。

| 项目 | 版本 |
|---|---|
| 上游缺陷版本 | 上游 2.2.0 |
| 上游修复版本 | 上游 2.2.3（已包含上游修复，记录见 [PR #3874](https://github.com/arrow-kt/arrow/pull/3874/files) / [issue #3873](https://github.com/arrow-kt/arrow/issues/3873)） |
| 我方低版本（存在缺陷） | Arrow 2.2.0（上游 2.2.0 的鸿蒙化版本） |
| 我方新版本（已解决） | Arrow 2.2.3（上游 2.2.3 的鸿蒙化版本，鸿蒙示例实测通过场景 6） |

**处理结论**：该缺陷存在于我方低版本 Arrow 2.2.0（上游 2.2.0 的鸿蒙化版本），我方新版本 2.2.3（上游 2.2.3 的鸿蒙化版本）已随上游修复解决，鸿蒙示例实测通过。低版本不修改上游源码，**申请按“非问题”处理**。在 README_OH 的“遗留问题”中说明并附上游修复记录（[PR #3874](https://github.com/arrow-kt/arrow/pull/3874/files) / [issue #3873](https://github.com/arrow-kt/arrow/issues/3873)），供开发者按需自行修改；如需在低版本修复，可参照上游修复实现让十项校验共用同一份错误列表。
