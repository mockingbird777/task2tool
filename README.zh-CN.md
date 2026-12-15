# Task2Tool · 按任务筛选技能和 MCP 工具

[English](README.md) · [在线演示](https://mockingbird777.github.io/task2tool/) · [全部工具](https://mockingbird777.github.io/)

当本地技能、提示词和 MCP 配置越来越多时，先按任务筛选候选项，再决定需要把哪些工具交给智能体。

## 先运行样例

准备 Node.js 20 或更新版本、npm 和 Git。首次运行需要联网获取代码并构建，演示数据随工具提供。

```bash
npx --yes github:mockingbird777/task2tool#v0.3.0 demo
```

默认任务是审查代码变更。示例扫描 8 项资源，返回 2 个匹配。将命令末尾改成 `demo "write a blameless incident summary"`，第一项就会变成 Incident Brief。

## 在自己的项目里使用

```bash
npx --yes github:mockingbird777/task2tool#v0.3.0 compose "review an API change and update release notes" --root ./agents --limit 5
```

把 `./agents` 换成自己的资源目录。`compose` 会列出每个候选项新增覆盖的词，以及尚未覆盖的词。如果只需要找单项资源，可以换用 `find`。

参考[支持的资源类型](README.md#what-gets-discovered)和[排序方法](README.md#retrieval-model)。匹配基于词项，未命中时可尝试添加项目中实际使用的关键词。

## 反馈与参与

遇到问题时，请附上操作系统、Node.js 版本、命令和脱敏后的最小示例。可以[提交反馈](https://github.com/mockingbird777/task2tool/issues/new/choose)或查看[项目计划](https://github.com/mockingbird777/task2tool/issues/1)。安全问题请参阅[安全报告流程](SECURITY.md)。
