---
name: auto-start-on-unlock
overview: 为 Catime 添加"屏幕解锁时自动开始倒计时"功能：检测 Windows 会话解锁事件，自动以默认时长启动倒计时，支持开关切换并持久化偏好设置。
todos:
  - id: add-config-support
    content: 在 config.h 的 TimerState 中添加 auto_start_on_unlock 字段；在 config_defaults.c 中添加配置元数据项和默认值；在 resource.h 中添加 CLOCK_IDM_AUTO_START_UNLOCK 菜单 ID
    status: pending
  - id: add-dispatch-and-handlers
    content: 在 window_procedure.c 中添加 HandleSessionChange 处理器并注册到消息分发表；在 window_message_handlers.c 的 HandleCreate/HandleDestroy 中注册/注销 WTS 会话通知
    status: pending
    dependencies:
      - add-config-support
  - id: add-menu-and-commands
    content: 在 tray_menu.c 的右键菜单中添加"Auto Start on Unlock"勾选项；在 window_commands.c 中添加菜单命令切换处理逻辑
    status: pending
    dependencies:
      - add-config-support
  - id: add-libs-and-i18n
    content: 在 CMakeLists.txt 中添加 wtsapi32 链接；在所有 11 个语言 INI 文件中添加 "Auto Start on Unlock" 翻译条目
    status: pending
    dependencies:
      - add-config-support
---

## 产品概述

为 Catime（纯 C Win32 倒计时/番茄钟工具）增加"屏幕解锁自动开始倒计时"功能。

## 核心功能

1. **屏幕解锁检测**：利用 Windows API 监听工作站解锁事件，检测到解锁后自动触发倒计时
2. **自动开始倒计时**：使用用户预设的默认时长（默认为 25 分钟/1500 秒）启动倒计时，如果已有计时器在运行则不重复启动
3. **配置持久化**：在 INI 配置文件中记住功能的开关状态
4. **托盘菜单控制**：在右键菜单中添加勾选项，便于用户快速开启/关闭此功能
5. **时长复用**：直接复用已有的"默认倒计时时长"设置（用户可通过现有的"修改默认倒计时"功能切换时长）

## 技术栈

- **语言/平台**：C11 (C99+)，Windows Win32 API
- **构建系统**：CMake (MSVC/MinGW-w64)
- **配置格式**：INI 文件 (`%APPDATA%\Catime\config.ini`)
- **多语言**：嵌入式 INI 资源（11 种语言，通过 RCDATA 嵌入）
- **相关 API**：WTSRegisterSessionNotification / WM_WTSSESSION_CHANGE / WTS_SESSION_UNLOCK

## 实现方案

### 核心策略

利用 Windows Terminal Services API 注册会话通知，通过 `WM_WTSSESSION_CHANGE` 消息的 `WTS_SESSION_UNLOCK` 事件检测屏幕解锁。该方案准确可靠、零 CPU 开销、与系统锁屏事件完全同步。

检测到解锁后，检查用户配置开关 `auto_start_on_unlock`，若为 TRUE 且计时器未在运行中，则调用已有的 `StartDefaultCountDown(hwnd)` 启动倒计时，该函数使用 `g_AppConfig.timer.default_start_time`（默认 1500 秒 = 25 分钟）。

### 关键设计决策

1. **WTS API vs 轮询**：选择 WTS API 通知机制而非轮询。WTS 提供事件驱动的回调，零 CPU 开销，严格同步；轮询会引入不必要的 CPU 占用和检测延迟。
2. **时长配置**：复用现有 `default_start_time`（用户可通过"修改默认倒计时"更改），仅新增一个 BOOL 开关。不增加冗余配置项。
3. **注册/注销时机**：在 `WM_CREATE` 中注册、`WM_DESTROY` 中注销（遵循现有 `HandleCreate`/`HandleDestroy` 模式），确保生命周期管理正确。
4. **消息处理**：直接添加到 `MESSAGE_DISPATCH_TABLE`，与 `HandlePowerBroadcast` 并排放置，保持代码结构一致性。
5. **菜单项**：在右键菜单中与现有开关项（如"置顶"）风格一致，使用勾选标记表示状态。

### 实现注意事项

- **链接库**：`CMakeLists.txt` 需要添加 `wtsapi32` 到 `target_link_libraries`
- **头文件**：需要 `#include <wtsapi32.h>`
- **防重复启动**：处理 `WTS_SESSION_UNLOCK` 时检查计时器是否已在运行，避免在番茄钟模式中重复启动
- **默认关闭**：功能默认关闭（opt-in），用户通过托盘菜单手动开启

## 架构设计

### 系统架构

```mermaid
flowchart TD
    A[Windows 锁屏事件] -->|WTS_SESSION_UNLOCK| B[WM_WTSSESSION_CHANGE 处理器]
    B --> C{auto_start_on_unlock\n已开启?}
    C -->|否| D[忽略事件]
    C -->|是| E{计时器是否\n已在运行?}
    E -->|是| D
    E -->|否| F[调用 StartDefaultCountDown]
    F --> G[倒计时开始]
```

### 数据流

```mermaid
flowchart LR
    A[config.ini] -->|ReadConfig| B[AppConfig.timer.auto_start_on_unlock]
    C[托盘菜单切换] -->|WriteIniBool| A
    D[WM_WTSSESSION_CHANGE] -->|WTS_SESSION_UNLOCK| E[解锁处理器]
    E -->|g_AppConfig.timer.auto_start_on_unlock| F{已开启?}
    F -->|是| G[StartDefaultCountDown]
    G --> H[使用 default_start_time 启动倒计时]
```

## 目录结构

### 全部修改/新增文件清单

```
d:/prj/archive/Catime/
├── CMakeLists.txt                                          # [MODIFY] 添加 wtsapi32 链接库
├── include/
│   └── config.h                                            # [MODIFY] TimerState 新增 BOOL auto_start_on_unlock
├── resource/
│   ├── resource.h                                          # [MODIFY] 新增菜单 ID: CLOCK_IDM_AUTO_START_UNLOCK
│   └── languages/
│       ├── en.ini                                          # [MODIFY] 添加 "Auto Start on Unlock" = "Auto Start on Unlock"
│       ├── zh_CN.ini                                       # [MODIFY] 添加 "Auto Start on Unlock" = "屏幕解锁时自动开始"
│       ├── zh-Hant.ini                                     # [MODIFY] 添加 "Auto Start on Unlock" = "螢幕解鎖時自動開始"
│       ├── de.ini                                          # [MODIFY] 添加翻译
│       ├── es.ini                                          # [MODIFY] 添加翻译
│       ├── fr.ini                                          # [MODIFY] 添加翻译
│       ├── it.ini                                          # [MODIFY] 添加翻译
│       ├── ja.ini                                          # [MODIFY] 添加翻译
│       ├── ko.ini                                          # [MODIFY] 添加翻译
│       ├── pt.ini                                          # [MODIFY] 添加翻译
│       └── ru.ini                                          # [MODIFY] 添加翻译
├── src/
│   ├── config/config_defaults.c                            # [MODIFY] 添加 AUTO_START_ON_UNLOCK 配置元数据条目
│   ├── window_procedure/
│   │   ├── window_message_handlers.c                       # [MODIFY] HandleCreate 添加 WTSRegisterSessionNotification
│   │   │                                                   #          HandleDestroy 添加 WTSUnRegisterSessionNotification
│   │   ├── window_procedure.c                              # [MODIFY] 新增 HandleSessionChange 处理器
│   │   │                                                   #          注册到 MESSAGE_DISPATCH_TABLE
│   │   └── window_commands.c                               # [MODIFY] 处理新菜单命令的切换逻辑
│   └── tray/tray_menu.c                                    # [MODIFY] 右键菜单中添加勾选项
```

# Agent Extensions

本次任务只涉及对现有纯 C/Win32 代码库的功能增强，不涉及可用扩展列表中的任何扩展。无需使用 Skills、MCP 或 SubAgent。