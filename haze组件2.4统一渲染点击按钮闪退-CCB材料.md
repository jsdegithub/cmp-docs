**CCB 材料**

**【KMP三方框架】【统一渲染】【版本号：7.1】【归属子系统：KMP三方库】【基本功能】Kmp三方库haze组件2.4分支编译的包点击组件内任一按钮均闪退**

|  |  |  |
|:--:|:---|:--:|
| SR139-SR140 | **Kmp三方库haze组件2.4分支编译的包点击组件内任一按钮均闪退** | 潘江 |

**1 议题**

**1.1 问题现象描述**

在统一渲染（fusion-renderer）环境下，运行基于 haze 组件 2.4
分支产物构建的
haze-demo（develop-2.4），应用安装、启动正常，首页可显示；但点击组件内任一测试按钮或场景按钮后应用立即闪退，无法进入或完成对应测试，影响全部页面功能。

同一 demo 切换为 skia
渲染后端时可正常运行；仅在统一渲染（fusion-renderer）后端出现必现闪退。编译、打包阶段无报错，问题发生在运行期首次构建/绘制
haze 效果的阶段。

触发范围包括：haze 场景 Demo、haze API Demo、haze-blur 场景
Demo、haze-blur API Demo、haze-materials 场景 Demo 等所有依赖 haze
模糊渲染的入口；当前 haze-demo
未包含独立的液态玻璃页面，液态玻璃能力位于 haze-liquidglass
模块，若集成同样受影响。由于这些页面的任意操作最终都会进入 blurEffect
默认渲染链，因此表现为“点击任一按钮均闪退”。

**1.2 影响分析（明确影响范围和影响严重问题）**

影响范围：

- haze-demo（develop-2.4）全部场景、全部 API
  测试与材质预设演示在统一渲染后端下均不可用，点击任意按钮即闪退。

- haze-blur 默认模糊路径不可用：blurEffect 默认开启噪声混合（noiseFactor
  默认 0.15），会直接进入受限的 ImageFilter/Shader
  滤镜链；progressive、mask、TintBrush、colorEffects 等同样受影响。

- haze-liquidglass 全模块渲染不可用：首次绘制即编译 SkSL 并构造
  RuntimeShaderBuilder，触发运行期崩溃。

- haze-materials 仅样式数据可用，实际渲染经 haze-blur
  后仍不可用；下游任何使用上述能力的 HAP 都会受影响。

影响严重程度：闪退，属于阻断性基本功能问题，直接导致 haze
组件在统一渲染场景无法验收、无法使用。

不受影响能力：haze 核心的 hazeSource / hazeEffect
区域捕获与图层绘制管线本身可用；显式关闭模糊走 Scrim
回退（blurEnabled=false）在理论上可用，但当前 2.4
版本无统一渲染后端能力探测，默认不会自动走该路径。

**1.3 竞品对比（Android Studio/Xcode/Intellij体系/Vscode等）**

Android（Jetpack Compose /
Skia）：RenderEffect.createBlurEffect、ScriptIntrinsicBlur 及 AGSL
RuntimeShader 能力完整，haze 与 AndroidLiquidGlass
等组件可正常模糊与液态玻璃渲染。

iOS / macOS（Skia / Impeller）：完整支持 Skia ImageFilter 与
RuntimeShader，未出现因基础绘制能力缺失导致的统一性闪退。

鸿蒙统一渲染（fusion-renderer）：当前仅提供
Canvas、Paint、MaskFilter、ColorFilter、ImageFilter.makeBlur /
makeColorFilter / makeOffset 等基础能力，缺少 RuntimeEffect /
RuntimeShaderBuilder，且 ImageFilter.makeShader / makeBlend /
makeCompose / makeRuntimeShader 与 Shader.makeFractalNoise
为空实现。该差异属于统一渲染后端能力边界问题，并非 haze 组件在
Android/iOS 上的通用缺陷。

**1.4 根因分析**

经对 haze 2.4 分支源码与统一渲染底层产物核查，闪退由“平台能力缺失 +
库侧未做后端能力探测与降级”叠加导致：

（1）平台侧（fusion-renderer）：native 归档中不存在
RuntimeEffect、RuntimeShaderBuilder
对象及其符号；ImageFilter.makeShader、ImageFilter.makeBlend、ImageFilter.makeCompose、ImageFilter.makeRuntimeShader(FromArray)、Shader.makeFractalNoise
等接口为恒返回 null 的空实现。运行期调用这些 API 即触发异常/崩溃。

（2）库侧（haze 2.4 skikoMain 实现）：默认按完整 Skia
能力实现，且能力探测恒为真：

- HazeBlurDefaults.blurEnabled() 在 skikoMain 下恒返回 true，未识别
  fusion 后端，也未自动降级到 Scrim。

- isRuntimeShaderRenderEffectSupported() 恒返回 true，未探测
  RuntimeShader 真实可用性。

- BlurRenderEffect 默认路径会创建噪声 Shader，并执行
  blendForeground，进而调用
  ImageFilter.makeBlend、ImageFilter.makeShader、Shader.makeFractalNoise
  等受限 API。

- BlurVisualEffect.progressive / HazeProgressive.forShader 走
  createGradientBlurRenderEffect → createRuntimeShaderRenderEffect，依赖
  RuntimeEffect 与 RuntimeShaderBuilder。

- LiquidGlassVisualEffect 在 skikoMain 下无条件选择
  RuntimeShaderLiquidGlassDelegate，createLiquidGlassRenderEffect 依赖
  RuntimeEffect / RuntimeShaderBuilder / ImageFilter.makeRuntimeShader。

（3）触发链路：haze-demo 所有按钮最终都会执行 Modifier.hazeEffect {
blurEffect { ... } } 或
liquidGlassEffect。默认路径下模糊效果先创建滤镜链，命中上述缺失/空实现
API，应用在首次绘制时闪退；因此表现为点击任一按钮均闪退。

（4）直接结论：闪退不是 demo 业务逻辑或按钮点击事件本身的问题，而是 haze
2.4 产物在统一渲染后端下调用了 fusion-renderer
不支持的运行时着色器与图像滤镜组合能力，同时库侧缺少能力探测、守卫和降级机制。

**1.5 解决方案**

**1.5.1 推荐方案说明**

API 收敛：将受限 API 置为
internal，使开发者不可调用：将统一渲染下会触发受限能力的公开 API
统一调整为
internal，使其在下游编译期不可见、不可调用，从源头避免调用受限 API
导致运行期闪退。

涉及范围：blurEffect、BlurVisualEffect（含
blurEnabled、blurRadius、noiseFactor、mask、progressive、colorEffects、style
等渲染属性）、HazeProgressive 全部（LinearGradient / RadialGradient /
Brush / verticalGradient / horizontalGradient /
forShader）、HazeColorEffect.TintBrush 与
tint(brush)、HazeBlurDefaults.blurEnabled()；haze-liquidglass 的
liquidGlassEffect 与 LiquidGlassVisualEffect。

效果：下游误用受限 API 时在编译期即暴露并失败，不再产生运行期闪退；haze
核心的 hazeSource / hazeEffect / 自定义 VisualEffect
以及样式数据能力仍可用，可用于实现 Scrim 等非受限效果。

注意事项：该方案会收缩 haze-blur 与 haze-liquidglass
的公开渲染面，依赖这些能力的 demo 与下游需同步改造（改用自定义
VisualEffect 或 Scrim 降级）；haze-utils 中标注 @InternalHazeApi
的跨模块函数受模块依赖限制暂不能直接改 internal，接口 draw
重写方法也无法降低可见性，需单独说明或后续通过模块重构解决。

适用场景：可作为 7.1
版本的临时收敛/规避方案，先行阻断闪退问题；后续待框架平台支持受限API再逐步恢复完整模糊与液态玻璃能力。

**伙伴意见：**

（待评审填写）
