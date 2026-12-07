# Winlator 11.2 升级版 — 改动清单（CHANGES.md）

基线：winlator-app commit `a030f552f452158a2db64fdb32b490fa19c0b48d`
（2026-09-14，“Bump version code to 33”，真 11.2 源码，见
`~/workspace/winlator-reverse/source-reverse-addendum.md` 第 8 节）。
本目录是该源码的副本，原件在 `~/workspace/winlator-reverse/source-11.2/` 未动。

目标：只改 App 层默认值，不碰 Wine / Box64 / Mesa 源码重编。
手机：Redmi K90（骁龙 8 Elite + Adreno 830），游戏 ADV / SLG / RPG。

## 版本核实（2026-12-07 拉取，决定了下面每项能不能升）

组件下载地址是 `https://raw.githubusercontent.com/brunodev85/winlator/main/installable_components/<类型>/index.txt`
（`GeneralComponents.java:28` 与 `:334`），每类一个 `index.txt`。
实测各 `index.txt` 内容：

| 组件 | 11.2 内置默认 | index 里最高 | 上游最新 | 结论 |
|---|---|---|---|---|
| Box64 | 0.4.4 | **0.4.5** | 0.4.4（2026-08-02，ptitSeb/box64 最新 release） | 能升到 0.4.5（index 里的 0.4.5 是作者从 Box64 master 打的包，比上游 release 还新） |
| DXVK | 2.4.1 | **2.6.1** | 3.2（2026-11-26，doitsujin/dxvk） | 能升到 2.6.1；**3.2 升不上去**（index 里没有，仓库里也没有 3.x 的包；要升 3.2 得自己把上游 `dxvk-3.2.tar.gz` 的 DLL 按 Winlator 的 `system32` / `syswow64` 布局重打成 `.tzst`，本次不做——见“没做的事”） |
| VKD3D-Proton | 2.14.1 | **3.0b** | 3.2（2026-12-04） | 能升到 3.0b（index 里的最高版，带 `b` 是作者打的 beta 包） |
| Turnip | 26.2.0 | 26.0.3 | Mesa 26.3.1（社区 A8xx 构建，如 StevenMXZ V37） | **不能升**：index 最高 26.0.3 比内置 26.2.0 还低，升了是降级；上游 26.3.1 的社区包是 AdrenoTools `.zip`，不是 Winlator `.tzst` 格式，也不能直接塞进 `DefaultVersion`。保持 26.2.0 |
| Wine | 10.10 | —（不在 index 里，随 rootfs 内置） | 11.0 / 11.23 | 不动，等新版 Winlator 或换 fork |

关键机制（读代码核实的，不是猜的）：`GeneralComponents.extractFile()` 里，
默认值是“内置组件”——首次启动时直接从 APK 的 `assets/` 里解
`assets/<文件夹>/<类型>-<版本号>.tzst`（`GeneralComponents.java:205-216`）。
所以**光改 `DefaultVersion` 的数字会把首次安装弄坏**（新版本号在 `assets/` 里
找不到文件）；必须同时把对应版本的 `.tzst` 文件放进 `assets/` 才算改完。
下面第 1–3 项都是“改数字 + 补 assets 文件”成对做的。

## 改动 1 — Box64 默认 0.4.4 → 0.4.5

- 文件：`app/src/main/java/com/winlator/core/DefaultVersion.java:8`
- 改前：`public static final String BOX64 = "0.4.4";`
- 改后：`public static final String BOX64 = "0.4.5";`
- 配套 assets：新增 `app/src/main/assets/box64/box64-0.4.5.tzst`（4.4MB，
  下载自 `raw.githubusercontent.com/brunodev85/winlator/main/installable_components/box64/box64-0.4.5.tzst`，
  已解开核实：仅含 `./usr/local/bin/box64` 一个文件，字符串含 `Box64 v0.4.5`，
  ARM64 ELF，解释器是 rootfs 的 glibc ld，与 0.4.4 包结构一致）。
  旧文件 `box64-0.4.4.tzst` 保留在 `assets/` 里不删。
- 为什么：所有 x86 代码都经 Box64 翻译，0.4.5 是作者提供的最新包；新容器默认
  就用它，不用每次手动下载切换。
- 回退：容器设置里把 Box64 版本切回 0.4.4 即可（0.4.4 仍是内置组件；
  也可以把 `DefaultVersion.BOX64` 改回 `"0.4.4"` 再编一版）。

## 改动 2 — DXVK 默认 2.4.1 → 2.6.1

- 文件：`app/src/main/java/com/winlator/core/DefaultVersion.java:21`
- 改前：`public static final String MAJOR_DXVK = "2.4.1";`
- 改后：`public static final String MAJOR_DXVK = "2.6.1";`
- 配套 assets：新增 `app/src/main/assets/dxwrapper/dxvk-2.6.1.tzst`（4.5MB，
  下载自 `.../installable_components/dxvk/dxvk-2.6.1.tzst`，已解开核实：
  13 个成员，`system32/` 与 `syswow64/` 各一套 `d3d8/d3d9/d3d10core/d3d11/dxgi.dll`，
  与 2.4.1 包布局完全一致）。旧文件 `dxvk-2.4.1.tzst` 与 `dxvk-1.10.3.tzst`
  （小版本 fallback，`MINOR_DXVK` 未动）都保留。
- 为什么：D3D9/10/11 游戏走 DXVK，2.6.1 是作者提供的最新包；2.4.1 → 2.6.1
  跨了 2.5、2.6 两个版本的上游修复。只影响 Turnip / Vulkan ≥ 1.3 的路径
  （`DefaultVersion.DXVK()` 的判断逻辑未动），低 Vulkan 版本仍走 1.10.3。
- 回退：容器设置里把 DXVK 版本切回 2.4.1 即可（仍是内置组件）。

## 改动 3 — VKD3D-Proton 默认 2.14.1 → 3.0b

- 文件：`app/src/main/java/com/winlator/core/DefaultVersion.java:16`
- 改前：`public static final String VKD3D = "2.14.1";`
- 改后：`public static final String VKD3D = "3.0b";`
- 配套 assets：新增 `app/src/main/assets/dxwrapper/vkd3d-3.0b.tzst`（3.9MB，
  下载自 `.../installable_components/vkd3d/vkd3d-3.0b.tzst`，已解开核实：
  7 个成员，`system32/` 与 `syswow64/` 各一套 `d3d12/d3d12core.dll`，
  与 2.14.1 包布局一致）。旧文件 `vkd3d-2.14.1.tzst` 保留。
- 为什么：只影响 D3D12 游戏；2.14.1 → 3.0b 是 index 里能拿到的最高版。
  注意 `3.0b` 带 `b`，是作者打的 beta 包，未在真机上验证过 D3D12 游戏；
  用户的 ADV / SLG / RPG 大多是 D3D9–11，走 DXVK，不受这项影响。
- 回退：容器设置里把 VKD3D 版本切回 2.14.1 即可（仍是内置组件；
  也可以直接把 `DefaultVersion.VKD3D` 改回 `"2.14.1"` 再编一版）。

## 改动 4 — 标明这是升级版（versionCode / versionName）

- 文件：`app/build.gradle:11-12`
- 改前：`versionCode 33` / `versionName "11.2"`
- 改后：`versionCode 34` / `versionName "11.2-upgraded"`
- 为什么：让这个包在系统里能与官方 11.2 区分开；versionName 只显示在
  “关于”里，没有代码拿它做版本比较（全文 grep 核实过）。
- 注意：Debug 包用默认 debug key 签名，与官方包签名不同，手机上必须先
  卸载官方 11.2 才能装，容器与存档会丢——装之前先在 Winlator 内备份容器。

## 改动 5 — CI 构建内存（仅影响编译，不影响运行）

- 文件：`gradle.properties`，末尾新增一行 `org.gradle.jvmargs=-Xmx4g`
- 为什么：真 11.2 的 `gradle.properties` 里没有 `jvmargs`（11.1 有 `-Xmx2048m`）；
  GitHub Actions 免费 runner 是 16GB 内存，给 Gradle 4GB 够编 `libwinlator.so` 等
  原生库，避免 OOM。

## 查过、决定不动的项（别重复提）

- **Box64 默认预设**：不用改。之前补记写“默认 INTERMEDIATE”是错的——
  实测 `Container.java:49` 是 `box64Preset = Box64Preset.DEFAULT`，
  而 `Box64Preset.java` 里 `DEFAULT = PERFORMANCE`。新容器默认已经是
  PERFORMANCE（SAFEFLAGS=1、BIGBLOCK=3、FASTNAN/FASTROUND=1），已是四档里最快的。
- **容器默认分辨率**：不用改。`Container.java:21` 已是 `"1280x720"`。
- **环境变量**：没有安全可加的项。`XServerDisplayActivity.java:493-494` 已有
  `MESA_DEBUG=silent`、`MESA_NO_ERROR=1`；`Container.DEFAULT_ENV_VARS`
  已有 `mesa_glthread=true`、`MESA_SHADER_CACHE_MAX_SIZE=512MB`、`WINEESYNC=1`；
  Turnip 的 `MESA_VK_WSI_PRESENT_MODE` 由 `TurnipConfigDialog.setEnvVars()`
  按用户选择写；`DXVK_ASYNC` 在 DXVK 2.x 已移除，加了也没用。
  `WINEFSYNC` 没加：Android 内核的 futex 支持不确定，Wine 也不一定编了 fsync，
  风险大于收益。
- **Turnip 默认 26.2.0**：不动，原因见上表（index 最高 26.0.3 是降级）。
- **Wine 10.10**：不动，随 rootfs 内置，不在 index 里。

## 没做的事（诚实写明）

- **DXVK 3.2 没升**：index 里没有 3.x 的包。升它要自己把上游
  `dxvk-3.2.tar.gz`（x64 / x32 的 DLL）按 Winlator 的 `system32` / `syswow64`
  布局重打成 `.tzst` 再塞进 `assets/`，且 3.2 的头条功能 present timing
  （`VK_EXT_present_timing`）需要 Wayland 合成器 / Gamescope 配合，
  Winlator 的 XServer 提供不了，在这台手机上预期收益低；3.0 换的
  dxbc-spirv 着色器编译器也未经 Winlator 适配验证。2.6.1 是作者打包的最新
  安全选择。3.2 可以以后单独做一版只换 DXVK 的验证版。
- **没重编 Wine / Box64 / Mesa**：上游没有这些组件的构建脚本，不可行
  （见 `~/workspace/winlator-reverse/report.md` 第 6.3 节），本次只换预编译包。
- **没真机验证**：本机没有 K90，编出来的包只在 CI 里保证能装、能启动；
  帧率提升是定性预期，进游戏实测以用户手机为准。

## 编译

见 `.github/workflows/android.yml`：`ubuntu-latest` + Temurin JDK 17 +
SDK `android-35` + NDK `24.0.8215888` + `./gradlew assembleDebug`，
产物 `app/build/outputs/apk/debug/app-debug.apk`。

## 推送说明 — rootfs.tzst 分包存储（2026-12-07 补）

- GitHub git blobs API 拒绝 65MB 的 `rootfs.tzst`（422 too large），且本机到
  api.github.com 的上传速度约 0.5MB/s，65MB 单请求超过令牌有效期会报 401。
  因此 GitHub 仓库里的 `rootfs.tzst` 改为 4 个 16MB 分包存储：
  `app/src/main/assets/rootfs.tzst.part00` ~ `part03`，`cat` 拼回后 SHA256
  与原文件一致（aeea2938…ffc1dc）。
- `.github/workflows/android.yml` 已加 "Reassemble rootfs.tzst" 步骤，构建前
  自动拼回；本地仍保留完整 `rootfs.tzst`，该步骤在本地是空操作。
- 除分包外，推送的树与本地提交内容一致。

---

# v2 顶配版（2026-12-07，versionCode 35 / 11.2-top）

v1 用户实测“没什么明显提升”后，用户要求直接上顶配。v2 在 v1 基础上再升三样，
Box64 保持 0.4.5（见下“CPU 一侧”）。

## 改动 6 — DXVK 默认 2.6.1 → 3.2（自己重打的包）

- 文件：`app/src/main/java/com/winlator/core/DefaultVersion.java`（`MAJOR_DXVK`）
- 改前：`"2.6.1"`；改后：`"3.2"`
- 配套 assets：新增 `app/src/main/assets/dxwrapper/dxvk-3.2.tzst`（8.46MB）。
  来源：上游 doitsujin/dxvk v3.2（2026-11-26），
  `https://github.com/doitsujin/dxvk/releases/download/v3.2/dxvk-3.2.tar.gz`，
  SHA-256 `17449ed21602377971289eb2984750699825ac1bac3bbfa2426b2bba0f355692` 已验。
  按 2.6.1 包的布局重打：`./system32/` 放 x64 的 5 个 DLL，
  `./syswow64/` 放 x32 的 5 个 DLL（d3d8/d3d9/d3d10core/d3d11/dxgi），
  重打后解开逐文件核对过，10 个 DLL 尺寸与上游一致。
  旧文件 `dxvk-2.6.1.tzst`、`dxvk-2.4.1.tzst`、`dxvk-1.10.3.tzst` 都保留。
- 注意：3.2 的头条功能 present timing（`VK_EXT_present_timing`）需要 Wayland
  合成器 / Gamescope，Winlator 的 XServer 提供不了；3.0 起用的 dxbc-spirv
  着色器编译器未经 Winlator 适配验证。回退：容器设置里把 DXVK 切回 2.6.1。

## 改动 7 — Turnip 默认 26.2.0 → 26.3.0（AdrenoTools 社区包重打）

- 文件：`app/src/main/java/com/winlator/core/DefaultVersion.java`（`TURNIP`）
- 改前：`"26.2.0"`；改后：`"26.3.0"`
- 配套 assets：新增 `app/src/main/assets/graphics_driver/turnip-26.3.0.tzst`（2.09MB）。
  来源：The412Banner/Banners-Turnip 最新一个 26.3.0 构建
  `v26.3.0-20261015-r7` 的 A8xx 包
  `Turnip-v26.3.0-20261015-r7-A8xx.zip`（Mesa 26.3.0-devel，git-827d538ed9，
  Vulkan 1.4.363，whitebelyash `turnip/gen8` A8xx 栈，对应 Adreno 830），
  SHA-256 `9853f4f7175477e2320ec36be3376e71910bb0eeb3fc2bd62817a511c66a031c` 已验。
  按 26.2.0 包的布局重打：`./usr/lib/libvulkan_freedreno.so`（zip 里的 .so，
  ARM64 ELF 已验）+ `./usr/share/vulkan/icd.d/freedreno_icd.aarch64.json`
  （`library_path` 与 26.2.0 的一致，`api_version` 按新驱动改为 `1.4.363`），
  重打后解开逐文件核对过。旧文件 `turnip-26.2.0.tzst` 保留。
  没用更新的 27.0.0：26.3.0 是目标版本，风险更小；27.0.0 是 Mesa main 每日构建。
- 机制核实：`XServerDisplayActivity.java:750` 经 `GeneralComponents.extractFile(TURNIP, …)`
  把 `graphics_driver/turnip-<版本>.tzst` 解到 rootfs 根目录，tar 是原样解压，
  所以 `.tzst` 里的 `./usr/lib/…` 必须与 26.2.0 包完全一致——已按此核对。
  ICD json 里的 `library_path` 指向 `rootfs/lib/libvulkan_freedreno.so`，
  rootfs 里 `/lib` 是指向 `usr/lib` 的合并链接，26.2.0 也是这么写的。
- 回退：容器设置里把 Turnip 切回 26.2.0。

## 改动 8 — VKD3D-Proton 默认 3.0b → 3.2（自己重打的包）

- 文件：`app/src/main/java/com/winlator/core/DefaultVersion.java`（`VKD3D`）
- 改前：`"3.0b"`；改后：`"3.2"`
- 配套 assets：新增 `app/src/main/assets/dxwrapper/vkd3d-3.2.tzst`（4.57MB）。
  来源：上游 HansKristian-Work/vkd3d-proton v3.2（2026-12-04），
  `vkd3d-proton-3.2.tar.zst`（5.74MB，zstd 压的 tar），按 3.0b 包的布局重打：
  `./system32/` 放 x64 的 d3d12/d3d12core.dll，`./syswow64/` 放 x86 的，
  重打后解开逐文件核对过。旧文件 `vkd3d-3.0b.tzst`、`vkd3d-2.14.1.tzst` 保留。
- 注意：只影响 D3D12 游戏；用户主玩的 RPG Maker 游戏走不到 VKD3D。
  回退：容器设置里把 VKD3D 切回 3.0b。

## 改动 9 — 标明顶配版（versionCode / versionName）

- 文件：`app/build.gradle:11-12`
- 改前：`versionCode 34` / `versionName "11.2-upgraded"`
- 改后：`versionCode 35` / `versionName "11.2-top"`

## CPU 一侧（用户 2026-12-07 补的要求）：Box64 保持 0.4.5，原因如实写明

- 上游 ptitSeb/box64 最新正式 release 仍是 v0.4.4（2026-08-02），没有 0.4.5；
  0.4.5 已是 Winlator 作者从 Box64 master 打的快照，Winlator index 里最高也是
  0.4.5（`installable_components/box64/` 只有 0.3.5 / 0.3.7 / 0.4.5）。
  master 在 2026-12-03 仍有提交，但没有更新的正式版或作者快照可拿。
- 从 master 自己编译没做：Winlator 仓库里找不到作者编 Box64 的构建脚本，
  编译参数只能猜；本机没有 qemu-aarch64，编出来的 ARM64 二进制无法运行验证，
  唯一验证手段是用户手机，编错会直接导致所有游戏打不开。按“核实不了就别硬上”，
  保持 0.4.5。旧包保留，容器设置里仍可切换。
- 默认预设已是最快：`Box64Preset.DEFAULT = PERFORMANCE`，
  `Box64PresetManager.java` 里 PERFORMANCE 一档的 dynarec 参数已是极限
  （BIGBLOCK=3 最高、STRONGMEM=0 最弱、SAFEFLAGS=1、FASTNAN/FASTROUND=1、
  FORWARD=512、CALLRET/NATIVEFLAGS=1），没有可再调的 CPU 默认项。
- 边界：手机硬件换不了；Wine 10.10 烘在 rootfs 里，重编 rootfs 不可行。
  CPU 一侧能动的只有 Box64 这一层，这次没动成。

## 瘦身没做成

- v1 的 APK 235MB 是因为 `rootfs.tzst.part00~03` 四个分包也被打进 APK。
  想在 workflow 拼回步骤后加 `rm` 删分包，但 workflow 文件走 PAT/MCP 都写不进
  去（PAT 404、MCP 403），只能走浏览器改，这次没改——v2 的 APK 仍会偏大，
  不影响安装运行。

## 对《降临战纪》的诚实预期

- 《降临战纪》是 RPG Maker 游戏，瓶颈主要在 CPU / nw.js（Chromium）一侧，
  DXVK 3.2 + Turnip 26.3.0 + VKD3D 3.2 都是 GPU 侧升级，对它帮助可能有限。
  v1 用户实测已是“没什么明显提升”。顶配照用户要求做了，但不承诺大提升。

---

## v3：Box64 从 master 自编（2026-12-07，用户 10:48 明确说“没找到，你能不能自己做一个”）

v2 时“从 master 自编没做”的三个拦路原因，这次全部解决了：
上游 Box64 仓库自带的 `.github/workflows/release.yml` 里就有作者编 Winlator
版 Box64 的完整配方（ANDROID_GLIBC 一节）；本机装好了 qemu-aarch64-static，
编出的二进制能在 qemu 下跑起来验证；编译参数不再是猜——配方是上游现成的，
只有下面标明的两处是我自己的选择。

### 改动 10 — Box64 默认 0.4.5 → master-20261207（自编）

- 文件：`app/src/main/java/com/winlator/core/DefaultVersion.java:8`
- 改前：`public static final String BOX64 = "0.4.5";`
- 改后：`public static final String BOX64 = "master-20261207";`
- 源码：ptitSeb/box64 master，commit `76a690cf67ccdfd45900751873d972954001b12c`
  （2026-12-03 08:34 UTC，“[LA64_DYNAREC] Fixed xmm and native flags restore
  on signals (#4820)”）。上游 version.h 仍是 0.4.5（0.4.5 之后还没发新版），
  所以二进制内部版本号仍显示 v0.4.5，区别在 commit：`box64 --version` 报
  `Box64 arm64 v0.4.5 76a690c with Dynarec`。
- 编译配方（照上游 release.yml 的 ANDROID_GLIBC 一节，Ubuntu 24.04，GCC 13.3）：
  `cmake -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DWINLATOR_GLIBC=1
  -DARM_DYNAREC=1 -DBAD_SIGNAL=1 -DCMAKE_BUILD_TYPE=Release
  -DHAVE_TRACE=0 -DSTATICBUILD=0 -DCI=1`，`cmake --build -j3`，约 18 分钟编完。
  本机内存 7.7GB，编的时候可用内存一度只剩约 550MB，没 OOM。
- 我自己的两处选择（写明，不藏着）：
  1. 平台调优用 `-DSDORYON1=1` 代替配方里的 `-DARM64=1`：上游配方是通用
     ARM64；SDORYON1 是 Box64 给第一代 Oryon（X Elite）的调优项，
     `-march=armv8.6-a+crypto+sm4+sha3+fp16 -mtune=cortex-a57`。K90 的
     骁龙 8 Elite 是第二代 Oryon（ARMv8.7），armv8.6 是它的子集，指令不会越界。
     8 Elite 没有专用的官方调优项（SD8EG5 是给 8 Elite Gen 5 的，
     按注释它用的也是和 SDORYON1 基本相同的参数）。
  2. 其余参数全部照配方，没动。
- patchelf（照参考二进制原样复制，不是猜的）：参考 0.4.5 二进制的
  INTERP 是 `/data/data/com.winlator/files/rootfs/lib/ld-linux-aarch64.so.1`、
  RUNPATH 是 `/data/data/com.winlator/files/rootfs/lib`，与上游 release.yml
  里“Package WCP file for Winlator”那步的 patchelf 命令一致；自编二进制
  也用同一条命令改过，改后核实过 INTERP/RUNPATH 与参考二进制逐字相同。
- 本地验证（qemu-aarch64-static，sysroot 用交叉工具链的
  `/usr/aarch64-linux-gnu`，在 patchelf 之前测的）：
  - `file`：ARM aarch64 ELF，动态链接，未 strip，32,109,608 字节
    （参考 0.4.5 是 31,001,864 字节，master 多了一个月代码，大一点正常）。
  - NEEDED 与参考二进制完全相同：libc.so.6、libm.so.6、libresolv.so.2、
    ld-linux-aarch64.so.1；要求的最大 glibc 版本是 2.39，与参考二进制
    和 rootfs 里的 glibc（2.39）都一致，不会因为 glibc 太新跑不起来。
  - `.comment`：GCC 13.3.0 Ubuntu 24.04，与参考二进制的编译器一致。
  - `box64 --version` 在 qemu 下正常输出版本与 commit。
  - 编了一个 x86_64 静态 hello 程序，在 qemu 下用自编 box64 跑通了，
    正确打印并返回退出码 42；日志确认 `Dynarec for ARM64` 已启用。
  - 没验证到的：真机 Adreno 830 上的实际运行（没有真机环境），以及
    Wine + 完整游戏流程。qemu 的 CPU 型号与真机不同，dynarec 在真机上
    的表现以用户实测为准。
- 配套 assets：新增 `app/src/main/assets/box64/box64-master-20261207.tzst`
  （4,684,687 字节，zstd --ultra -22）。包内布局与参考包逐项一致：
  `.`、`./usr`、`./usr/local`、`./usr/local/bin`、`./usr/local/bin/box64`
  （模式 0770），二进制 SHA256 与 patchelf 后的文件一致。
  旧文件 `box64-0.4.5.tzst`、`box64-0.4.4.tzst` 保留。
- 回退：容器设置里把 Box64 版本切回 0.4.5 即可（仍是内置组件）。
  如果新 Box64 导致游戏打不开，先切回 0.4.5 再报给我。

### 改动 11 — 标明 CPU 版（versionCode / versionName）

- 文件：`app/build.gradle:11-12`
- 改前：`versionCode 35` / `versionName "11.2-top"`
- 改后：`versionCode 36` / `versionName "11.2-top-cpu"`

### 诚实预期

- Box64 从 0.4.5（参考包里的二进制文件日期是 2026-10-24，约一个半月前的
  master 快照）升到 2026-12-03 的 master，中间约一个多月的上游
  dynarec/兼容修复；SDORYON1 的 Oryon 调优是锦上添花。RPG Maker 游戏的瓶颈在 nw.js/Chromium 这一侧，Box64 提速
  有帮助，但别指望翻倍，真机实测为准。
