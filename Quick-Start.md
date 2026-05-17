# 🚀 Quick Start / 快速开始

This guide walks you through compiling, signing, loading, and verifying KernelBase.  
本指南将带你完成 KernelBase 的编译、签名、加载与验证。

---

## 1. Requirements / 环境要求

- **Visual Studio Build Tools** (2019 or later, with MSVC toolchain)  
  **Visual Studio Build Tools**（2019 或更高，包含 MSVC 工具链）
- **Windows Driver Kit (WDK)** – e.g., version `10.0.26100.0`  
  **Windows Driver Kit (WDK)** – 例如版本 `10.0.26100.0`
- WDK installed at `D:\WindowsKit` (adjust as needed / 根据实际情况修改)

---

## 2. Build / 编译

Open **x64 Native Tools Command Prompt for VS**, then run:  
打开 **x64 Native Tools Command Prompt for VS**，然后运行：

```cmd
cd C:\path\to\KernelBase
set WDKBuildRoot=D:\WindowsKit
build.bat
```

If successful, you'll see:  
如果成功，你会看到：

```
[OK] KernelBase.sys generated successfully.
```

---

## 3. Sign / 签名

Use the provided test certificate or your own:  
使用提供的测试证书或你自己的证书：

```cmd
sign.bat
```

For your own certificate, edit `sign.bat` and update `PFX` and `PASSWORD`.  
如果使用自己的证书，编辑 `sign.bat` 并更新 `PFX` 和 `PASSWORD`。

---

## 4. Enable Test Signing / 开启测试模式

```cmd
bcdedit /set testsigning on
shutdown /r /t 0
```

> After reboot, the desktop will show "Test Mode" watermark.  
> 重启后，桌面右下角会显示“测试模式”水印。

---

## 5. Load the Driver / 加载驱动

```cmd
sc create KernelBase type= kernel binPath= "C:\full\path\to\KernelBase.sys"
sc start KernelBase
```

To make it start automatically at boot:  
设置为系统启动时自动加载：

```cmd
sc config KernelBase start= system
```

---

## 6. Verify / 验证

Check that the driver is running:  
检查驱动是否正在运行：

```cmd
sc query KernelBase
```

You should see `STATE : 4 RUNNING`.  
你应该看到 `STATE : 4 RUNNING`。

List all exported functions:  
列出所有导出函数：

```cmd
"C:\MinGW64\bin\objdump.exe" -p KernelBase.sys | findstr "GetKernel IsAddress IsKernel GetModule GetSystem GetKernelSection IsPatchGuard GetDriverObject SafeReadKernelMemory GetProcess GetThread WriteKernel ForceUnload ForceClose"
```

You should see **17 exports** (plus one import).  
你应该看到 **17 个导出**（外加一个导入）。

---

## 7. Next Steps / 下一步

- Read the [API Reference](API-Reference) to learn each function.  
  阅读 [API 参考](API-Reference) 了解每个函数。
- See [Calling KernelBase from Your Driver](Calling-KernelBase-from-Your-Driver) to use it in your own code.  
  查看 [从你的驱动调用 KernelBase](Calling-KernelBase-from-Your-Driver) 在自己的代码中使用。