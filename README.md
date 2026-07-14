# SleepWatcher WeChat Scripts

在 macOS 上，用 [SleepWatcher](https://www.bernhard-baehr.de/) 在**系统睡眠 / 唤醒**时自动处理微信：

| 时机 | 脚本 | 做什么 |
|------|------|--------|
| 进入睡眠 | `sleep` | 退出微信，让手机端恢复消息提醒 |
| 从睡眠唤醒 | `wakeup` | 后台启动微信 → 解锁后自动点击「进入微信」→ 再回到你原来的应用（支持全屏 IDEA 等） |

> 适用：已登录过微信、唤醒后出现「进入微信」按钮的场景（账号选择 / 一键进入页）。

---

## 目录结构

```text
SleepWatcherScript/
├── README.md     # 本说明
├── sleep         # 睡眠脚本（安装后通常链接/复制为 ~/.sleep）
└── wakeup        # 唤醒脚本（安装后通常链接/复制为 ~/.wakeup）
```

---

## 原理简述

```text
合盖 / 菜单睡眠 / 空闲睡眠
        │
        ▼
  sleepwatcher 调用 ~/.sleep
        │
        └─► 退出微信

开盖 / 按键 / 电源键唤醒
        │
        ▼
  sleepwatcher 调用 ~/.wakeup
        │
        ├─► 立刻后台启动微信（锁屏阶段即可预热）
        ├─► 轮询等待解锁（避免在密码页误操作）
        ├─► 解锁后切到微信所在桌面/全屏 Space
        ├─► 检测到「进入微信」按钮后合成鼠标点击
        └─► 隐藏微信，恢复唤醒前的前台应用
```

**重要限制：**

1. SleepWatcher 监听的是**系统睡眠 / 唤醒**，不是「合盖」本身。  
   若合盖后因 AlDente「充电前不休眠」等原因**不进入系统睡眠**，则这两个脚本都不会触发。
2. macOS 无法对后台微信可靠发送「回车」；`wakeup` 使用 **辅助功能读取按钮坐标 + CGEvent 点击**，因此需要短暂把微信置于前台。
3. 需要授予 **辅助功能**（以及必要时的相关权限），否则无法读 UI / 点击。

---

## 环境要求

- macOS（已在 Apple Silicon + macOS 15 上验证思路）
- [Homebrew](https://brew.sh/)
- 微信 Mac 版（Bundle ID：`com.tencent.xinWeChat`）
- 终端使用 zsh（macOS 默认）
- 系统自带 `/usr/bin/python3`、`osascript`

---

## 从零安装

### 1. 安装 SleepWatcher

```bash
brew install sleepwatcher
```

查看说明（Homebrew 会提示脚本路径）：

```bash
brew info sleepwatcher
```

常见提示：使用 `brew services` 时，脚本路径为：

- `~/.sleep`
- `~/.wakeup`

### 2. 获取本仓库脚本

```bash
git clone https://github.com/Javnie/wechat-sleepwatcher.git
cd wechat-sleepwatcher
chmod +x sleep wakeup
```

### 3. 安装到用户目录

任选一种方式。

**方式 A：复制（简单）**

```bash
cp sleep ~/.sleep
cp wakeup ~/.wakeup
chmod +x ~/.sleep ~/.wakeup
```

**方式 B：符号链接（改仓库即生效，适合持续维护）**

```bash
ln -sf "$(pwd)/sleep" ~/.sleep
ln -sf "$(pwd)/wakeup" ~/.wakeup
```

确认：

```bash
ls -la ~/.sleep ~/.wakeup
head -15 ~/.sleep
head -15 ~/.wakeup
```

### 4. 启动 SleepWatcher 服务

```bash
brew services start sleepwatcher
brew services list | grep sleepwatcher
```

期望状态为 `started`。

也可查看 LaunchAgent：

```bash
launchctl list | grep sleepwatcher
ls -la ~/Library/LaunchAgents/homebrew.mxcl.sleepwatcher.plist
```

服务实际执行的命令大致为：

```text
sleepwatcher -V -s ~/.sleep -w ~/.wakeup
```

### 5. 授予辅助功能权限（必须）

打开：

**系统设置 → 隐私与安全性 → 辅助功能**

至少允许：

- `sleepwatcher`（路径一般在 `/opt/homebrew/opt/sleepwatcher/sbin/sleepwatcher`）
- 如列表中有 `osascript` / `python3` / 终端，也一并打开（不同系统版本展示名可能不同）

若点击无效、日志里大量 `osa err` / 读不到按钮，优先检查这一项。

可选：

**系统设置 → 隐私与安全性 → 输入监控**

若合成鼠标点击被拦，给 `sleepwatcher` 也勾上。

修改权限后建议：

```bash
brew services restart sleepwatcher
```

### 6. 配置脚本（可选）

两个脚本文件**最上方**有相同风格配置：

```bash
# ========== 可配置项（按需修改）==========
LOG_ENABLED=1                 # 1=写日志, 0=关闭日志
LOG_RETAIN_HOURS=24           # 日志保留时长（小时）
LOG_FILE="${HOME}/Library/Logs/sleepwatcher-sleep.log"   # sleep 默认
# LOG_FILE="${HOME}/Library/Logs/sleepwatcher-wakeup.log" # wakeup 默认
# ========================================
```

| 变量 | 含义 |
|------|------|
| `LOG_ENABLED` | `1` 写日志，`0` 关闭 |
| `LOG_RETAIN_HOURS` | 每次运行时裁剪，只保留最近 N 小时 |
| `LOG_FILE` | 日志路径 |

日志格式统一为：

```text
YYYY-MM-DD HH:MM:SS [sleep|wakeup] +X.XXs 消息
```

示例：

```text
2026-07-15 00:49:36 [wakeup] +0.00s ==== start pid=95248 ppid=54167 ====
2026-07-15 00:49:36 [wakeup] +0.00s early launch WeChat
2026-07-15 00:49:37 [wakeup] +1.00s unlocked poll#1
2026-07-15 00:49:40 [wakeup] +3.28s SUCCESS entered
```

---

## 验证是否工作

### 1）手动冒烟（不睡眠）

**注意：`sleep` 会退出微信。**

```bash
# 仅看脚本能否执行（会退微信）
~/.sleep
tail -20 ~/Library/Logs/sleepwatcher-sleep.log
```

`wakeup` 更适合在「微信处于登录页 / 已退到登录按钮」时测：

```bash
# 先退出微信，再手动跑唤醒逻辑
osascript -e 'tell application id "com.tencent.xinWeChat" to quit'
sleep 2
~/.wakeup
tail -50 ~/Library/Logs/sleepwatcher-wakeup.log
```

### 2）真实睡眠 / 唤醒

1. 确认微信已登录过（存在可点的「进入微信」）
2. **让机器真正进入系统睡眠**（合盖且系统允许睡眠，或苹果菜单 → 睡眠）
3. 唤醒并解锁
4. 观察：
   - 睡眠时微信应退出
   - 唤醒解锁后应自动进入微信，并回到你之前的应用

查看日志：

```bash
tail -50 ~/Library/Logs/sleepwatcher-sleep.log
tail -50 ~/Library/Logs/sleepwatcher-wakeup.log
```

成功时 `wakeup` 日志中通常会出现：

- `early launch WeChat`
- `unlocked poll#...`
- `click (...)`
- `SUCCESS entered`

### 3）服务是否在跑

```bash
brew services list | grep sleepwatcher
pgrep -lf sleepwatcher
```

---

## 常见问题

### Q1：合盖了但脚本没跑？

SleepWatcher 只在**系统睡眠 / 唤醒**时触发。  
检查是否被阻止睡眠，例如：

- AlDente：**睡眠行为**里不要启用「充电前不休眠 / Disable Sleep until Charge Limit」
- `caffeinate`、视频会议、部分下载工具等阻止睡眠

可在终端查看：

```bash
pmset -g assertions
ioreg -r -k AppleClamshellCausesSleep | grep Clamshell
```

### Q2：唤醒后不自动进微信？

按顺序查：

1. `brew services list` 是否 `started`
2. 辅助功能是否给了 `sleepwatcher`
3. 日志是否有 `==== start`（没有则脚本没被调用）
4. 日志是否有 `SUCCESS` / `FAILED` / `osa err`
5. 微信登录页按钮文案是否仍是「进入微信」（改版后需改脚本中的按钮名）

### Q3：全屏 App（如 IDEA）下会怎样？

`wakeup` 会尝试 `activate` 微信以切出全屏 Space，点击完成后再把前台还给原来的应用。  
若偶发偏慢，多半是 Space 切换 / 微信窗口尚未就绪，属正常现象。

### Q4：会不会在锁屏密码页乱点？

不会主动在锁屏点击。`wakeup` 先等 `loginwindow` 不再前台（判定已解锁）再操作。

### Q5：如何暂时关闭唤醒自动进微信？

```bash
# 备份后换成空脚本
cp ~/.wakeup ~/.wakeup.bak
printf '%s\n' '#!/bin/zsh' 'exit 0' > ~/.wakeup
chmod +x ~/.wakeup
```

恢复：

```bash
mv ~/.wakeup.bak ~/.wakeup
```

或：

```bash
brew services stop sleepwatcher
```

### Q6：如何卸载？

```bash
brew services stop sleepwatcher
brew uninstall sleepwatcher
rm -f ~/.sleep ~/.wakeup
rm -f ~/Library/LaunchAgents/homebrew.mxcl.sleepwatcher.plist
# 可选：删日志
rm -f ~/Library/Logs/sleepwatcher-sleep.log ~/Library/Logs/sleepwatcher-wakeup.log
```

---

## 安全与隐私说明

- 脚本仅本地运行，不上传网络数据。
- 需要辅助功能权限以读取微信窗口控件并模拟点击。
- 请从可信来源获取脚本；安装前建议自行审阅 `sleep` / `wakeup` 内容。
- 日志可能包含前台应用名、时间戳等本地信息，注意勿公开分享敏感日志。

---

## 自定义建议

- 只想「睡眠退微信」、不要自动进入：可把 `~/.wakeup` 换成 `exit 0`，或 `brew services` 定制参数（进阶）。
- 微信 UI 文案变更：编辑 `wakeup` 中 AppleScript 里的 `进入微信` 字符串。
- 换其他应用：需同时改 Bundle ID、进程名、按钮识别逻辑，不能只改名字。

---

## License

按你的仓库选择添加（MIT / Apache-2.0 等）。本 README 不附带许可证声明时，以仓库根目录 `LICENSE` 为准。
