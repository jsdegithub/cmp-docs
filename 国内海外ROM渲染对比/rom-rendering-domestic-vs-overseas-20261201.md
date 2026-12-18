# 国内 ALN ROM 与海外 ROM 渲染差异分析

日期：2026-12-01 至 2026-12-02

## 1. 结论

本次基于同一构建、同一 HAP、相同页面和相同参数，对比了国内 ALN ROM 与海外 ROM，覆盖问题清单中的 11 个用例。

结果：

- 没有稳定复现国内与海外 ROM 的应用界面绘制差异。
- 所有静态绘制状态的应用内容区均逐像素一致。
- `PullRefreshIndicator` 只有转圈动画相位存在动态差异，不是描边或阴影差异。
- `Indicator.padding=24dp` 首轮出现过一次约 `0.0003%` 的边缘差异，连续重复测试后消失，判定为截图合成噪声。

因此，当前版本下不支持“ROM 本身导致 CMP 组件绘制不同”的结论。若某个属性切换看起来变化不明显，该现象也在两套 ROM 上同时存在，应归入 CMP 共用实现或测试数据设计，而不是 ROM 差异。

## 2. 测试基线

| 项目 | 国内 ROM | 海外 ROM |
| --- | --- | --- |
| 设备 | HUAWEI Pura 90 Pro Max | HUAWEI Pura 90 Pro Max |
| 型号 | `SCA-AL00` | `SCA-LX9` / 版本串 `SCA-L49` |
| 软件版本（`const.product.software.version`） | `SCA-AL00 7.0.0.130(SP6C00E130R2P4log)` | `SCA-L49 7.1.0.21(C900E5R1P1log)` |
| API | 26 | 26 |
| 分辨率 | 1308 x 2880 | 1308 x 2880 |

构建信息：

| 项目 | 值 |
| --- | --- |
| 用例仓库 | `kmp-cmp-test-demo-2.4` |
| 分支 | `cmp-compatibility-base-shift` |
| Bundle | `com.cmp.sample` |
| Renderer | `fusion-renderer` |
| Compose | `1.12.2-0.2.0-01` |
| ohosSkiko | `0.150.2-0.1.0-01` |
| HAP SHA-256 | `7c4bf48084aff19c1e28b8c26b49274f4c0388608f1752fbe293ad932e985778` |

两台设备安装的是同一份 HAP。

## 3. 用例结果总表

“跨 ROM 结果”均基于截图应用内容区比较，状态栏不计入。

| 清单编号 | 用例 | 测试状态 | 参数效果 | 跨 ROM 结果 |
| ---: | --- | --- | --- | --- |
| 02 | `Material.OutlinedTextField(TextFieldValue).textStyle` | 12sp、24sp | 字号变化正常 | 逐像素一致 |
| 03 | `Foundation.Image.filterQuality` | None、Low、High | None 与 Low/High 有差异；Low 与 High 相同 | 逐像素一致 |
| 04 | `Material.SnackbarHost` | 默认短消息 | 背景、圆角、6dp 阴影正常 | 逐像素一致 |
| 05 | `Material.PullRefreshIndicator.state` | 空闲、刷新中 | 静态圆框和阴影正常 | 静态一致；仅转圈动画相位不同 |
| 08 | `Material.OutlinedButton.modifier.clip` | 无、圆角8、圆形 | 圆形变化明显；无与圆角8仅四角少量抗锯齿差异 | 逐像素一致 |
| 10 | `Material.NavigationRail.modifier.height` | 不设置、120dp、200dp、280dp | 高度变化正常 | 逐像素一致 |
| 11 | `Material.NavigationRail.modifier.alpha` | 100%、30%、60% | 透明度变化正常 | 逐像素一致 |
| 20 | `Material3.Text.maxLines` | 1行、3行、5行 | 行数和省略正常；样例只有四行，5行实际显示四行 | 逐像素一致 |
| 25 | `Material3.Thumb.modifier.width` | 不设置、12dp、24dp、40dp | 宽度生效但视觉变化较小 | 逐像素一致 |
| 27 | `Material3.Indicator.modifier.padding` | 无、8dp、24dp | 无与8dp接近；24dp明显下移 | 复测逐像素一致 |
| 31 | `Material3.InputField.shape` | 圆角28dp、圆形、直角 | 28dp 与圆形接近；直角差异明显 | 逐像素一致 |

## 4. 截图证据

### 02. OutlinedTextField TextStyle

入口：

```text
Basic -> material -> 搜索“TextFieldValue”
-> OutlinedTextField (value: TextFieldValue 参数版)
-> 搜索“textStyle” -> 特大(24)
```

![OutlinedTextField TextStyle 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-domestic-vs-overseas-20261201/textstyle-24sp-compare.png)

### 03. Image filterQuality

入口：

```text
Basic -> foundation -> 搜索“Image”
-> Image -> 搜索“filterQuality”
```

`None` 为硬边插值，`Low/High` 为柔化插值；当前样例中 Low 与 High 相同。该行为在两套 ROM 上一致。

![Image filterQuality 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-20261202/image-filter-quality-domestic-overseas.png)

### 04. SnackbarHost 阴影

入口：

```text
Basic -> material -> 搜索“SnackbarHost”
-> SnackbarHost -> 显示 Snackbar
```

![SnackbarHost 阴影国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-domestic-vs-overseas-20261201/snackbar-shadow-compare.png)

### 05. PullRefreshIndicator

入口：

```text
Basic -> material -> 搜索“PullRefresh”
-> PullRefreshIndicator -> 勾选“手动触发刷新”
```

圆形指示器、`2.5dp` 描边和 `6dp` 阴影一致。唯一差异是截图瞬间转圈动画相位，范围为 `16 x 16` 像素。

![PullRefreshIndicator 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-domestic-vs-overseas-20261201/pullrefresh-compare.png)

### 08. OutlinedButton modifier.clip

入口：

```text
Basic -> material -> 搜索“OutlinedButton”
-> OutlinedButton -> 搜索“modifier.clip”
```

![OutlinedButton 裁剪国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-20261202/outlined-button-clip-domestic-overseas.png)

### 10. NavigationRail modifier.height

入口：

```text
Basic -> material -> 搜索“NavigationRail”
-> NavigationRail -> 搜索“modifier.height”
```

120dp、200dp、280dp 均产生清晰的高度变化，原记录中的“中200和大280无变化”未复现。

![NavigationRail height 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-round2-20261202/navigationrail-height-domestic-overseas.png)

### 11. NavigationRail modifier.alpha

30% 和 60% 均正常显示半透明导航轨道，原记录中的“30%和60%不显示”未复现。

![NavigationRail alpha 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-round2-20261202/navigationrail-alpha-domestic-overseas.png)

### 20. Material3 Text maxLines

入口：

```text
Basic -> material3 -> 搜索“Text”
-> Text -> 搜索“maxLines”
```

![Text maxLines 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-20261202/text-maxlines-domestic-overseas.png)

### 25. Material3 Thumb modifier.width

入口：

```text
Basic -> material3 -> 搜索“Thumb”
-> Thumb -> 搜索“modifier.width”
```

宽度参数生效，但受拇指本身的细长绘制方式影响，视觉变化较小；两套 ROM 完全一致。

![Thumb width 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-round2-20261202/thumb-width-domestic-overseas.png)

### 27. Material3 Indicator modifier.padding

入口：

```text
Basic -> material3 -> 搜索“Indicator”
-> Indicator -> 搜索“modifier.padding”
```

`无` 与 `8dp` 的指示器位置变化很小，`24dp` 明显向下移动。两套 ROM 一致。

![Indicator padding 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-round2-20261202/indicator-padding-domestic-overseas.png)

### 31. Material3 InputField shape

入口：

```text
Basic -> material3 -> 搜索“InputField”
-> InputField -> 搜索“shape”
```

输入框高度约 56dp，圆角 28dp 与圆形视觉接近；直角变化明显。三种状态在两套 ROM 上一致。

![InputField shape 国内 ALN 与海外对照](../../artifacts/perf/rom-rendering-additional-cases-20261202/inputfield-shape-domestic-overseas.png)

## 5. 系统字体与 HAP 一致性

两台设备的系统字体资源和字体映射配置完全一致：

| 文件 | SHA-256 |
| --- | --- |
| `/system/fonts/HarmonyOS_Sans.ttf` | `72d5adb60242fae60686ca94c27e10b89cb7ed2008531390d3f22ac61ad64593` |
| `/system/fonts/HarmonyOS_Sans_SC.ttf` | `8978e05044e7089ad6a9de38c505c8148305607983487435a916d2610700a7ca` |
| `/system/etc/fontconfig.json` | `fb5c66dfbdbb4c14b6657ac35b8cb9091b45ace201725e10b083a8dabab3dac4` |

两台设备安装的 HAP SHA-256 均为：

```text
7c4bf48084aff19c1e28b8c26b49274f4c0388608f1752fbe293ad932e985778
```

## 6. 根因判断

### 直接证据

- 同一 HAP 在 11 个用例、26 个补充参数状态下没有稳定跨 ROM 差异。
- 字体文件、字体配置和 HAP 均一致。
- Image、Shape、Clip、Alpha、布局、文本行数和阴影等绘制结果一致。
- 参数切换变化小的现象同时出现在两套 ROM 上，属于 CMP 共用行为或用例设计，不是 ROM 特例。

### 历史问题判断

历史记录中的“组件字体粗细不一致”更接近 CMP 侧 OHOS 系统主题字体适配问题，而不是 ROM 字体文件差异。当前 CMP 中对应的处理入口为：

```text
compose-multiplatform-core/compose/ui/ui-text/src/ohosArm64Main/kotlin/androidx/compose/ui/text/font/FontFamilyResolver.ohos.kt
compose-multiplatform-core/compose/ui/ui-arkui/src/ohosArm64Main/cpp/compose/src/main/ets/compose/font/OhosSystemThemeFontResolver.ets
```

这两个入口负责把 `FontFamily.Default` / `FontFamily.SansSerif` 映射到当前 OHOS 系统主题字体。旧构建若未正确解析不同 ROM 的 `fontId`、主题字体路径或字体缓存身份，可能出现字重或字形选择不同，责任边界在 CMP 适配层。

不过，当前 HAP 已无法复现该差异。若后续仍需对历史问题精确定责，应找回 2026-11-13 至 2026-11-20 期间实际安装的 HAP，并在两台设备上复跑相同用例。

## 7. 最终判断

```text
同一 2.4 base-shift Fusion HAP
+ 国内 ALN ROM
+ 海外 ROM
+ 11 个渲染用例
= 未复现稳定的 ROM 绘制差异
```

当前版本不需要针对国内/海外 ROM 增加渲染分支或 ROM 特判。需要注意区分：

- ROM 差异：本测试未发现。
- CMP 共用行为或测试数据导致的变化不明显：已观察到，两套 ROM 一致。
- 历史 CMP 版本问题：当前版本无法复现，需要旧 HAP 才能完成历史定责。
