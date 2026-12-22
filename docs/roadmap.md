# 路线图与产品范围

## 产品定位

Touckey 是运行在 Android 触屏上的**可塑形可编程输入表面**，通过标准 Bluetooth HID 向 Windows 与 macOS 输出键盘、相对鼠标和 consumer control，桌面端无需安装任何伴生软件。

它的核心不是远程鼠标或固定快捷遥控面板，而是两层可组合能力：

- **触屏布局层**：用户可自由定义、移动、缩放与组合按键区、手势区、触控板区和页面。
- **Quantum 行为层**：借鉴 QMK/ZMK 行为模型，将触摸输入解释为按键、修饰键、层切换、宏、tap-hold、one-shot、combo/chord 等通用动作。

默认布局与用户自定义布局最终应共用同一套 schema 与 runtime；早期测试入口或媒体按钮仅用于验证连通性，不代表长期产品形态。

## 当前已实现基线

- **Bluetooth HID 组合传输**：已完成 Keyboard (`0x01`)、Relative Mouse (`0x02`，含滚轮与横向滚动)、Consumer Control (`0x03`) 描述符与编码器，具备前台保活服务、最近主机重连/切换与断连防卡键释放。
- **活跃 3 层控制台（Lab）**：默认进入 `Base` 层，中央竖条提供连接弹窗入口与 `Fn Num` / `Base` / `Mouse Nav` 层切换，双侧 5×5 手势矩阵支持真实键位发送、双击修饰键锁定与 `Mouse Nav` 左侧触控板/滚轮。
- **初步 Surface Schema / Runtime 基线**：已在 `input/surface/` 落地 `SurfaceSchema`、`SurfaceRuntime`、`BehaviorReducer`（Preset/Hold）、`SurfaceProfileValidator`（含 36dp/48dp 触控尺寸检查）及 `SharedPreferences` 持久化，目前由保留的旧 `Keyboard` / `SettingsScreen` 回归路径与 9 个 JVM 单元测试套件覆盖。

## 分阶段演进

### Phase 1：HID 传输与会话稳定性收口

- 在现代 Windows 与 macOS 主机上完成键盘、修饰键组合、鼠标移动、点击拖拽、纵/横向滚动与媒体键端到端实机验证。
- 确保配对、重连、切主机、后台切换与触摸取消全路径不残留卡键或按键锁定状态。

### Phase 2：统一 Surface Schema 与 Quantum 行为核心

- 将当前硬编码的 Lab 默认 3 层控制台迁入统一 `input/surface/` schema 与 runtime，消除双套 UI/行为路径。
- 扩展 `BehaviorReducer` 为完整的纯 Kotlin Quantum 行为引擎：多层切换、基础宏、tap-hold、one-shot modifier、combo/chord 与通用手势映射。
- 维持核心逻辑与 Android UI 解耦，以 JVM 单元测试作为行为回归门禁。

### Phase 3：可编辑触屏表面

- 提供面向手机横屏的触屏布局编辑器：创建、移动、缩放、分组与删除按键区、手势区和触控板区。
- 在编辑流中实时执行吸附、误触边距、最小触控尺寸与 `HidCapabilityCatalog` 校验。
- 升级配置存储以支持多场景/分系统（Windows / macOS）profile 的本地持久化与导入/导出。

### Phase 4：产品化与体验打磨

- 优化蓝牙配对与多主机切换引导、提供开箱即用的内置 profile 模板、完善按压/层/宏运行时的视觉与触觉反馈。
- 探索按场景/应用切换布局与输入调试回放工具。

## 明确非目标（暂不做）

- 桌面端伴生软件或自定义桌面驱动。
- 将固定快捷遥控器面板作为长期产品形态。
- 伪装原生 MacBook 触摸板或 Windows Precision Touchpad（优先标准 HID 兼容性，差异化来自可塑形表面与 Quantum 行为层）。
- 在经典 Bluetooth HID 组合设备完全稳定前过早投入 BLE HOGP 专用协议。
- 远程桌面/屏幕串流、云端同步、插件市场、游戏手柄仿真。
