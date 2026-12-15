[![拾寻 · 找文件，不必记文件名。](assets/cover-zh.jpg)](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.1)

# 拾寻 LocalFind

[English](README.md) · [下载 Apple 芯片 Mac 测试版](https://github.com/idoia1027/LocalFind-Releases/releases/download/v1.8.0-beta.1/LocalFind-1.8.0-beta.1-arm64.zip) · [版本说明与校验文件](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.1) · [隐私说明](PRIVACY.md)

**描述一张图，输入表格里的一句话，或是项目名里的几个字。** 拾寻会在你的 Mac 上查找文件名、文件夹和正文，也能按含义匹配文档和图片。应用内置 Google 的 EmbeddingGemma 2 440M 模型和基于 Ollama、MLX 的本地推理引擎，无需另装 Ollama、单独下载模型或配置服务。

> **1.8.0 测试版 1** 适用于搭载 Apple 芯片、运行 macOS 14 或更高版本且支持 Metal 的 Mac。此版本使用临时签名，尚未通过 Apple 公证，macOS 可能阻止打开。

## 开始使用

1. 在 **Releases** 下载 `LocalFind-1.8.0-beta.1-arm64.zip`。GitHub 自动生成的 **Source code** 压缩包只含公开介绍资料和图片。
2. 解压后，将「拾寻独立版」拖到「应用程序」并打开。界面会根据 Mac 的语言偏好显示简体中文或英文。
3. 点「添加文件夹」（⌘O），选择要搜索的目录。文件名会先出现在搜索结果中，拾寻会在后台继续为文档和图片建立索引。

## 先找到项目，再打开文件

试着搜「**旅行计划**」。拾寻会直接列出名称匹配的文件夹，方便你进入项目。完整名称匹配优先于局部匹配，其他条件相同时，最近创建或修改的文件更靠前。

![在演示资料中搜索旅行计划](assets/folders-zh.png)

## 记得画面，也能找图

试着搜「**海面上橙红色的落日**」。即使文件名里没有这些字，拾寻也能按画面内容查找。如果你记得截图或扫描版 PDF 里的一行字，也可以直接搜那行字。拾寻可在本机识别中英文。

![在独立演示资料中按画面描述搜图](assets/semantic-zh.png)

两张截图均使用独立演示资料。实际结果取决于你的文件和索引进度。

## 从一点线索找到原件

- **按正文搜索。** 拾寻可读取 Excel 单元格、PDF 页面，以及 Word、PowerPoint、HTML 和 Markdown 正文。按格式、修改时间或目录筛选，预览后到 Finder 定位原件。
- **边索引，边搜索。** 更新时跳过没有变化的文件，内存紧张时暂缓处理。关闭窗口后，拾寻会留在菜单栏，你可以查看进度、暂停索引或退出应用。
- **自己决定搜哪里。** 默认从你添加的文件夹开始搜索。用图钉让常用目录的匹配靠前。索引可以单独清理，原文件和收藏都会保留。

过大、加密、格式不支持或仅存于云端的文件可能只能按名称查找。语义匹配结果仅供参考。模型不可用时，仍可按文件名和关键词搜索。
