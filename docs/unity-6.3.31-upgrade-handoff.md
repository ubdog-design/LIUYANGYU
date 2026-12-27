# Unity 6.3 LTS (6000.3.31f1) 升级与交接指南（给 Codex 执行）

本文档面向协作者的 **Codex**（及协作开发者），用于在 `upgrade/unity-6.3` 分支的基础上，完成 **Unity 6000.3.31f1 LTS** 的安装、工程升级、真机/构建复测、`README.md` 更新以及合入 `main`。

---

## 1. 任务目标（Codex 执行总览）

1. 拉取远端分支 `upgrade/unity-6.3`，在本地接入 **PICO Unity Integration SDK 3.4.0**。
2. 安装 **Unity 6000.3.31f1**（含 Android Build Support、OpenJDK、Android SDK & NDK Tools）。
3. 用 `6000.3.31f1` 打开工程完成小版本升级，验证编辑器编译、Console 零报错、Play Mode 正常。
4. 使用 `6000.3.31f1` 验证 Android APK 构建（以及条件允许时的 PICO 4 Ultra 真机复测）。
5. 更新 `README.md`（主分支版本、依赖表、真机与包名说明、6.3 补丁共存规范），删除本临时交接文档 `docs/unity-6.3.31-upgrade-handoff.md`。
6. 确认 Git 卫生检查全部通过后，提交并合入 `main`。

---

## 2. 已完成基线摘要（`6000.3.27f1` + PICO 4 Ultra 真机已验证）

分支 `upgrade/unity-6.3` 从 `main`（`80e892d`）切出，已完成以下配置与真机验证：

- **Unity 编辑器基线**：`6000.3.27f1`
- **PICO SDK 接入**：`PICO Integration 3.4.0`，通过相对路径 `file:../LocalPackages/com.unity.xr.picoxr` 引用
- **主要升级依赖**：
  - `com.unity.render-pipelines.universal`：`17.0.4` → `17.3.0`
  - `com.unity.xr.interaction.toolkit`：`3.0.11` → `3.3.2`
  - `com.unity.inputsystem`：`1.20.0` → `1.20.1`
  - `com.unity.xr.management`：`4.6.1`
  - `com.unity.xr.core-utils`：`2.6.0`
- **已验证的 Android / PICO 配置**：
  - `Assets/XR/XRGeneralSettingsPerBuildTarget.asset`：已启用 Android 平台 PICO XR Loader。
  - `ProjectSettings/ProjectSettings.asset`：`IL2CPP` + `ARM64`、`AndroidMinSdkVersion: 29`、`defaultScreenOrientation: 3`（Landscape Left）、`androidApplicationEntry: 1`（Activity）、`companyName: LucidDream`、`applicationIdentifier.Android: com.liuyangyu.luciddreamvr`。
    > **重要说明**：此前沿用模板默认包名 `com.UnityTechnologies.com.unity.template.urpblank` 时，PICO OS 会在安装/启动时触发 **“版权校验不通过：非法签名”**；修改为 `com.liuyangyu.luciddreamvr` 后，在 `PICO 4 Ultra` 上已成功打包并正常运行。
  - `Assets/Resources/PXR_PlatformSetting.asset`：`startTimeEntitlementCheck: 0`、`appID` 留空（无需上架 PICO 商店即可本地运行）。
- **场景与示例资产**：
  - 导入了 XRI `3.3.2` 的 `Starter Assets` 与 `XR Device Simulator`（位于 `Assets/Samples/XR Interaction Toolkit/3.3.2/`）。
  - `Assets/Scenes/SampleScene.unity` 已加入 `XR Origin (VR)`；`Assets/Scenes/DemoScene.unity` 已加入 `ProjectSettings/EditorBuildSettings.asset` 构建列表。

---

## 3. Codex 分步执行清单

> **执行原则**：安装 Unity 编辑器、接受软件条款、向 `main` 合并推送等慢速或不可逆操作前，**先向用户确认**；严禁把代理地址、凭据、本机绝对路径、`LocalPackages/`、`PXR_Debugger*.prefab` 或 `.apk` 提交进 Git。

### Step 1：环境与分支准备

1. 按 `README.md` 规范先检查 GitHub 连通性（如需代理请使用本机已有网络配置，切勿将代理或凭据写入仓库）：
   ```powershell
   git ls-remote origin HEAD
   ```
2. 在**干净的工作目录**拉取并切到 `upgrade/unity-6.3`（若在原 `6000.0.85f2` 目录就地切换，请先关闭 Unity 并删除旧 `Library/`、`Temp/`）：
   ```powershell
   git fetch origin
   git checkout -b upgrade/unity-6.3 origin/upgrade/unity-6.3
   ```
3. 确认本地 `LocalPackages/com.unity.xr.picoxr` 已正确链接或解压（原厂 3.4.0 完整 ZIP，非 Git LFS 残缺包）：
   - `LocalPackages/com.unity.xr.picoxr/package.json` 存在，且 `name` 为 `com.unity.xr.picoxr`、`version` 为 `3.4.0`。
   - `LocalPackages/com.unity.xr.picoxr/SpatialAudio/Samples/material/unity_logo.mat` 大小为 `2,120` 字节（非 132 字节 LFS 指针）。

### Step 2：安装 Unity `6000.3.31f1` 及 Android 模块

> ⚠️ **先向用户确认后再执行安装**。

1. 检查本地已安装的 Unity 版本与 `6000.3.31f1` 发行信息：
   ```powershell
   unity editors --installed --format json
   unity editors info 6000.3.31f1 --format json
   ```
2. 若尚未安装 `6000.3.31f1`，执行（包含 Android 子模块）：
   ```powershell
   unity install 6000.3.31f1 --module android --child-modules
   ```
   若已安装 `6000.3.31f1` 但缺少 Android 模块，执行：
   ```powershell
   unity editors module add 6000.3.31f1 --module android --child-modules
   ```
   > **Unity Hub GUI 备选**：在 Unity Hub 安装 `6000.3.31f1` 时，务必展开并勾选 **Android Build Support** 及其子项 **OpenJDK**、**Android SDK & NDK Tools**。
3. 验证编辑器与模块完整性：
   ```powershell
   unity editors verify 6000.3.31f1
   unity editors modules 6000.3.31f1
   ```
   如首次启动前需要确认软件条款，请提示用户确认或运行 `unity terms accept 6000.3.31f1`。

### Step 3：用 `6000.3.31f1` 升级并做编辑器验收

1. **带图形设备打开工程**（切勿使用 `-nographics`，否则 PICO Portal 初始化会报图形设备错误）：
   - 通过 Unity Hub 使用 `6000.3.31f1` 打开工程，或在命令行确认其完成导入与编译。
2. 核对升级后关键文件：
   - `ProjectSettings/ProjectVersion.txt` 已更新为 `m_EditorVersion: 6000.3.31f1`。
   - `Packages/manifest.json` 与 `Packages/packages-lock.json` 中的 PICO 包入口仍保持 `"file:../LocalPackages/com.unity.xr.picoxr"`（**禁止**变成个人本机绝对路径）。
   - `Assets/XR/XRGeneralSettingsPerBuildTarget.asset` 中 Android PICO Loader 保持启用。
   - `ProjectSettings/ProjectSettings.asset` 中 `applicationIdentifier.Android` 保持 `com.liuyangyu.luciddreamvr`（勿回退到模板默认值）。
3. 通过 Unity CLI 检查包状态、编译状态、控制台与 Play Mode（如有运行中编辑器）：
   ```powershell
   unity command package list --caller plugin --skill unity-cli
   unity command script recompile_status --caller plugin --skill unity-cli
   unity command console status --caller plugin --skill unity-cli
   ```
   - 确认 0 个红色 Console 错误，无 `PXR_PicoDebuggerManager` 空引用。
   - 分别打开 `Assets/Scenes/SampleScene.unity` 与 `Assets/Scenes/DemoScene.unity`，进入并退出 Play Mode，确认帧推进正常且 Console 无新增错误。

### Step 4：`6000.3.31f1` Android 构建与真机复测

1. 使用 `6000.3.31f1` 打一个验证 APK（输出路径放在 `.gitignore` 覆盖位置或仓库外部，**禁止提交 `.apk`**）。
   - 说明：`6000.3.30f1+` 修复了 Android Adreno GPU + OpenGL ES 下的间歇性崩溃（`UUM-147815`），因此 PICO 4 Ultra 正式打包建议统一以 `6000.3.31f1` 为准。
2. 如手头有 PICO 4 Ultra（确认系统为 PICO OS ≥ 5.14.0），安装并验证：**正常启动、双目画面渲染、6DoF 头部追踪、手柄输入**。

### Step 5：更新 `README.md` 与收尾整理

1. 请与团队确认：是否将 `Assets/Samples/`（XRI Starter Assets / Device Simulator）和 `Assets/Scenes/DemoScene.unity` 保留在 `main` 中；若仅作升级测试用且团队不需要，可按团队意见清理或保留。
2. 更新 `README.md`：
   - 将主分支推荐编辑器版本由 `6000.0.85f2` 更新为 **`6000.3.31f1`**。
   - 按 `6000.3.31f1` 升级后的 `Packages/packages-lock.json` 更新依赖版本表。
   - 补充说明 Android 构建与 PICO 4 Ultra 真机已验证通过，并写明**禁止使用 Unity 模板默认包名 `com.UnityTechnologies.*`（会触发 PICO OS 非法签名/版权校验拦截）**。
   - 增加 **6.3 LTS 补丁协作提示**：主分支以 `6000.3.31f1` 为基准；使用同条 6.3 LTS 其他补丁（如 `6000.3.27f1`）的协作者日常开发时，提交前不要把 `ProjectSettings/ProjectVersion.txt` 或 `Packages/` 改回旧补丁号，正式打包优先使用 `6000.3.31f1`。
   - 保留历史回退指引（如需退回 `6000.0.85f2`，可从提交 `80e892d` 检出；接入 SDK 前的原始骨架为 `4effe2d`）。
3. 删除本临时交接文档：
   ```powershell
   git rm docs/unity-6.3.31-upgrade-handoff.md
   ```

### Step 6：回归核验与合入 `main`

1. 执行 Git 卫生检查：
   ```powershell
   git check-ignore -v LocalPackages/com.unity.xr.picoxr/package.json
   git ls-files -- LocalPackages
   git check-ignore -v Assets/Resources/PXR_DebuggerPanel.prefab Assets/Resources/PXR_PICODebugger.prefab
   git status --short
   ```
   - `LocalPackages` 与两个 `PXR_Debugger*.prefab` 必须均被忽略、`git ls-files -- LocalPackages` 必须为空。
   - 检查 `git diff` 确认无本机绝对路径、无 `.apk` / `.keystore`、无 `Library/`、无代理或账号凭据。
2. 在 `upgrade/unity-6.3` 提交 `6000.3.31f1` 的升级改动，并向用户确认后合入 `main` 并推送远端。

---

## 4. 红线与注意事项（给 Codex）

- **禁止**在 Unity 中使用 *Add package from disk* 重新选择 PICO SDK（会把 `file:../LocalPackages/com.unity.xr.picoxr` 改成本机绝对路径）。
- **禁止**将 `ProjectSettings/ProjectSettings.asset` 中的 `applicationIdentifier.Android` 改回 `com.UnityTechnologies.com.unity.template.urpblank`。
- **禁止**提交 `LocalPackages/`、`Assets/Resources/PXR_DebuggerPanel.prefab`、`Assets/Resources/PXR_PICODebugger.prefab`、`Library/`、`*.apk`、`*.keystore` 或任何代理/Token 配置。
- **涉及编辑器安装、条款接受或向 `main` 推送前，务必先向用户确认。**
