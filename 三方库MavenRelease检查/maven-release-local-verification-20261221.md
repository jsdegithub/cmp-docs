# 前 20 条 KMP 三方库低版本 Maven Release 与本地构建验证报告

- **日期**：2026-12-21 至 2026-12-22
- **范围**：三方库文档列表前 20 条
- **去重规则**：同一库连续出现多个版本时，只处理低版本
- **源仓库目录**：`/Users/jinshuo/Desktop/Workspace/Third_Libs/maven_release_deps_check`
- **构建产物仓库**：`/Users/jinshuo/Desktop/Workspace/Third_Libs/maven_release_deps_check/maven-local/repository`
- **构建日志目录**：`/Users/jinshuo/Desktop/Workspace/Third_Libs/maven_release_deps_check/artifacts/logs`

## 一、结论

前 20 条记录按“同库取低版本”去重后为 **12 个目标**。12 个目标对应低版本的首个正式 POM 均可在 `maven-releases` 获取。

本轮完成了以下工作：

1. 使用 CPF 鸿蒙化仓库的 `main-*-OH` 分支或发布 tag，不使用 GitHub 上游 `main/master` 作为最终构建源。
2. 构建配置中的 `maven-develop`、`maven-inner`、`maven-public`、`maven-hw` 内部依赖入口统一收敛到 `maven-releases`。Maven Central、Google Maven 和 Gradle Plugin Portal 仅用于公共 Gradle 插件解析。
3. 执行 OH Arm64/X64 编译或发布任务；旧版本没有 X64 目标时按实际存在的目标执行。
4. room3 缺失的 paging/SQLite/annotation/collection/CMP internal 构件已从 Nexus 精确镜像到任务专用本地 Maven，只用于本轮构建验证。
5. 所有改动仓库均完成 `git diff --check` 和本地 commit，未 push。
6. 修正首轮机械替换产生的重复 `maven-releases` 声明：直接删除非 release 仓库行，而不是用 release 行覆盖；修正内容已并入每个仓库唯一的构建配置提交。

最终状态为 **PASS_WITH_CAVEATS**：

- 11 个目标在对应的精确 OH 分支或 tag 上完成构建。
- datastore 的低版本 `1.3.0-alpha05-1.0.0` 在 releases 中已存在，但 CPF monorepo 没有对应源码 tag；本轮使用 `main-094969d9-OH` 当前的 `1.3.0-alpha05-1.1.0` 完成构建，并单独确认低版本 `1.0.0` 的 release POM 存在。
- haze 的 `v1.7.2-1.0.0` tag 只定义 OH Arm64 目标，没有 `compileKotlinOhosX64` 任务；该低版本以 Arm64 编译通过，当前 `1.1.0` 分支曾额外做过 X64 验证，但不属于本轮目标。

## 二、表格与分支级去重结果

### main-*-OH 分支选择

每个仓库存在多个 `main-*-OH` 分支时，只选择最低版本分支：

| 仓库 | 可选的 `main-*-OH` 分支 | 选择 |
| --- | --- | --- |
| atomicfu | `main-0.31.0-OH`、`main-0.33.0-OH` | `main-0.31.0-OH` |
| kotlinx-serialization | `main-1.9.1-SNAPSHOT-OH`、`main-1.11.0-OH` | `main-1.9.1-SNAPSHOT-OH` |
| kotlinx.coroutines | `main-1.10.2-OH`、`main-1.11.0-OH` | `main-1.10.2-OH` |
| okio | `main-3.16.4-OH`、`main-3.17.0-OH` | `main-3.16.4-OH` |
| kotlinx-datetime | `main-0.7.1-OH`、`main-0.8.0-OH` | `main-0.7.1-OH` |
| kotlinx-io | `main-0.9.0-OH`、`main-0.9.1-OH` | `main-0.9.0-OH` |
| arrow | `main-2.2.0-OH`、`main-2.2.3-OH` | `main-2.2.0-OH` |
| coil | `main-3.3.0-OH`、`main-3.5.0-OH` | `main-3.3.0-OH` |
| haze | 仅 `main-1.7.2-OH` | `main-1.7.2-OH` |
| androidx monorepo | `main-094969d9-OH`、`main-de4cda56...-OH` | `main-094969d9-OH` |

AndroidX 两条分支的版本对比：

| 分支 | datastore | room3 | sqlite |
| --- | --- | --- | --- |
| `main-094969d9-OH` | 1.3.0-alpha05-1.1.0 | 3.0.0-alpha01-1.1.0 | 2.7.0-alpha01-1.1.0 |
| `main-de4cda56...-OH` | 1.3.0 | 3.1.0-alpha02 | 2.8.0-alpha02 |

因此 AndroidX 选择 `main-094969d9-OH`。表格前 20 条中重复出现的库，同时按“低版本行”和“低版本 OH 分支”两层规则去重。

### 表格前 20 条去重结果

| 原表序号 | 目标库 | 采用版本 | 构建源码 | maven-releases 根 POM | 结果 |
| --- | --- | --- | --- | --- | --- |
| 1、2 | atomicfu | 0.31.0-1.0.0 | `main-0.31.0-OH` | 200 | PASS |
| 3、4 | kotlinx-serialization | 1.9.1-1.0.0 | `main-1.9.1-SNAPSHOT-OH` | 200 | PASS |
| 5、6 | kotlinx.coroutines | 1.10.2-1.0.0 | `main-1.10.2-OH` | 200 | PASS |
| 7、8 | okio | 3.16.4-1.0.0 | `main-3.16.4-OH` | 200 | PASS |
| 9、10 | kotlinx-datetime | 0.7.1-1.0.0 | `main-0.7.1-OH` | 200 | PASS |
| 11、12 | kotlinx-io | 0.9.0-1.0.0 | `main-0.9.0-OH` | 200 | PASS |
| 13 | androidx-datastore | 1.3.0-alpha05-1.0.0 | 低版本源码 tag 缺失；使用 `main-094969d9-OH` 当前 1.1.0 做补充构建 | 200 | PASS_WITH_CAVEAT |
| 14、15 | androidx-room3 | 3.0.0-alpha01-1.1.0 | `main-094969d9-OH` 的 `room3/room3` | 200 | PASS |
| 16、17 | androidx-sqlite | 2.7.0-alpha01-1.1.0 | `main-094969d9-OH` 的 `sqlite/sqlite` | 200 | PASS |
| 18 | arrow | 2.2.0-1.0.0 | `main-2.2.0-OH` | 200 | PASS |
| 19 | coil | 3.3.0-1.0.0 | `main-3.3.0-OH` | 200 | PASS |
| 20 | haze | 1.7.2-1.0.0 | tag `v1.7.2-1.0.0` | 200 | PASS（Arm64） |

未处理的高版本：

- atomicfu 0.33.0
- kotlinx-serialization 1.11.0
- kotlinx.coroutines 1.11.0
- okio 3.17.0
- kotlinx-datetime 0.8.0
- kotlinx-io 0.9.1
- androidx-room3 3.0.2
- androidx-sqlite 2.7.0

## 三、实际构建任务

### Kotlin 库

| 库 | OH 任务 | 结果 |
| --- | --- | --- |
| atomicfu | `:atomicfu:publishOhosArm64PublicationToMavenLocal` | SUCCESS |
| serialization | core/json/json-io/protobuf 的 OH Arm64 发布任务 | SUCCESS |
| coroutines | core/test 的 OH Arm64 发布任务 | SUCCESS |
| okio | `:okio:publishOhosArm64PublicationToMavenLocal` | SUCCESS |
| datetime | datetime OH Arm64、zoneinfo KMP metadata 发布 | SUCCESS |
| io | OH Arm64 聚合发布 | SUCCESS |
| arrow | annotations/atomic/autoclose/collectors/core/high-arity/eval/functions/fx-coroutines 的 OH Arm64 发布 | SUCCESS |
| coil | coil/coil-compose/coil-network-ktor3/coil-gif 的 OH Arm64 发布 | SUCCESS |
| haze 1.0.0 | haze/haze-materials 的 OH Arm64 编译 | SUCCESS |

### AndroidX

| 库 | 任务 | 结果 |
| --- | --- | --- |
| datastore 1.1.0（补充构建） | 官方 `scripts/build-ohos.sh`，KMP/iOS/Android/OH Arm64/OH X64 全量发布 | SUCCESS |
| room3-common | OH Arm64/X64 发布 | SUCCESS |
| room3-paging | OH Arm64/X64 发布 | SUCCESS |
| room3-runtime | OH Arm64/X64 发布 | SUCCESS |
| sqlite | OH Arm64/X64 发布 | SUCCESS |
| sqlite-framework | OH Arm64/X64 发布 | SUCCESS |
| sqlite-bundled | OH Arm64/X64 发布 | SUCCESS |

room3 最终聚合验证的 agent-run task id：`maven-release-room3-final`，退出码 0。

## 四、room3 本地依赖补发

room3 是 12 个目标中唯一因 release 依赖闭包不完整而需要本地补件的目标。

| 本地 Maven 坐标 | 来源仓库 | 用途 |
| --- | --- | --- |
| `androidx.paging:paging-common:3.5.0-dev22-0.1.1` | `maven-inner` | room3 runtime/paging |
| `androidx.paging:paging-common:3.5.0-dev22-0.1.4` | `maven-inner` | room3 runtime/paging |
| `androidx.sqlite:sqlite:2.7.0-0.1.0-03` | `maven-develop` | room3 runtime |
| `androidx.sqlite:sqlite-framework:2.7.0-0.1.0-03` | `maven-develop` | room3 runtime |
| `androidx.sqlite:sqlite-async:2.7.0-0.1.0-03` | `maven-develop` | room3 runtime/paging |
| `androidx.annotation:annotation:1.10.0-dev22-0.1.0` | `maven-develop` | room3 SQLite 依赖 |
| `androidx.annotation:annotation:1.10.0-0.1.0-03` | `maven-develop` | room3 SQLite 依赖 |
| `androidx.collection:collection:1.6.0-0.1.0-04` | `maven-develop` | room3 runtime |
| `org.jetbrains.compose.annotation-internal:annotation:1.9.2-1.1.0-31` | `maven-develop` | room3 OH 内部依赖 |
| `org.jetbrains.compose.collection-internal:collection:1.9.2-1.1.0-31` | `maven-develop` | room3 OH 内部依赖 |
| `androidx.arch.core:core-common:2.2.0` | Google Maven | paging 传递依赖 |

上述构件都包含 Nexus 上同版本可获取的全部 root、OH Arm64、OH X64、POM、Module Metadata、来源包和校验文件。没有向任何远端 Maven 仓库上传。

### 版本号处理说明

本地 Maven 不受远端 release 仓库“不可覆盖”限制，因此本轮保留原坐标进行兼容性验证，能够直接证明现有 NuGet/Nexus 预构建件的依赖闭包可闭合。

正式上线时：

- 如果只是把 develop/inner 中**字节完全一致**的缺失构件补到 releases，原版本号可以保留，因为 releases 中原本不存在该坐标。
- 如果修改了源码、POM 或 Module Metadata，则必须递增版本号，不能覆盖已有 releases 构件。

## 五、构建配置改动

所有目标的内部依赖仓库都改为 `https://maven.eazytec-cloud.com/nexus/repository/maven-releases/`：

- 关闭 `maven-develop`
- 关闭 `maven-inner`
- 关闭 `maven-public`
- 关闭 `maven-hw`
- 移除 AndroidX playground 构建中的全局 `mavenLocal`

公共 Gradle 插件仍允许从 Maven Central、Google Maven、JetBrains 仓库和 Gradle Plugin Portal 获取；这些仓库不参与目标三方库的运行时依赖验收。

room3 额外支持 `TASK_LOCAL_MAVEN` 环境变量，用于在本地验证时显式加入任务专用 Maven 目录。未设置该变量时，不会引入本地替代仓库。

### 仓库声明去重修正

首轮把 `maven-public`、`maven-develop`、`maven-inner`、`maven-hw` 机械替换为 `maven-releases`，在部分文件中产生了相邻的重复 `maven-releases` 声明：原 `maven-public` 行被改写成了第二个 `maven-releases`，而不是被删除。

第二轮已改为直接删除非 release 仓库声明，只保留原有的 `maven-releases` 条目；AndroidX 中相邻的相同 repository 块也已一并清理。修正后：

- 11 个仓库的去重修正已合并进唯一一条 `build: restrict dependency resolution to maven releases` 提交；atomicfu 的两处 release 声明位于不同作用域，不属于相邻重复，保持原单条提交。
- 所有被修正文件仍至少保留一个 `maven-releases` 入口。
- `git diff --check` 通过，全部目标仓库保持 clean。
- 历史整理前，去重后重新执行了 okio OH Arm64 与 room3 OH Arm64/X64 发布任务，agent-run task `maven-release-okio-dedup-verify`、`maven-release-room3-oh-dedup-verify` 均退出码 0。12 个目标的完整构建证据采集于首轮配置；第二轮只删除了语义相同的重复仓库项，没有改变依赖来源集合。

### 普通仓库形式

原 `worktrees/` 下的 linked worktree 已全部移除。9 个 Kotlin 库直接使用 `repos/<name>` 的普通 clone；3 个 AndroidX 目标从本地对象库重新 clone 为 `repos/androidx-*` 普通仓库，并保留 `datastore`、`room3`、`sqlite` 稀疏检出。每个目标仓库的 `.git` 是目录，`git worktree list` 只显示自身，不再包含 linked worktree。转换只改变工作目录形式，目标分支 commit 未变化。

## 六、本地提交（每个仓库一条）

| 普通仓库目录 | 本地验证分支 | commit |
| --- | --- | --- |
| `repos/kotlinx-atomicfu-0.31.0` | `maven-release-local-verification` | `84f54730e048` |
| `repos/kotlinx-serialization-1.9.1` | `maven-release-local-verification` | `3feb0d2464d5` |
| `repos/kotlinx-coroutines-1.10.2` | `maven-release-local-verification` | `11710b352d6f` |
| `repos/okio-3.16.4` | `maven-release-local-verification` | `085061aeb69f` |
| `repos/kotlinx-datetime-0.7.1` | `maven-release-local-verification` | `02cc6a9b493e` |
| `repos/kotlinx-io-0.9.0` | `maven-release-local-verification` | `fd72594f2695` |
| `repos/arrow-2.2.0` | `maven-release-local-verification` | `55fc67617b77` |
| `repos/coil-3.3.0` | `maven-release-local-verification` | `e01859616664` |
| `repos/haze-1.7.2` | `maven-release-local-verification` | `65f0b418b80a` |
| `repos/androidx-datastore-1.3.0-alpha05` | `maven-release-local-verification-datastore` | `4a80be1c08ea` |
| `repos/androidx-room3-3.0.0-alpha01` | `maven-release-local-verification-room3` | `ce3348d311d8` |
| `repos/androidx-sqlite-2.7.0-alpha01` | `maven-release-local-verification-sqlite` | `a27fdcd470be` |

每个验证分支均以对应低版本 `main-*-OH` 分支或低版本 tag 的 HEAD 为起点，并且相对起点只保留一条构建配置提交；该提交同时包含“限制仓库来源”和“删除重复 release 声明”两项改动。本次历史整理未重新执行构建验证，合并前后每个分支的 tree hash 保持一致，说明代码内容没有变化。所有目标仓库均为独立普通 Git 仓库，当前均切换到对应验证分支且保持 clean，均未 push。

## 七、产物核验

本地 Maven 中已确认存在：

- `org.jetbrains.kotlinx:atomicfu-ohosarm64:0.31.0-1.0.0`
- `org.jetbrains.kotlinx:kotlinx-serialization-core-ohosarm64:1.9.1-1.0.0`
- `org.jetbrains.kotlinx:kotlinx-coroutines-core-ohosarm64:1.10.2-1.0.0`
- `com.squareup.okio:okio-ohosarm64:3.16.4-1.0.0`
- `org.jetbrains.kotlinx:kotlinx-datetime-ohosarm64:0.7.1-1.0.0`
- `org.jetbrains.kotlinx:kotlinx-io-core-ohosarm64:0.9.0-1.0.0`
- `io.arrow-kt:arrow-core-ohosarm64:2.2.0-1.0.0`
- `io.coil-kt.coil3:coil-ohosarm64:3.3.0-1.0.0`
- `dev.chrisbanes.haze:haze-ohosarm64:1.7.2-1.1.0`（补充构建）
- `androidx.datastore:datastore-ohosarm64:1.3.0-alpha05-1.1.0`（补充构建）
- `androidx.room3:room3-common/paging/runtime-ohosarm64:3.0.0-alpha01-1.1.0`
- `androidx.sqlite:sqlite/sqlite-framework/sqlite-bundled-ohosarm64:2.7.0-alpha01-1.1.0`

本地 Maven 当前约 106 MB。

## 八、限制与风险

1. **datastore 精确低版本源码不可复现**：`1.3.0-alpha05-1.0.0` 的 release POM 存在，但 CPF monorepo 未发现对应 tag。当前分支 `1.1.0` 构建通过只能证明当前源码可构建，不能替代 1.0.0 源码逐行核验。
2. **haze 低版本只有 Arm64**：`v1.7.2-1.0.0` 没有 OH X64 编译任务，不能宣称该 tag 已通过 X64。
3. **Maven/Nexus TLS 握手不稳定**：本轮多次遇到服务端提前终止 TLS。构建通过重试完成；网络失败不计作依赖缺失。
4. **本地补件不是生产发布**：本地 Maven 中的候选构件仍需按正式流程进入 releases，或在修改依赖声明后递增版本重新发布。
5. **未执行 HAP/设备验证**：本任务只验证库源码和 OH klib 发布任务，不涉及应用 HAP 安装或运行。

## 九、复现入口

构建辅助脚本：

- `scripts/run-gradle-repo.sh`
- `scripts/run-androidx-oh-build.sh`
- `scripts/mirror-nexus-assets.sh`

任务专用 init 脚本：

- `init/release-only.init.gradle`
- `init/androidx-ci-output.init.gradle`

最终日志位于：

`/Users/jinshuo/Desktop/Workspace/Third_Libs/maven_release_deps_check/artifacts/logs/`

