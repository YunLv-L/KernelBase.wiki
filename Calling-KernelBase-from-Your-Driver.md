# 📞 Calling KernelBase from Your Driver / 从你的驱动调用 KernelBase

This page explains the **correct** way to retrieve exported functions from `KernelBase.sys` in your own driver, and why the most obvious method **will always fail**.

本页面解释了在你的驱动中获取 `KernelBase.sys` 导出函数的**正确**方法，以及为什么最直观的做法**永远会失败**。

---

## ❌ The Wrong Way / 错误做法

Many developers instinctively reach for `MmGetSystemRoutineAddress` — but this function **only** searches the export tables of `ntoskrnl.exe` and `hal.dll`. It **cannot** resolve exports from any third‑party driver, including `KernelBase.sys`.

许多开发者本能地使用 `MmGetSystemRoutineAddress` — 但这个函数**仅**搜索 `ntoskrnl.exe` 和 `hal.dll` 的导出表，**无法**解析任何第三方驱动的导出，包括 `KernelBase.sys`。

```c
// ❌ THIS WILL NEVER WORK / 这永远无效
UNICODE_STRING name;
RtlInitUnicodeString(&name, L"GetKernelBase");
PVOID (*GetKernelBase)(void) = (PVOID (*)(void))MmGetSystemRoutineAddress(&name);

if (!GetKernelBase) {
    // Always NULL — MmGetSystemRoutineAddress doesn't search KernelBase.sys
    // 永远为 NULL — MmGetSystemRoutineAddress 不搜索 KernelBase.sys
    return STATUS_NOT_FOUND;
}
```

> **Do not use this approach. It will always return NULL for KernelBase exports.**  
> **请勿使用此方法。对于 KernelBase 的导出，它永远返回 NULL。**

---

## ✅ The Correct Way / 正确做法

You need to **manually locate `KernelBase.sys`** in the system module list and **parse its PE export table** yourself. The generic helper function below can retrieve **any** exported function from any loaded driver by name.

你需要**手动在系统模块列表中定位 `KernelBase.sys`**，并**自己解析它的 PE 导出表**。下面的通用辅助函数可以通过名称获取任意已加载驱动的**任何**导出函数。

### Step 1: Add the Universal Helper / 添加通用辅助函数

Copy this function into your driver's source code:  
将此函数复制到你的驱动源码中：

```c
// Universal helper: get exported function address from a loaded driver
// 通用辅助函数：从已加载驱动中获取导出函数地址
PVOID GetExportFromDriver(PCWSTR DriverFileName, PCSTR ExportName)
{
    NTSTATUS status;
    ULONG size = 0;
    PRTL_PROCESS_MODULES modules = NULL;
    PVOID funcAddr = NULL;

    // 1. Query system module list
    status = ZwQuerySystemInformation(SystemModuleInformation, NULL, 0, &size);
    if (status != STATUS_INFO_LENGTH_MISMATCH) return NULL;

    modules = (PRTL_PROCESS_MODULES)ExAllocatePoolWithTag(NonPagedPool, size, 'gKwK');
    if (!modules) return NULL;

    status = ZwQuerySystemInformation(SystemModuleInformation, modules, size, NULL);
    if (!NT_SUCCESS(status)) { ExFreePoolWithTag(modules, 'gKwK'); return NULL; }

    // 2. Find KernelBase.sys by file name
    PVOID targetBase = NULL;
    for (ULONG i = 0; i < modules->NumberOfModules; ++i) {
        PCWSTR fullPath = modules->Modules[i].FullPathName;
        PCWSTR fileName = wcsrchr(fullPath, L'\\');
        fileName = fileName ? (fileName + 1) : fullPath;
        if (_wcsicmp(fileName, DriverFileName) == 0) {
            targetBase = modules->Modules[i].ImageBase;
            break;
        }
    }
    ExFreePoolWithTag(modules, 'gKwK');
    if (!targetBase) return NULL;

    // 3. Parse PE export table
    PIMAGE_DOS_HEADER dos = (PIMAGE_DOS_HEADER)targetBase;
    if (dos->e_magic != IMAGE_DOS_SIGNATURE) return NULL;
    PIMAGE_NT_HEADERS nt = (PIMAGE_NT_HEADERS)((PUCHAR)targetBase + dos->e_lfanew);
    if (nt->Signature != IMAGE_NT_SIGNATURE) return NULL;

    ULONG exportRva = nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT].VirtualAddress;
    if (!exportRva) return NULL;

    PIMAGE_EXPORT_DIRECTORY exports = (PIMAGE_EXPORT_DIRECTORY)((PUCHAR)targetBase + exportRva);
    DWORD* names = (DWORD*)((PUCHAR)targetBase + exports->AddressOfNames);
    WORD* ordinals = (WORD*)((PUCHAR)targetBase + exports->AddressOfNameOrdinals);
    DWORD* functions = (DWORD*)((PUCHAR)targetBase + exports->AddressOfFunctions);

    for (DWORD i = 0; i < exports->NumberOfNames; ++i) {
        PCSTR name = (PCSTR)((PUCHAR)targetBase + names[i]);
        if (strcmp(name, ExportName) == 0) {
            funcAddr = (PVOID)((PUCHAR)targetBase + functions[ordinals[i]]);
            break;
        }
    }
    return funcAddr;
}
```

### Step 2: Use It in Your DriverEntry / 在你的 DriverEntry 中使用

```c
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    // ... your initialization code ...

    // Get the helpers you need
    PVOID (*GetKernelBase)(void) = (PVOID (*)(void))
        GetExportFromDriver(L"KernelBase.sys", "GetKernelBase");

    PVOID (*GetModuleBaseByName)(PCWSTR) = (PVOID (*)(PCWSTR))
        GetExportFromDriver(L"KernelBase.sys", "GetModuleBaseByName");

    // For High‑Risk functions (debug mode required!)
    PVOID (*WriteKernelMemory)(PVOID, PVOID, SIZE_T) = (PVOID (*)(PVOID, PVOID, SIZE_T))
        GetExportFromDriver(L"KernelBase.sys", "WriteKernelMemory");

    if (GetKernelBase) {
        PVOID ntosBase = GetKernelBase();
        // Now you can use it...
    }

    return STATUS_SUCCESS;
}
```

---

## ⚠️ Important: Loading Order / 加载顺序

Your driver **must** load **after** `KernelBase.sys`, otherwise it won't be found in the module list. Use service dependency:  
你的驱动**必须**在 `KernelBase.sys` **之后**加载，否则模块列表中找不到它。请使用服务依赖：

```cmd
sc create YourDriver type= kernel binPath= "C:\path\to\YourDriver.sys" depend= KernelBase
```

---

## 📦 Complete Template / 完整模板

A minimal driver that successfully calls `GetKernelBase` is available as **RightDemo** in the repository's test area.  
一个成功调用 `GetKernelBase` 的极简驱动作为 **RightDemo** 提供在仓库的测试区中。

See the [Demo Drivers](Demo-Drivers) page for full source code and build instructions.  
完整源码和编译说明见 [Demo Drivers](Demo-Drivers) 页面。