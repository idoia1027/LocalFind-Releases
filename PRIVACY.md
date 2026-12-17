# LocalFind · Privacy / 拾寻隐私说明

[English overview](README.md) · [简体中文介绍](README.zh-CN.md)

## English

**Indexing and search run on your Mac.** LocalFind uses a bundled model and a private helper process. The helper communicates through local pipes and opens no HTTP port. LocalFind does not send files or queries to a remote model. It can also ask macOS Spotlight for matches within your search locations.

**You choose the scope.** By default, LocalFind searches folders you add. Turning on **Find Personal Files Automatically** expands the scope to eligible files in your home folder and downloaded cloud storage. macOS manages access permissions. Cloud providers, backups and apps that open a result may handle data under their own settings.

**The index contains readable information.** It can include filenames, paths, extracted text, text recognized in images, and numerical representations of content called embeddings. Treat the local index as sensitive. Favorite paths, folder settings, and times when you opened files through LocalFind are stored separately.

**You can pause or clear indexing.** Closing the window leaves the app running in the menu bar. Pausing keeps existing results searchable. In **Manage Index**, you can clear one folder’s index, all semantic vectors or the entire active index. Clearing pauses automatic indexing and preserves original files, favorites, search locations and preferences. Spotlight may still supply results.

**Upgrades and storage.** The standalone edition stores its index in `~/Library/Application Support/LocalFind-Standalone/`. Beta 3 reuses the Beta 2 database and adds a local full-text index during indexing. An earlier database kept for rollback when upgrading from Beta 1 may still contain readable text. Clearing the active index leaves that older database in place. Semantic sampling limits vectors only. Extracted text remains available for keyword searches.

## 简体中文

**建索引和搜索都在你的 Mac 上完成。** 拾寻内置模型，通过本地管道与独立的推理进程通信，无需开放 HTTP 端口。拾寻不会把文件或查询发送给远程模型。应用还可调用 macOS 的 Spotlight，在搜索范围内查找匹配项。

**你决定搜索范围。** 默认搜索你添加的文件夹。开启「自动发现个人文件」后，范围会扩展到个人目录中符合条件的文件和云盘中已下载的文件。访问权限由 macOS 管理。云盘同步、备份及打开搜索结果的其他应用各自遵循其设置。

**索引包含可读信息。** 本地索引可能保存文件名、路径、提取的正文、图片中识别出的文字，以及表示内容含义的语义向量。请像保护原文件一样保护索引。收藏路径、文件夹设置和通过拾寻打开文件的时间另行保存。

**可以暂停或清理索引。** 关闭窗口后，拾寻仍在菜单栏运行。暂停后仍能搜索已收录的内容。在「索引管理」中，可以清理单个目录的索引、仅清除语义向量，或清除当前版本的全部索引。清除会暂停自动索引，保留原文件、收藏、搜索范围及偏好设置。Spotlight 仍可能返回结果。

**升级与存储。** 独立版的索引位于 `~/Library/Application Support/LocalFind-Standalone/`。测试版 3 沿用测试版 2 的数据库，并在更新时补建本地全文索引。从测试版 1 升级时保留的旧库可能含有可读正文，清除当前索引不会删除那份旧库。语义抽样只限制向量数量，已提取的正文仍可用于关键词搜索。
