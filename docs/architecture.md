# 架构说明

## 系统边界

Touckey 完全运行在 Android 端，通过标准 Bluetooth HID Device profile 将手机暴露为组合输入外设（`BluetoothHidDevice.SUBCLASS1_COMBO`），桌面端（Windows / macOS）只需按标准蓝牙外设配对，**不需要任何伴生软件或自定义驱动**。

与 QMK/ZMK 等硬件固件的本质差异在于：Touckey 的输入表面不是固定物理矩阵，而是软件定义的触屏布局。架构演进必须保持“布局定义—行为引擎—HID 传输”解耦，不把固定键位或快捷遥控按钮写死成产品模型。

## HID Report 协议边界

当前 `BluetoothHidDescriptor` 定义单一组合 Report Map，承载三类标准 report：

| Report ID | 类型 | 载荷说明 |
| --- | --- | --- |
| `0x01` | Keyboard | 8 字节标准引导风格报告：1B 修饰键位掩码 + 1B 保留 + 6B 键位 usage（6KRO） |
| `0x02` | Relative Mouse | 5 字节：1B 按键位掩码（5 键）+ `deltaX` + `deltaY` + 纵向滚轮 + AC Pan 横向滚轮 |
| `0x03` | Consumer Control | 2 字节小端 16-bit usage（音量、媒体控制等，按下后配对发送 `0x0000` 释放） |

## 当前代码架构与数据流

### 应用装配与入口

- `MainActivity`：锁定横屏沉浸式（`userLandscape` + edge-to-edge + display cutout），承接蓝牙权限（Android 12+ `BLUETOOTH_CONNECT` / `BLUETOOTH_ADVERTISE`）、打开蓝牙、300 秒可发现性弹窗，以及 `BluetoothHidForegroundService`（`connectedDevice` 类型前台保活服务）的启停。
- `AppContainer`：集中装配单一 `BluetoothHidController`（同时实现 `SessionController` 与 `HidGateway`）、`UserSurfaceProfileStore`、`QueuedActionDispatcher` 与 `ControlPresenter`。
- `TouckeyApp`：将 `SessionController.snapshots`（`StateFlow<SessionSnapshot>`）与 `UserSurfaceProfileStore.profileSet` 绑定到 `ControlScreen`。

### 两条输入链路（活跃控制台 vs 保留回归代码）

```text
[活跃主路径：Lab 3 层控制台]
Touch -> LabInteractionScreen -> LabInteraction (纯状态/手势/触控板计算)
      -> ControlPresenter.dispatch(InputAction)
      -> QueuedActionDispatcher (校验 SessionSnapshot.canSendInput)
      -> BluetoothHidController -> HidReportEncoder -> BluetoothHidDevice.sendReport

[保留回归路径：旧 Keyboard / Touchpad / Settings]
Touch -> ControlScreen (KeyboardPage / TouchpadPage) / SettingsScreen
      -> SurfaceRuntime + BehaviorReducer (+ UserSurfaceProfileStore)
      -> ControlPresenter.dispatch(InputAction) -> QueuedActionDispatcher -> BluetoothHidController
```

- **活跃主控制台**：`ControlScreen` 默认进入 `ControlPage.Lab0`（`Base`），通过中央竖条 `CenterControlRail` 提供连接状态弹窗入口与竖向层控件（`Fn Num` / `Base` / `Mouse Nav`，上下滑切换、点击归中）。`LabInteraction` 用双侧 5×5 手势矩阵与触发器状态机产出键位、修饰键锁定、重复动作与鼠标按键；在 `Mouse Nav`（`Lab2`）层左侧切换为相对指针移动、单/双指点击与按住触发滚轮模式。
- **保留回归代码**：`ControlPage.Keyboard`、`ControlPage.Touchpad` 与 `SettingsScreen` 不在 `ControlPage.primaryEntries` 中，但仍参与编译与单元测试，用作早期 HID/触控板回归对照，以及 `input/surface/` 统一 schema/runtime 的验证基线。

### 线程模型与状态安全

- `BluetoothHidController` 使用独立单线程 `callbackExecutor`（接收 `BluetoothHidDevice.Callback`）与 `sendExecutor`（异步发送高频 `PointerMove` / `Scroll` / `MouseButton` 动作），内部以 `stateLock` 保护连接态与按键状态。
- **单一 HID 能力真源**：`HidCapabilityCatalog` 统一维护修饰键位、键位 usage、鼠标按键位与 consumer usage；`HidReportEncoder`、`SurfaceProfileValidator` 与 `LabKeyBinding` 均消费该目录，确保不会出现“布局合法但编码失败”的漂移。
- **卡键释放不变量**：
  - `BluetoothHidController` 在主动断连、切换 host 前调用 `releaseHeldInput` 发送 `HidReportEncoder.releaseAllPackets(...)`；在 HID 注销、对端断开、服务断开时调用 `clearHeldInputState()` 清空本地保持态。
  - UI 与行为层在切换层/页面或收到触摸取消（`ACTION_CANCEL` / `ZoneCancel`）时同步释放本地 `activeHoldKeys` / `LabTriggerState`。
- **触控布局校验约束**：`SurfaceProfileValidator` 校验网格边界、交互区重叠、HID 能力支持，以及渲染后尺寸（硬底线 `36dp`，推荐底线 `48dp`）。

## 目标子系统边界（演进方向）

将当前硬编码的 Lab 控制台迁入统一可编程表面模型时，按以下子系统收敛职责：

1. **应用外壳层**：`MainActivity`、权限、横屏沉浸式安全区与前台服务接入。
2. **HID 服务与会话层**：`BluetoothHidController` + `BluetoothHidForegroundService`，封装注册、重连、主机切换与状态释放，对外只暴露 `SessionController` 和 `HidGateway`。
3. **布局模型（Layout Schema）**：用统一 `SurfaceLayoutProfile` 描述页面、多视口变体、按键区、触控板区、手势区与分组，默认布局与用户布局共用同一 schema。
4. **输入表面运行时（Surface Runtime）**：`SurfaceRuntime` / `SurfacePointerRuntime` 负责坐标渲染、hit-test、多指捕获与规范化 `SurfaceEvent`。
5. **Quantum 行为引擎**：在 `BehaviorReducer` 基础上扩展多层状态机、宏、tap-hold、one-shot modifier、combo/chord 与手势映射，保持纯 Kotlin 可测。
6. **动作分发与编码层**：`QueuedActionDispatcher` + `HidReportEncoder` 将 `InputAction` 流映射为标准 HID report。
7. **配置存储与编辑器**：以 `UserSurfaceProfileStore` 为起点升级为多 profile 本地持久化与导入/导出，并由独立编辑器支持移动、缩放、吸附与布局校验。

## 现实约束与参考实现

- Android `BluetoothHidDevice` 对前后台生命周期敏感，配对和持续使用时需依赖前台服务。
- Windows 与 macOS 对滚轮方向、横向滚动及部分快捷键组合的语义存在差异，需在平台 profile/keymap 层处理，而非写死在传输层。
- 参考实现：
  - `hid-barcode-scanner`（https://github.com/Fabi019/hid-barcode-scanner）：参考 Android HID 服务生命周期管理。
  - `Kontroller`（https://github.com/meromelo/Kontroller）：参考组合 HID descriptor 与触控到相对鼠标报告映射。
