---
name: auto-start-on-unlock
overview: 为 Catime 添加屏幕解锁时自动开始倒计时的功能，使用 WTS API 检测解锁事件。倒计时结束后显示 10 秒全屏遮罩并同步 SAPI 语音播报数字，最后自动锁屏。支持托盘菜单开关和时长记忆。
todos:
  - id: add-config-support
    content: 在 config.h 的 TimerState 添加 auto_start_on_unlock 字段；在 config_defaults.c 中添加配置元数据条目和默认值；在 resource.h 中添加 CLOCK_IDM_AUTO_START_UNLOCK=40113 和 TIMER_ID_UNLOCK_OVERLAY=2006
    status: pending
  - id: add-timer-global-flag
    content: 在 timer.h 声明 extern BOOL g_auto_start_unlock_active；在 timer.c 中定义并初始化为 FALSE
    status: pending
    dependencies:
      - add-config-support
  - id: add-wts-registration
    content: 在 window_message_handlers.c 的 HandleCreate 添加 WTSRegisterSessionNotification，HandleDestroy 添加 WTSUnRegisterSessionNotification；在 window_message_handlers.h 声明 HandleSessionChange
    status: pending
    dependencies:
      - add-config-support
  - id: add-unlock-handler
    content: 在 window_procedure.c 新增 HandleSessionChange 处理器（检测解锁事件+检查开关+启动倒计时），注册到 MESSAGE_DISPATCH_TABLE
    status: pending
    dependencies:
      - add-wts-registration
      - add-timer-global-flag
  - id: add-overlay-voice-lock
    content: 在 timer_events.c 新增 SpeakNumber SAPI 语音函数和 ShowUnlockTimeoutOverlay 全屏遮罩窗口（10秒倒计时+语音播报+锁屏）；修改 HandleCountdownCompletion 分流到遮罩流程
    status: pending
    dependencies:
      - add-timer-global-flag
  - id: add-menu-command
    content: 在 tray_menu.c 右键菜单添加"Auto Start on Unlock"勾选项；在 window_commands.c 新增 CmdToggleAutoStartUnlock 命令处理器并注册到 COMMAND_DISPATCH_TABLE
    status: pending
    dependencies:
      - add-config-support
  - id: add-libs-i18n
    content: 在 CMakeLists.txt 添加 wtsapi32 和 sapi 链接；在所有 11 个语言 INI 文件中添加 "Auto Start on Unlock" 翻译条目
    status: pending
    dependencies:
      - add-config-support
---

## 产品概述

为 Catime（纯 C Win32 倒计时/番茄钟工具）增加一个可选功能：检测到屏幕解锁后，自动以用户偏好的时长启动倒计时；倒计时结束后，显示全屏黑色半透明遮罩并用语音播报 10 秒倒计时，之后自动锁屏。

## 核心功能

1. **屏幕解锁检测**：利用 Windows WTS API（WTSRegisterSessionNotification）监听工作站解锁事件
2. **自动倒计时**：解锁后使用用户设定的默认时长（默认 25 分钟/1500 秒）启动倒计时
3. **时长记忆**：复用已有的 default_start_time 配置，用户可通过现有"修改默认倒计时"功能调整时长
4. **倒计时结束遮罩**：全屏黑色半透明遮罩 + 白色大号文字显示"屏幕将在 N 秒后锁定"
5. **语音播报**：使用 Windows SAPI（Speech API）同步播报倒计时数字（"10"、"9"... "1"）
6. **自动锁屏**：10 秒倒数归零后自动调用 LockWorkStation()
7. **可取消**：遮罩期间支持按 ESC 键或点击鼠标取消
8. **可选开关**：通过托盘菜单勾选项控制功能启用/关闭，默认关闭

## 技术栈

- **语言/平台**：C11，Windows Win32 API
- **构建系统**：CMake（支持 MSVC 和 MinGW-w64）
- **配置格式**：INI 文件（%APPDATA%\Catime\config.ini）
- **多语言**：嵌入式 INI 资源（11 种语言，通过 RCDATA 嵌入）
- **新增依赖**：
- `WTSRegisterSessionNotification` / `WM_WTSSESSION_CHANGE` / `WTS_SESSION_UNLOCK` — 屏幕解锁检测
- `ISpVoice`（SAPI COM 接口） — TTS 语音播报
- `LockWorkStation()` — 锁屏

## 实现方案

### 核心架构

```
[Windows 解锁事件] -> WM_WTSSESSION_CHANGE(WTS_SESSION_UNLOCK)
    -> HandleSessionChange()
        -> 检查 auto_start_on_unlock 开关 && 计时器空闲
        -> 设置 g_auto_start_unlock_active = TRUE
        -> StartDefaultCountDown(hwnd)

[倒计时结束] -> HandleCountdownCompletion()
    -> 检测 g_auto_start_unlock_active == TRUE
        -> 创建全屏遮罩窗口（独立分层窗口，WS_EX_LAYERED + WS_EX_TOPMOST）
        -> 设置 WM_TIMER（1秒间隔），共 10 次
        -> 每次定时器触发：
            - 更新遮罩文字（"屏幕将在 N 秒后锁定"）
            - 调用 SAPI ISpVoice.Speak() 异步播报数字
        -> 用户按 ESC/鼠标点击：销毁遮罩，g_flag = FALSE
        -> 10 秒到：LockWorkStation()，销毁遮罩，g_flag = FALSE
    -> 检测 FALSE：走正常超时流程
```

### SAPI 语音播报方案

使用 Windows SAPI（Speech API）COM 接口：

- 通过 `CoCreateInstance(&CLSID_SpVoice, ...)` 获取 `ISpVoice` 接口
- 调用 `ISpVoice_Speak(text, SPF_ASYNC, NULL)` 异步播报
- 每次定时器触发时播报当前数字字符串
- SAPI 已内置在所有现代 Windows 系统中，无需额外安装依赖
- `SPF_ASYNC` 标志确保不阻塞界面更新
- 每次播报后立即 `Release` 接口，避免 COM 资源泄漏
- 链接库：`sapi.lib`（MSVC） / `-lsapi`（MinGW）

### 遮罩窗口设计

- 独立分层窗口，覆盖整个虚拟桌面（GetSystemMetrics 获取多显示器范围）
- 样式：`WS_EX_LAYERED | WS_EX_TOPMOST | WS_EX_TOOLWINDOW | WS_EX_TRANSPARENT`
- 背景：黑色纯色填充，`SetLayeredWindowAttributes` 设置透明度约 180/255
- 文字：白色，GDI 大号字体（参考 notification.c 的实现方式）
- 定时器：`SetTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY, 1000, NULL)`
- 取消处理：`WM_KEYDOWN(VK_ESCAPE)` / `WM_LBUTTONDOWN` -> `DestroyWindow`

### 关键设计决策

1. **WTS API vs 轮询**：WTS API 零 CPU 开销、完全同步，优于任何轮询方案
2. **全局标志区分**：`g_auto_start_unlock_active` 用于区分普通倒计时和解锁触发倒计时
3. **独立遮罩窗口**：不污染主窗口逻辑，可独立管理生命周期
4. **SAPI TTS**：Windows 内置组件，无需额外安装包，`SPF_ASYNC` 异步播报不阻塞 UI
5. **配置隔离**：仅新增一个 BOOL 开关，时长复用 `default_start_time`
6. **注册/注销时机**：`HandleCreate` 中注册、`HandleDestroy` 中注销

### 实现注意事项

- **防重复启动**：解锁触发前检查 `CLOCK_SHOW_CURRENT_TIME`、`CLOCK_COUNT_UP`、`CLOCK_TOTAL_TIME > 0` 以及番茄钟状态
- **SAPI 初始化**：利用已有的 `CoInitialize(NULL)`（在 main_initialization.c 中），无需额外初始化
- **SAPI 增量播报**：每次播报一个数字，不使用长字符串播报，避免 SAPI 占线
- **遮罩窗口资源管理**：确保遮罩窗口在程序退出、锁屏完成或用户取消时正确销毁
- **多显示器**：遮罩窗口覆盖 `SM_XVIRTUALSCREEN` / `SM_CXVIRTUALSCREEN` / `SM_CYVIRTUALSCREEN` 定义的整个虚拟桌面
- **SAPI 链接**：CMakeLists.txt 需要添加 `sapi` 到 link_libraries，MSVC 使用 `sapi.lib`，MinGW 使用 `-lsapi`

## 目录结构

```
d:/prj/archive/Catime/
├── CMakeLists.txt                                              # [MODIFY] 添加 wtsapi32 sapi 链接
├── include/
│   ├── config.h                                                # [MODIFY] TimerState 新增 BOOL auto_start_on_unlock
│   └── timer/timer.h                                           # [MODIFY] 声明 extern BOOL g_auto_start_unlock_active
├── resource/
│   ├── resource.h                                              # [MODIFY] 新增 CLOCK_IDM_AUTO_START_UNLOCK=40113
│   │                                                           #          新增 TIMER_ID_UNLOCK_OVERLAY=2006
│   └── languages/
│       ├── en.ini                                              # [MODIFY] "Auto Start on Unlock" = ...
│       ├── zh_CN.ini                                           # [MODIFY] "Auto Start on Unlock" = "屏幕解锁时自动开始"
│       ├── zh-Hant.ini                                         # [MODIFY] "Auto Start on Unlock" = "螢幕解鎖時自動開始"
│       ├── de.ini                                              # [MODIFY] 添加翻译
│       ├── es.ini                                              # [MODIFY] 添加翻译
│       ├── fr.ini                                              # [MODIFY] 添加翻译
│       ├── it.ini                                              # [MODIFY] 添加翻译
│       ├── ja.ini                                              # [MODIFY] 添加翻译
│       ├── ko.ini                                              # [MODIFY] 添加翻译
│       ├── pt.ini                                              # [MODIFY] 添加翻译
│       └── ru.ini                                              # [MODIFY] 添加翻译
├── src/
│   ├── config/
│   │   └── config_defaults.c                                   # [MODIFY] 添加 AUTO_START_ON_UNLOCK 配置元数据条目
│   ├── timer/
│   │   ├── timer.c                                             # [MODIFY] 定义 g_auto_start_unlock_active = FALSE
│   │   └── timer_events.c                                      # [MODIFY] 新增如下内容:
│   │                                                            #   - SpeakNumber() 静态函数：SAPI 语音播报数字
│   │                                                            #   - UnlockOverlayWndProc()：遮罩窗口过程
│   │                                                            #   - ShowUnlockTimeoutOverlay()：创建遮罩窗口+启动10秒定时器
│   │                                                            #   - HandleCountdownCompletion()：添加 g_auto_start_unlock_active 分流
│   └── window_procedure/
│       ├── window_message_handlers.c                           # [MODIFY] HandleCreate 添加 WTSRegisterSessionNotification
│       │                                                            #          HandleDestroy 添加 WTSUnRegisterSessionNotification
│       ├── window_message_handlers.h                           # [MODIFY] 声明 HandleSessionChange 处理器
│       ├── window_procedure.c                                  # [MODIFY] 新增 HandleSessionChange 处理器
│       │                                                            #          注册 WM_WTSSESSION_CHANGE 到 MESSAGE_DISPATCH_TABLE
│       ├── window_procedure.h                                  # [MODIFY] 声明 HandleSessionChange
│       ├── window_commands.c                                   # [MODIFY] 新增 CmdToggleAutoStartUnlock 命令处理器
│       │                                                            #          COMMAND_DISPATCH_TABLE 注册 CLOCK_IDM_AUTO_START_UNLOCK
│       └── tray/tray_menu.c                                    # [MODIFY] ShowColorMenu 添加菜单项
```

## 关键代码结构

### 新增的全局标志

```c
// include/timer/timer.h 中声明
extern BOOL g_auto_start_unlock_active;

// src/timer/timer.c 中定义
BOOL g_auto_start_unlock_active = FALSE;
```

### 配置结构体变更

```c
// include/config.h
typedef struct {
    int default_start_time;
    BOOL auto_start_on_unlock;  // 新增
} TimerState;
```

### 资源 ID 变更

```c
// resource/resource.h
#define CLOCK_IDM_AUTO_START_UNLOCK 40113    // 菜单 ID
#define TIMER_ID_UNLOCK_OVERLAY 2006          // 遮罩定时器 ID
```

### 解锁处理器流程

```c
// window_procedure.c — 伪代码
static LRESULT HandleSessionChange(HWND hwnd, WPARAM wp, LPARAM lp) {
    if (wp != WTS_SESSION_UNLOCK) return TRUE;
    if (!g_AppConfig.timer.auto_start_on_unlock) return TRUE;
    // 检查计时器是否空闲
    if (CLOCK_SHOW_CURRENT_TIME || CLOCK_COUNT_UP || 
        current_pomodoro_phase != POMODORO_PHASE_IDLE ||
        (CLOCK_TOTAL_TIME > 0 && countdown_elapsed_time < CLOCK_TOTAL_TIME))
        return TRUE;
    g_auto_start_unlock_active = TRUE;
    StartDefaultCountDown(hwnd);
    return TRUE;
}
```

### SAPI 语音播报函数

```c
// timer_events.c — 静态辅助函数
#include <sapi.h>

static void SpeakNumber(int n) {
    ISpVoice* pVoice = NULL;
    wchar_t text[8];
    swprintf(text, 8, L"%d", n);
    HRESULT hr = CoCreateInstance(&CLSID_SpVoice, NULL, CLSCTX_ALL,
                                   &IID_ISpVoice, (void**)&pVoice);
    if (SUCCEEDED(hr) && pVoice) {
        pVoice->lpVtbl->Speak(pVoice, text, SPF_ASYNC, NULL);
        pVoice->lpVtbl->Release(pVoice);
    }
}
```

### 遮罩窗口过程

```c
// timer_events.c — 伪代码
#define UNLOCK_OVERLAY_SECONDS 10

static LRESULT CALLBACK UnlockOverlayWndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp) {
    switch (msg) {
        case WM_CREATE: {
            SetTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY, 1000, NULL);
            break;
        }
        case WM_TIMER: {
            static int secondsLeft = UNLOCK_OVERLAY_SECONDS;
            secondsLeft--;
            if (secondsLeft <= 0) {
                // 时间到，锁屏
                LockWorkStation();
                KillTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY);
                DestroyWindow(hwnd);
                g_auto_start_unlock_active = FALSE;
                return 0;
            }
            // 更新显示
            InvalidateRect(hwnd, NULL, TRUE);
            // 语音播报
            SpeakNumber(secondsLeft);
            return 0;
        }
        case WM_PAINT: {
            // 绘制黑色背景 + 白色大号倒计时文字
            PAINTSTRUCT ps;
            HDC hdc = BeginPaint(hwnd, &ps);
            // ... 绘制代码
            EndPaint(hwnd, &ps);
            return 0;
        }
        case WM_KEYDOWN:
        case WM_LBUTTONDOWN: {
            // 用户取消
            KillTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY);
            DestroyWindow(hwnd);
            g_auto_start_unlock_active = FALSE;
            return 0;
        }
        case WM_DESTROY:
            KillTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY);
            g_auto_start_unlock_active = FALSE;
            return 0;
    }
    return DefWindowProc(hwnd, msg, wp, lp);
}
```

## 所用扩展

### SubAgent

- **code-explorer**: 用于在探索阶段搜索代码库的多文件模式和架构模式（消息分发表、命令分发表、配置元数据表等），确保了方案基于实际代码结构。

### Skill

本次实现不涉及可用的 Skills、MCP 或 Integration。代码完全基于现有的纯 C/Win32 架构进行增强。