# 📝 Version History / 版本历史

This page lists all KernelBase releases, their new features, and export counts.  
本页面列出了 KernelBase 的所有版本、新功能及导出函数数量。

---

| Version | Date | Exports | Highlights / 亮点 |
|---------|------|---------|-------------------|
| **v1.7.0** | 2026-06-06 | 25 | `GetThreadTeb`, `GetProcessParentId`, `GetModuleEntryPoint`, `SafeCompareKernelMemory`。Thread/process introspection and safe memory comparison. / 线程/进程内省与安全内存比较。 |
| **v1.6.0** | 2026-05-23 | 22 | `ReadProcessMemory`, `WriteProcessMemory`, `GetProcessPeb`, `GetProcessMainModuleBase`。Cross‑process memory access and PEB resolution. / 跨进程内存访问与 PEB 解析。 |
| **v1.5.0** | 2026-05-17 | 17 | 首次引入未声明内核函数：`GetProcessObject`、`GetThreadObject`、`WriteKernelMemory`、`ForceUnloadDriver`、`ForceCloseHandle`。All exports categorized by risk level. / 所有导出函数按风险等级分类。 |
| **v1.4.0** | 2026-05-17 | 12 | `IsAddressInModule`、`SafeReadKernelMemory`、`GetDriverObjectByName`。Safe memory access and driver object inspection. / 安全内存访问与驱动对象检查。 |
| **v1.3.0** | 2026-05-17 | 9 | `GetModuleBaseByName`、`GetModuleSizeByName`、`GetSystemModuleCount`。Module information queries. / 模块信息查询。 |
| **v1.2.0** | 2026-05-10 | 6 | `GetKernelExportByName`、`IsAddressInKernelImage`、`IsKernelAddress`、`GetKernelSectionByName`、`IsPatchGuardEnabled`。PE parsing, address validation, PatchGuard diagnostics. / PE 解析、地址验证、PatchGuard 诊断。 |
| **v1.1.0** | 2026-05-10 | 2 | `GetKernelVaByRva`。RVA→VA conversion. / RVA→VA 转换。 |
| **v1.0.0** | 2026-05-09 | 1 | `GetKernelBase`。Initial release. / 首次发布。 |

---

For detailed changes in each version, see the [Releases page](https://github.com/YunLv-L/KernelBase/releases).  
每个版本的详细变更请见 [Releases 页面](https://github.com/YunLv-L/KernelBase/releases)。