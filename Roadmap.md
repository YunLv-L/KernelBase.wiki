# 🗺️ Roadmap / 未来计划

This page outlines the planned features and direction for future KernelBase releases.  
本页面概述了 KernelBase 未来版本的计划功能和方向。

---

## 📊 Version Plan / 版本规划

| Version | New Exports | Milestone / 里程碑 |
|---------|-------------|-------------------|
| **v2.0.0** | 10 | First "true integer" version. Truly un‑exported functions via hardcoded offset definitions (`unexported_defs.h`) and a pattern‑scanning engine. / 首个"真整数"版本。通过硬编码偏移定义文件（`unexported_defs.h`）和特征码扫描引擎引入完全未导出函数。 |
| **v1.5.0** ✅ | 5 | First un‑declared kernel functions introduced. Risk‑level categorization. / 首次引入未声明内核函数。风险等级分类。 |
| **v1.4.0** ✅ | 3 | Module address checking, safe memory read, driver object retrieval. / 模块地址判断、安全内存读取、驱动对象获取。 |
| **v1.3.0** ✅ | 3 | Module base, size, and count queries. / 模块基址、大小和数量查询。 |
| **v1.2.0** ✅ | 4 | Export lookup, address validation, section parsing, PatchGuard diagnostics. / 导出查找、地址验证、节区解析、PatchGuard 诊断。 |
| **v1.1.0** ✅ | 1 | RVA‑to‑VA conversion. / RVA 到 VA 转换。 |
| **v1.0.0** ✅ | 1 | Initial release with `GetKernelBase`. / 首次发布，包含 `GetKernelBase`。 |

---

## 🔮 v2.0.0 Planned Features / v2.0.0 计划功能

v2.0.0 will be the first "true integer" release with **10 new functions**. Planned capabilities include:  
v2.0.0 将是首个"真整数"版本，包含 **10 个新函数**。计划中的能力包括：

- **Pattern scanning engine** — find any function or data by byte pattern within the kernel image.  
  **特征码扫描引擎** — 通过字节特征码在内核映像中查找任意函数或数据。

- **Truly un‑exported function addresses** — defined in a separate `unexported_defs.h` file using hardcoded offsets (e.g., `MiRemoveLoaderEntry`, `ExpLookupHandleTableEntry`).  
  **完全未导出函数地址** — 在单独的 `unexported_defs.h` 文件中通过硬编码偏移定义（如 `MiRemoveLoaderEntry`、`ExpLookupHandleTableEntry`）。

- **Process/thread injection primitives** — kernel‑mode APC injection, thread creation.  
  **进程/线程注入原语** — 内核模式 APC 注入、线程创建。

- **Forced memory read/write across processes** — bypass protection mechanisms.  
  **跨进程强制内存读写** — 绕过保护机制。

- **SSDT and Shadow SSDT inspection** — detect hooks and modifications.  
  **SSDT 和 Shadow SSDT 检查** — 检测钩子和修改。

---

## 💡 Have a Feature Request? / 有功能建议？

If you need a specific internal function exposed or have an idea for a new helper, open an issue or contact the maintainer. Your suggestion may appear in a future version!  
如果你需要暴露某个特定的内部函数，或有新辅助函数的想法，请提交 Issue 或联系维护者。你的建议可能会出现在未来的版本中！