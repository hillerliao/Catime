---
name: auto-start-on-unlock
overview: 为 Catime 添加\"屏幕解锁时自动开始倒计时\"功能：检测 Windows 会话解锁事件，自动以默认时长启动倒计时，支持开关切换并持久化偏好设置。倒计时结束后显示 10 秒全屏遮罩倒计时提示，然后自动锁屏。
todos:
  - id: add-config-support
    content: 使用 [subagent:code-explorer] 确认配置文件结构后，在 config.h 的 TimerState 添加 auto_start_on_unlock 字段；在 config_defaults.c 中添加配置元数据；在 resource.h 中添加 CLOCK_IDM_AUTO_START_UNLOCK 和 TIMER_ID_UNLOCK_OVERLAY
    status: pending
  - id: add-wts-registration
    content: 在 window_message_handlers.c 的 HandleCreate 添加 WTSRegisterSessionNotification，HandleDestroy 添加 WTSUnRegisterSessionNotification；声明 HandleSessionChange
    status: pending
    dependencies:
      - add-config-support
  - id: add-unlock-handler
    content: 在 window_procedure.c 新增 HandleSessionChange 处理器（检测 WTS_SESSION_UNLOCK + 检查配置 + 启动倒计时），注册到 MESSAGE_DISPATCH_TABLE
    status: pending
    dependencies:
      - add-wts-registration
  - id: add-overlay-and-timeout
    content: 在 timer.h 声明 g_auto_start_unlock_active，timer.c 中定义；timer_events.c 新增 ShowUnlockTimeoutOverlay 全屏遮罩+10秒倒计时+锁屏函数，修改 HandleCountdownCompletion 分流
    status: pending
    dependencies:
      - add-unlock-handler
  - id: add-menu-and-command
    content: 在 tray_menu.c 右键菜单添加"Auto Start on Unlock"勾选项；在 window_commands.c 新增 CmdToggleAutoStartUnlock 命令处理器并注册到 COMMAND_DISPATCH_TABLE
    status: pending
    dependencies:
      - add-config-support
  - id: add-libs-and-i18n
    content: 在 CMakeLists.txt 添加 wtsapi32 链接；在所有 11 个语言 INI 文件中添加 "Auto Start on Unlock" 翻译条目（英文=英文，中文=屏幕解锁时自动开始，其余参考已有翻译模式）
    status: pending
    dependencies:
      - add-config-support
---

## 产品概述

为 Catime（纯 C Win32 倒计时/番茄钟工具）增加一个可选功能：检测到屏幕解锁后，自动以用户偏好的时长启动倒计时；倒计时结束后，显示全屏黑色半透明遮罩，用 10 秒倒计时提醒用户即将锁屏，最后自动锁定工作站。

## 核心功能

1. **屏幕解锁检测**：利用 Windows WTS API 监听工作站解锁事件，检测到 WTS_SESSION_UNLOCK 后自动触发
2. **自动开始倒计时**：使用用户设定的默认时长（默认 25 分钟/1500 秒）启动倒计时，若已有计时器在运行则不重复启动
3. **时长可切换并记忆**：复用已有的 default_start_time 配置，用户可通过现有"修改默认倒计时"功能调整时长
4. **倒计时结束 → 全屏遮罩提醒**：倒计时归零后，全屏黑色半透明遮罩覆盖所有显示器，中央白色大号文字显示"屏幕将在 N 秒后锁定"，每秒更新
5. **自动锁屏**：10 秒倒计时归零后自动调用 LockWorkStation() 锁定工作站
6. **遮罩可取消**：支持按 ESC 键或点击鼠标取消遮罩，取消后回到正常倒计时结束状态（显示通知）
7. **可选开关**：通过托盘菜单勾选项控制功能启用/关闭，默认关闭

## 技术栈

- **语言/平台**：C11 (C99+)，Windows Win32 API
- **构建系统**：CMake (MSVC/MinGW-w64)
- **配置格式**：INI 文件（`%APPDATA%\Catime\config.ini`）
- **多语言**：嵌入式 INI 资源（11 种语言，通过 RCDATA 嵌入）
- **相关 API**：WTSRegisterSessionNotification / WM_WTSSESSION_CHANGE / WTS_SESSION_UNLOCK / LockWorkStation / WS_EX_LAYERED UpdateLayeredWindow

## 实现方案

### 核心策略

利用 Windows Terminal Services API 注册会话通知，通过 `WM_WTSSESSION_CHANGE` 消息的 `WTS_SESSION_UNLOCK` 事件检测屏幕解锁。该方案零 CPU 开销、与系统锁屏事件完全同步。

解锁事件触发后：

1. 检查配置开关 `auto_start_on_unlock` — 若关闭则忽略
2. 检查计时器是否已在运行（防止冲突）— 若运行中则忽略
3. 设置全局标志 `g_auto_start_unlock_active = TRUE`
4. 调用 `StartDefaultCountDown(hwnd)` 启动倒计时

倒计时完成后（`HandleCountdownCompletion`）：

1. 检查 `g_auto_start_unlock_active` — 若为 FALSE 则走正常超时处理
2. 若为 TRUE 且已启用：

- 创建全屏黑色半透明分层窗口（WS_EX_LAYERED + WS_EX_TOPMOST + WS_EX_TOOLWINDOW）
- 使用 WM_TIMER（ID: TIMER_ID_UNLOCK_OVERLAY）每秒更新一次，共 10 秒
- 处理 ESC / 鼠标点击取消遮罩
- 10 秒后调用 LockWorkStation() 并销毁遮罩窗口

### 关键设计决策

1. **WTS API vs 轮询**：选择 WTS API 通知机制，零 CPU 开销
2. **全局标志区分类型**：使用 `g_auto_start_unlock_active` 区分"解锁触发"和"普通"倒计时
3. **遮罩实现**：创建独立的分层窗口而非修改主窗口，避免干扰主窗口逻辑；使用现有通知窗口类似的 `SetLayeredWindowAttributes` 模式
4. **配置隔离**：仅新增一个 BOOL 开关，时长复用 `default_start_time`，不增加冗余配置
5. **注册/注销时机**：`HandleCreate` 中注册、`HandleDestroy` 中注销

### 实现注意事项

- **链接库**：`wtsapi32.lib` — 需在 CMakeLists.txt 中添加
- **头文件**：`#include <wtsapi32.h>` — 需在 window_message_handlers.c 中引入
- **防重复启动**：解锁触发前检查 `CLOCK_SHOW_CURRENT_TIME`、`CLOCK_COUNT_UP`、`CLOCK_TOTAL_TIME > 0` 以及番茄钟状态
- **遮罩窗口资源管理**：确保遮罩窗口在程序退出、锁屏完成或用户取消时正确销毁
- **多显示器支持**：遮罩窗口覆盖整个虚拟桌面（GetSystemMetrics(SM_XVIRTUALSCREEN) / SM_CXVIRTUALSCREEN）

## 架构设计

### 系统架构

```mermaid
flowchart TD
    A[Windows 解锁事件] -->|WTS_SESSION_UNLOCK| B[HandleSessionChange]
    B --> C{auto_start_on_unlock\n已开启?}
    C -->|否| D[忽略]
    C -->|是| E{计时器已在运行\n或番茄钟活跃?}
    E -->|是| D
    E -->|否| F[g_auto_start_unlock_active = TRUE]
    F --> G[StartDefaultCountDown]
    G --> H[正常倒计时运行]
    
    H -->|倒计时归零| I{unlock_active}
    I -->|否| J[走正常超时流程]
    I -->|是| K[创建全屏遮罩窗口]
    K --> L[WM_TIMER 每秒更新\n显示 N/10 秒]
    L --> M{用户取消?\nESC/点击}
    M -->|是| N[销毁遮罩\n停止锁屏]
    M -->|否| O{10 秒到?}
    O -->|否| L
    O -->|是| P[LockWorkStation]
    P --> Q[销毁遮罩\ng_flag = FALSE]
```

### 数据流

```mermaid
flowchart LR
    A[config.ini] -->|ReadConfig| B[AppConfig.timer.auto_start_on_unlock]
    C[托盘菜单切换] -->|WriteConfigBoolAtomic| A
    D[WM_WTSSESSION_CHANGE\nWTS_SESSION_UNLOCK] -->|解锁处理器| E{auto_start_on_unlock\n&& 无活动计时器?}
    E -->|是| F[StartDefaultCountDown]
    F -->|default_start_time| G[倒计时运行]
    G -->|时间到| H{g_auto_start_unlock_active}
    H -->|TRUE| I[全屏遮罩窗口]
    I -->|10 秒倒计时| J[LockWorkStation / 用户取消]
    J -->|结束| K[g_auto_start_unlock_active=FALSE]
```

## 目录结构

```
d:/prj/archive/Catime/
├── CMakeLists.txt                                               # [MODIFY] 添加 wtsapi32 链接库
├── include/
│   ├── config.h                                                 # [MODIFY] TimerState 新增 BOOL auto_start_on_unlock
│   └── timer/timer.h                                            # [MODIFY] 声明 extern BOOL g_auto_start_unlock_active
├── resource/
│   ├── resource.h                                               # [MODIFY] 新增 CLOCK_IDM_AUTO_START_UNLOCK 菜单 ID
│   │                                                            #          新增 TIMER_ID_UNLOCK_OVERLAY 定时器 ID
│   └── languages/
│       ├── en.ini                                               # [MODIFY] "Auto Start on Unlock" = "Auto Start on Unlock"
│       ├── zh_CN.ini                                            # [MODIFY] "Auto Start on Unlock" = "屏幕解锁时自动开始"
│       ├── zh-Hant.ini                                          # [MODIFY] "Auto Start on Unlock" = "螢幕解鎖時自動開始"
│       ├── de.ini                                               # [MODIFY] "Auto Start on Unlock" 翻译
│       ├── es.ini                                               # [MODIFY] 同上
│       ├── fr.ini                                               # [MODIFY] 同上
│       ├── it.ini                                               # [MODIFY] 同上
│       ├── ja.ini                                               # [MODIFY] 同上
│       ├── ko.ini                                               # [MODIFY] 同上
│       ├── pt.ini                                               # [MODIFY] 同上
│       └── ru.ini                                               # [MODIFY] 同上
├── src/
│   ├── config/
│   │   └── config_defaults.c                                    # [MODIFY] 添加 AUTO_START_ON_UNLOCK 配置元数据条目
│   ├── timer/
│   │   ├── timer.c                                              # [MODIFY] 定义 g_auto_start_unlock_active = FALSE
│   │   └── timer_events.c                                       # [MODIFY] 新增 ShowUnlockTimeoutOverlay 函数（全屏遮罩+10秒倒计时+锁屏）
│   │                                                            #          HandleCountdownCompletion 中检查 g_auto_start_unlock_active
│   └── window_procedure/
│       ├── window_message_handlers.c                            # [MODIFY] HandleCreate 添加 WTSRegisterSessionNotification
│       │                                                            #          HandleDestroy 添加 WTSUnRegisterSessionNotification
│       ├── window_message_handlers.h                            # [MODIFY] 声明 HandleSessionChange、HandleUnlockOverlay 处理器
│       ├── window_procedure.c                                   # [MODIFY] 新增 HandleSessionChange 处理器
│       │                                                            #          MESSAGE_DISPATCH_TABLE 注册 WM_WTSSESSION_CHANGE
│       │                                                            #          新增 HandleUnlockOverlayTimer 定时器处理器
│       └── window_commands.c                                    # [MODIFY] 新增 CmdToggleAutoStartUnlock 命令处理器
│            │                                                        #          COMMAND_DISPATCH_TABLE 注册 CLOCK_IDM_AUTO_START_UNLOCK
│            └── tray/
│                └── tray_menu.c                                 # [MODIFY] ShowColorMenu 添加"Auto Start on Unlock"勾选项
```

## 关键代码结构

### 新增全局变量

```c
// timer/timer.h 中声明
extern BOOL g_auto_start_unlock_active;

// timer/timer.c 中定义
BOOL g_auto_start_unlock_active = FALSE;
```

### 新增配置结构体字段

```c
// config.h - TimerState 结构体
typedef struct {
    int default_start_time;
    BOOL auto_start_on_unlock;  // 新增：解锁时自动开始倒计时
} TimerState;
```

### 新增资源 ID

```c
// resource.h
#define CLOCK_IDM_AUTO_START_UNLOCK 40120  // 菜单 ID（接在现有语言 ID 之后）
#define TIMER_ID_UNLOCK_OVERLAY 3000       // 遮罩定时器 ID
```

### 遮罩窗口核心逻辑

```c
// timer_events.c 中新增
static void ShowUnlockTimeoutOverlay(HWND hwndOwner) {
    // 1. 创建全屏黑色半透明窗口
    // 2. 设置 WS_EX_LAYERED | WS_EX_TOPMOST | WS_EX_TOOLWINDOW
    // 3. 设置透明度为 200/255 (~78%)
    // 4. 初始化倒计时为 10 秒
    // 5. 设置 WM_TIMER 每秒更新
    // 6. 在 WM_PAINT 中绘制：黑色背景 + 白色大号文字 "屏幕将在 X 秒后锁定"
    // 7. 处理 WM_KEYDOWN (VK_ESCAPE) 和 WM_LBUTTONDOWN 取消
    // 8. 10 秒后 LockWorkStation() + DestroyWindow
}
```

# Agent Extensions

本次任务只涉及对现有纯 C/Win32 代码库的功能增强。代码探索使用了 [subagent:code-explorer] 进行多文件搜索和模式分析，找出了消息分发表、命令分发表、配置元数据表等关键架构模式。其余实现不涉及可用扩展列表中的 Skills、MCP 或 SubAgent。