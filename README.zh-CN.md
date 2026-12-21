[![拾寻 · 找文件，不必记文件名。](assets/cover-zh.jpg)](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.4)

# 拾寻 LocalFind

[English](README.md) · [下载 Apple 芯片 Mac 版](https://github.com/idoia1027/LocalFind-Releases/releases/download/v1.8.0-beta.4/LocalFind-1.8.0-beta.4-arm64-notarized.zip) · [版本说明与校验文件](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.4) · [隐私说明](PRIVACY.md)

**忘了文件名？记得一点就行。** 「海边那张橙红色落日」「去年夏天写的客流报告」。拾寻能在 Mac 上按文件名、正文或画面找文件。文件和搜索内容不发给远程模型。

> **1.8.0 Beta 4 · Build 34** · Apple 芯片 Mac，macOS 14 或更新版本。下载包已通过 Apple 公证。

## 第一次怎么搜

1. [下载公证版 ZIP](https://github.com/idoia1027/LocalFind-Releases/releases/download/v1.8.0-beta.4/LocalFind-1.8.0-beta.4-arm64-notarized.zip)，解压后把「拾寻独立版」拖到「应用程序」。
2. 打开拾寻，点「添加文件夹」（⌘O），选一个想搜的目录。不用另装模型或服务。
3. 输入线索。文件名通常先能搜到，正文和图片在后台继续建立索引。**Beta 4 会标出「部分结果」**，告诉你索引还没建完。升级前先退出旧版，再替换应用。[上一版 Beta 3](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.3)仍可下载。

## 记得什么，就搜什么

- **记得名字。** 打几个字，或粘贴完整文件路径。搜「旅行计划」也能直接找到同名文件夹。
- **记得原文。** 可以搜 Excel 里的词、PDF 里的一句，或截图上的几个字。加上 `.csv` 只看 CSV，也可按日期和目录筛选。
- **只记得大意或画面。** 试试「分析夏季客流变化的报告」或「海面上橙红色的落日」。找到后可以先预览，再打开原文件。

![搜索名为旅行计划的文件夹](assets/folders-zh.png)

![按画面描述搜索橙红色的落日](assets/semantic-zh.png)

截图使用演示资料。大文件、加密文件或尚未下载到 Mac 的云盘文件，可能只能按文件名找。

## 技术实现

- **文件名检索**：并行查询本地索引和 Spotlight。高置信的名称匹配先显示，随后返回的语义结果不会把它们挤下去。
- **全文检索**：用 SQLite FTS5 搜索提取出的正文，用 Apple Vision 识别图片和扫描 PDF 中的中英文。命中后显示对应片段；模型不可用时也能搜文件名和关键词。
- **语义检索**：内置 EmbeddingGemma 2 440M，通过本机进程管道生成 768 维向量。查询时比较向量相似度，每个文件取最匹配的片段，因此可以用描述找相关文档和图片。
- **增量索引**：跳过未改动的文件，复用重复向量，并以半精度存储。更新一个文件夹不用重建整库。长表格默认只为部分内容生成向量；如果按描述没找到，试试原词，或为该文件夹开启完整语义索引。

## 管理索引与升级

「索引管理 → 按文件夹管理」可以查看或清理各目录的索引，不会删除原文件或收藏。清理后会暂停自动索引。关闭窗口后，拾寻仍在菜单栏运行，可以在那里暂停或退出。

从 Beta 2 升级后，下一次索引更新会补建全文索引，可能增加磁盘占用。从 Beta 1 升级，建议预留约一份当前索引大小的空间；转换后旧库会保留供回退。1.7.x 的索引和独立版分开。
