# Touckey — Agent Entry Guide

Touckey 是 Android 端可编程触屏输入表面（Kotlin 2.2 + Jetpack Compose + Material 3，`io.github.xhugoliu.touckey`，`minSdk 28` / `targetSdk 36`，横屏沉浸式），经标准 Bluetooth HID 向桌面输出键盘、相对鼠标与 consumer control，桌面端零伴生软件。

**当前代码现状**：
- **活跃主控制台**：`ControlScreen` 默认进入 `Lab0`（`Base`），中央竖条（`CenterControlRail`）含连接状态入口与 `Fn Num`（`Lab1`）/`Base`（`Lab0`，居中）/`Mouse Nav`（`Lab2`）层控件（上下滑切换、点击归中），由 `LabInteraction.kt` + `LabInteractionScreen.kt` 驱动（双侧 5×5 手势矩阵；`Mouse Nav` 左侧切换触控板/滚轮）。
- **保留回归代码**：`ControlPage.Keyboard`、`ControlPage.Touchpad`、`SettingsScreen.kt` 及 `input/surface/` schema/runtime/validator/store 不在主导航中，保留用于 HID/触控板回归对照与 Lab 迁入统一 schema 的基线。

## 文档导航（按需读取）

仅维护白名单常青文档；代码与 `HidCapabilityCatalog` 是唯一事实源。

| 任务类型 | 先读文档 |
| --- | --- |
| 项目概览与构建入口 | [README.md](README.md) |
| 文档目录 | [docs/README.md](docs/README.md) |
| HID descriptor/编码/会话/前景服务，或布局/runtime/Lab 边界 | [docs/architecture.md](docs/architecture.md) |
| 产品定位、非目标、当前基线与阶段演进 | [docs/roadmap.md](docs/roadmap.md) |

## 架构硬边界（不可打破）

1. **标准 Bluetooth HID，桌面零伴生软件**：仅经 `BluetoothHidDescriptor` 暴露组合设备（Keyboard `0x01` / Relative Mouse `0x02` / Consumer Control `0x03`，`SUBCLASS1_COMBO`），无桌面驱动或私有协议。
2. **输入分层解耦**：UI/手势、表面布局与行为（`input/surface/`、`LabInteraction.kt`）、动作分发（`ActionDispatcher`，按 `SessionSnapshot.canSendInput` 闸控）与 HID 传输（`hid/`）严格分离；UI 不直接调用 `BluetoothHidDevice`。
3. **单一 HID 能力真源**：修饰键、键位、鼠标键与 consumer usage 均由 `HidCapabilityCatalog` 定义，`SurfaceProfileValidator`、`LabKeyBinding` 与 `HidReportEncoder` 共同消费。
4. **状态释放不变量（禁卡键）**：断连、切换 host、HID 注销、服务断开、切层/切页或触摸取消（`ACTION_CANCEL` / `ZoneCancel`）时，须经 `HidReportEncoder.releaseAllPackets`、`BluetoothHidController.releaseHeldInput`/`clearHeldInputState` 及 UI/reducer 释放全部按住的键位、修饰键与鼠标键。
5. **纯 Kotlin 核心可单测**：`HidReportEncoder`、`QueuedActionDispatcher`、`ControlPresenter`、`LabInteraction` 及 `input/surface/`（除 `UserSurfaceProfileStore`）保持 Android 无关，直接跑 JVM 单测。

## 代码地图

```text
app/src/main/
├── AndroidManifest.xml                  # 蓝牙权限、userLandscape MainActivity、connectedDevice 前台服务
└── java/io/github/xhugoliu/touckey/
    ├── MainActivity.kt                  # 横屏沉浸式壳、权限/蓝牙/可发现性弹窗、前台服务启停
    ├── TouckeyApplication.kt / app/AppContainer.kt  # Application 宿主与手动 DI
    ├── ui/TouckeyApp.kt & ui/theme/     # Compose 根绑定与 Material 3 主题
    ├── core/model/                      # ConnectionStatus、HostDevice
    ├── session/SessionController.kt     # SessionSnapshot、HostControlState、SessionHostCommand
    ├── hid/
    │   ├── BluetoothHidDescriptor.kt    # 组合 Report Map (0x01/0x02/0x03) 与 SDP/QoS
    │   ├── HidCapabilityCatalog.kt      # HID 用途单一真源
    │   ├── HidReportEncoder.kt          # 纯 Kotlin 编码器（6KRO、修饰键、鼠标状态、全释放包）
    │   ├── HidGateway.kt / BluetoothHidController.kt  # HID 生命周期、host 切换、发送队列、卡键释放
    │   └── BluetoothHidForegroundService.kt           # connectedDevice 保活服务
    ├── input/
    │   ├── InputAction.kt / ActionDispatcher.kt / QueuedActionDispatcher.kt
    │   └── surface/                     # SurfaceSchema/Runtime/Validator、BehaviorReducer、Profiles、Store
    └── feature/control/
        ├── ControlModels.kt / ControlPresenter.kt     # 纯状态派生（连接态、SetupPrompt、主机动作）
        ├── ControlScreen.kt             # 主壳、CenterControlRail、连接弹窗 + 保留旧 Keyboard/Touchpad
        ├── LabInteraction.kt / LabInteractionScreen.kt  # 活跃 3 层 5×5 矩阵与 Lab2 触控板
        ├── ModifierMode.kt / SettingsScreen.kt        # 修饰键辅助与保留旧布局编辑器
app/src/test/java/io/github/xhugoliu/touckey/
├── feature/control/   # ControlPresenterTest、LabInteractionTest、ModifierModeTest
├── hid/               # HidReportEncoderTest
├── input/             # QueuedActionDispatcherTest
└── input/surface/     # BehaviorReducerTest、SurfaceProfileValidatorTest、SurfaceRuntimeTest、UserSurfaceProfilesTest
```

## 工具链与验证命令

- **工具链**：JDK 25（JVM 目标 17）、Gradle Wrapper `9.1.0`（configuration cache 开启）、AGP `9.0.1`、Kotlin `2.2.21`、Android SDK API `36`（`local.properties` 或 `ANDROID_HOME`）。
- **常用命令**：

```bash
./gradlew testDebugUnitTest   # 纯 JVM 单测（9 个套件，改动逻辑必跑）
./gradlew lintDebug           # Android Lint 静态检查
./gradlew assembleDebug       # 构建 debug APK（app/build/outputs/apk/debug/app-debug.apk；release 未签名）
```

- **边界提示**：ADB 安装启动成功不等价于桌面 Bluetooth HID 端到端通过；禁止写入本机绝对路径、手机 IP 或配对码。
