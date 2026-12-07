# Winlator 11.2-upgraded — 构建结果（BUILD_RESULT.md）

日期：2026-12-07
仓库：https://github.com/SphinxELrey/winlator-11.2-upgraded（公开库，新建）
本地源码：`~/workspace/winlator-reverse/build-11.2-upgraded/`（本地 HEAD `55d2d59`）

## 状态：代码已全部推上 GitHub，只差 workflow 文件，Actions 尚未触发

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

文件一落地，`on: push` 会自动触发 Android CI，约 10–20 分钟跑完。
跑完后在仓库 Actions 页下载 artifact `winlator-11.2-upgraded-debug`，
即 `app-debug.apk`，再按下面核对。

### 跑完后的核对清单（待做）

- 文件：`Winlator-11.2-upgraded.apk`（下载后放
  `~/workspace/winlator-reverse/build-11.2-upgraded/`）。
- `unzip -l` 能列出内容；Manifest 里 versionCode 是 34、
  versionName 是 `11.2-upgraded`、包名仍是 `com.winlator`。
- 注意：重签名后与官方版签名不同，装之前须先卸载官方 11.2（容器数据会丢，先备份）。

### 附：本轮遇到的 API 限制（已实测）

- `git push` HTTPS 不能用 PAT surrogate（GitHub 报密码认证不支持）。
- git blobs API 拒绝 65MB 单个 blob（422 too large）；本机到 api.github.com
  上传约 0.5MB/s，大请求会超过令牌有效期报 401。
- Contents API 并行写同一分支会 409 冲突，必须串行推。
- git/refs 写入、`merges` API、`.github/workflows/` 写入均被拒
  （404 / 403），与该 PAT 的权限范围有关。
