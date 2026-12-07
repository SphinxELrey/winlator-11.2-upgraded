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
