# 问题 1：Ktor 3.3.3 Curl 将心跳应答识别为请求【一般】（潘阳）

|  |  |  |
|:---|:---|:--:|
| [<u>DTS2026122211342</u>](https://dts-szv.clouddragon.huawei.com/DTSPortal/workspace/dealwith/DTS2026122211342) | [<u>Ktor \#48</u>](https://gitcode.com/CPF-KMP-CMP/ktor/issues/48)　WSS 心跳保活失败 | 潘阳 |

## 1 议题

提请 CCB 按“非问题”处理。心跳应答类型错误来自 Ktor 3.3.3 的 Curl
引擎，鸿蒙适配未引入该缺陷。已与 SE 确认，本版本不修改上游源码。

### 1.1 问题现象描述

在 Ktor 示例中打开“Curl WSS 需求场景”，找到“心跳保活”，点击“执行
4”。客户端通过加密的 WebSocket 连接（WSS）发送心跳请求
Ping，预期连续三轮收到内容相同的应答 Pong。首轮收到的内容为
ping-0，类型却是 Ping，测试失败。

<img src="CCB材料-7.1-Arrow和Ktor/media/ktor-p04-original.png"
style="width:2.69444in;height:3.48594in"
alt="原版首轮收到 Ping，内容仍为 ping-0。" />

图 1　鸿蒙示例首轮收到的内容是 ping-0，帧类型却是 Ping。

### 1.2 影响分析

使用 Curl 引擎且依赖 Pong
判断连接是否存活的客户端，可能将正常应答判为超时，触发不必要的重连。本次测试只确认了应答类型错误，无法据此判断连接是否断开。

### 1.3 竞品对比（跨平台与版本对照）

2026 年 11 月 18 日在同一台 HarmonyOS 6.1.1 模拟器上，Kotlin 2.2 搭配
Ktor 3.3.3 首轮失败，Kotlin 2.4 搭配 Ktor 3.5.1
三轮通过。由于库和编译器同时变化，12
月又单独验证了应答类型对结果的影响。

12 月 9 日，两端均在 ARM64 环境测试。鸿蒙使用 3.3.3-1.1.0-07，macOS
使用官方
3.3.3。两端执行同一用例，均在首轮失败。只改正应答类型后，两端均通过三轮心跳。恢复原版后，两端再次在首轮失败。

**两端复测记录（2026 年 12 月 9 日）　**测试
4，心跳内容和判定条件保持不变。

鸿蒙在 Demo 中点击“执行 4”，macOS
在命令行运行同一用例。下方日志摘自对应测试。仅在第二组改正心跳应答类型，未改动正式发布的库。

**原版　　两端首轮均收到 Ping，预期为 Pong。**

<table style="width:99%;">
<colgroup>
<col style="width: 99%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p><strong>鸿蒙 · HiLog</strong> 17:15:22.474 … KMP_PORT_TEST CASE
id=P04 status=FAIL<br />
… 第1轮：应收到 Frame.Pong，实际 PING，payload=ping-0</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p><strong>macOS · 终端</strong> P04_SAME_DEMO_RESULT|FAIL<br />
… Round 1: expected Frame.Pong, received PING, payload=ping-0</p>
</blockquote></td>
</tr>
</tbody>
</table>

**仅改正应答类型　　两端均连续三轮收到 Pong，内容与请求一致。**

<table style="width:99%;">
<colgroup>
<col style="width: 99%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p><strong>鸿蒙 · HiLog</strong> 17:15:47.242 … KMP_PORT_TEST CASE
id=P04 status=PASS<br />
… 步骤1：第1轮 Ping 与 Pong 负载一致 … 步骤3：第3轮 Ping 与 Pong
负载一致</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p><strong>macOS · 终端</strong> … P04.pong.2|PASS|Ping and Pong
payloads match in round 3<br />
P04_SAME_DEMO_RESULT|PASS</p>
</blockquote></td>
</tr>
</tbody>
</table>

**恢复原版　　两端首轮再次收到 Ping，测试失败。**

<table style="width:99%;">
<colgroup>
<col style="width: 99%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: left;"><blockquote>
<p><strong>鸿蒙 · HiLog</strong> 17:16:11.670 … KMP_PORT_TEST CASE
id=P04 status=FAIL<br />
… 第1轮：应收到 Frame.Pong，实际 PING，payload=ping-0</p>
</blockquote></td>
</tr>
<tr>
<td style="text-align: left;"><blockquote>
<p><strong>macOS · 终端</strong> P04_SAME_DEMO_RESULT|FAIL<br />
… Round 1: expected Frame.Pong, received PING, payload=ping-0</p>
</blockquote></td>
</tr>
</tbody>
</table>

### 1.4 根因分析

底层网络库用标志 CURLWS_PONG 表示收到心跳应答。[<u>上游
3.3.3</u>](https://github.com/ktorio/ktor/blob/3.3.3/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L68-L70)
和[<u>鸿蒙分支</u>](https://gitcode.com/CPF-KMP-CMP/ktor/blob/main-3.3.3-OH/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L51-L53)都把应答构造成请求对象
Frame.Ping。内容仍是 ping-0，类型检查却失败。3.5.1
在相同条件下返回应答对象 Frame.Pong。

<table style="width:99%;">
<colgroup>
<col style="width: 99%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: left;"><p><a
href="https://github.com/ktorio/ktor/blob/3.3.3/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L68-L70"><strong><u>Ktor
3.3.3　将应答交给客户端时误用请求类型</u></strong></a></p>
<p>68 (flags and CURLWS_PONG != 0) -&gt; {</p>
<p>69 _incoming.trySend(<strong>Frame.Ping</strong>(data = buffer))</p>
<p>70 }</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><a
href="https://github.com/ktorio/ktor/blob/3.5.1/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L121-L125"><strong><u>Ktor
3.5.1　按应答类型返回</u></strong></a></p>
<p>123 (flags and CURLWS_PONG != 0) -&gt;
<strong>Frame.Pong</strong>(data)</p></td>
</tr>
</tbody>
</table>

[<u>libcurl
官方文档</u>](https://curl.se/libcurl/c/curl_ws_meta.html#CURLWSPONG)将该标志定义为应答，原文为“This
is a pong message.”

中文翻译　“这是一条 Pong 消息。”

### 1.5 解决方案

#### 1.5.1 推荐方案说明

在 README_OH 的“遗留问题”中说明上游 3.3.3 的 Curl
引擎存在应答类型错误。调用 session.incoming.receive()
接收心跳应答时，返回的是请求帧。[<u>上游问题
KTOR-8767</u>](https://youtrack.jetbrains.com/issue/KTOR-8767) 自
[<u>3.4.0</u>](https://github.com/ktorio/ktor/blob/3.4.0/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L64-L72)
起已修复，3.5.1 也包含该修复。附上将 Frame.Ping 改为 Frame.Pong 的
[<u>3.4.0 第 68
行修复代码</u>](https://github.com/ktorio/ktor/blob/3.4.0/ktor-client/ktor-client-curl/desktop/src/io/ktor/client/engine/curl/internal/CurlWebSocketResponseBody.kt#L68)和
[<u>PR \#5274
完整差异</u>](https://github.com/ktorio/ktor/pull/5274/files#diff-65e4568f88787bf033afc13a6e2260ca63a0bcea9f4287747a6803d7897a4d36R68)，供开发者按需自行修改。

#### 1.5.2 备选方案（1）

评估将 Ktor 升级至 3.5.1。采用该方案需同步升级鸿蒙版 Kotlin 框架。

#### 1.5.3 备选方案（2）

由鸿蒙适配团队参照上游 3.4.0 的实现，修改 Ktor 3.3.3 的 Curl
引擎，将心跳应答按 Pong 帧返回。

# 问题 2：Arrow 2.2.0 十项校验漏报第 1 项错误【一般】（潘阳）

|  |  |  |
|:---|:---|:--:|
| [<u>DTS2026120359986</u>](https://dts-szv.clouddragon.huawei.com/DTSPortal/workspace/dealwith/DTS2026120359986) | [<u>Arrow \#27</u>](https://gitcode.com/CPF-KMP-CMP/arrow/issues/27)　错误累积验证失败 | 潘阳 |

## 1 议题

提请 CCB 按“非问题”处理。漏报来自 Arrow 2.2.0
的跨平台代码，鸿蒙适配未引入该缺陷。已与 SE 确认，本版本不修改上游源码。

### 1.1 问题现象描述

在 Arrow 示例的多项校验模块 arrow-core-high-arity 中，打开“场景
Demo6”，点击“执行6”。用例把第 1 和第 10 个字段设为
0，其余字段均有效。预期同时返回两项错误，实际只返回第 10 项。

<img src="CCB材料-7.1-Arrow和Ktor/media/image1.jpeg"
style="width:2.98611in;height:2.84162in"
alt="鸿蒙示例执行场景 6 后显示验证失败" />

图 4　鸿蒙示例执行场景 6 后显示“验证失败”。

根据 [<u>Arrow
官方校验文档</u>](https://arrow-kt.io/learn/typed-errors/validation/)，本例应同时报告两项错误。

原文　“… the different validations we want to run aggregating their
output.”

中文翻译　“……执行各项校验，并汇总它们的结果。”

### 1.2 影响分析

使用十项校验一次汇总错误时，业务仍能识别校验失败，但可能只提示部分错误。例如用户修正第
10 项并再次提交后，才会看到第 1 项的错误。

### 1.3 竞品对比（跨平台与版本对照）

2026 年 11 月，Android 和 iOS 使用官方 Arrow 2.2.0，均与鸿蒙一样漏报。12
月 29 日在三端模拟器上复测，原版均漏报第 1
项，仅替换十项校验实现后均返回两项错误，恢复原版后均再次漏报。

在[<u>上游问题
\#3873</u>](https://github.com/arrow-kt/arrow/issues/3873)
中也有漏报记录。鸿蒙示例使用 2.2.3 后通过场景 6。

复测沿用相同输入和断言。iOS 和鸿蒙采用 2.2.3 的十项校验函数体。Android
为兼容 2.2.0 的原有注解，在该函数体中显式读取校验结果。

**三端复测记录（2026 年 12 月 29 日）**　场景
6，输入和判定条件保持不变。

三端均从原 Demo 的“场景
Demo6”进入，点击“执行6”。每轮上方为结果截图，下方为同次运行的日志。鸿蒙端除十项校验模块外，其余
Arrow 模块均使用 2.2.0-1.2.0-01。第三轮重新安装首轮的鸿蒙安装包。

第 1 和第 10 项同时失败时，预期返回 field-1 和
field-10。日志中的省略号表示节选。

**图 5　原版　　三端均只返回第 10 项错误，漏报第 1 项。**

<table style="width:100%;">
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: center;"><strong>Android</strong></td>
<td style="text-align: center;"><strong>iOS</strong></td>
<td style="text-align: center;"><strong>鸿蒙</strong></td>
</tr>
<tr>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image2.png"
style="width:1.69444in;height:0.4732in"
alt="Android，图 5　原版　　三端均只返回第 10 项错误，漏报第 1 项。" /></td>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image3.png"
style="width:1.69444in;height:0.46327in"
alt="iOS，图 5　原版　　三端均只返回第 10 项错误，漏报第 1 项。" /></td>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image4.jpeg"
style="width:1.69444in;height:0.4867in"
alt="鸿蒙原 Demo，场景 6，第 1 轮。Result: Either.Right(Validation successful: a=10, b=Hello), accumulated: Either.Left([field-10]) ✗ 验证失败" /></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>Android · Logcat</strong> 16:01:20.967 … KMP_PORT_TEST CASE
id=arrow-sr085-s06 status=FAIL<br />
… accumulated:_Either.Left([field-10])</p>
</blockquote></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>iOS · XCTest</strong> ARROW_IOS_CASE arrow-sr085-s06<br />
… accumulated: Either.Left([field-10])</p>
</blockquote></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>鸿蒙 · HiLog</strong> 16:25:17.431 … KMP_PORT_TEST CASE
id=arrow-sr085-s06 status=FAIL<br />
… accumulated:_Either.Left([field-10])</p>
</blockquote></td>
</tr>
</tbody>
</table>

**图 6　仅替换十项校验实现　　三端均返回第 1、10 项错误。**

<table style="width:100%;">
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: center;"><strong>Android</strong></td>
<td style="text-align: center;"><strong>iOS</strong></td>
<td style="text-align: center;"><strong>鸿蒙</strong></td>
</tr>
<tr>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image5.png"
style="width:1.69444in;height:0.4732in"
alt="Android，图 6　仅替换十项校验实现　　三端均返回第 1、10 项错误。" /></td>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image6.png"
style="width:1.69444in;height:0.5552in"
alt="iOS，图 6　仅替换十项校验实现　　三端均返回第 1、10 项错误。" /></td>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image7.jpeg"
style="width:1.69444in;height:0.55717in"
alt="鸿蒙原 Demo，场景 6，第 2 轮。Result: Either.Right(Validation successful: a=10, b=Hello), accumulated: Either.Left([field-1, field-10]) ✓ 验证通过" /></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>Android · Logcat</strong> 16:02:29.936 … KMP_PORT_TEST CASE
id=arrow-sr085-s06 status=PASS<br />
… accumulated:_Either.Left([field-1,_field-10])</p>
</blockquote></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>iOS · XCTest</strong> ARROW_IOS_CASE arrow-sr085-s06<br />
… accumulated: Either.Left([field-1, field-10])</p>
</blockquote></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>鸿蒙 · HiLog</strong> 16:26:08.290 … KMP_PORT_TEST CASE
id=arrow-sr085-s06 status=PASS<br />
… accumulated:_Either.Left([field-1,_field-10])</p>
</blockquote></td>
</tr>
</tbody>
</table>

**图 7　恢复原版　　三端均再次只返回第 10 项错误。**

<table style="width:100%;">
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: center;"><strong>Android</strong></td>
<td style="text-align: center;"><strong>iOS</strong></td>
<td style="text-align: center;"><strong>鸿蒙</strong></td>
</tr>
<tr>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image8.png"
style="width:1.69444in;height:0.4732in"
alt="Android，图 7　恢复原版　　三端均再次只返回第 10 项错误。" /></td>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image9.png"
style="width:1.69444in;height:0.46327in"
alt="iOS，图 7　恢复原版　　三端均再次只返回第 10 项错误。" /></td>
<td style="text-align: center;"><img
src="CCB材料-7.1-Arrow和Ktor/media/image10.jpeg"
style="width:1.69444in;height:0.4867in"
alt="鸿蒙原 Demo，场景 6，第 3 轮。Result: Either.Right(Validation successful: a=10, b=Hello), accumulated: Either.Left([field-10]) ✗ 验证失败" /></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>Android · Logcat</strong> 16:02:44.733 … KMP_PORT_TEST CASE
id=arrow-sr085-s06 status=FAIL<br />
… accumulated:_Either.Left([field-10])</p>
</blockquote></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>iOS · XCTest</strong> ARROW_IOS_CASE arrow-sr085-s06<br />
… accumulated: Either.Left([field-10])</p>
</blockquote></td>
</tr>
<tr>
<td colspan="3" style="text-align: left;"><blockquote>
<p><strong>鸿蒙 · HiLog</strong> 16:26:24.755 … KMP_PORT_TEST CASE
id=arrow-sr085-s06 status=FAIL<br />
… accumulated:_Either.Left([field-10])</p>
</blockquote></td>
</tr>
</tbody>
</table>

### 1.4 根因分析

汇总校验错误的函数 zipOrAccumulate 在[<u>上游
2.2.0</u>](https://github.com/arrow-kt/arrow/blob/2.2.0/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L52-L68)和[<u>鸿蒙分支</u>](https://gitcode.com/CPF-KMP-CMP/arrow/blob/main-2.2.0-OH/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L52-L68)中都分两层处理。第
1 项错误已记下，但内层报错时，外层还没来得及汇总。

左侧第 62 行再次调用同一函数。右侧[<u>2.2.3
的实现</u>](https://github.com/arrow-kt/arrow/blob/2.2.3/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L40-L53)用
[<u>accumulate</u>](https://github.com/arrow-kt/arrow/blob/2.2.3/arrow-libs/core/arrow-core/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L847-L856)
把十项放进同一组。单项校验方法
[<u>accumulating</u>](https://github.com/arrow-kt/arrow/blob/2.2.3/arrow-libs/core/arrow-core/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L1179-L1184)
立即执行校验，成功时保存结果，失败时记下错误并返回失败标记，让下一项继续执行。

<table style="width:99%;">
<colgroup>
<col style="width: 40%" />
<col style="width: 58%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: left;"><p><a
href="https://github.com/arrow-kt/arrow/blob/2.2.0/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L52-L68"><strong><u>Arrow
2.2.0　嵌套调用</u></strong></a></p>
<p>52 <strong>zipOrAccumulate</strong>(</p>
<p>53 { a1 = action1() },</p>
<p>…</p>
<p>61 {</p>
<p>62 <strong>zipOrAccumulate</strong>(</p>
<p>63 { a9 = action9() },</p>
<p>64 { a10 = action10() },</p>
<p>65 ) { _, _ -&gt; }</p>
<p>66 }</p></td>
<td style="text-align: left;"><p><a
href="https://github.com/arrow-kt/arrow/blob/2.2.3/arrow-libs/core/arrow-core-high-arity/src/commonMain/kotlin/arrow/core/raise/RaiseAccumulate.kt#L40-L53"><strong><u>Arrow
2.2.3　同一列表收集错误</u></strong></a></p>
<p>40 return <strong>accumulate</strong> {</p>
<p>41 val a1 by <strong>accumulating</strong> { action1() }</p>
<p>…</p>
<p>48 val a8 by <strong>accumulating</strong> { action8() }</p>
<p>49 val a9 by <strong>accumulating</strong> { action9() }</p>
<p>50 val a10 by <strong>accumulating</strong> { action10() }</p>
<p>…</p>
<p>52 }</p></td>
</tr>
</tbody>
</table>

### 1.5 解决方案

#### 1.5.1 推荐方案说明

在 README_OH 的“遗留问题”中说明上游 2.2.0 的十项校验方法 zipOrAccumulate
会在第 1、10 项同时失败时漏报第 1 项。上游自
[<u>2.2.2</u>](https://github.com/arrow-kt/arrow/releases/tag/2.2.2)
起已修复，2.2.3 已包含此改动。贴出十项共用同一列表的[<u>修复代码（PR
\#3874 差异，第 42–54
行）</u>](https://github.com/arrow-kt/arrow/pull/3874/files#diff-4468173dd6190e3f082b4e1d0e569b84b916db78702c66d7284e7a751daebc1aR42-R54)，供开发者按需自行修改。

#### 1.5.2 备选方案（1）

评估将 Arrow 升级至 2.2.3。采用该方案需同步升级鸿蒙版 Kotlin 框架。

#### 1.5.3 备选方案（2）

由鸿蒙适配团队参照上游 2.2.2 的实现，修改 Arrow 2.2.0
的十项校验方法，让十项校验共用同一份错误列表，避免漏报。
