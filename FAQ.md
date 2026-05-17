# ❓ FAQ / 常见问题

This page answers the most common questions and issues encountered when building, signing, loading, and using KernelBase.

本页面解答在编译、签名、加载和使用 KernelBase 过程中最常遇到的问题。

---

## Build / 编译

### Q: `build.bat` fails with "WDK not found" / 编译提示找不到 WDK

**A:** Set the `WDKBuildRoot` environment variable to your WDK installation path before running `build.bat`:

```cmd
set WDKBuildRoot=D:\WindowsKit
```

If your WDK is installed elsewhere, adjust the path accordingly.

---

### Q: Compilation fails with C4819 / 编译出现 C4819 警告

**A:** This is a file encoding warning. The solution is already in `build.bat` — the `/wd4819` flag suppresses it. If you see this as an error, make sure `build.bat` includes `/wd4819` in the compiler options.

---

### Q: Linking fails with LNK1104 / 链接提示无法打开文件

**A:** The previous `KernelBase.sys` is still loaded. Stop the driver first:

```cmd
sc stop KernelBase
build.bat
```

---

## Sign / 签名

### Q: Signing fails with "certificate not found" / 签名提示找不到证书

**A:** Make sure your `.pfx` file is in the correct location. Edit `sign.bat` to update the `PFX` and `PASSWORD` variables. The repository provides a public test certificate in the `certs/` folder (password: `none`).

---

### Q: Can I use the provided test certificate for production? / 可以用提供的测试证书发布产品吗？

**A:** **No.** The test certificate in `certs/` is publicly shared and intended for development only. For production, obtain an EV Code Signing Certificate or use WHQL attestation signing.

---

## Load / 加载

### Q: `sc start` fails with error 577 / 启动驱动提示错误 577

**A:** Error 577 means Windows cannot verify the digital signature. Make sure:
1. You have signed `KernelBase.sys` with `sign.bat` after building.
2. Test signing mode is enabled: `bcdedit /set testsigning on` and reboot.

---

### Q: `sc start` fails with error 31 / 启动驱动提示错误 31

**A:** Error 31 usually means a dependency is not running. If you set `depend= KernelBase` for your calling driver, make sure `KernelBase` is started first:

```cmd
sc query KernelBase
sc start KernelBase
```

---

### Q: Driver loads but DebugView shows nothing / 驱动加载了但 DebugView 没输出

**A:** Try these steps in order:
1. Run DebugView **as Administrator**.
2. Enable `Capture` → `Capture Kernel`.
3. Stop and restart the driver while DebugView is open:
   ```cmd
   sc stop KernelBase
   sc start KernelBase
   ```
4. If still no output, import the `Enable_DbgPrint.reg` file (included in the test area) and reboot.

---

## Usage / 使用

### Q: `MmGetSystemRoutineAddress` returns NULL for KernelBase exports / `MmGetSystemRoutineAddress` 对 KernelBase 导出返回 NULL

**A:** `MmGetSystemRoutineAddress` **only** searches `ntoskrnl.exe` and `hal.dll`. It cannot find exports from any third‑party driver. You must manually parse `KernelBase.sys`'s PE export table. See the [Calling KernelBase from Your Driver](Calling-KernelBase-from-Your-Driver) page for the correct approach.

---

### Q: My driver loads but can't find KernelBase's exports / 我的驱动加载了但找不到 KernelBase 的导出

**A:** Your driver must load **after** `KernelBase.sys`. Create your driver's service with a dependency:

```cmd
sc create YourDriver type= kernel binPath= "C:\path\to\YourDriver.sys" depend= KernelBase
```

---

## Safety / 安全

### Q: Can I use High‑Risk functions without a debugger? / 能在没有调试器的情况下使用高危函数吗？

**A:** **No.** High‑Risk functions directly modify kernel internals. If PatchGuard is active, calling them will cause an immediate blue screen (BSOD). You must attach a kernel debugger first. See [Risk Levels Explained](Risk-Levels-Explained).

---

### Q: Does `testsigning on` disable PatchGuard? / 测试模式会禁用 PatchGuard 吗？

**A:** **No.** Test signing mode only allows loading self‑signed drivers. PatchGuard remains active. The only supported way to disable PatchGuard is to attach a kernel debugger.

---

## Version / 版本

### Q: How do I check which version of KernelBase is loaded? / 如何检查加载的 KernelBase 版本？

**A:** Use `objdump` to list all exported functions. The number of exports corresponds to the version:

| Exports | Version |
|---------|---------|
| 2 | v1.1.0 |
| 6 | v1.2.0 |
| 9 | v1.3.0 |
| 12 | v1.4.0 |
| 17 | v1.5.0 |