# Lucid Dream VR · PICO 4 Ultra 协作指南

项目面向 **PICO 4 Ultra / PICO OS 5**。开发和排查问题时，请使用 [PICO Unity Integration SDK 3.4.0 官方中文指南](https://developer.picoxr.com/zh/document/unity/overview/?v=3.4.0)。查阅手柄输入、追踪、渲染和平台服务时，请确认文档版本为 **3.4.0**。

主分支使用 [Unity 6000.3.31f1 LTS](https://unity.com/releases/editor/whats-new/6000.3.31f1)。请安装匹配的 Android Build Support、OpenJDK、Android SDK & NDK Tools，配置本地 PICO SDK 后再打开工程。仓库保留 XRI 3.3.2 的 Starter Assets 和 XR Device Simulator。

## 首次拉取

1. 用 Git 克隆 [LIUYANGYU](https://github.com/ubdog-design/LIUYANGYU)，切到 `main`。若之前已克隆，先保存自己的改动，再拉取最新提交。安装 Git LFS，执行 `git lfs pull` 和 `git lfs fsck`，以免把模型、贴图和音效的指针文件当作素材导入。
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

- Unity Hub 选择仓库根目录，用 `6000.3.31f1` 打开。首次解析 Unity 注册表依赖需要联网或已有相应缓存。
- 在 **Window → Package Manager → In Project** 确认 **PICO Integration 3.4.0**，来源为 **Local**。检查 Console 是否有红色错误。若首次打开提示缺少本地包，先检查 `LocalPackages/com.unity.xr.picoxr/package.json` 的层级和目录联接，再重试解析。
- 分别打开 `Assets/Scenes/SampleScene.unity` 和 `Assets/Scenes/DemoScene.unity`。进入 Play Mode，检查帧数递增、退出播放后 Console 无错误。Android 构建只启用后者，请勿混用 `Assets/Samples/` 下的同名场景。编辑器检查不能替代 PICO 真机测试。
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
| `Packages/manifest.json`、`Packages/packages-lock.json`、`ProjectSettings/PackageManager.policy` | 保留相对入口、依赖版本与包管理策略 |
| `Assets/Resources/` 下的两个 PXR 配置、`Assets/XR/`、`Assets/XRI/` 和对应 `.meta` | 共享项目配置和资源标识 |
| `LocalPackages/com.unity.xr.picoxr` | 每台机器自行准备，Git 忽略该目录或联接 |
| `PXR_DebuggerPanel.prefab`、`PXR_PICODebugger.prefab` 及其 `.meta` | 由 SDK 在 `Assets/Resources/` 自动生成，Git 逐项忽略 |
| `Library/`、`Temp/`、`Logs/`、`UserSettings/` | 本机生成，不提交 |

**为什么使用完整 ZIP**　测试 [PICO 官方 3.4.0 Git 标签](https://github.com/Pico-Developer/PICO-Unity-Integration-SDK/releases/tag/release_3.4.0) 时，Unity 在重载脚本时中断 CLI 连接。复核导入日志后发现，Unity 取到的 [unity_logo.mat](https://github.com/Pico-Developer/PICO-Unity-Integration-SDK/blob/e0740bf309b26a0b9adae33c506514569bfe5d38/SpatialAudio/Samples/material/unity_logo.mat) 是 132 字节的 LFS 指针，出现材质加载失败及异常。原厂 ZIP 中该文件为 2,120 字节。本次验证使用的 ZIP 的 SHA-256 为 `e31a8c97c9993dfb98fa6a6abe2e3187d26b03a74d6246b41671f95021cab4a1`，仅供比对同一份下载文件。

## 编辑器与设备验证记录

**官方支持范围**　[PICO 硬件和软件要求](https://developer.picoxr.com/zh/document/unity/hardware-and-software-requirements/?v=3.4.0) 列出 PICO 4 Ultra 的系统要求为 PICO OS 5.14.0 及以上，支持的 Unity 编辑器版本上限为 6.3。真机测试前请先核对头显系统版本。下表记录升级前的测试，使用过的 6.3 编辑器为 [Unity 6000.3.27f1](https://unity.com/releases/editor/whats-new/6000.3.27f1)。

**实测方法**　2026-12-26，在 Windows 上从待提交内容导出独立工程，使用另一位置重新解压的官方包，启用图形设备运行后台编辑器。检查 `unity command package list`、`unity command script recompile_status` 和 `unity command console status`，核实 8 个 PICO 程序集。使用 `unity command scene open` 打开 SampleScene，进入 Play Mode，以 `unity command job wait` 观察 `UnityEngine.Time.frameCount` 变化，退出后再读控制台。

| 测试 | SDK 位置 | 首次导入 | SampleScene |
| --- | --- | --- | --- |
| 6000.0.85f2 | 项目下直接解压 | 0 错误，155 警告 | 帧数 39,106 → 40,203，0 错误 |
| 6000.0.85f2 | 目录联接，另一处 SDK | 配置修复后重新加载 | 帧数 51,406 → 52,657，0 错误 |
| 6000.3.27f1 | 目录联接，另一处 SDK | 0 错误，155 警告 | 帧数 45,286 → 45,760，0 错误 |

2026-12-27，Windows 使用 `6000.3.31f1`、Direct3D 11 和本地 PICO 3.4.0 复测。首次导入编译无错误，Console 记录 155 条警告。修复下方模拟器面板问题后，两场景均可进入并退出 Play Mode。

| 场景 | 帧计数 | 播放中和退出后 Console 错误 |
| --- | --- | --- |
| `Assets/Scenes/SampleScene.unity` | 1215 → 1310 | 0 |
| `Assets/Scenes/DemoScene.unity` | 1147 → 1242 | 0 |

帧数只用于证明播放循环正在运行，不代表帧率或头显性能。

### 依赖版本

| 依赖 | 历史版本 6000.0.85f2 | 主分支 6000.3.31f1 |
| --- | --- | --- |
| PICO Integration | 3.4.0 | 3.4.0 |
| XR Plug-in Management | 4.6.1 | 4.6.1 |
| XR Interaction Toolkit | 3.0.11 | 3.3.2 |
| XR Core Utilities | 2.6.0 | 2.6.0 |
| Input System | 1.20.0 | 1.20.2 |
| Core RP、Universal RP、Shader Graph | 17.0.4 | 17.3.0 |
| XR Legacy Input Helpers | 2.1.12 | 2.1.13 |
| AI Navigation | 2.0.15 | 2.0.17 |
| Burst | 1.8.30 | 1.8.31 |
| Unity Version Control | 2.13.6 | 2.15.0 |
| Rider | 3.0.39 | 3.1.0 |
| Mathematics | 1.3.2 | 1.3.3 |
| Multiplayer Center | 1.0.0 | 1.0.1 |
| Searcher | 4.9.3 | 4.9.5 |
| Performance Testing | 3.5.0 | 3.7.0 |
| Visual Scripting | 1.9.12 | 1.9.13 |

版本依据为 `Packages/packages-lock.json`。PICO 的锁定项只记录相对路径，版本号需查看本地 SDK 的 `package.json`。同为 6.3 LTS 的其他补丁（如 `6000.3.27f1`）可用于日常开发。提交前检查 `git diff HEAD -- ProjectSettings/ProjectVersion.txt Packages`，避免把编辑器版本和包依赖回退。正式打包统一使用 `6000.3.31f1`。

### 测试中发现的问题

- 首次用 `-nographics` 测试时，PICO Portal 尝试打开窗口并报了 3 个图形设备错误。正式复测改用保留图形设备的 `-batchmode`。
- SDK 3.4.0 启动时读取 `PXR_PicoDebuggerSO`，缺少该文件会在首次播放时报空引用。仓库已包含由 Unity 生成的默认配置，`isOpen: 0`，无须改动第三方 SDK。
- 原厂 SDK 存在旧 API、未使用字段、空动画和调试模型网格等警告。未删改原厂文件或屏蔽警告。

## 回归检查

| 场景 | 复现步骤 | 通过条件 |
| --- | --- | --- |
| SDK 安装位置不同 | 用全新工作目录，按上述方式将另一位置的 3.4.0 关联到项目，首次打开并等待导入完成 | Package Manager 显示 Local 3.4.0。使用主分支指定版本时，两份包清单无变化。Git 不跟踪 SDK 本体 |
| 模拟器快捷键与设备延迟接入 | 用带图形设备的批处理编辑器播放 SampleScene，先不提供键鼠，再在 Input System 中添加测试键盘和鼠标 | 模拟器保持运行，等待阶段折叠面板和主面板均隐藏。键鼠就绪后显示其一，Console 无索引越界。重新导入 XRI 样例后复测此项 |
| 首次播放空引用 | 确认 `Assets/Resources/PXR_PicoDebuggerSO.asset` 和同名 `.meta` 已检出，直接打开 SampleScene，播放后再停止 | 调试器默认关闭，场景帧数推进，Console 没有 `PXR_PicoDebuggerManager.OnBeforeSceneLoadRuntimeMethod` 空引用 |
| 自动复制的调试资源 | 从干净副本启动 Unity，等待首次导入完成，再执行 `git status --short` | 两个 PXR 调试预制件和对应的 `.meta` 由 SDK 生成，均不出现于待提交列表 |

## Android 与 PICO 4 Ultra

- Android 平台启用 PICO XR Loader 和启动初始化。使用 IL2CPP、ARM64、最低 API 29、横屏 Landscape Left、Activity 入口。保持 `com.liuyangyu.luciddreamvr` 包名，**禁止使用 Unity 模板默认包名 `com.UnityTechnologies.*`**。本项目曾因默认包名被 PICO OS 拦截，提示“版权校验不通过：非法签名”。
- [升级分支记录](https://github.com/ubdog-design/LIUYANGYU/commit/d41f2dd) 确认 `6000.3.27f1` 在修改包名后已成功构建 APK 并在 PICO 4 Ultra 上运行。每次更换打包版本，请在目标头显上复核启动、双目显示、6DoF 追踪与手柄输入，分别记录结果。
- 2026-12-27，`6000.3.31f1` 在 Windows 上使用 Direct3D 11 构建 DemoScene APK，0 错误、13 条警告。验包确认 Activity 启动入口、最低 API 29、目标 API 36、ARM64 IL2CPP、PICO 原生库和 APK v2 签名，ZIP 对齐检查通过。ADB 未发现设备，**此补丁的头显体验尚未验证**。
- 验证包放在仓库外。不要提交 SDK 本体、APK、签名密钥或个人路径。

## 回退

需要恢复 6.0 时，在独立目录检出 [80e892d](https://github.com/ubdog-design/LIUYANGYU/commit/80e892d)，按上文链接 SDK，使用 `6000.0.85f2` 打开。接入 SDK 前的骨架保存在 [4effe2d](https://github.com/ubdog-design/LIUYANGYU/commit/4effe2d)。不同副本不要共享 Library 或 Temp。

## 项目规矩

- Windows 下用 Git 访问 GitHub → 已出现直连超时和连接重置 → 先用 `git ls-remote origin HEAD` 核对连通性，需要代理时使用本机现有网络配置，勿把代理地址或凭据写进共享工程。
- PICO 图形验收 → 手工传入 `-nographics` 曾触发 Portal 报错，本次 `unity build` 也自动选择了空图形设备 → 使用保留图形的批处理编辑器或 `unity run`，核对日志中的真实设备和实际场景帧推进，再记录验证结果。
