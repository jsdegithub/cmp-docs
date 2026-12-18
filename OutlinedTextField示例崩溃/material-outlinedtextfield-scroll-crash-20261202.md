# Material OutlinedTextField 页面滑到底崩溃分析

日期：2026-12-02

## 1. 结论

崩溃不是海外 ROM 特有，也不是 `OutlinedTextField` 组件本身发生原生渲染崩溃。

直接原因是：

```text
安装的 HAP 中缺少
composeResources/kmptpc_compose_sample.composeapp.generated.resources/drawable/ic_search.xml
```

页面向下滑动到 `leadingIcon` 属性卡时，`painterResource(Res.drawable.ic_search)` 尝试读取该文件。文件不存在，`OhosAssetReader` 抛出未捕获的 `IllegalArgumentException`，最终以 `SIGABRT` 终止进程。

根因落在 sample 的资源打包/暂存链路，而不是 ROM。国内 ROM 使用同一 HAP 也能在同一位置稳定复现。

## 2. 复现路径

设备：

- 海外：`const.product.software.version=SCA-L49 7.1.0.21(C900E5R1P1log)`
- 国内：`const.product.software.version=SCA-AL00 7.0.0.130(SP6C00E130R2P4log)`

应用：

```text
bundleName: com.cmp.sample
HAP SHA-256: 7c4bf48084aff19c1e28b8c26b49274f4c0388608f1752fbe293ad932e985778
renderer: fusion-renderer
```

操作：

```text
Basic
-> material
-> 搜索“OutlinedTextField”
-> 进入第一个结果 OutlinedTextFieldDecorationBox
-> 向下快速滑动
```

两次 fling 后，`com.cmp.sample` 进程退出并回到桌面。

## 3. 崩溃证据

Faultlogger：

```text
Reason: Signal:SIGABRT(SI_TKILL)
Uncaught Kotlin exception:
kotlin.IllegalArgumentException:
Failed to open raw file:
composeResources/kmptpc_compose_sample.composeapp.generated.resources/drawable/ic_search.xml
```

崩溃日志：

```text
artifacts/logs/overseas-outlinedtextfield-crash-20261202/latest-cppcrash.txt
```

崩溃前 hilog：

```text
artifacts/logs/overseas-outlinedtextfield-crash-20261202/hilog-buffer.txt
```

国内外对照：

```text
海外：
artifacts/logs/overseas-outlinedtextfield-crash-20261202/faultlogger-after.txt

国内：
artifacts/logs/overseas-outlinedtextfield-crash-20261202/domestic-faultlogger-after.txt
artifacts/logs/overseas-outlinedtextfield-crash-20261202/domestic-hilog-buffer.txt
```

国内日志中的异常完全相同：

```text
Failed to open raw file:
composeResources/kmptpc_compose_sample.composeapp.generated.resources/drawable/ic_search.xml
```

## 4. 触发代码

页面实现：

```text
kmp-cmp-test-demo-2.4/composeApp/src/commonMain/kotlin/com/example/kmptpc_compose_sample/demos/material/OutlinedTextFieldDecorationBoxDemo.kt
```

`leadingIcon` 属性卡在进入组合时加载图标：

```kotlin
leadingIcon = if (showLeading) { {
    Icon(
        painter = painterResource(Res.drawable.ic_search),
        contentDescription = null,
        modifier = Modifier.size(20.dp),
    )
} } else null
```

因为页面使用 `LazyColumn`，初始打开时 `leadingIcon` 卡尚未进入组合；向下滚动到该卡时才加载图标，所以表现为“进入页面不崩，滑到下方才崩”。

资源读取异常位置：

```text
compose-multiplatform-core/compose/ui/ui/src/ohosArm64Main/kotlin/androidx/compose/ui/res/internal/OhosAssetReader.kt
```

`OH_ResourceManager_OpenRawFile` 返回空后直接抛出：

```kotlin
?: throw IllegalArgumentException("Failed to open raw file: $normalizedPath")
```

## 5. 资源打包不一致

当前工作区中的资源数量：

| 阶段 | 文件数 | 是否包含 `drawable/ic_search.xml` |
| --- | ---: | --- |
| `composeApp/src/commonMain/composeResources` | 71 | 是 |
| Compose 资源生成目录 `preparedResources` | 72 | 是 |
| `harmonyApp/entry/src/main/resources/rawfile/...` | 49 | 否 |
| Hvigor 中间资源 `intermediates/res/...` | 49 | 否 |
| 最终 HAP | 49 | 否 |

因此资源并非从未生成，而是在进入 HarmonyOS rawfile 暂存目录前没有同步。

缺失的不只 `ic_search.xml`，还包括：

```text
drawable/drag_handle.xml
drawable/ic_add.xml
drawable/ic_arrowback.xml
drawable/ic_arrowdropdown.xml
drawable/ic_attachment.xml
drawable/ic_big.png
drawable/ic_check.xml
drawable/ic_edit.xml
drawable/ic_email.xml
drawable/ic_history.xml
drawable/ic_home.xml
drawable/ic_homesel.xml
drawable/ic_image_display.png
drawable/ic_info.xml
drawable/ic_lock_border.xml
drawable/ic_lock_filled.xml
drawable/ic_morevert.xml
drawable/ic_refresh.xml
drawable/ic_search.xml
drawable/ic_searchsel.xml
drawable/ic_setting.xml
drawable/ic_settingsel.xml
drawable/ic_star.xml
```

暂存目录里还存在当前源目录没有的 `drawable/ic_custom_icon.xml`，说明暂存目录是旧构建快照，而不是当前资源的完整副本。

## 6. 构建原因

当前安装 HAP 的构建记录为：

```text
task_id: rom-24-hap2
option: D
```

构建脚本定义：

```text
D:
  无源码修改，重新编译/归档/安装/拉起 HAP
  执行环节 6 到 9
```

选项 D 不执行：

```text
环节 3：发布样例产物
```

而 `publishReleaseBinariesToHarmonyApp` 才负责：

```kotlin
from("src/commonMain/composeResources") {
    into("entry/src/main/resources/rawfile/composeResources/$composeResourcePackage/")
}
```

因此本次 HAP 是用旧的 49 个 rawfile 资源重新打包，源码中的 `ic_search.xml` 没有进入 HAP。

## 7. 责任判断

- **ROM**：不是。国内 ROM 同样崩溃。
- **`OutlinedTextField` 组件渲染**：不是直接原因。崩溃发生在资源文件打开阶段。
- **CMP 资源读取层**：会把缺失资源转成未捕获异常，缺少缺失资源时的降级处理，但不是本次文件缺失的根因。
- **Sample 资源打包链路**：根因。使用了不包含资源发布步骤的 HAP-only 构建，导致旧 rawfile 快照被打包。

## 8. 修复方向

1. 重新构建 sample 时必须执行资源发布步骤，不应使用当前选项 `D`。
2. 对 sample 资源变更使用选项 `C`，确保执行
   `publishReleaseBinariesToHarmonyApp`。
3. 构建后检查：

```text
unzip -l <HAP> | rg 'drawable/ic_search.xml'
```

4. 同时检查 HAP 中 Compose rawfile 资源数量应与
   `composeApp/src/commonMain/composeResources` 一致。
5. 必要时清理旧的
   `harmonyApp/entry/src/main/resources/rawfile/composeResources/...`
   暂存目录后再打包，避免旧快照混入。

完成上述修复后，`leadingIcon` 卡可以正常加载 `ic_search.xml`，该滑动崩溃应消失。

## 9. 修复实施与验证

已执行以下修复：

- 将 `composeApp/src/commonMain/composeResources` 中缺失的 23 个资源同步到 HarmonyOS rawfile 暂存目录。
- rawfile 资源数由 49 个增加到 72 个。
- 本地提交：`05719a332 修复sample资源发布缺失导致OutlinedTextField页面闪退`。
- 仅对 native 产物已存在的 arm64 真机目标重新打包 HAP。

修复后 HAP：

```text
artifacts/tmp/rom-render-24-20261202/haps/20261202153034_提交资源修复后最终验证OutlinedTextField闪退_release_D.hap
```

修复后 HAP SHA-256：

```text
91856a8d24418b2ed55de69b6e46b7cdc0385dfdfa008b5df9e712c88a6b87c2
```

HAP 内资源数：72，已包含：

```text
drawable/ic_search.xml
drawable/ic_refresh.xml
drawable/ic_star.xml
```

双 ROM 验证：

| 设备 | 操作 | 结果 |
| --- | --- | --- |
| 海外 ROM | 进入 `OutlinedTextFieldDecorationBox`，连续下滑 15 次 | 进程保持存活，到达底部 `border` 卡 |
| 国内 ALN ROM | 同一 HAP、同一路径，连续下滑 15 次 | 进程保持存活，到达底部 `border` 卡 |

Faultlogger 在验证前后没有新增目标应用 crash 条目。

验证截图：

```text
artifacts/logs/outlinedtextfield-crash-fixed-final-20261202/6WS0226612000028_bottom.jpeg
artifacts/logs/outlinedtextfield-crash-fixed-final-20261202/6WX0126131000878_bottom.jpeg
```
