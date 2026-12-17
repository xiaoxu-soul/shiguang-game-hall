# 时光游戏厅

Android 怀旧游戏大厅，一个 App 集成 Java/J2ME、冒泡 MRP、NES，以及正在接入的塞班 Symbian（EKA2L1 内核）模拟能力。界面采用手机模型机皮肤（`PhoneShellSkin`），支持虚拟摇杆、数字键盘、横竖屏切换和长按删除游戏。

## 当前进度（v11）

- Java/J2ME：已接入 J2ME-Loader 内核，竖屏左列（锁 / 全屏 / OK / 摇杆）与右侧数字键盘顶底对齐，横屏键盘上方图标居中。
- MRP 冒泡：已接入 Mrpoid 内核，像素风模型机界面，关闭按钮位于机身右上角圆角内。
- NES：InfoNES 内核，支持虚拟手柄、4/8 向摇杆切换、调色板修正。
- 大厅：单文件 `assets/index.html`，触屏设备全屏铺满、自适应多列网格、长按条目弹出删除确认。
- 塞班 Symbian：采用三步走方案（官方 EKA2L1 内核验证 → 照 Java 页建塞班页 → 彻底融合：仅编 EKA2L1 core 为 `.so`，配自写原生界面与 Java 风格皮肤）。计划合入 EKA2L1（GPLv3）。

## 目录结构

```
src/
  app-android/                     冒泡大厅与网页 UI（含 assets/index.html）
  J2ME-Loader/                     Java/J2ME 内核及 PhoneShellSkin 皮肤
  nes-src/                         NES 内核
```

> 说明：当前仓库为对外公开的源码入口与核心改动快照，完整可构建工程随版本同步整理；第三方组件来源与许可证见 [NOTICE.md](NOTICE.md)。

## 开源许可

本项目原创代码以 **GNU General Public License v3.0 or later（GPL-3.0-or-later）** 发布。后续合入 EKA2L1（GPLv3）后，整体分发同样遵循 GPLv3。

第三方组件保持各自许可证：

- J2ME-Loader（Apache-2.0）
- Mrpoid Project / edroid 公共库（Apache-2.0 / LGPL-2.1）
- InfoNES（LGPL）
- EKA2L1（GPLv3，接入中）

本项目不包含任何商业游戏、Nokia/Symbian 固件 ROM 或盗版资源。ROM 需用户从自有真机合法导出。

## 构建

需 JDK 21、Android SDK、Gradle 9.x；在 `src/J2ME-Loader` 目录执行 `gradle :app:assembleOpenDebug`。

## 来源与致谢

详见 [NOTICE.md](NOTICE.md)。
