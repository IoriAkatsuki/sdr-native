# SDR Native

**在 GNOME 快速设置中一键开启原生色域 SDR，并自动保持状态。**

[![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE)
![GNOME Shell: 50 / 51](https://img.shields.io/badge/GNOME_Shell-50%20%2F%2051-4a86cf)

[English](README.md) · [Releases](https://github.com/IoriAkatsuki/sdr-native/releases/latest) · [反馈问题](https://github.com/IoriAkatsuki/sdr-native/issues)

![为什么需要 SDR Native](assets/why-sdr-native.svg)

## 为什么需要这个插件？

在 GNOME 50 / 51 中，Mutter 已经原生支持 `sdr-native` 模式，可以让宽色域显示器在 SDR 下直接以面板原生色域输出。但系统自带的“显示设置”只提供了默认 SDR（`default`）和 HDR 开关，并没有为 `sdr-native` 暴露 UI 入口。

即使通过命令行或 D-Bus 手动切到 `sdr-native`，每次重新登录、睡眠唤醒、显示器热插拔，或者在设置里关闭 HDR 后，GNOME 都会自动将输出重置回 `default`。

**SDR Native**（插件名：**Force SDR Native**）正是为了解决这一日常痛点：

- 在 **GNOME 快速设置**中提供原生风格的 **SDR Native** 开关，一键切换所有兼容的 SDR 显示器。
- 在登录、唤醒、热插拔和关闭 HDR 后自动恢复 `sdr-native`。
- 正在使用 HDR 的显示器保持原样，互不干扰。

> **说明**：原生色域 SDR 会让宽色域显示器直接发挥面板完整色域（与 HDR 或 ICC 校色不同），未经过色彩管理的 sRGB 内容在宽色域屏幕上会显得更鲜艳。

## 为什么需要专门的扩展仓库，而不是一条脚本？

单靠一条 `gdctl` 命令在日常桌面中很难用得顺手：每次状态变化都要重新执行，子进程容易卡顿，还可能误触 HDR 屏幕或覆盖现有的显示布局。本仓库基于 Mutter 原生 D-Bus 接口构建了一套完整的事件驱动方案：

![SDR Native 工作原理](assets/architecture-workflow.svg)

- **原生异步 D-Bus**：通过 `Gio.DBusProxy` 直接调用 `org.gnome.Mutter.DisplayConfig`，不启动 `gdctl` 子进程，不阻塞 GNOME Shell 主线程。
- **事件驱动自动恢复**：监听 `MonitorsChanged` 信号（内置 900ms 防抖），无论是热插拔、睡眠唤醒还是开关 HDR，都能无缝恢复。
- **无损且无侵入**：切换时完整保留分辨率/刷新率模式、VRR、缩放、位置、旋转、主屏、RGB 范围、欠扫描、布局模式等全部配置；仅采用临时应用，绝不改写 `~/.config/monitors.xml`。
- **精细的逐屏保护**：自动跳过 HDR 输出，并在应用前校验 EDID RGB 原色，避免退化 EDID 导致异常色彩变换。
- **真实状态回显**：快速设置卡片实时反馈合成器真实状态（已开启、部分开启、切换中、HDR 保持不变、EDID 保护等）。
- **同源 CLI 与测试套件**：附带复用同一控制器的 `apply-once.js` 独立命令行工具，以及基于独立 D-Bus 会话的回归测试。

## 环境要求

- **GNOME Shell / Mutter 50 或 51**（**Wayland** 会话）
- 显示器在 Mutter 中报告的 `supported-color-modes` 包含 `sdr-native`

## 安装

### 方式一：从 GitHub Releases 安装（推荐）

从 [GitHub Releases](https://github.com/IoriAkatsuki/sdr-native/releases/latest) 下载 `force-sdr-native@oasis.github.io.shell-extension.zip` 和 `SHA256SUMS` 到同一目录，然后执行：

```bash
sha256sum -c SHA256SUMS
gnome-extensions install --force ./force-sdr-native@oasis.github.io.shell-extension.zip
```

### 方式二：从源码打包安装

需要 `git` 和 `gnome-extensions`：

```bash
git clone https://github.com/IoriAkatsuki/sdr-native.git
cd sdr-native
gnome-extensions pack . \
  --extra-source=displayConfig.js \
  --extra-source=apply-once.js \
  --extra-source=README.md \
  --extra-source=README.zh-CN.md \
  --extra-source=LICENSE \
  --extra-source=COPYING.md \
  --out-dir=.
gnome-extensions install --force ./force-sdr-native@oasis.github.io.shell-extension.zip
```

### 启用插件

安装或更新完成后，注销并重新登录以加载最新扩展代码，然后执行：

```bash
gnome-extensions enable force-sdr-native@oasis.github.io
```

## 使用方式

- **快速设置开关**：打开 GNOME 右上角快速设置，点击 **SDR Native** 即可在 `sdr-native` 与 `default` 之间切换所有兼容的 SDR 输出。
- **自动恢复**：启用插件后自动生效。手动关闭开关会将兼容输出恢复为 `default`，并暂停当前会话的自动恢复，直到下次登录或重新启用。

### 独立命令行工具

也可以在图形会话的终端或快捷键中直接调用同一套控制器：

```bash
gjs -m apply-once.js        # 单次应用 sdr-native
gjs -m apply-once.js --off  # 将兼容 SDR 输出恢复为 default
```

*（如果插件处于运行状态，执行 `--off` 前请先关闭快速设置中的开关，以免自动恢复重新切回 `sdr-native`。）*

## 排障与卸载

查看插件状态和运行日志：

```bash
gnome-extensions info force-sdr-native@oasis.github.io
journalctl -b _COMM=gnome-shell --grep=force-sdr-native
```

如需卸载，可先关闭快速设置中的开关以恢复 `default`，再执行：

```bash
gnome-extensions disable force-sdr-native@oasis.github.io
gnome-extensions uninstall force-sdr-native@oasis.github.io
```

## 开发与测试

项目采用纯 GJS JavaScript 编写，无需 npm 依赖或构建步骤：

- `extension.js` — 快速设置界面与插件生命周期
- `displayConfig.js` — 异步 Mutter DisplayConfig 控制器与 EDID 校验
- `apply-once.js` — 复用 `displayConfig.js` 的独立命令行入口
- `tests/` — 隔离 D-Bus 后端、UI 与 CLI 回归测试

运行测试（依赖 `gjs`、`node`、`dbus-run-session` 和 `timeout`）：

```bash
sh tests/run.sh
```

欢迎提交 Issue 和 PR。反馈问题时请附上 GNOME Shell / Mutter 版本、显卡与显示器型号、复现步骤以及相关 `journalctl` 日志。

## 许可证

基于 [GPL-2.0-or-later](LICENSE) 开源，详见 [COPYING.md](COPYING.md)。
