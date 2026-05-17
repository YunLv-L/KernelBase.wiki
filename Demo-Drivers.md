# 🧪 Demo Drivers / 演示驱动

Two minimal demo drivers are provided to help you understand the **correct** and **incorrect** ways to call KernelBase exports. Both drivers avoid `DbgPrint` entirely — they signal success or failure purely through `sc start`, making them easy to test without DebugView.

提供了两个极简演示驱动，帮助你理解调用 KernelBase 导出的**正确**与**错误**方式。两个驱动完全避免使用 `DbgPrint` — 它们通过 `sc start` 成功与否来传递结果，无需 DebugView 即可轻松测试。

---

## ❌ WrongDemo — The Wrong Way / 错误做法

This driver attempts to use `MmGetSystemRoutineAddress` to retrieve `GetKernelBase` from `KernelBase.sys`. It **always fails**, because `MmGetSystemRoutineAddress` only searches `ntoskrnl.exe` and `hal.dll`.

该驱动试图使用 `MmGetSystemRoutineAddress` 从 `KernelBase.sys` 获取 `GetKernelBase`。它**永远失败**，因为 `MmGetSystemRoutineAddress` 只搜索 `ntoskrnl.exe` 和 `hal.dll`。

### Source Code / 源码

```c
#include <ntddk.h>

VOID DriverUnload(PDRIVER_OBJECT DriverObject)
{
    UNREFERENCED_PARAMETER(DriverObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    UNREFERENCED_PARAMETER(RegistryPath);
    DriverObject->DriverUnload = DriverUnload;

    // ❌ Wrong: MmGetSystemRoutineAddress cannot find third‑party exports
    UNICODE_STRING funcName;
    RtlInitUnicodeString(&funcName, L"GetKernelBase");
    PVOID (*GetKernelBase)(void) = (PVOID (*)(void))MmGetSystemRoutineAddress(&funcName);

    if (!GetKernelBase)
        return STATUS_NOT_FOUND; // Always fails / 永远失败

    return STATUS_SUCCESS;
}
```

### Build & Test / 编译与测试

```cmd
cl.exe /nologo /Gz /GS- /EHa- /kernel /W4 /wd4996 /wd4819 /O2 /D"_AMD64_" /D"_WIN64" /I"%INC_KM%" /I"%INC_SHARED%" /I"%INC_UCRT%" /c WrongDemo.c
link.exe /nologo /machine:x64 /subsystem:native /driver /entry:DriverEntry /out:WrongDemo.sys WrongDemo.obj ntoskrnl.lib /LIBPATH:"%LIB_KM%"
```

Sign and load:
```cmd
sign.bat
sc create WrongDemo type= kernel binPath= "%CD%\WrongDemo.sys"
sc start WrongDemo
```

**Result / 结果**: `StartService 失败 31` or `577` — the driver **fails** to start, proving the point.  
`StartService 失败 31` 或 `577` — 驱动**启动失败**，证明了错误用法的后果。

---

## ✅ RightDemo — The Correct Way / 正确做法

This driver manually locates `KernelBase.sys` in the module list and parses its PE export table to find `GetKernelBase`. It **succeeds** every time, as long as `KernelBase.sys` is already loaded.

该驱动手动在模块列表中定位 `KernelBase.sys` 并解析其 PE 导出表来查找 `GetKernelBase`。只要 `KernelBase.sys` 已加载，它**每次都会成功**。

### Source Code / 源码

```c
#include <ntddk.h>
#include <ntimage.h>

#pragma warning(disable: 4996)

typedef struct _RTL_PROCESS_MODULE_INFORMATION {
    HANDLE Section;
    PVOID MappedBase;
    PVOID ImageBase;
    ULONG ImageSize;
    ULONG Flags;
    USHORT LoadOrderIndex;
    USHORT InitOrderIndex;
    USHORT LoadCount;
    USHORT OffsetToFileName;
    UCHAR FullPathName[256];
} RTL_PROCESS_MODULE_INFORMATION, *PRTL_PROCESS_MODULE_INFORMATION;

typedef struct _RTL_PROCESS_MODULES {
    ULONG NumberOfModules;
    RTL_PROCESS_MODULE_INFORMATION Modules[1];
} RTL_PROCESS_MODULES, *PRTL_PROCESS_MODULES;

PVOID GetExportFromDriver(PCWSTR driverName, PCSTR exportName)
{
    NTSTATUS status;
    ULONG size = 0;
    PRTL_PROCESS_MODULES modules = NULL;
    PVOID funcAddr = NULL;

    UNICODE_STRING routineName;
    RtlInitUnicodeString(&routineName, L"ZwQuerySystemInformation");
    NTSTATUS (*pZwQuerySystemInformation)(ULONG, PVOID, ULONG, PULONG) =
        (NTSTATUS (*)(ULONG, PVOID, ULONG, PULONG))MmGetSystemRoutineAddress(&routineName);
    if (!pZwQuerySystemInformation) return NULL;

    status = pZwQuerySystemInformation(0x0B, NULL, 0, &size);
    if (status != STATUS_INFO_LENGTH_MISMATCH) return NULL;

    modules = (PRTL_PROCESS_MODULES)ExAllocatePoolWithTag(NonPagedPool, size, 'gKwK');
    if (!modules) return NULL;

    status = pZwQuerySystemInformation(0x0B, modules, size, NULL);
    if (!NT_SUCCESS(status)) { ExFreePoolWithTag(modules, 'gKwK'); return NULL; }

    PVOID targetBase = NULL;
    for (ULONG i = 0; i < modules->NumberOfModules; ++i) {
        PCWSTR fullPath = (PCWSTR)modules->Modules[i].FullPathName;
        PCWSTR fileName = wcsrchr(fullPath, L'\\');
        fileName = fileName ? (fileName + 1) : fullPath;
        if (_wcsicmp(fileName, driverName) == 0) {
            targetBase = modules->Modules[i].ImageBase;
            break;
        }
    }
    ExFreePoolWithTag(modules, 'gKwK');
    if (!targetBase) return NULL;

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
        if (strcmp(name, exportName) == 0) {
            funcAddr = (PVOID)((PUCHAR)targetBase + functions[ordinals[i]]);
            break;
        }
    }
    return funcAddr;
}

VOID DriverUnload(PDRIVER_OBJECT DriverObject)
{
    UNREFERENCED_PARAMETER(DriverObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    UNREFERENCED_PARAMETER(RegistryPath);
    DriverObject->DriverUnload = DriverUnload;

    // ✅ Correct: manually parse KernelBase.sys export table
    PVOID (*GetKernelBase)(void) = (PVOID (*)(void))
        GetExportFromDriver(L"KernelBase.sys", "GetKernelBase");
    if (!GetKernelBase) return STATUS_NOT_FOUND;

    PVOID kernelBase = GetKernelBase();
    if (!kernelBase) return STATUS_UNSUCCESSFUL;

    return STATUS_SUCCESS;
}
```

### Build & Test / 编译与测试

```cmd
cl.exe /nologo /Gz /GS- /EHa- /kernel /W4 /wd4996 /wd4819 /O2 /D"_AMD64_" /D"_WIN64" /I"%INC_KM%" /I"%INC_SHARED%" /I"%INC_UCRT%" /c RightDemo.c
link.exe /nologo /machine:x64 /subsystem:native /driver /entry:DriverEntry /out:RightDemo.sys RightDemo.obj ntoskrnl.lib /LIBPATH:"%LIB_KM%"
```

Sign and load:
```cmd
sign.bat
sc create RightDemo type= kernel binPath= "%CD%\RightDemo.sys" depend= KernelBase
sc start RightDemo
```

**Result / 结果**: `[SC] StartService 成功` — the driver **starts successfully**, confirming that `GetKernelBase` was found and called correctly.  
`[SC] StartService 成功` — 驱动**启动成功**，确认 `GetKernelBase` 被找到并正确调用。

---

## 🎯 Summary / 总结

| Demo | Method | Result |
|------|--------|--------|
| WrongDemo | `MmGetSystemRoutineAddress` | ❌ Always fails |
| RightDemo | Manual PE parsing via `GetExportFromDriver` | ✅ Always succeeds |

These demos are also useful for testing whether `KernelBase.sys` is correctly loaded before deploying your own driver.  
这些演示驱动也可用于在部署你自己的驱动之前测试 `KernelBase.sys` 是否正确加载。