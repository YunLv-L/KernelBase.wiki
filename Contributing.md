# 🤝 Contributing / 贡献指南

Thank you for your interest in contributing to KernelBase! This page explains how to report issues, suggest features, and submit code contributions.

感谢你对贡献 KernelBase 的关注！本页面说明了如何报告问题、建议功能以及提交代码贡献。

---

## 📝 Reporting Issues / 报告问题

If you encounter a bug, have a question, or want to suggest a new feature:  
如果你遇到 Bug、有问题或想建议新功能：

1. Go to the [Issues page](https://github.com/YunLv-L/KernelBase/issues).  
   前往 [Issues 页面](https://github.com/YunLv-L/KernelBase/issues)。
2. Click **New Issue** and choose the appropriate template.  
   点击 **New Issue** 并选择合适的模板。
3. Provide as much detail as possible:
   - Windows version and build number
   - KernelBase version
   - Steps to reproduce
   - Expected vs actual behavior

   尽可能提供详细信息：
   - Windows 版本和构建号
   - KernelBase 版本
   - 重现步骤
   - 预期与实际行为

---

## 🔧 Pull Requests / 提交代码

1. Fork the repository. / Fork 本仓库。
2. Create a new branch for your changes. / 为你的更改创建新分支。
3. Make your changes, following the existing code style. / 按照现有代码风格进行修改。
4. Test your changes thoroughly:
   - Build with `build.bat`
   - Sign and load the driver
   - Run the demo drivers to verify exports still work
5. Submit a Pull Request against the `main` branch. / 向 `main` 分支提交 Pull Request。

**Note / 注意**: All new High‑Risk functions must include appropriate warnings in the README, Release Notes, and Wiki.  
所有新的高危函数必须在 README、Release Notes 和 Wiki 中包含相应的警告。

---

## 📜 Attribution / 署名

This project includes a [NOTICE](https://github.com/YunLv-L/KernelBase/blob/main/NOTICE) file that requires attribution to the original author.  
本项目包含一个 [NOTICE](https://github.com/YunLv-L/KernelBase/blob/main/NOTICE) 文件，要求对原作者进行署名。

By contributing to KernelBase, you agree that your contributions will be distributed under the attribution terms of the [NOTICE](https://github.com/YunLv-L/KernelBase/blob/main/NOTICE) file and the Apache License 2.0.  
通过向 KernelBase 贡献代码，你同意你的贡献将按照 [NOTICE](https://github.com/YunLv-L/KernelBase/blob/main/NOTICE) 文件和 Apache License 2.0 的署名条款进行分发。

Any fork, redistribution, or derivative work must retain the `Copyright` line from the NOTICE file.  
任何 Fork、再分发或衍生作品都必须保留 NOTICE 文件中的 `Copyright` 行。

---

## 📚 Wiki Contributions / Wiki 贡献

The Wiki is open for improvements! You can help by:  
Wiki 也欢迎改进！你可以：

- Fixing typos or unclear explanations
- Adding examples for existing functions
- Translating pages into other languages

- 修正错别字或不清晰的解释
- 为现有函数添加示例
- 将页面翻译成其他语言

---

## 🛡️ Safety Guidelines / 安全准则

When proposing new functions, please categorize them by risk level:  
在提议新函数时，请按风险等级分类：

| Risk Level | Criteria |
|------------|----------|
| ✅ Safe | Read‑only, no side effects |
| ⚠️ Moderate | Returns sensitive pointers or requires IRQL caution |
| 🔴 High | Modifies kernel state; requires debugger attached |

---

## 📄 License / 许可证

By contributing, you agree that your contributions will be licensed under the **Apache License 2.0** that covers this project.  
通过贡献代码，你同意你的贡献将按照本项目的 **Apache License 2.0** 进行许可。

See the [LICENSE](https://github.com/YunLv-L/KernelBase/blob/main/LICENSE) file for full details.  
完整条款见 [LICENSE](https://github.com/YunLv-L/KernelBase/blob/main/LICENSE) 文件。