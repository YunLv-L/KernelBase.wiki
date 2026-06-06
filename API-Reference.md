# 📖 API Reference / API 参考

This page documents all 17 exported functions of KernelBase v1.5.0, grouped by risk level.  
本页面记录了 KernelBase v1.5.0 的全部 17 个导出函数，按风险等级分组。

---

## ✅ Safe / 安全（可任意调用 / Safe to call anytime）

These functions perform read‑only operations with no side effects.  
这些函数执行只读操作，无任何副作用。

### `GetKernelBase`

```c
PVOID GetKernelBase(void);
```

**Returns** the base address of `ntoskrnl.exe` in memory, or `NULL` on failure.  
**返回** `ntoskrnl.exe` 在内存中的基址，失败返回 `NULL`。

---

### `GetKernelVaByRva`

```c
PVOID GetKernelVaByRva(ULONG_PTR Rva);
```

**Converts** a relative virtual address (RVA) within the kernel image to an absolute virtual address (VA).  
**将**内核映像内的相对虚拟地址（RVA）转换为绝对虚拟地址（VA）。

**Returns** the absolute address, or `NULL` if the kernel base is not available.  
**返回**绝对地址，若内核基址不可用则返回 `NULL`。

---

### `GetKernelExportByName`

```c
PVOID GetKernelExportByName(PCWSTR ModuleName, PCSTR FunctionName);
```

**Retrieves** the absolute address of any exported function from a loaded kernel module (e.g., `hal.dll`, `win32k.sys`).  
**从**任意已加载的内核模块获取导出函数的绝对地址（如 `hal.dll`、`win32k.sys`）。

**Parameters / 参数：**
- `ModuleName` – File name of the module, e.g., `"hal.dll"`. / 模块文件名，例如 `"hal.dll"`。
- `FunctionName` – Name of the exported function, e.g., `"HalGetBusData"`. / 导出函数名，例如 `"HalGetBusData"`。

**Returns** the function address, or `NULL` if not found.  
**返回**函数地址，若未找到则返回 `NULL`。

---

### `IsAddressInKernelImage`

```c
BOOLEAN IsAddressInKernelImage(PVOID Address);
```

**Checks** whether a given address falls within the memory range of `ntoskrnl.exe`.  
**检查**给定地址是否位于 `ntoskrnl.exe` 的内存范围内。

**Returns** `TRUE` if inside, `FALSE` otherwise.  
**返回** `TRUE` 表示在内，`FALSE` 反之。

---

### `IsKernelAddress`

```c
BOOLEAN IsKernelAddress(PVOID Address);
```

**Checks** whether an address belongs to kernel space (x64: `>= 0xFFFF800000000000`).  
**检查**地址是否属于内核空间（x64: `>= 0xFFFF800000000000`）。

---

### `GetKernelSectionByName`

```c
PVOID GetKernelSectionByName(PCSTR SectionName, PULONG SectionSize);
```

**Returns** the base address and size of a named PE section within `ntoskrnl.exe` (e.g., `.text`, `.data`).  
**返回** `ntoskrnl.exe` 内指定名称的 PE 节区的基址和大小（如 `.text`, `.data`）。

**Parameters / 参数：**
- `SectionName` – Section name, e.g., `".text"`. / 节区名称，例如 `".text"`。
- `SectionSize` – Pointer to receive the section size. / 用于接收节区大小的指针。

**Returns** the base address of the section, or `NULL` if not found.  
**返回**节区基址，若未找到则返回 `NULL`。

---

### `GetModuleBaseByName`

```c
PVOID GetModuleBaseByName(PCWSTR ModuleName);
```

**Returns** the load base of a specified kernel module (e.g., `"hal.dll"`).  
**返回**指定内核模块的加载基址（如 `"hal.dll"`）。

---

### `GetSystemModuleCount`

```c
ULONG GetSystemModuleCount(void);
```

**Returns** the total number of currently loaded kernel modules.  
**返回**当前已加载内核模块的总数。

### `GetProcessPeb`

```c
PVOID GetProcessPeb(HANDLE ProcessId);
```

**Returns** the Process Environment Block (PEB) pointer for any process. Internally uses `PsGetProcessPeb`, an exported but undeclared kernel function.  
**返回**任意进程的进程环境块（PEB）指针。内部使用已导出但未声明的内核函数 `PsGetProcessPeb`。

---

### `GetProcessMainModuleBase`

```c
PVOID GetProcessMainModuleBase(HANDLE ProcessId);
```

**Returns** the base address of the main executable (EXE) for any process, by parsing the PEB's loader list.  
**通过**解析 PEB 的加载器链表，返回任意进程的主可执行文件（EXE）基址。

---

### `GetThreadTeb`

```c
PVOID GetThreadTeb(HANDLE ThreadId);
```

**Returns** the Thread Environment Block (TEB) pointer of the specified thread. Internally uses `PsGetThreadTeb`, an exported but undeclared kernel function.  
**返回**指定线程的线程环境块（TEB）指针。内部使用已导出但未声明的内核函数 `PsGetThreadTeb`。

---

### `GetProcessParentId`

```c
HANDLE GetProcessParentId(HANDLE ProcessId);
```

**Returns** the parent process ID of the given process. Uses `ZwQueryInformationProcess` via `ProcessBasicInformation` — no hardcoded offsets, fully compatible across Windows versions.  
**返回**给定进程的父进程 ID。使用 `ZwQueryInformationProcess` 获取 `ProcessBasicInformation`，无硬编码偏移，跨 Windows 版本完全兼容。

---

### `GetModuleEntryPoint`

```c
PVOID GetModuleEntryPoint(PCWSTR ModuleName);
```

**Returns** the entry point address of a loaded kernel module (e.g., `ntoskrnl.exe`, `hal.dll`). Parses the PE header's `AddressOfEntryPoint` field.  
**返回**已加载内核模块（如 `ntoskrnl.exe`、`hal.dll`）的入口点地址。解析 PE 头的 `AddressOfEntryPoint` 字段。

---

## ⚠️ Moderate / 中危（返回敏感对象或需注意使用条件）

These functions return sensitive pointers or require caution.  
这些函数返回敏感指针或需要注意使用条件。

### `IsPatchGuardEnabled`

```c
BOOLEAN IsPatchGuardEnabled(void);
```

**Diagnostic** helper that indicates whether PatchGuard is currently active.  
**诊断**辅助函数，指示 PatchGuard 当前是否激活。

**Note**: Returns `TRUE` if PatchGuard is likely running (kernel debugger not attached).  
**注意**：如果 PatchGuard 可能正在运行（未连接内核调试器），返回 `TRUE`。

---

### `GetModuleSizeByName`

```c
ULONG GetModuleSizeByName(PCWSTR ModuleName);
```

**Returns** the image size of a specified kernel module.  
**返回**指定内核模块的映像大小。

---

### `IsAddressInModule`

```c
BOOLEAN IsAddressInModule(PVOID Address, PCWSTR ModuleName);
```

**Checks** whether an address falls within the memory range of a specified loaded kernel module.  
**检查**地址是否在指定的已加载内核模块内存范围内。

---

### `GetDriverObjectByName`

```c
PDRIVER_OBJECT GetDriverObjectByName(PCWSTR DriverName);
```

**Returns** the `DRIVER_OBJECT` pointer of a loaded driver by its service name (e.g., `"KernelBase"`).  
**通过**服务名返回已加载驱动的 `DRIVER_OBJECT` 指针（如 `"KernelBase"`）。

**Note**: The returned pointer should be used for inspection only; do not modify the driver object.  
**注意**：返回的指针仅供查看，请勿修改驱动对象。

---

### `SafeReadKernelMemory`

```c
NTSTATUS SafeReadKernelMemory(PVOID Address, PVOID Buffer, SIZE_T Size, PSIZE_T BytesRead);
```

**Safely** reads kernel memory with built‑in exception protection. Returns an error instead of crashing on invalid addresses.  
**带**内置异常保护的安全内核内存读取。遇到无效地址时返回错误而非崩溃。

**Parameters / 参数：**
- `Address` – Source address in kernel space. / 内核空间中的源地址。
- `Buffer` – Destination buffer. / 目标缓冲区。
- `Size` – Number of bytes to read. / 要读取的字节数。
- `BytesRead` – Optional; receives the number of bytes actually read. / 可选；接收实际读取的字节数。

**Returns** `STATUS_SUCCESS` on success, or an error status on failure.  
**返回**成功时返回 `STATUS_SUCCESS`，失败时返回错误状态。

### `ReadProcessMemory`

```c
NTSTATUS ReadProcessMemory(HANDLE ProcessId, PVOID Address, PVOID Buffer, SIZE_T Size, PSIZE_T BytesRead);
```

**Safely** reads memory from any user‑mode process by PID, using `KeStackAttachProcess`. Includes exception protection.  
**通过** PID 安全读取任意用户进程的内存，使用 `KeStackAttachProcess` 附加，包含异常保护。

**⚠️ Caution**: May fail if the target process is protected (PPL). Keep IRQL ≤ APC_LEVEL.  
**⚠️ 注意**：若目标进程受保护（PPL），可能失败。保持 IRQL ≤ APC_LEVEL。

### `SafeCompareKernelMemory`

```c
NTSTATUS SafeCompareKernelMemory(PVOID Address1, PVOID Address2, SIZE_T Size, PBOOLEAN Equal);
```

**Safely** compares two kernel memory regions using `RtlCompareMemory` with exception protection.  
**带**异常保护地使用 `RtlCompareMemory` 比较两个内核内存区域。

**Parameters / 参数：**
- `Address1`, `Address2` – The two kernel addresses to compare. / 要比较的两个内核地址。
- `Size` – Number of bytes to compare. / 要比较的字节数。
- `Equal` – Receives `TRUE` if the two regions are identical, `FALSE` otherwise. / 如果两个区域相同则接收 `TRUE`，否则接收 `FALSE`。

**Returns** `STATUS_SUCCESS` on success, or an error status on access violation.  
**返回**成功时返回 `STATUS_SUCCESS`，访问违规则返回错误状态。

---

## 🔴 High / 高危（必须在内核调试模式下使用）

> ☠️ **These functions access or modify kernel internals directly. Using them while PatchGuard is active will cause a blue screen.**  
> ☠️ **这些函数直接访问或修改内核内部结构。在 PatchGuard 活动状态下使用它们将导致蓝屏。**
>
> - **Must** run with a kernel debugger attached (PatchGuard is then disabled automatically).  
>   **必须**在连接内核调试器的情况下运行（此时 PatchGuard 自动禁用）。
> - Only for advanced kernel research and security tooling.  
>   仅用于高级内核研究与安全工具开发。

### `GetProcessObject`

```c
PEPROCESS GetProcessObject(HANDLE ProcessId);
```

**Returns** a direct `EPROCESS` pointer for any process ID, bypassing standard system calls (internally uses `PsLookupProcessByProcessId`, an exported but undeclared function).  
**返回**任意进程 ID 的直接 `EPROCESS` 指针，绕过标准系统调用（内部使用 `PsLookupProcessByProcessId`，这是一个已导出但未声明的函数）。

**Example / 示例：**
```c
PEPROCESS eproc = GetProcessObject((HANDLE)4); // System process
```

---

### `GetThreadObject`

```c
PETHREAD GetThreadObject(HANDLE ThreadId);
```

**Returns** a direct `ETHREAD` pointer for any thread ID (internally uses `PsLookupThreadByThreadId`, an exported but undeclared function).  
**返回**任意线程 ID 的直接 `ETHREAD` 指针（内部使用 `PsLookupThreadByThreadId`，这是一个已导出但未声明的函数）。

---

### `WriteKernelMemory`

```c
NTSTATUS WriteKernelMemory(PVOID Address, PVOID Buffer, SIZE_T Size);
```

**Safely** writes to kernel‑mode memory (including read‑only sections) with built‑in write‑protection bypass via MDL mapping.  
**安全**写入内核内存（包括只读区域），通过 MDL 映射内置写保护绕过。

**Parameters / 参数：**
- `Address` – Destination address in kernel space. / 内核空间的目标地址。
- `Buffer` – Source buffer. / 源缓冲区。
- `Size` – Number of bytes to write. / 要写入的字节数。

**Returns** `STATUS_SUCCESS` on success, or an error status on failure.  
**返回**成功时返回 `STATUS_SUCCESS`，失败时返回错误状态。

---

### `ForceUnloadDriver`

```c
NTSTATUS ForceUnloadDriver(PCWSTR ServiceName);
```

**Forcefully** unloads a loaded driver by its service name (e.g., `"KernelBase"`), even if it lacks an unload routine.  
**通过**服务名强制卸载已加载驱动（如 `"KernelBase"`），即使该驱动没有卸载例程。

**Note**: Currently uses `IoDeleteDriver`. Truly un‑exported unloading mechanisms will be added in v2.0.  
**注意**：当前使用 `IoDeleteDriver`。真正未导出的卸载机制将在 v2.0 中添加。

---

### `ForceCloseHandle`

```c
NTSTATUS ForceCloseHandle(HANDLE ProcessId, HANDLE Handle);
```

**Forcefully** closes any handle in any process by duplicating it with `DUPLICATE_CLOSE_SOURCE`.  
**通过**复制句柄并标记 `DUPLICATE_CLOSE_SOURCE`，强制关闭任意进程的任意句柄。

**Example / 示例：**
```c
ForceCloseHandle((HANDLE)1234, (HANDLE)0x1A8); // Close handle 0x1A8 in process 1234
```

### `WriteProcessMemory`

```c
NTSTATUS WriteProcessMemory(HANDLE ProcessId, PVOID Address, PVOID Buffer, SIZE_T Size);
```

**Writes** memory to any user‑mode process by PID, using `KeStackAttachProcess`. **Debug mode required.**  
**通过** PID 写入任意用户进程的内存，使用 `KeStackAttachProcess`。**需要调试模式。**

**☠️ High‑Risk**: This function modifies another process's memory. Use only with PatchGuard disabled (debug mode).  
**☠️ 高危**：此函数修改其他进程的内存。仅在 PatchGuard 禁用（调试模式）时使用。

---

## 📚 Related Pages / 相关页面

- [Risk Levels Explained](Risk-Levels-Explained) – 风险等级的详细定义。
- [Calling KernelBase from Your Driver](Calling-KernelBase-from-Your-Driver) – 如何在你的驱动中调用这些函数。