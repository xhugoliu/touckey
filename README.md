<a id="zh"></a>

# Touckey

<p align="center"><a href="#en">English</a></p>

Touckey 是一个 Android 应用，可将手机变成面向桌面系统的可编程触屏输入表面，通过标准 Bluetooth HID 向 Windows 与 macOS 输出键盘、相对鼠标和媒体控制，桌面端无需安装任何伴生软件。

## 文档

- [docs/README.md](./docs/README.md) — 文档目录
- [docs/architecture.md](./docs/architecture.md) — 系统边界、当前代码架构、HID/状态不变量与演进边界
- [docs/roadmap.md](./docs/roadmap.md) — 产品定位、非目标、当前基线与分阶段路线图

## 开发

环境要求：

- JDK 25（应用 JVM 编译目标为 Java 17）
- Android SDK（API 36），在仓库根目录提供 `local.properties`（`sdk.dir=...`）或设置 `ANDROID_HOME`
- 项目内置 Gradle Wrapper `9.1.0`（AGP `9.0.1`、Kotlin `2.2.21`）

常用命令：

```bash
# 运行纯 JVM 单元测试
./gradlew testDebugUnitTest

# 运行 Android Lint 静态检查
./gradlew lintDebug

# 构建 debug APK（输出到 app/build/outputs/apk/debug/app-debug.apk）
./gradlew assembleDebug
```

## 许可证

[MIT](./LICENSE)

---

<a id="en"></a>

# Touckey

<p align="center"><a href="#zh">简体中文</a></p>

Touckey is an Android app that turns a phone into a programmable touchscreen input surface for Windows and macOS, outputting keyboard, relative mouse, and consumer media controls over standard Bluetooth HID with zero desktop companion software.

## Documentation

- [docs/README.md](./docs/README.md) — Documentation index
- [docs/architecture.md](./docs/architecture.md) — System boundaries, current architecture, HID/state invariants, and target subsystems
- [docs/roadmap.md](./docs/roadmap.md) — Product positioning, non-goals, current baseline, and phased roadmap

## Development

Requirements:

- JDK 25 (app JVM compilation target is Java 17)
- Android SDK (API 36), configured via `local.properties` (`sdk.dir=...`) or `ANDROID_HOME`
- Bundled Gradle Wrapper `9.1.0` (AGP `9.0.1`, Kotlin `2.2.21`)

Common commands:

```bash
# Run pure JVM unit tests
./gradlew testDebugUnitTest

# Run Android Lint checks
./gradlew lintDebug

# Build debug APK (output: app/build/outputs/apk/debug/app-debug.apk)
./gradlew assembleDebug
```

## License

[MIT](./LICENSE)
