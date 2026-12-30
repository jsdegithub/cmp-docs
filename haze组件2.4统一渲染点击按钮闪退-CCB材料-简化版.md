# CCB 材料

**【KMP三方框架】【统一渲染】【版本号：7.1】【归属子系统：KMP三方库】【基本功能】Kmp三方库haze组件2.4分支编译的包点击组件内任一按钮均闪退**

| 编号 | 问题 | 上报人 |
|---|---|---|
| SR139-SR140 | Kmp三方库haze组件2.4分支编译的包点击组件内任一按钮均闪退 | 潘江 |

## 1 议题

## 1.1 问题背景与现象描述

**问题背景**：在统一渲染（fusion-renderer）后端下，运行基于 haze 组件 2.4 分支产物构建的 haze-demo（develop-2.4）。应用安装、启动正常，首页可显示；haze 模糊渲染能力由统一渲染后端的 Canvas / Paint / ImageFilter 管线承载。

**现象**：点击组件内任一测试按钮或场景按钮后，应用立即闪退，全部页面功能不可用；同一 demo 切换为 skia 后端则可正常运行。编译、打包阶段无报错，问题发生在运行期首次构建/绘制 haze 效果时，为统一渲染后端必现。

触发范围包括 haze 场景/API Demo、haze-blur 场景/API Demo、haze-materials 场景 Demo 等所有依赖模糊渲染的入口；haze-liquidglass 模块若集成同样受影响。

## 1.2 根因分析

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

## 1.3 影响分析

- 影响范围：haze-demo 全部场景、全部 API 测试与材质预设演示在统一渲染下均不可用；haze-blur 默认模糊路径（含 progressive、mask、TintBrush、colorEffects 等）、haze-liquidglass 全模块、haze-materials 实际渲染均受影响，下游任何使用上述能力的 HAP 同样受影响。
- 严重程度：点击任意按钮即闪退，属阻断性基本功能问题，统一渲染场景下无法验收、无法使用。
- 不受影响：haze 核心的 hazeSource / hazeEffect 区域捕获与图层绘制管线本身可用；显式关闭模糊（blurEnabled=false）走 Scrim 回退理论上可用，但当前 2.4 版本无后端能力探测，默认不会自动走该路径。

## 1.4 竞品对比（结论）

- Android（Skia / AGSL）与 iOS / macOS（Skia / Impeller）均完整支持模糊、ImageFilter 与 RuntimeShader，未出现此类闪退。
- 鸿蒙 fusion-renderer 仅提供基础 Canvas / Paint / Filter 能力，缺少 RuntimeEffect / RuntimeShaderBuilder，相关 ImageFilter / Shader 接口为空实现。
- 结论：属统一渲染后端能力边界问题，并非 haze 组件在 Android / iOS 上的通用缺陷。

## 1.5 解决方案与处理申请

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
