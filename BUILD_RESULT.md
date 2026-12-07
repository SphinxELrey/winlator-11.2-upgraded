# Winlator 11.2-upgraded — 构建结果（BUILD_RESULT.md）

日期：2026-12-07
仓库：https://github.com/SphinxELrey/winlator-11.2-upgraded（公开库，新建）
本地源码：`~/workspace/winlator-reverse/build-11.2-upgraded/`（本地 HEAD `55d2d59`）

## 状态：Run #1 已跑完，失败（setup-android 步骤过时，见下方“Run #1 结果”一节）。没有编出 APK，待修 workflow 后重跑。

### 已完成

- 仓库已创建（201，`SphinxELrey/winlator-11.2-upgraded`）。
- 944 / 945 个文件已推到 `main`，逐文件核对 blob SHA：**944 个全对，无多余文件**。
  其中 `rootfs.tzst`（65MB）按 CHANGES.md 的分包方案存为 4 个 16MB 分包
  （`rootfs.tzst.part00`~`part03`），拼回后 SHA256 与原文件一致。
- 改动内容（见 CHANGES.md）：Box64 0.4.4→0.4.5、DXVK 2.4.1→2.6.1、
  VKD3D 2.14.1→3.0b（均已配好 assets 里的 `.tzst`）、versionCode 33→34、
  versionName `11.2-upgraded`。

### 卡住的地方：只差 `.github/workflows/android.yml` 一个文件

- 该文件在 GitHub 上不存在，本地有现成的文件：
  `~/workspace/winlator-reverse/build-11.2-upgraded/.github/workflows/android.yml`
  （876 字节，ubuntu-latest + Temurin JDK 17 + SDK android-35 + NDK r24 +
  `./gradlew assembleDebug`，产物 `app-debug.apk`）。
- 推不上去的原因：当前 GitHub PAT 没有 `workflow` 权限。
  GitHub 对 `.github/workflows/` 下的文件写入要求 `workflow` scope，
  没有时返回 404 Not Found（已用 helper 的 put-file 复核过一次，同样 404，
  不是偶发）。同理，`git/refs` 的写入接口也返回 404，所以也不能用
  git objects API 的方式移动 main 引用——改动是逐文件经 Contents API
  推上去的，历史因此是 900 多个单文件提交，而不是本地的单个提交。
- 另外：经 git objects API 建好的完整树提交 `1a428c70`
  （基于旧本地提交 `6b36906`，不含后来补的 workflow 重组步骤和 CHANGES.md
  分包说明）目前在 GitHub 上是孤儿提交，未被任何引用指向，可忽略。

### 下一步（需要主代理 / 用户做）

把 `.github/workflows/android.yml` 这一个文件放到仓库 `main` 分支
（任选其一）：

1. 用主代理的 GitHub MCP `push-files` 工具推这一个文件；或
2. 用户在 GitHub 网页上打开仓库 → Add file → Upload files，上传本地
   `~/workspace/winlator-reverse/build-11.2-upgraded/.github/workflows/android.yml`。

2026-12-07 09:47 主代理已试第 1 条：`push-files` 返回 403 Resource not accessible by integration（读文件正常，写树被拒）；PAT 那条路之前也已确认缺 `workflow` scope，写 `.github/workflows/` 返回 404。所以只剩第 2 条：用户在浏览器里手动上传这一个文件。

文件一落地，`on: push` 会自动触发 Android CI，约 10–20 分钟跑完。
跑完后在仓库 Actions 页下载 artifact `winlator-11.2-upgraded-debug`，
即 `app-debug.apk`，再按下面核对。

### 跑完后的核对清单（待做）

- 文件：`Winlator-11.2-upgraded.apk`（下载后放
  `~/workspace/winlator-reverse/build-11.2-upgraded/`）。
- `unzip -l` 能列出内容；Manifest 里 versionCode 是 34、
  versionName 是 `11.2-upgraded`、包名仍是 `com.winlator`。
- 注意：重签名后与官方版签名不同，装之前须先卸载官方 11.2（容器数据会丢，先备份）。

## Run #1 结果（2026-12-07 10:05 CST 查到，已结束）

- Run #1：https://github.com/SphinxELrey/winlator-11.2-upgraded/actions/runs/47733096528
- Head SHA `14d8674`（用户把 workflow 文件移到 `.github/workflows/android.yml` 的那次提交），2026-12-07 02:04:23Z 触发，02:04:44Z 结束，只跑了 21 秒，结论 **failure**。
- 失败步骤：第 4 步 `Set up Android SDK`（`android-actions/setup-android@v3`）；第 1–3 步成功，第 5–8 步全部 skipped，**没有编出 APK，artifact 数量 0**。

### 失败原因（已从日志核实）

`setup-android@v3` 默认要装的包是 `tools platform-tools`，其中 `tools` 这个包在现在的 Android SDK 仓库里已经不存在了。日志原话：`Warning: Failed to find package 'tools'`，随后 `sdkmanager` 以 exit code 1 退出，整个 step 失败。不是缺依赖、不是内存、不是 rootfs 拼回那步（那步根本没跑到），也不是代码问题——是 workflow 里用的这个 setup-android 步骤本身过时了。

完整失败段落已存 `build-log.txt`（该步日志最后 40 行）。

### 修复判断（只分析，未动手重跑）

能修，而且是一处小改：删掉 `Set up Android SDK` 这一步（`ubuntu-latest` 自带 Android SDK，日志里能看到预装的 cmdline-tools 20.0），只留后面的 `Install SDK packages` 那步自己装 `platform-tools`、`platforms;android-35`、`build-tools;35.0.0`、`ndk;24.0.8215888`、`cmake;3.22.1`。或者把 setup-android 的包改成只装 `platform-tools`。改完推上去会触发 Run #2，预计仍是 10–20 分钟。修哪个、谁来推，等主代理决定——本次按任务要求没有自己再推代码重跑。

### 附：本轮遇到的 API 限制（已实测）

- `git push` HTTPS 不能用 PAT surrogate（GitHub 报密码认证不支持）。
- git blobs API 拒绝 65MB 单个 blob（422 too large）；本机到 api.github.com
  上传约 0.5MB/s，大请求会超过令牌有效期报 401。
- Contents API 并行写同一分支会 409 冲突，必须串行推。
- git/refs 写入、`merges` API、`.github/workflows/` 写入均被拒
  （404 / 403），与该 PAT 的权限范围有关。

## Run #2 结果（2026-12-07 10:07 CST 查到，已结束）

- Run #2：https://github.com/SphinxELrey/winlator-11.2-upgraded/actions/runs/47733404315
- Head SHA `8d5d066`（删掉过时的 setup-android 步骤的那次提交），2026-12-07 02:07:07Z 触发，02:07:22Z 结束，只跑了 15 秒，结论 **failure**。
- 失败步骤：第 4 步 `Install SDK packages`；第 1–3 步成功，第 5–8 步全部 skipped，**没有编出 APK，artifact 数量 0**。

### 失败原因（已从日志核实）

`sdkmanager: command not found`，exit code 127。Run #1 的修复删掉了 `android-actions/setup-android@v3` 这一步，但正是这一步把 sdkmanager 放进 PATH（Run #1 日志里能看到它调用的是 `/usr/local/lib/android/sdk/cmdline-tools/16.0/bin/sdkmanager`）。步子删了，裸 `sdkmanager` 就找不到了。不是代码问题、不是内存、不是 rootfs 拼回那步（根本没跑到）。

完整失败段落已存 `build-log-run2.txt`，全部日志在 `run2-logs/`（9 个文件）。

### 修复判断（只分析，未动手推代码重跑）

能修，一处小改：在 workflow 的 `Install SDK packages` 那步开头先 `export PATH="$ANDROID_SDK_ROOT/cmdline-tools/latest/bin:$PATH"`，再跑原来的两条 sdkmanager 命令。不要把 setup-android@v3 原样加回来——那会带回 Run #1 的 `tools` 包已不存在的失败。改完推上去触发 Run #3，预计仍是 10–20 分钟。修不修、谁来推，等主代理决定。

## Run #3 结果（2026-12-07 10:18 CST 查到，已结束）

- Run #3：https://github.com/SphinxELrey/winlator-11.2-upgraded/actions/runs/47733642409
- Head SHA `a4f3815`（Install SDK packages 那步开头加 export PATH 的那次提交），2026-12-07 02:09:15Z 触发，02:11:46Z 结束，只跑了约 2 分 31 秒，结论 **success**。
- Artifact：`winlator-11.2-upgraded-debug`，234,838,988 字节，已下载并解开。

### APK 核对（全部通过）

- 文件：`Winlator-11.2-upgraded.apk`，235,709,614 字节
- SHA256：`00586962a402850fc2e27b74e7d5c22db026bfc7b4acac5324839b38e3f58b19`
- `unzip -l` 正常列出 986 个文件，未压缩共 247,100,566 字节
- Manifest（androguard 核实）：包名 `com.winlator`，versionCode **34**，versionName **11.2-upgraded**，minSdk 26，targetSdk 28，4 个 Activity
- 升级内容都在包里：`assets/box64/box64-0.4.5.tzst`、`assets/dxwrapper/dxvk-2.6.1.tzst`、`assets/dxwrapper/vkd3d-3.0b.tzst`；旧版 0.4.4 / 2.4.1 / 2.14.1 也保留在包里作 fallback
- `assets/rootfs.tzst` 已在构建时由 4 个分包拼回，65,254,618 字节

### 注意

- 本包 235.7MB，比官方原版 157MB 大，因为 `rootfs.tzst.part00`~`part03` 四个分包也被一起打进了 APK（它们是仓库里的源文件，构建时拼回 rootfs.tzst 后分包本身没有删）。不影响安装和运行，只是包大了约 65MB；下次想瘦身可在 workflow 的拼回步骤后加一行删分包。
- 下载 artifact 时遇到过一个坑：urllib 自动跟随 302 跳转会把认证头带到存储域名上导致 401。已修好 `check_run3.py`（手动捕获跳转、用无认证请求取文件），以后查 run / 下 artifact 直接用它。
- `/tmp` 是 512MB tmpfs，解压 235MB 的 zip 时一度塞满导致 `unzip` 报错。已改到 workspace 里解压，`/tmp` 里的 zip 已删。

## 状态更新

- **APK 已编出并核实，任务完成。** 文件在 `~/workspace/winlator-reverse/build-11.2-upgraded/Winlator-11.2-upgraded.apk`。
- 未动用户手机，未改原 APK `~/workspace/apps/Winlator_11.2.apk`，未动 `source/` 和 `source-11.2/`。
- 提醒用户：升级版签名和官方版不同，装之前先备份容器数据，再卸载官方 11.2 后安装；真机帧率仍未实测。

## v2 顶配版（2026-12-07，用户实测 v1“没什么明显提升”后要求上顶配，游戏《降临战纪》）

### v2 改动（见 CHANGES.md 末尾“v2 顶配版”一节）

- DXVK 2.6.1 → **3.2**：上游 doitsujin/dxvk v3.2 tar.gz（SHA 已验）按 system32/syswow64 布局重打 `dxvk-3.2.tzst`（8.46MB），旧版保留。
- Turnip 26.2.0 → **26.3.0**：The412Banner/Banners-Turnip `v26.3.0-20261015-r7` A8xx 包（Mesa 26.3.0-devel，Vulkan 1.4.363，SHA 已验）按 26.2.0 布局重打 `turnip-26.3.0.tzst`（2.09MB），旧版保留。
- VKD3D-Proton 3.0b → **3.2**：上游 v3.2 tar.zst 按 3.0b 布局重打 `vkd3d-3.2.tzst`（4.57MB），旧版保留。
- versionCode 34 → **35**，versionName `11.2-upgraded` → **11.2-top**。
- CPU 一侧：Box64 保持 0.4.5。上游最新正式版仍是 0.4.4，index 最高 0.4.5；从 master 自编无法验证（本机无 qemu-aarch64，仓库里找不到作者的编译参数），按“核实不了就别硬上”没做。默认预设已是 PERFORMANCE 最快档，dynarec 参数无可再调。Wine 10.10 烘在 rootfs 里动不了。
- 瘦身没做：workflow 文件走 API 写不进去，分包仍会打进 APK，v2 包仍偏大。

### 状态：已推送并编出，Run #10 成功（2026-12-07 10:46 CST 查到）

- 7 个文件已串行经 PAT Contents API 推到 main，7 个 blob SHA 与本地逐个核对全对
  （DefaultVersion.java `dffbf2e`、build.gradle `ff60eaf`、turnip-26.3.0.tzst
  `6410dc7`、vkd3d-3.2.tzst `cb28119`、dxvk-3.2.tzst `2900726`、
  CHANGES.md `ecc844f`、BUILD_RESULT.md `ea1ca68`）。
  注意：7 次推送各触发一次 Actions run（Run #4–#10），只取最后一次
  （head `ea1ca68`，含全部 v2 改动）的产物，中间几跑的 APK 不完整，不要用。
- Run #10：https://github.com/SphinxELrey/winlator-11.2-upgraded/actions/runs/47737183832
  Head SHA `ea1ca68`，2026-12-07 02:40:26Z 触发，02:42:22Z 结束，约 1 分 56 秒，结论 **success**。
  Artifact：`winlator-11.2-upgraded-debug`，249,968,014 字节，已下载。

### APK 核对（全部通过）

- 文件：`Winlator-11.2-top.apk`，250,834,094 字节
- SHA256：`6c4e6c88b17ef07f3a2eb092eaa1f56143064422a4fd331cde274df443f068c8`
- `unzip -l` 正常列出 989 个文件，未压缩共 262,227,478 字节
- Manifest（androguard 核实）：包名 `com.winlator`，versionCode **35**，versionName **11.2-top**，minSdk 26，targetSdk 28，4 个 Activity
- 新升级内容都在包里，尺寸与本地重打的文件逐字节一致：
  `assets/dxwrapper/dxvk-3.2.tzst`（8,459,919）、
  `assets/graphics_driver/turnip-26.3.0.tzst`（2,093,803）、
  `assets/dxwrapper/vkd3d-3.2.tzst`（4,573,222）；
  旧版 2.6.1 / 2.4.1、26.2.0、3.0b / 2.14.1、Box64 0.4.5 / 0.4.4 也保留在包里作 fallback
- `assets/rootfs.tzst` 已在构建时由 4 个分包拼回，65,254,618 字节（与 v1 一致）
- 包比 v1 大（250.8MB vs 235.7MB）：DXVK 3.2 的 DLL 本身更大，且 rootfs 分包瘦身没做成（见 CHANGES.md v2 一节）

### 提醒

- 未动用户手机，未改原 APK `~/workspace/apps/Winlator_11.2.apk`，未动 `source/` 和 `source-11.2/`，v1 的 `Winlator-11.2-upgraded.apk` 原样保留。
- 升级版签名和官方版不同，装之前先备份容器数据，再卸载旧版后安装；真机帧率仍未实测。
- 对《降临战纪》（RPG Maker 游戏）的诚实预期：瓶颈主要在 CPU / nw.js 一侧，GPU 侧三件套升级帮助可能有限，不承诺大提升。

待推文件（7 个，串行经 PAT Contents API 推，workflow 不动）：

1. `app/src/main/java/com/winlator/core/DefaultVersion.java`（TURNIP 26.3.0、VKD3D 3.2、MAJOR_DXVK 3.2）
2. `app/build.gradle`（versionCode 35、versionName 11.2-top）
3. `app/src/main/assets/dxwrapper/dxvk-3.2.tzst`（8.46MB，SHA256 `5da40c5bb16a85b284f03839d0cd040bb3b575c883cb0ebf28ecdfc1a69c3251`）
4. `app/src/main/assets/graphics_driver/turnip-26.3.0.tzst`（2.09MB，SHA256 `acaba428e15209de65fc1241782863899607fc43791cf45afe2d8a98c8ba3591`）
5. `app/src/main/assets/dxwrapper/vkd3d-3.2.tzst`（4.57MB，SHA256 `741953343989d170118c0c28ef8c181d770c3b1e439bf815457171ca5fa29fee`）
6. `CHANGES.md`（已追加 v2 一节）
7. `BUILD_RESULT.md`（本文件）

## v3：Box64 自编 master 版（2026-12-07，用户明确要求自己编一个）

### v3 改动（见 CHANGES.md 末尾“v3”一节）

- Box64 0.4.5 → **master-20261207**：ptitSeb/box64 master 自编，commit `76a690cf67ccdfd45900751873d972954001b12c`（2026-12-03）。
  上游 release.yml 的 ANDROID_GLIBC 配方，GCC 13.3 交叉编译，`WINLATOR_GLIBC=1 + ARM_DYNAREC=1 + BAD_SIGNAL=1`，Release，约 18 分钟编完。
  两处自己的选择：平台调优用 `-DSDORYON1=1`（armv8.6-a，8 Elite 的子集）代替配方的通用 ARM64；patchelf 的 INTERP/RUNPATH 照参考二进制原样复制。
- versionCode 35 → **36**，versionName `11.2-top` → **11.2-top-cpu**。
- 本地验证（qemu-aarch64-static）：aarch64 ELF、NEEDED 与参考二进制相同、最大 glibc 2.39 与 rootfs 一致、`box64 --version` 正常、x86_64 静态 hello 程序跑通（退出码 42）、Dynarec 已启用。真机未验证。
- 新包 `box64-master-20261207.tzst`（4,684,687 字节），布局与参考包一致；0.4.5 / 0.4.4 保留作 fallback。

### 待推文件（5 个，串行经 PAT Contents API 推，workflow 不动）

1. `app/src/main/assets/box64/box64-master-20261207.tzst`（4.68MB）
2. `app/src/main/java/com/winlator/core/DefaultVersion.java`（BOX64 master-20261207）
3. `app/build.gradle`（versionCode 36、versionName 11.2-top-cpu）
4. `CHANGES.md`（已追加 v3 一节）
5. `BUILD_RESULT.md`（本文件）

### 状态：已推送并编出，Run #16 成功（2026-12-07 11:25 CST 查到）

- 5 个文件已串行经 PAT Contents API 推到 main，关键 blob SHA 与本地逐个核对全对
  （box64-master-20261207.tzst `f023ebf`、DefaultVersion.java `dee375d`；
  其余三个文件推送返回 200，main HEAD 为最后一次推送）。
  注意：5 次推送各触发一次 Actions run（Run #12–#16），只取最后一次
  （head `a1d0089`，含全部 v3 改动）的产物，中间几跑的 APK 不完整，不要用。
- Run #16：https://github.com/SphinxELrey/winlator-11.2-upgraded/actions/runs/47741973150
  Head SHA `a1d0089`，2026-12-07 03:22:46Z 触发，约 2 分钟，结论 **success**。
  Artifact：`winlator-11.2-upgraded-debug`，254,603,685 字节，已下载
  （下载时注意：urllib 自动跟随 302 会把认证头带到存储域名导致 401，
  已改成手动取 Location 再无认证下载；脚本在 `/tmp/box64-work/check_runs.py`）。

### APK 核对（全部通过）

- 文件：`Winlator-11.2-top-cpu.apk`，255,468,079 字节
- SHA256：`7304cfb65e4bf2ae4588b249d0ba6b1bf34f35de8308b89b954d0ebc632d2073`
- `unzip -l` 正常列出 990 个文件，未压缩共 266,912,185 字节
- Manifest（androguard 核实）：包名 `com.winlator`，versionCode **36**，versionName **11.2-top-cpu**，minSdk 26，targetSdk 28，4 个 Activity
- 新 Box64 在包里，尺寸与本地重打的文件逐字节一致：
  `assets/box64/box64-master-20261207.tzst`（4,684,687）；包里的二进制
  SHA256 前 16 位 `79793e4c7c8d0d5f`，与本地编出并 patchelf 后的二进制一致；
  旧版 0.4.5 / 0.4.4 也保留在包里作 fallback
- `assets/rootfs.tzst` 已在构建时由 4 个分包拼回，65,254,618 字节（与 v1/v2 一致）
- 其余 v2 内容都在：DXVK 3.2、Turnip 26.3.0、VKD3D 3.2

### 提醒

- 未动用户手机，未改原 APK `~/workspace/apps/Winlator_11.2.apk`，未动 `source/` 和 `source-11.2/`，v1/v2 的 APK 原样保留。
- 升级版签名和官方版不同，装之前先备份容器数据，再卸载旧版后安装。
- **新 Box64 未在真机验证过**：只在 qemu 下验证了启动和 x86_64 程序运行。
  如果游戏打不开，在容器设置里把 Box64 切回 0.4.5。
- 对《降临战纪》（RPG Maker 游戏）的诚实预期：Box64 是 CPU 侧升级，
  比 GPU 三件套更对症，但别指望翻倍，真机实测为准。
