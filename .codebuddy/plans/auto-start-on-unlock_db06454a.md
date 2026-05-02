---
name: auto-start-on-unlock
overview: 为 Catime 添加屏幕解锁时自动开始倒计时的功能，使用 WTS API 检测解锁事件。倒计时结束后显示 10 秒全屏遮罩，遮罩出现时播报一次语音提示，最后自动锁屏。支持托盘菜单开关和时长记忆。
todos:
  - id: add-config-support
    content: 在 config.h 的 TimerState 添加 auto_start_on_unlock 字段；在 config_defaults.c 中添加配置元数据条目（默认 FALSE）；在 resource.h 中添加 CLOCK_IDM_AUTO_START_UNLOCK=40113 和 TIMER_ID_UNLOCK_OVERLAY=2006
    status: completed
  - id: add-timer-global-flag
    content: 在 timer.h 声明 extern BOOL g_auto_start_unlock_active；在 timer.c 中定义并初始化为 FALSE
    status: completed
    dependencies:
      - add-config-support
  - id: add-wts-registration
    content: 在 window_message_handlers.c 的 HandleCreate 添加 WTSRegisterSessionNotification，HandleDestroy 添加 WTSUnRegisterSessionNotification；在 window_message_handlers.h 声明 HandleSessionChange
    status: completed
    dependencies:
      - add-config-support
  - id: add-unlock-handler
    content: 在 window_procedure.c 新增 HandleSessionChange 处理器（检测 WTS_SESSION_UNLOCK + 检查开关 + 启动倒计时），注册到 MESSAGE_DISPATCH_TABLE
    status: completed
    dependencies:
      - add-wts-registration
      - add-timer-global-flag
  - id: add-overlay-voice-lock
    content: 在 timer_events.c 新增 SpeakLockWarning SAPI 语音函数和 ShowUnlockTimeoutOverlay 全屏遮罩窗口（WM_CREATE 播报一次+10秒倒计时+锁屏）；修改 HandleCountdownCompletion 分流到遮罩流程
    status: completed
    dependencies:
      - add-timer-global-flag
  - id: add-menu-command
    content: 在 tray_menu.c 右键菜单添加"Auto Start on Unlock"勾选项；在 window_commands.c 新增 CmdToggleAutoStartUnlock 命令处理器并注册到 COMMAND_DISPATCH_TABLE
    status: completed
    dependencies:
      - add-config-support
  - id: add-libs-i18n
    content: 在 CMakeLists.txt 添加 wtsapi32 和 sapi 链接；在所有 11 个语言 INI 文件中添加 "Auto Start on Unlock" 翻译条目
    status: completed
    dependencies:
      - add-config-support
---

## 产品概述

为 Catime 增加一个可选功能：检测到屏幕解锁后，自动以用户偏好的时长启动倒计时；倒计时结束后，显示全屏黑色半透明遮罩并用语音播报一次警告，10 秒后自动锁屏。

## 核心功能

1. **屏幕解锁检测**：利用 Windows WTS API（WTSRegisterSessionNotification / WM_WTSSESSION_CHANGE / WTS_SESSION_UNLOCK）监听工作站解锁事件
2. **自动倒计时**：解锁后使用用户设定的默认时长（默认 25 分钟/1500 秒）启动倒计时
3. **时长记忆**：复用已有的 default_start_time 配置，用户可通过现有"修改默认倒计时"功能调整时长
4. **倒计时结束遮罩**：全屏黑色半透明遮罩 + 白色大号文字（72pt）显示本地化倒计时文字
5. **语音播报**：遮罩出现时使用 Windows SAPI（运行时动态 COM）异步播报一次 "The screen will be locked after 10 seconds."
6. **自动锁屏**：10 秒倒数归零后自动调用 LockWorkStation()
7. **可取消**：遮罩期间支持按 ESC 键或点击鼠标取消
8. **可选开关**：通过托盘菜单勾选项控制功能启用/关闭，默认关闭

## 技术栈

- **语言/平台**：C11，Windows Win32 API
- **构建系统**：CMake（支持 MSVC 和 MinGW-w64）
- **配置格式**：INI 文件（%APPDATA%\Catime\config.ini）
- **多语言**：嵌入式 INI 资源（11 种语言，通过 RCDATA 嵌入）
- **新增依赖**：
- wtsapi32 — WTSRegisterSessionNotification / WM_WTSSESSION_CHANGE / WTS_SESSION_UNLOCK 屏幕解锁检测
- LockWorkStation() — 锁屏（user32，已链接）
- **无需额外链接的**：SAPI 通过运行时 COM 动态加载（CLSIDFromString），仅需 ole32（已链接）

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
        -> 创建全屏遮罩窗口（独立分层窗口，覆盖虚拟桌面）
            -> WM_CREATE: 创建72pt字体 + SAPI异步播报一次 + 设置1秒定时器 + SetForegroundWindow获取焦点
            -> WM_TIMER: 更新倒计时文字（秒数递减）
            -> 10 秒到: LockWorkStation(), 销毁窗口
            -> ESC/鼠标点击: 销毁窗口, 取消锁屏
        -> 重置 g_auto_start_unlock_active = FALSE
    -> 检测 FALSE: 走正常超时流程
```

### SAPI 语音播报（运行时动态 COM）

遮罩窗口 `WM_CREATE` 中调用一次 SAPI，**不 #include <sapi.h>**：

- 通过 `CLSIDFromString` / `IIDFromString` 在运行时获取 CLSID 和 IID
- 使用 `CoCreateInstance` 获取 `ISpVoice` 接口
- 调用 `lpVtbl->Speak(..., SPF_ASYNC, NULL)` **异步播报**，不阻塞窗口显示
- 播报后立即 `Release` 接口
- 固定英文语句，无需多语言 TTS 适配
- 无需链接 sapi.lib，仅依赖 ole32（已链接）

### 遮罩窗口设计

- **窗口类注册**：首次创建时用 `static BOOL` 保护，调用 `RegisterClassW` 注册
- 独立分层窗口，覆盖整个虚拟桌面（SM_XVIRTUALSCREEN / SM_CXVIRTUALSCREEN / SM_CYVIRTUALSCREEN）
- 样式：`WS_EX_LAYERED | WS_EX_TOPMOST | WS_EX_TOOLWINDOW`
- 背景：黑色纯色，`SetLayeredWindowAttributes(hwnd, 0, 180, LWA_ALPHA)` 设置 ~70% 不透明
- 字体：72pt 白色字体，`WM_CREATE` 创建，`WM_DESTROY` 释放
- 定时器：`SetTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY, 1000, NULL)` — 10 次触发
- 焦点：创建后 `SetForegroundWindow` + `SetFocus` 确保 ESC 键可响应
- 取消处理：`WM_KEYDOWN(VK_ESCAPE)` / `WM_LBUTTONDOWN` -> `DestroyWindow`
- 闪烁防护：`WM_ERASEBKGND` 返回 1
- 多语言文字：`GetLocalizedString(NULL, L"Screen locks in %d seconds")` 获取翻译
- 状态存储：`SetWindowLongPtr(hwnd, GWLP_USERDATA, ...)` 存储 secondsLeft

### 关键设计决策

1. **WTS API**：零 CPU 开销、完全同步，优于任何轮询方案
2. **全局标志区分**：`g_auto_start_unlock_active` 区分普通倒计时和解锁触发倒计时
3. **独立遮罩窗口**：不污染主窗口逻辑，独立管理生命周期
4. **SAPI 异步播报**：SPF_ASYNC 不阻塞窗口创建和显示，用户体验好
5. **运行时 COM**：不依赖 sapi.h 头文件和 sapi 链接库，MSVC/MinGW 兼容
6. **配置隔离**：仅新增一个 BOOL 开关，时长复用 default_start_time
7. **注册/注销时机**：HandleCreate 注册、HandleDestroy 注销
8. **菜单 ID 5001**：远离插件范围 4000-4999，接在 CLOCK_IDM_HOTKEY_SETTINGS 之后

### 实现注意事项

- **防重复启动**：解锁触发前检查 `CLOCK_SHOW_CURRENT_TIME`、`CLOCK_COUNT_UP`、计时器是否正在运行、番茄钟是否活跃
- **COM 初始化**：利用已有的 `CoInitialize(NULL)`（在 main_initialization.c 中），无需额外 COM 初始化
- **遮罩窗口资源管理**：全局 `g_hOverlayWnd` 保存句柄，在 CleanupResources 中检查并销毁
- **多显示器**：遮罩窗口覆盖 `SM_XVIRTUALSCREEN` / `SM_CXVIRTUALSCREEN` / `SM_CYVIRTUALSCREEN` 定义的整个虚拟桌面
- **仅链接 wtsapi32**：不需要 sapi 链接库

## 目录结构

```
d:/prj/archive/Catime/
├── CMakeLists.txt                                           # [MODIFY] 添加 wtsapi32 链接
├── include/
│   ├── config.h                                             # [MODIFY] TimerState 新增 BOOL auto_start_on_unlock
│   └── timer/timer.h                                        # [MODIFY] 声明 extern BOOL g_auto_start_unlock_active
├── resource/
│   ├── resource.h                                           # [MODIFY] CLOCK_IDM_AUTO_START_UNLOCK=5001
│   │                                                        #          TIMER_ID_UNLOCK_OVERLAY=2006
│   └── languages/
│       ├── en.ini                                           # [MODIFY] 添加翻译条目
│       ├── zh_CN.ini                                        # [MODIFY] "屏幕解锁时自动开始" / "屏幕将在 %d 秒后锁定"
│       ├── zh-Hant.ini                                      # [MODIFY] "螢幕解鎖時自動開始" / "螢幕將在 %d 秒後鎖定"
│       ├── de.ini / es.ini / fr.ini / it.ini / ja.ini / ko.ini / pt.ini / ru.ini
│                                                            # [MODIFY] 各语言翻译
├── src/
│   ├── config/config_defaults.c                             # [MODIFY] 添加 AUTO_START_ON_UNLOCK 元数据条目
│   ├── timer/
│   │   ├── timer.c                                          # [MODIFY] 定义 g_auto_start_unlock_active = FALSE
│   │   └── timer_events.c                                   # [MODIFY] 新增:
│   │                                                            # - SpeakLockWarning() 运行时 COM SAPI 播报
│   │                                                            # - UnlockOverlayWndProc() 遮罩窗口过程（含 RegisterClassW）
│   │                                                            # - ShowUnlockTimeoutOverlay() 创建遮罩
│   │                                                            # - HandleCountdownCompletion 分流
│   ├── main/main_initialization.c                           # [MODIFY] CleanupResources 中销毁遮罩窗口
│   └── window_procedure/
│       ├── window_message_handlers.c                        # [MODIFY] HandleCreate/Destroy 中 WTS 注册/注销
│       ├── window_message_handlers.h                        # [MODIFY] 声明 HandleSessionChange
│       ├── window_procedure.c                               # [MODIFY] 新增 HandleSessionChange 处理器
│       │                                                     #          注册到 MESSAGE_DISPATCH_TABLE
│       ├── window_procedure.h                               # [MODIFY] 声明 HandleSessionChange
│       ├── window_commands.c                                # [MODIFY] 新增 CmdToggleAutoStartUnlock 命令处理器
│       │                                                     #          注册到 COMMAND_DISPATCH_TABLE
│       └── tray/tray_menu.c                                 # [MODIFY] ShowColorMenu 添加勾选项
```

## 关键代码结构

### 新增全局标志

```c
// include/timer/timer.h 中声明
extern BOOL g_auto_start_unlock_active;

// src/timer/timer.c 中定义
BOOL g_auto_start_unlock_active = FALSE;
```

### 配置结构体变更

```c
// include/config.h — TimerState 结构体
typedef struct {
    int default_start_time;
    BOOL auto_start_on_unlock;  // 新增
} TimerState;
```

### 资源 ID 变更

```c
// resource/resource.h
#define CLOCK_IDM_AUTO_START_UNLOCK 5001   // 菜单 ID（接在 CLOCK_IDM_HOTKEY_SETTINGS 之后）
#define TIMER_ID_UNLOCK_OVERLAY 2006       // 遮罩定时器 ID
```

### 解锁处理器

```c
// window_procedure.c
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

### SAPI 语音播报（运行时动态 COM，异步播报）

```c
// timer_events.c — 遮罩创建时调用一次
// 不 #include <sapi.h>，运行时动态加载 COM

static void SpeakLockWarning(void) {
    ISpVoice* pVoice = NULL;
    static const wchar_t SPVOICE_CLSID[] = L"{96749377-3391-11D2-9EE3-00C04F797396}";
    static const wchar_t SPVOICE_IID[]   = L"{6C44DF74-72B9-4992-A1EC-EF996E0422D4}";
    CLSID clsid; IID iid;
    if (FAILED(CLSIDFromString(SPVOICE_CLSID, &clsid))) return;
    if (FAILED(IIDFromString(SPVOICE_IID, &iid))) return;
    if (SUCCEEDED(CoCreateInstance(&clsid, NULL, CLSCTX_ALL, &iid, (void**)&pVoice)) && pVoice) {
        pVoice->lpVtbl->Speak(pVoice,
            L"The screen will be locked after 10 seconds.",
            SPF_ASYNC, NULL);  // 异步播报，不阻塞窗口显示
        pVoice->lpVtbl->Release(pVoice);
    }
}
```

### 遮罩窗口过程（含窗口类注册、多显示器、大字体、焦点）

```c
// timer_events.c — 完整的遮罩窗口
#define UNLOCK_OVERLAY_SECONDS 10
#define UNLOCK_OVERLAY_CLASS_NAME L"CatimeUnlockOverlayClass"
#define UNLOCK_OVERLAY_ALPHA 180  // ~70% 不透明

static HWND g_hOverlayWnd = NULL;

static LRESULT CALLBACK UnlockOverlayWndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp) {
    switch (msg) {
        case WM_CREATE: {
            // 存储 secondsLeft 到 GWLP_USERDATA
            SetWindowLongPtr(hwnd, GWLP_USERDATA, (LONG_PTR)UNLOCK_OVERLAY_SECONDS);
            // 创建 72pt 大号字体
            HFONT hFont = CreateFontW(-MulDiv(72, 96, 72), 0, 0, 0, FW_BOLD,
                FALSE, FALSE, FALSE, DEFAULT_CHARSET, OUT_DEFAULT_PRECIS,
                CLIP_DEFAULT_PRECIS, CLEARTYPE_QUALITY, DEFAULT_PITCH | FF_SWISS, NULL);
            SetWindowLongPtr(hwnd, GWLP_USERDATA + sizeof(LONG_PTR),
                (LONG_PTR)(uintptr_t)hFont);  // 存字体（或用额外 static）
            SetTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY, 1000, NULL);
            SpeakLockWarning();  // 异步播报一次
            SetForegroundWindow(hwnd);
            SetFocus(hwnd);
            return 0;
        }
        case WM_ERASEBKGND:
            return 1;  // 防闪烁
        case WM_TIMER: {
            int secondsLeft = (int)GetWindowLongPtr(hwnd, GWLP_USERDATA) - 1;
            SetWindowLongPtr(hwnd, GWLP_USERDATA, (LONG_PTR)secondsLeft);
            if (secondsLeft <= 0) {
                KillTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY);
                LockWorkStation();
                DestroyWindow(hwnd);
                return 0;
            }
            InvalidateRect(hwnd, NULL, FALSE);
            return 0;
        }
        case WM_PAINT: {
            PAINTSTRUCT ps;
            HDC hdc = BeginPaint(hwnd, &ps);
            RECT rc;
            GetClientRect(hwnd, &rc);
            HBRUSH hBrush = CreateSolidBrush(RGB(0, 0, 0));
            FillRect(hdc, &rc, hBrush);
            DeleteObject(hBrush);
            int secondsLeft = (int)GetWindowLongPtr(hwnd, GWLP_USERDATA);
            HFONT hFont = (HFONT)GetWindowLongPtr(hwnd, GWLP_USERDATA + sizeof(LONG_PTR));
            if (hFont) SelectObject(hdc, hFont);
            SetTextColor(hdc, RGB(255, 255, 255));
            SetBkMode(hdc, TRANSPARENT);
            const wchar_t* fmt = GetLocalizedString(NULL, L"Screen locks in %d seconds");
            wchar_t text[128];
            swprintf(text, 128, fmt, secondsLeft);
            DrawTextW(hdc, text, -1, &rc, DT_CENTER | DT_VCENTER | DT_SINGLELINE);
            EndPaint(hwnd, &ps);
            return 0;
        }
        case WM_KEYDOWN:
            if (wp == VK_ESCAPE) {
                KillTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY);
                DestroyWindow(hwnd);
                return 0;
            }
            break;
        case WM_LBUTTONDOWN: {
            KillTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY);
            DestroyWindow(hwnd);
            return 0;
        }
        case WM_DESTROY: {
            g_auto_start_unlock_active = FALSE;
            g_hOverlayWnd = NULL;
            KillTimer(hwnd, TIMER_ID_UNLOCK_OVERLAY);
            HFONT hFont = (HFONT)GetWindowLongPtr(hwnd, GWLP_USERDATA + sizeof(LONG_PTR));
            if (hFont) DeleteObject(hFont);
            return 0;
        }
    }
    return DefWindowProc(hwnd, msg, wp, lp);
}

void ShowUnlockTimeoutOverlay(void) {
    static BOOL classRegistered = FALSE;
    if (!classRegistered) {
        WNDCLASSW wc = {0};
        wc.lpfnWndProc = UnlockOverlayWndProc;
        wc.hInstance = GetModuleHandle(NULL);
        wc.lpszClassName = UNLOCK_OVERLAY_CLASS_NAME;
        wc.hCursor = LoadCursor(NULL, IDC_ARROW);
        RegisterClassW(&wc);
        classRegistered = TRUE;
    }
    int x = GetSystemMetrics(SM_XVIRTUALSCREEN);
    int y = GetSystemMetrics(SM_YVIRTUALSCREEN);
    int w = GetSystemMetrics(SM_CXVIRTUALSCREEN);
    int h = GetSystemMetrics(SM_CYVIRTUALSCREEN);
    g_hOverlayWnd = CreateWindowExW(
        WS_EX_LAYERED | WS_EX_TOPMOST | WS_EX_TOOLWINDOW,
        UNLOCK_OVERLAY_CLASS_NAME, L"",
        WS_POPUP | WS_VISIBLE,
        x, y, w, h,
        NULL, NULL, GetModuleHandle(NULL), NULL);
    if (g_hOverlayWnd) {
        SetLayeredWindowAttributes(g_hOverlayWnd, 0, UNLOCK_OVERLAY_ALPHA, LWA_ALPHA);
    }
}
```

## 所用扩展

### SubAgent

- **code-explorer**: 用于探索阶段搜索代码库的多文件模式和架构模式

### Skills / MCP / Integration

本次实现不涉及 Skills、MCP 或 Integration。代码完全基于现有的纯 C/Win32 架构进行增强。