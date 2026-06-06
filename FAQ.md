# ❓ FAQ / 常见问题

This page answers the most common questions and issues encountered when building, signing, loading, and using KernelBase.

本页面解答在编译、签名、加载和使用 KernelBase 过程中最常遇到的问题。

---

## Build / 编译

### Q: `build.bat` fails with "WDK not found" / 编译提示找不到 WDK

**A:** Set the `WDKBuildRoot` environment variable to your WDK installation path before running `build.bat`:
在运行 `build.bat` 之前，请将 `WDKBuildRoot` 环境变量设置为你的 WDK 安装路径：

```cmd
set WDKBuildRoot=D:\WindowsKit
```

If your WDK is installed elsewhere, adjust the path accordingly.
如果你的 WDK 安装在其他位置，请相应调整路径。

---

### Q: Compilation fails with C4819 / 编译出现 C4819 警告

**A:** This is a file encoding warning. The solution is already in `build.bat` — the `/wd4819` flag suppresses it. If you see this as an error, make sure `build.bat` includes `/wd4819` in the compiler options.
这是一个文件编码警告。`build.bat` 中已经通过 `/wd4819` 标志抑制了它。如果你看到这个错误，请确保 `build.bat` 在编译器选项中包含 `/wd4819`。

---

### Q: Linking fails with LNK1104 / 链接提示无法打开文件

**A:** The previous `KernelBase.sys` is still loaded. Stop the driver first:
先前的 `KernelBase.sys` 仍在加载中。请先停止驱动：

```cmd
sc stop KernelBase
build.bat
```

---

## Sign / 签名

### Q: Signing fails with "certificate not found" / 签名提示找不到证书

**A:** Make sure your `.pfx` file is in the correct location. Edit `sign.bat` to update the `PFX` and `PASSWORD` variables. The repository provides a public test certificate in the `certs/` folder (password: `none`).
请确保你的 `.pfx` 文件在正确位置。编辑 `sign.bat` 来更新 `PFX` 和 `PASSWORD` 变量。仓库在 `certs/` 文件夹中提供了一个公共测试证书（密码为 `none`）。

---

### Q: Can I use the provided test certificate for production? / 可以用提供的测试证书发布产品吗？

**A:** **No.** The test certificate in `certs/` is publicly shared and intended for development only. For production, obtain an EV Code Signing Certificate or use WHQL attestation signing.
**不可以。** `certs/` 中的测试证书是公开共享的，仅用于开发目的。对于生产环境，请获取 EV 代码签名证书或使用 WHQL 证明签名。

---

## Load / 加载

### Q: `sc start` fails with error 577 / 启动驱动提示错误 577

**A:** Error 577 means Windows cannot verify the digital signature. Make sure:
错误 577 表示 Windows 无法验证数字签名。请确保：

1. You have signed `KernelBase.sys` with `sign.bat` after building.
   编译后已使用 `sign.bat` 对 `KernelBase.sys` 进行签名。
2. Test signing mode is enabled: `bcdedit /set testsigning on` and reboot.
   已启用测试签名模式：运行 `bcdedit /set testsigning on` 并重启。

---

### Q: `sc start` fails with error 31 / 启动驱动提示错误 31

**A:** Error 31 usually means a dependency is not running. If you set `depend= KernelBase` for your calling driver, make sure `KernelBase` is started first:
错误 31 通常表示某个依赖服务没有运行。如果你为调用驱动设置了 `depend= KernelBase`，请确保 `KernelBase` 已先启动：

```cmd
sc query KernelBase
sc start KernelBase
```

---

### Q: Driver loads but DebugView shows nothing / 驱动加载了但 DebugView 没输出

**A:** Try these steps in order:
请按顺序尝试以下步骤：

1. Run DebugView **as Administrator**.
   以管理员身份运行 DebugView。
2. Enable `Capture` → `Capture Kernel`.
   启用 `Capture` → `Capture Kernel`。
3. Stop and restart the driver while DebugView is open:
   保持 DebugView 打开，停止并重新启动驱动：
   ```cmd
   sc stop KernelBase
   sc start KernelBase
   ```
4. If still no output, import the `Enable_DbgPrint.reg` file (included in the test area) and reboot.
   如果仍然没有输出，请导入 `Enable_DbgPrint.reg` 文件（位于测试区中）并重启。

---

## Usage / 使用

### Q: `MmGetSystemRoutineAddress` returns NULL for KernelBase exports / `MmGetSystemRoutineAddress` 对 KernelBase 导出返回 NULL

**A:** `MmGetSystemRoutineAddress` **only** searches `ntoskrnl.exe` and `hal.dll`. It cannot find exports from any third‑party driver. You must manually parse `KernelBase.sys`'s PE export table. See the [Calling KernelBase from Your Driver](Calling-KernelBase-from-Your-Driver) page for the correct approach.
`MmGetSystemRoutineAddress` **仅**搜索 `ntoskrnl.exe` 和 `hal.dll`，无法找到任何第三方驱动的导出。你必须手动解析 `KernelBase.sys` 的 PE 导出表。正确方法请参阅 [从你的驱动调用 KernelBase](Calling-KernelBase-from-Your-Driver) 页面。

---

### Q: My driver loads but can't find KernelBase's exports / 我的驱动加载了但找不到 KernelBase 的导出

**A:** Your driver must load **after** `KernelBase.sys`. Create your driver's service with a dependency:
你的驱动必须在 `KernelBase.sys` **之后**加载。创建驱动服务时添加依赖项：

```cmd
sc create YourDriver type= kernel binPath= "C:\path\to\YourDriver.sys" depend= KernelBase
```


### Q: `GetProcessParentId` returns NULL even though the process exists / `GetProcessParentId` 返回 NULL 但进程确实存在

**A:** This function requires `PROCESS_QUERY_INFORMATION` access to the target process. If the process is protected (e.g., PPL, system critical), the call to `ZwOpenProcess` may fail. Additionally, some processes (like System, PID 4) have a parent PID of 0, which is normal.  
**答：** 此函数需要对目标进程具有 `PROCESS_QUERY_INFORMATION` 访问权限。如果进程受保护（如 PPL、系统关键进程），`ZwOpenProcess` 调用可能失败。此外，某些进程（如 System，PID 4）的父进程 PID 为 0，属于正常现象。

---

### Q: What's the difference between `SafeCompareKernelMemory` and `RtlCompareMemory`? / `SafeCompareKernelMemory` 和 `RtlCompareMemory` 有什么区别？

**A:** `SafeCompareKernelMemory` wraps `RtlCompareMemory` with `__try/__except` exception handling. If either of the two kernel addresses is invalid or unmapped, it returns an error status instead of crashing the system. Use it when comparing memory from untrusted or potentially invalid addresses.  
**答：** `SafeCompareKernelMemory` 使用 `__try/__except` 异常处理包裹了 `RtlCompareMemory`。如果两个内核地址中的任何一个无效或未映射，它会返回错误状态而不会导致系统崩溃。当需要比较来自不可信或可能无效地址的内存时，应使用此函数。

---

## Safety / 安全

### Q: Can I use High‑Risk functions without a debugger? / 能在没有调试器的情况下使用高危函数吗？

**A:** **No.** High‑Risk functions directly modify kernel internals. If PatchGuard is active, calling them will cause an immediate blue screen (BSOD). You must attach a kernel debugger first. See [Risk Levels Explained](Risk-Levels-Explained).
**不可以。** 高危函数会直接修改内核内部结构。如果 PatchGuard 处于活动状态，调用它们将立即导致蓝屏 (BSOD)。你必须先连接内核调试器。参见 [风险等级说明](Risk-Levels-Explained)。

---

### Q: Does `testsigning on` disable PatchGuard? / 测试模式会禁用 PatchGuard 吗？

**A:** **No.** Test signing mode only allows loading self‑signed drivers. PatchGuard remains active. The only supported way to disable PatchGuard is to attach a kernel debugger.
**不会。** 测试签名模式仅允许加载自签名驱动，PatchGuard 仍然处于活动状态。禁用 PatchGuard 的唯一受支持方法是连接内核调试器。

---

## Version / 版本

### Q: How do I check which version of KernelBase is loaded? / 如何检查加载的 KernelBase 版本？

**A:** Use `objdump` to list all exported functions. The number of exports corresponds to the version:  
**答：** 使用 `objdump` 列出所有导出函数。导出数量与版本的对应关系如下：

| Exports | Version |
|---------|---------|
| 1 | v1.0.0 |
| 2 | v1.1.0 |
| 6 | v1.2.0 |
| 9 | v1.3.0 |
| 12 | v1.4.0 |
| 17 | v1.5.0 |
| 21 | v1.6.0 |
| 25 | v1.7.0 |