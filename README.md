# reboot-stress-tool

Windows **系统重启（Reboot）** 独立循环压力测试工具（Python + Tkinter）。

## 主要功能

- **真实重启 + 自动续跑**：通过 `shutdown /r` 执行真实重启，借助 `schtasks` 计划任务在登录后自动恢复并校验重启前后启动时间。
- **支持无限循环**：目标次数填 `0` 即可持续重启直到手动停止。
- **开机后等待（默认 15 秒）**：重登录进桌面后先倒计时等待系统与延迟驱动就绪，再进行设备快照检查，减少误报。
- **设备监控与同名多设备追踪**：
  - 全设备快照对比（检测丢失、新增、状态变化与异常黄感设备）。
  - 同名多设备按 `InstanceId`（附带硬盘 `SerialNumber`）展开绑定，汇总区按唯一标识累计统计异常次数。

## 源码运行

```cmd
python reboot_app.py
```

## 自行打包为单文件 .exe

本仓库仅提供源码，不包含预编译 `.exe`：

```cmd
pip install pyinstaller
pyinstaller --noconfirm reboot_test_tool.spec
```
