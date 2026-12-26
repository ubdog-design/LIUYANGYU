# Lucid Dream VR · PICO 4 Ultra 协作指南

项目面向 **PICO 4 Ultra / PICO OS 5**。开发和排查问题时，请使用 [PICO Unity Integration SDK 3.4.0 官方中文指南](https://developer.picoxr.com/zh/document/unity/overview/?v=3.4.0)。查阅手柄输入、追踪、渲染和平台服务时，请确认文档版本为 **3.4.0**。

主分支使用 **Unity 6000.0.85f2**。请先配置本地 SDK，再用 Unity Hub 打开工程。**Unity 6.3.27** 是另行测试的编辑器版本，已通过编译和示例场景播放，尚未验证 Android 构建和真机。6.3 会升级项目依赖，请在独立副本测试。

## 首次拉取

1. 用 Git 克隆 [LIUYANGYU](https://github.com/ubdog-design/LIUYANGYU)，切到 `main`。若之前已克隆，先保存自己的改动，再拉取最新提交。
2. 按 [PICO 官方 SDK 介绍](https://developer.picoxr.com/zh/document/unity/?v=3.4.0) 取得 **PICO Unity Integration SDK 3.4.0** 完整 ZIP，已有同版原包可以复用。解压后找到直接包含 `package.json`、`Runtime` 和 `Editor` 的那层目录。清单中 `name` 应为 `com.unity.xr.picoxr`，`version` 应为 `3.4.0`。
3. 任选下面一种方式设置本地目录，然后打开 Unity。SDK 放在哪个磁盘或用户目录都可以。

### 已有解压目录 · Windows

在仓库根目录打开 PowerShell。执行下面两行，提示时粘贴自己的 **SDK 根目录** 完整路径，不要附加引号。目录联接只需创建一次，原始 SDK 需保留在原位置。若目标入口已存在，先检查指向，避免覆盖已有文件。

```powershell
New-Item -ItemType Directory -Path .\LocalPackages -Force
New-Item -ItemType Junction -Path .\LocalPackages\com.unity.xr.picoxr -Target (Read-Host 'SDK 根目录')
```

### 直接解压 · 无需命令

在仓库根目录新建 `LocalPackages/com.unity.xr.picoxr`，把原包内容直接解压到这里。验收时应能打开以下文件，注意不要多套一层同名文件夹。

```text
LocalPackages/
  com.unity.xr.picoxr/
    package.json
    Runtime/
    Editor/
    SpatialAudio/
Packages/
  manifest.json
  packages-lock.json
```

## 打开工程后检查

- Unity Hub 选择仓库根目录，用 `6000.0.85f2` 打开。首次解析 Unity 注册表依赖需要联网或已有相应缓存。
- 在 **Window → Package Manager → In Project** 确认 **PICO Integration 3.4.0**，来源为 **Local**。检查 Console 是否有红色错误。若首次打开提示缺少本地包，先检查 `LocalPackages/com.unity.xr.picoxr/package.json` 的层级和目录联接，再重试解析。
- 打开 `Assets/Scenes/SampleScene.unity`。确认能进入并退出 Play Mode。编辑器检查不能替代 PICO 真机测试。
- 在仓库根目录执行以下命令。第一条应命中忽略规则，第二条应无输出，第三条用于检查是否出现意外的包版本或路径变化。

```powershell
git check-ignore -v LocalPackages/com.unity.xr.picoxr/package.json
git ls-files -- LocalPackages
git diff HEAD -- Packages/manifest.json Packages/packages-lock.json
```

## 团队共享范围

两个包文件都保留在 Git 中。Unity [从 `Packages/` 解析相对路径](https://docs.unity3d.com/6000.0/Documentation/Manual/upm-localpath.html)，本项目使用 `file:../LocalPackages/com.unity.xr.picoxr`，所以每位开发者可自行选择实际安装目录。请勿通过 “Add package from disk” 再选个人目录，这可能把共享清单改回本机绝对路径。

| 内容 | 处理方式 |
| --- | --- |
| `Packages/manifest.json`、`Packages/packages-lock.json` | 一起提交，锁定相对入口和 Unity 依赖 |
| `Assets/Resources/` 下的两个 PXR 配置、`Assets/XR/`、`Assets/XRI/` 和对应 `.meta` | 共享项目配置和资源标识 |
| `LocalPackages/com.unity.xr.picoxr` | 每台机器自行准备，Git 忽略该目录或联接 |
| `PXR_DebuggerPanel.prefab`、`PXR_PICODebugger.prefab` 及其 `.meta` | 由 SDK 在 `Assets/Resources/` 自动生成，Git 逐项忽略 |
| `Library/`、`Temp/`、`Logs/`、`UserSettings/` | 本机生成，不提交 |

**为什么使用完整 ZIP**　测试 [PICO 官方 3.4.0 Git 标签](https://github.com/Pico-Developer/PICO-Unity-Integration-SDK/releases/tag/release_3.4.0) 时，Unity 在重载脚本时中断 CLI 连接。复核导入日志后发现，Unity 取到的 [unity_logo.mat](https://github.com/Pico-Developer/PICO-Unity-Integration-SDK/blob/e0740bf309b26a0b9adae33c506514569bfe5d38/SpatialAudio/Samples/material/unity_logo.mat) 是 132 字节的 LFS 指针，出现材质加载失败及异常。原厂 ZIP 中该文件为 2,120 字节。本次验证使用的 ZIP 的 SHA-256 为 `e31a8c97c9993dfb98fa6a6abe2e3187d26b03a74d6246b41671f95021cab4a1`，仅供比对同一份下载文件。

## Unity 6.3.27 兼容性

**官方支持范围**　[PICO 硬件和软件要求](https://developer.picoxr.com/zh/document/unity/hardware-and-software-requirements/?v=3.4.0) 列出 PICO 4 Ultra 的系统要求为 PICO OS 5.14.0 及以上，支持的 Unity 编辑器版本上限为 6.3。真机测试前请先核对头显系统版本。本次实测的编辑器为 [Unity 6000.3.27f1](https://unity.com/releases/editor/whats-new/6000.3.27f1)。

**实测方法**　2026-12-26，在 Windows 上从待提交内容导出独立工程，使用另一位置重新解压的官方包，启用图形设备运行后台编辑器。检查 `unity command package list`、`unity command script recompile_status` 和 `unity command console status`，核实 8 个 PICO 程序集。使用 `unity command scene open` 打开 SampleScene，进入 Play Mode，以 `unity command job wait` 观察 `UnityEngine.Time.frameCount` 变化，退出后再读控制台。

| 测试 | SDK 位置 | 首次导入 | SampleScene |
| --- | --- | --- | --- |
| 6000.0.85f2 | 项目下直接解压 | 0 错误，155 警告 | 帧数 39,106 → 40,203，0 错误 |
| 6000.0.85f2 | 目录联接，另一处 SDK | 配置修复后重新加载 | 帧数 51,406 → 52,657，0 错误 |
| 6000.3.27f1 | 目录联接，另一处 SDK | 0 错误，155 警告 | 帧数 45,286 → 45,760，0 错误 |

帧数只用于证明播放循环正在运行，不代表帧率或头显性能。

### 版本切换会改变工程

| 依赖 | 主分支 6000.0.85f2 | 6000.3.27f1 副本 |
| --- | --- | --- |
| PICO Integration | 3.4.0 | 3.4.0 |
| XR Plug-in Management | 4.6.1 | 4.6.1 |
| XR Interaction Toolkit | 3.0.11 | 3.3.2 |
| XR Core Utilities | 2.6.0 | 2.6.0 |
| Input System | 1.20.0 | 1.20.1 |
| Universal RP、Shader Graph | 17.0.4 | 17.3.0 |

数据来自两个工程的 `Packages/packages-lock.json` 与 Unity 包列表。6.0 两种接入方法测试后，已跟踪的资源、项目设置和两份依赖文件均与测试前一致。

6.3 自动改写了 9 个已跟踪文件，涉及两份包文件、三份渲染管线资源、PICO 配置中的类型标识，以及 GraphicsSettings、ProjectSettings 和 ProjectVersion。改动仅留在验证副本。协作者请勿从个人升级副本直接提交这些文件。

### 测试中发现的问题

- 首次用 `-nographics` 测试时，PICO Portal 尝试打开窗口并报了 3 个图形设备错误。正式复测改用保留图形设备的 `-batchmode`。
- SDK 3.4.0 启动时读取 `PXR_PicoDebuggerSO`，缺少该文件会在首次播放时报空引用。仓库已包含由 Unity 生成的默认配置，`isOpen: 0`，无须改动第三方 SDK。
- 原厂 SDK 存在旧 API、未使用字段、空动画和调试模型网格等警告。未删改原厂文件或屏蔽警告。

## 回归检查

| 场景 | 复现步骤 | 通过条件 |
| --- | --- | --- |
| SDK 安装位置不同 | 用全新工作目录，按上述方式将另一位置的 3.4.0 关联到项目，首次打开并等待导入完成 | Package Manager 显示 Local 3.4.0。使用主分支指定版本时，两份包清单无变化。Git 不跟踪 SDK 本体 |
| 首次播放空引用 | 确认 `Assets/Resources/PXR_PicoDebuggerSO.asset` 和同名 `.meta` 已检出，直接打开 SampleScene，播放后再停止 | 调试器默认关闭，场景帧数推进，Console 没有 `PXR_PicoDebuggerManager.OnBeforeSceneLoadRuntimeMethod` 空引用 |
| 自动复制的调试资源 | 从干净副本启动 Unity，等待首次导入完成，再执行 `git status --short` | 两个 PXR 调试预制件和对应的 `.meta` 由 SDK 生成，均不出现于待提交列表 |

## 验证边界与升级建议

- 以上为 Windows 编辑器测试。没有为 6.3.27 安装 Android 模块，也没有构建 APK、启用 Android PICO XR 加载器或连接头显测试。仅有 `PXR_Loader.asset` 不能证明已经启用加载器。
- 正式升级前，请在单独分支和副本按照 [Unity 6.3 升级指南](https://docs.unity3d.com/6000.3/Documentation/Manual/UpgradeGuideUnity63.html) 复核依赖与渲染配置，安装匹配的 Android Build Support、SDK、NDK 和 OpenJDK，在 PICO 4 Ultra 上验证启动、双目画面、头部跟踪和手柄输入。团队确认后再统一更新主分支版本。
- 如需退回 6.0，使用保留的 6.0 工作目录或全新检出主分支，避免在升级后的副本里直接降级。安装 SDK 前的原始工程可从 [4effe2d](https://github.com/ubdog-design/LIUYANGYU/commit/4effe2d9c5d09b930377353513b28535a1e22c32) 单独检出。

## 项目规矩

- Windows 下用 Git 访问 GitHub → 已出现直连超时和连接重置 → 先用 `git ls-remote origin HEAD` 核对连通性，需要代理时使用本机现有网络配置，勿把代理地址或凭据写进共享工程。
