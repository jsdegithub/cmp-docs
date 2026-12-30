# moko-permissions 与 Kamera 鸿蒙可行性分析

> 分析日期：2026-12-24
>
> 分析对象：`icerockdev/moko-permissions`、`Kashif-E/Kamera`（2.0 起项目名和 Maven 坐标为 CameraK）
>
> 方法：参照 `huangminzhong/skills` 的 `kmp-harmonization-analyzer`，检查上游源码、Gradle 配置、公开 Maven 和鸿蒙 Maven，并核对已发布鸿蒙源码包。
>
> 限制：本文是静态可行性分析，没有在工作区源码上添加 target、编译或做真机验证。

## 一、总体结论

| 库 | 是什么 | 上游是否支持鸿蒙 | 鸿蒙仓现状 | 结论 |
|---|---|---|---|---|
| `moko-permissions` | Android/iOS 运行时权限统一控制器，可选 Compose 包装和各权限扩展 | 否，上游只支持 Android、iOS | 已有整套常用运行模块的 `ohosArm64`、`ohosX64` 产物，版本为 `0.20.1-0.1.0-01` | **已有鸿蒙化版本，优先复用或升级该适配，不必从零改造** |
| `Kamera` / CameraK | Kotlin/Compose Multiplatform 相机框架，含预览、拍照、录像、控制能力和扫码等插件 | 否，当前为 Android、iOS、桌面 JVM | 未查到鸿蒙变体或 `-0.1.0` 适配版本 | **有条件可行，属于 L3 复杂改造；核心工作是重写一套完整相机后端，不是补几个 actual** |

如果业务只需要“申请相机权限并扫二维码”，最省事的路线是 **moko-permissions 的现有鸿蒙适配 + 鸿蒙系统 Scan Kit/服务端扫码能力**，没有理由为了扫码去完整移植 CameraK。

如果业务需要跨端统一的 `CameraKStateHolder`、Compose 预览、拍照、录像、分析器帧流和多个插件，则可以做 CameraK 鸿蒙化，但应先做预览和采集的后端 PoC，不能直接按通用的“L3 1～2 周”工期承诺。

## 二、moko-permissions

### 2.1 它解决什么问题

上游 [moko-permissions](https://github.com/icerockdev/moko-permissions/tree/d6d94f77a722cfcbafbef30c8f274da633fcc3bd) 是面向移动端的运行时权限库。它把权限名称、查询、申请、拒绝结果和“永久拒绝”语义封装成公共 API，并提供：

- `PermissionsController`：异步申请、查询状态、打开应用设置；
- `PermissionDelegate`：由各平台提供实际实现；
- `DeniedException`、`DeniedAlwaysException` 等类型化结果；
- Android Activity 生命周期绑定；
- `permissions-compose` 的 `rememberPermissionsControllerFactory()` 和 `BindEffect()`；
- 可选权限模块：蓝牙、相机、联系人、图库、定位、麦克风、运动、通知、存储。

它只负责权限，不负责相机拍摄、蓝牙通信、读联系人等业务能力。

检查时上游最新发布为 `0.20.1`，README 明确写的是 **Android 和 iOS**；源码 `src` 也只有 `commonMain`、`androidMain`、`iosMain`。上游没有 `ohos` target 或 HarmonyOS 实现。

### 2.2 鸿蒙仓已经有什么

鸿蒙 Maven 中已有 `dev.icerock.moko:*:0.20.1-0.1.0-01`。Gradle Module Metadata 明确包含 `ohos_arm64` 和 `ohos_x64`，不是把上游 Android/iOS 元数据简单镜像过来。

| 模块 | 鸿蒙变体 | 说明 |
|---|---|---|
| `permissions` | `ohosArm64`、`ohosX64` | 权限控制器核心，含 NAPI cinterop |
| `permissions-compose` | `ohosArm64`、`ohosX64` | Compose 工厂和绑定入口 |
| `permissions-bluetooth` | `ohosArm64`、`ohosX64` | 映射到蓝牙及定位相关系统权限 |
| `permissions-camera` | `ohosArm64`、`ohosX64` | `ohos.permission.CAMERA` |
| `permissions-contacts` | `ohosArm64`、`ohosX64` | 读/写联系人 |
| `permissions-gallery` | `ohosArm64`、`ohosX64` | 图库读取 |
| `permissions-location` | `ohosArm64`、`ohosX64` | 精确、模糊、后台定位；后台定位走设置页 |
| `permissions-microphone` | `ohosArm64`、`ohosX64` | 麦克风 |
| `permissions-motion` | `ohosArm64`、`ohosX64` | 活动/运动权限 |
| `permissions-notifications` | `ohosArm64`、`ohosX64` | 通过专用桥走向通知开关 |
| `permissions-storage` | `ohosArm64`、`ohosX64` | 图片/视频、音频读写权限 |
| `permissions-avfoundation` | 无 | Apple AVFoundation 专用内部实现，鸿蒙不需要同名模块 |
| `permissions-test` | 未查到鸿蒙产物 | 测试辅助模块；不影响应用运行面，但说明适配并非仓库全模块覆盖 |

因此按 skill 的“阶段零”，这个库的结论应直接写为：**已有鸿蒙化版本**。它已从上游的 Android/iOS actual 模型扩成了完整的 OHOS actual 实现。

### 2.3 现有适配如何工作

从鸿蒙源码包可以直接看到：

- 权限状态通过 HarmonyOS NDK 的 `OH_AT_CheckSelfPermission` 检查；
- 用户授权弹窗、设置页、通知开关等需要 UI 上下文，通过 `mokoPermissionsNapi` cinterop 和 ArkTS/NAPI 桥往返；
- `OhosPermissionNames` 定义了 `ohos.permission.CAMERA`、`MICROPHONE`、定位、图库、联系人、蓝牙、运动等权限字符串；
- 后台定位和通知不是普通弹窗权限，分别使用设置页和通知专用桥。

这说明已有实现不是纯 Kotlin 自动兼容，而是确实做过系统 API 适配。

### 2.4 接入条件和剩余风险

该产物不等于“只替换一个版本号就能在自己的 HAP 中工作”，接入时至少需要确认：

1. 在 `module.json5` 声明用到的 `user_grant` 权限、申请理由和使用场景；系统审核规则仍需按业务满足。
2. 按适配层约定提供 `UIAbilityContext`，在宿主创建时初始化权限桥；仅依赖 Maven 传递依赖不能自动获得运行中的 ability 上下文。
3. 现有 Compose 包依赖的是 `compose.runtime:1.9.2-1.3.0`、`skiko-ohosarm64-fusionrenderer:0.9.22.2-1.3.0` 这一组适配版本，说明它在 Compose 侧明确面向当时的 Fusion Renderer 栈。SkiaRender 或其他 Compose 版本线需要单独验证。
4. 这个适配版由 Kotlin `2.2.21-1.3.0`、coroutines `1.10.2-1.0.0` 编译，与当前 skill 中举例的较新工具链不是同一版本基线。接入前应做一次当前工程的编译和真机冒烟，确认 klib、Compose、Skiko 和交付工程一致。
5. 权限名称存在是一回事，具体设备/API 版本的授权行为、永久拒绝判定和后台定位设置页行为仍需真机验证。

结论：**可行性和实现都已经有现成证据；当前主要问题是版本对齐、宿主初始化和真机验收，而不是重新设计权限库。**

## 三、Kamera / CameraK

### 3.1 它解决什么问题

当前 [Kamera](https://github.com/Kashif-E/Kamera/tree/18d00a89dfa662ce2ebc69acccac4211efa9c706) 已升级到 2.0，品牌和坐标改为 **CameraK**。它是一个 KMP/Compose Multiplatform 相机框架，不是单纯的扫码库。

核心能力包括：

- `CameraKStateHolder` 统一管理相机状态和生命周期；
- `camerak` 提供 Compose 预览和界面，`camerak-core` 提供无 Compose 的同一套控制 API；
- 拍照、录像、暂停/恢复、录像时长和状态；
- 前后摄、超广角/长焦选择、变焦、闪光灯、手电筒；
- 对焦、曝光补偿、设备方向和相机能力查询；
- 把编码帧交给分析器；
- 可选 QR/条码、OCR、帧分析、相册保存插件。

平台实现分别是：

| 平台 | 后端 |
|---|---|
| Android | CameraX |
| iOS | AVFoundation/Vision 等 Apple 框架 |
| 桌面 JVM | JavaCV、FFmpeg、videoinput，OCR 使用 Tesseract |

检查时 Maven Central 最新发布为 `2.0.0-rc03`；默认分支已经写 `2.0.0-rc04`，但尚未出现在检查到的 Maven 元数据中。该库仍处于 2.0 RC 阶段。

上游 Klibs 标签和实际发布 metadata 都只有 Android、iOS、桌面 JVM。源码中没有 `ohos` 或 HarmonyOS 相关实现；鸿蒙仓中 `camerak-*:2.0.0-rc03` 也只有 `release`、`desktop`、`iosArm64`、`iosSimulatorArm64` 变体。

### 3.2 按 kmp-harmonization-analyzer 评估

| 维度 | 检查结果 | 评分 |
|---|---|---|
| 项目类型 | 标准 Gradle KMP；Kotlin `2.4.10`、Gradle `9.4.1`、AGP `8.13.2` | 可分析 |
| A. 依赖链 | coroutines `1.11.0`、atomicfu `0.33.0`、kotlinx-io `0.9.x` 及 Compose/lifecycle 均有独立鸿蒙适配版本线，但要与 Kamera 的较新上游版本对齐，不能直接沿用原版本 | A0，无已确认的 L4 核心阻塞 |
| B. Native/平台互操作 | 相机和 UI 必须接 HarmonyOS Camera Kit、上下文、Surface/预览、权限及文件/媒体能力；完整后端大概率需要 Kotlin↔ArkTS/NAPI 桥。现有 `signpost.def`、`rotation.def` 还错误地挂在所有 Kotlin/Native target 上 | B5，`+3` |
| C. expect/actual | 已发布运行模块有 16 个 expect 声明，其中 `createPlatformEngine` 背后是完整相机引擎；若连同 testing 模块则为 17 个 | C4，`+3` |
| D. 构建与发布 | 自定义 convention plugin 固定四个 target，启用 ABI 校验和发布规则；需增加 OHOS hierarchy、隔离 iOS cinterop、处理签名和 ABI 任务 | D5，`+1` |
| E. 测试兼容 | 扫描到 132 处 `assertFailsWith` 文本；是否全部因新编译器签名变化而需要改写，要编译确认，但属于已预判的适配项 | E3，`+1` |

按该矩阵合计为 **8 分，L3 复杂，无 L4 硬阻塞**。这里的 A0 是“选对鸿蒙依赖版本后没有缺失的核心依赖”，不代表 Kamera 当前锁定的每个上游版本都能原样解析到鸿蒙。

### 3.3 为什么不能把 Kamera 当成薄适配层

commonMain 可以复用，但现有平台引擎都不能给 OHOS 继承：

| 模块 | commonMain | Android 后端 | Apple 后端 | 桌面后端 |
|---|---:|---:|---:|---:|
| `cameraK-core`（仅生产源码） | 约 5,113 行 | 约 5,551 行 | 约 7,577 行 | 约 4,566 行 |
| `camerak` Compose 预览 | 约 1,033 行 | 约 237 行 | 约 185 行 | 约 299 行 |

桌面实现是 JVM + JavaCV/FFmpeg/videoinput，不能当鸿蒙 Native 后端；Apple 的 AVFoundation/Vision 和 Android CameraX 也都不可复用。新增 OHOS 后需要建立独立的 `ohosMain` 完整后端。

核心后端至少要实现：

- 枚举相机、查询镜头和能力，打开/关闭会话，并处理被系统打断和恢复；
- 把相机预览面接到 Compose 的 OHOS 渲染/XComponent/Surface 路径；
- JPEG 拍照、录像和音频、暂停/恢复、时长及文件落盘，并准确回传状态和错误；
- 变焦、闪光灯、手电筒、前后摄、超广角/长焦、对焦和曝光补偿；
- 方向、旋转补偿和设备形态变化；
- 向 Analyzer 暴露编码帧，并处理帧所有权、背压、线程和释放时机。

这些能力在不同 HarmonyOS API 版本、设备和镜头上的可用性并不完全一致，缺失能力必须映射为 `CameraKError.Unsupported` 或其他已有错误语义，不能只看 API 名称相同就认为行为一致。

### 3.4 插件不是随核心自动可用

| 插件 | 上游实现 | 鸿蒙需要补什么 | 判断 |
|---|---|---|---|
| QR/条码 | Android/桌面共享 JVM ZXing；iOS 用 Vision | OHOS 后端接鸿蒙扫码能力，或移植无 JVM 依赖的解码器；还要把结果接回现有确认/去重逻辑 | 可行，但独立于相机核心 |
| OCR | Android ML Kit、Apple Vision、桌面 Tesseract | 接鸿蒙文字识别 Kit，或移植 native OCR 和模型管理 | 可行，取决于识别语言、方向和性能要求 |
| 相册保存 | MediaStore、Photos、桌面文件复制 | 接 HarmonyOS 媒体资源和权限流程 | 中等 |
| Analyzer/编码帧 | 各平台相机帧源和编码器 | 需要稳定地从 OHOS 相机帧源取帧、编码、控制并发和生命周期 | 核心相机之外风险最高的部分 |

上游二维码实现目前没有可直接给 Kotlin/Native OHOS 使用的 actual：`jvmMain` 不会被 OHOS Native 继承，Apple Vision 也不可用。

### 3.5 工作量判断

skill 给出的 L3 通用参考是 1～2 周，但该数字的参照物是 coroutines 等“数量有限、边界清晰”的库。CameraK 的一个平台后端本身就是 4,000～7,000 行以上的子系统，还有预览、媒体和插件；直接套用 1～2 周会低估。

更合理的工程粗估是：

- 只做后置相机预览、拍照和基本生命周期：核心 PoC 以周计；
- 补齐前后摄、变焦、对焦/曝光、录像与暂停恢复、中断恢复、帧分析：约 **4～8 人周**量级；
- 再加扫码、保存、OCR 和完整设备矩阵验证：通常还需数周，完整对齐约 **8～14 人周**，功能或设备范围扩大时还会更高。

该范围是工程估算，不是 skill 的固定公式；主要不确定性来自目标 HarmonyOS API 版本、Compose/Surface 接入方式以及目标设备的 Camera Kit 能力差异。

## 四、建议路线

### 立即可用或优先复用

`moko-permissions` 选择现有 `0.20.1-0.1.0-01` 鸿蒙适配线，先完成：

1. 与当前 Kotlin/Compose/Skiko 版本对齐；
2. 核对宿主 NAPI/ArkTS 初始化要求；
3. 在目标设备验证相机、麦克风、相册等真正用到的权限；
4. 只保留实际需要的权限模块，减少权限声明和审核复杂度。

### CameraK 是否投入，取决于真实需求

- **只需要扫码**：使用鸿蒙系统扫码能力，不移植 CameraK。
- **需要轻量拍照**：优先直接使用 HarmonyOS Camera Kit，评估是否真的需要跨端统一 API。
- **明确需要跨端 CameraK API 和 Compose 预览**：fork 后在 `ohosMain` 实现后端，先做“后摄预览 + 拍照 + 权限 + 前后台生命周期”竖切，再决定是否做录像、Analyzer 和 OCR。
- **录像暂停恢复、Analyzer、OCR 不应放进首期承诺**；它们应在基础预览和采集稳定后逐项验收。

## 五、证据索引

- 上游 moko-permissions：[仓库](https://github.com/icerockdev/moko-permissions/tree/d6d94f77a722cfcbafbef30c8f274da633fcc3bd)、[Klibs 平台页](https://klibs.io/project/icerockdev/moko-permissions)。
- 鸿蒙权限核心包元数据：[permissions 0.20.1-0.1.0-01](https://maven.eazytec-cloud.com/nexus/repository/maven-public/dev/icerock/moko/permissions/0.20.1-0.1.0-01/permissions-0.20.1-0.1.0-01.module)。
- 鸿蒙 Compose 包元数据：[permissions-compose 0.20.1-0.1.0-01](https://maven.eazytec-cloud.com/nexus/repository/maven-public/dev/icerock/moko/permissions-compose/0.20.1-0.1.0-01/permissions-compose-0.20.1-0.1.0-01.module)。
- 上游 Kamera：[仓库](https://github.com/Kashif-E/Kamera/tree/18d00a89dfa662ce2ebc69acccac4211efa9c706)、[Klibs 平台页](https://klibs.io/project/Kashif-E/Kamera)。
- Kamera 当前核心发布元数据：[camerak-core 2.0.0-rc03](https://maven.eazytec-cloud.com/nexus/repository/maven-public/dev/kashifmehmood/camerak-core/2.0.0-rc03/camerak-core-2.0.0-rc03.module)。
- 分析规范：[kmp-harmonization-analyzer](https://gitcode.com/huangminzhong/skills#kmp-harmonization-analyzer)。
