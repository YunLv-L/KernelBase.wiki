# ⚠️ Risk Levels Explained / 风险等级说明

This page explains the risk classification system used by KernelBase, helping you choose the right functions for your use case and avoid system crashes.

本页面解释了 KernelBase 使用的风险分类体系，帮助你为你的用例选择合适的函数，并避免系统崩溃。

---

## ✅ Safe / 安全

**Color / 颜色**: Green / 绿色  
**Usage Precondition / 使用前提**: None / 无

**Description / 描述**:
Safe functions perform **read-only** operations. They do not modify any kernel state, do not return sensitive pointers, and cannot cause system instability under any circumstances.

安全函数执行**只读**操作。它们不修改任何内核状态，不返回敏感指针，在任何情况下都不会导致系统不稳定。

**Examples / 示例**:
- `GetKernelBase` — returns a base address
- `IsKernelAddress` — boolean check
- `GetSystemModuleCount` — returns a count

---

## ⚠️ Moderate / 中危

**Color / 颜色**: Yellow / 黄色  
**Usage Precondition / 使用前提**: Caution required / 需谨慎

**Description / 描述**:
Moderate functions may:
- Return **sensitive pointers** (e.g., `DRIVER_OBJECT`) that could be misused
- Require the caller to observe **IRQL** or **context** restrictions
- Read kernel memory with built‑in protection, but still carry minor risk at elevated IRQL

中危函数可能：
- 返回**敏感指针**（如 `DRIVER_OBJECT`），可能被误用
- 要求调用方遵守 **IRQL** 或**上下文**限制
- 带内置保护地读取内核内存，但在高 IRQL 下仍有轻微风险

**Examples / 示例**:
- `GetDriverObjectByName` — returns a sensitive driver object pointer
- `SafeReadKernelMemory` — requires IRQL ≤ APC_LEVEL to safely read paged memory

---

## 🔴 High / 高危

**Color / 颜色**: Red / 红色  
**Usage Precondition / 使用前提**: **Kernel debugger must be attached** / **必须连接内核调试器**

**Description / 描述**:
High functions **directly access or modify kernel internals**. They:
- Write to read‑only kernel memory (e.g., code sections)
- Unload drivers forcefully
- Close handles in other processes
- Return raw `EPROCESS` / `ETHREAD` pointers

**If PatchGuard is active while calling these functions, a Blue Screen of Death (BSOD) will occur.**

高危函数**直接访问或修改内核内部结构**。它们：
- 写入只读内核内存（如代码段）
- 强制卸载驱动
- 关闭其他进程的句柄
- 返回原始 `EPROCESS` / `ETHREAD` 指针

**如果在 PatchGuard 活跃时调用这些函数，将发生蓝屏死机（BSOD）。**

**Examples / 示例**:
- `WriteKernelMemory` — writes to kernel code sections
- `ForceUnloadDriver` — forcefully unloads a driver
- `ForceCloseHandle` — closes a handle in another process
- `GetProcessObject` — returns raw EPROCESS
- `GetThreadObject` — returns raw ETHREAD

---

## 🛡️ How to Disable PatchGuard / 如何禁用 PatchGuard

To use High‑Risk functions safely, you must attach a kernel debugger:

1. Enable debug mode:
   ```cmd
   bcdedit /debug on
   bcdedit /dbgsettings serial
   ```
2. Connect a debugger (e.g., WinDbg on another machine, or a local kernel debugger).
3. Reboot. PatchGuard will automatically disable itself when a debugger is attached.

> **Note**: Test signing mode (`testsigning on`) does **NOT** disable PatchGuard. It only allows loading self‑signed drivers. A debugger is required.

要安全地使用高危函数，必须连接内核调试器：

1. 开启调试模式：
   ```cmd
   bcdedit /debug on
   bcdedit /dbgsettings serial
   ```
2. 连接调试器（如另一台机器上的 WinDbg，或本地内核调试器）。
3. 重启。连接调试器后 PatchGuard 会自动禁用。

> **注意**：测试模式（`testsigning on`）**不会**禁用 PatchGuard。它只允许加载自签名驱动。必须使用调试器。

---

## 📊 Summary / 总结

| Risk Level / 风险等级 | Safe to Call? / 安全调用？ | Key Requirement / 关键要求 |
|-----------------------|---------------------------|---------------------------|
| ✅ Safe | Yes, anytime | None |
| ⚠️ Moderate | Yes, with caution | Follow IRQL / context rules |
| 🔴 High | **Only with debugger attached** | Kernel debugger required |
