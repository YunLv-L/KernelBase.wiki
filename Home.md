# 🧠 KernelBase Wiki

> A lightweight Windows kernel driver that exports **22 helper functions** for kernel development, categorized by risk level.  
> 轻量 Windows 内核驱动，导出 **22 个辅助函数**，按风险等级分类。

---

## 🎯 What is KernelBase? / KernelBase 是什么？

KernelBase is a minimal, no‑device, no‑IOCTL kernel driver that provides **ready‑to‑use exports** for common kernel development tasks — from resolving `ntoskrnl` base addresses to accessing previously un‑exported internal functions.

KernelBase 是一个极简、无设备、无 IOCTL 的内核驱动，为常见的内核开发任务提供**开箱即用的导出函数**——从解析 `ntoskrnl` 基址到访问此前未公开的内部函数。

---

## ⚡ Quick Overview / 快速概览

| 风险等级 Risk Level | 函数数量 Count | 说明 Description |
|---------------------|---------------|------------------|
| ✅ **Safe / 安全** | 10 | 纯只读操作，可随时调用。 |
| ⚠️ **Moderate / 中危** | 6 | 返回敏感对象或需注意使用条件。 |
| 🔴 **High / 高危** | 6 | **必须在内核调试模式下使用**（PatchGuard 禁用）。 |

---

## 🚀 Quick Start / 快速开始

```cmd
git clone https://github.com/YunLv-L/KernelBase.git
cd KernelBase
build.bat        # 编译
sign.bat         # 签名
sc create KernelBase type= kernel binPath= "%CD%\KernelBase.sys"
sc start KernelBase
```

> See the [Quick Start](Quick-Start) page for detailed instructions.  
> 详细指引见 [Quick Start](Quick-Start) 页面。

---

## 📖 Wiki Pages / Wiki 页面

- **[Home](Home)** – 你现在正在看的页面。
- **[Quick Start](Quick-Start)** – 编译、签名、加载、验证的完整流程。
- **[API Reference](API-Reference)** – 22 个导出函数的完整文档，按风险等级分组。
- **[Calling KernelBase from Your Driver](Calling-KernelBase-from-Your-Driver)** – 如何从其他驱动正确调用 KernelBase 的导出。
- **[Risk Levels Explained](Risk-Levels-Explained)** – 风险等级的详细定义和使用前提。
- **[FAQ](FAQ)** – DebugView 无输出、签名失败、加载顺序等常见问题。
- **[Version History](Version-History)** – 从 v1.0.0 到 v1.6.0 的完整更新记录。
- **[Demo Drivers](Demo-Drivers)** – WrongDemo 与 RightDemo 的完整源码和使用说明。
- **[Contributing](Contributing)** – 报告问题、提交功能建议和代码贡献。
- **[Roadmap](Roadmap)** – 未来版本规划与功能预告。

---

## ⚠️ Important / 重要提醒

- High‑Risk functions **REQUIRE** a kernel debugger attached (PatchGuard disabled).  
  高危函数**必须**在连接内核调试器的环境下使用（PatchGuard 自动禁用）。
- Never use `MmGetSystemRoutineAddress` to retrieve KernelBase exports — it only searches `ntoskrnl` and `hal.dll`. Use the provided `GetExportFromDriver` helper instead.  
  永远不要用 `MmGetSystemRoutineAddress` 获取 KernelBase 的导出——它只查找 `ntoskrnl` 和 `hal.dll`。请使用提供的 `GetExportFromDriver` 辅助函数。

---

## 🔗 Links / 链接

- **GitHub Repository**: [https://github.com/YunLv-L/KernelBase](https://github.com/YunLv-L/KernelBase)
- **Latest Release**: [https://github.com/YunLv-L/KernelBase/releases/latest](https://github.com/YunLv-L/KernelBase/releases/latest)
- **License**: Apache License 2.0