[![LocalFind — Find the file. Skip the name.](assets/cover-en.jpg)](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.4)

# LocalFind for Mac

[简体中文](README.zh-CN.md) · [Download for Apple silicon](https://github.com/idoia1027/LocalFind-Releases/releases/download/v1.8.0-beta.4/LocalFind-1.8.0-beta.4-arm64-notarized.zip) · [Release notes and checksums](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.4) · [Privacy](PRIVACY.md)

**Describe a photo, quote a line from a spreadsheet, or type part of a project name.** LocalFind searches your Mac by filename, folder, text and meaning. It bundles Google's EmbeddingGemma 2 440M with a local engine built on Ollama and MLX. No separate Ollama installation, model download or server setup.

> **1.8.0 Beta 4 · Build 34** requires an Apple silicon Mac with macOS 14 or later and Metal. The download above is signed with Developer ID and notarized by Apple.

**New in Beta 4:** LocalFind guides you to add a folder before your first search. It also distinguishes partial results while the index builds from a finished search with no matches. [Previous Beta 3 release](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.3).

## Search by name or by meaning

**Know the filename?** Paste a name like `summer-visitors-2026.pdf` or an absolute path. LocalFind can show strong name matches immediately, without waiting for the model. If a filename turns up empty, you can expand the search to file contents.

**Remember the topic?** Try **a report on summer visitor trends**. LocalFind searches names, indexed text and Spotlight alongside Gemma. It uses titles, matching passages and file types to order results. Add `.csv` as a separate word to limit results to CSV files.

Beta 3 keeps strong name matches in place as more results arrive. It also gives less space to duplicates. Descriptions can still bring up loosely related files, especially when the item you want is missing.

## Get started

1. Download `LocalFind-1.8.0-beta.4-arm64-notarized.zip` from **Releases**. GitHub’s **Source code** archives contain the public documentation and images.
2. Unzip the archive, move **LocalFind Standalone** to Applications and open it. The interface follows your Mac’s language preference for English or Simplified Chinese.
3. Choose **Add Folder** (⌘O) and pick a folder to search. Filenames become searchable first. LocalFind indexes documents and images in the background.

**From Beta 2** — quit the app before replacing it. Your search folders and existing index carry over. The next indexing pass builds an additional full-text index and may use more disk space.

**Upgrading from Beta 1?** Quit the previous app and allow free space roughly equal to your existing index. On first launch, LocalFind converts and checks the standalone index. It keeps the old database for rollback, so the two indexes initially use more space together. The 1.7.x index remains separate.

## Find the project first

Try **Travel Plans**. LocalFind can return the matching folder itself, so you can jump straight into the project. Exact names outrank partial matches. When matches are otherwise tied, newer creation and modification dates help decide the order.

![LocalFind searching the demo library for Travel Plans](assets/folders-en.png)

## Search by what you remember

Try **Orange sunset over the sea**. A picture can match even if its filename says nothing about the scene. If you remember words on a screenshot or scanned PDF page, LocalFind also recognizes English and Chinese text on your Mac.

![Local image search in a separate demo library](assets/semantic-en.png)

Both screenshots use a dedicated demo library. Your results depend on your files and indexing progress.

## From a clue to the original

- **Search inside files.** LocalFind reads Excel cells, PDF pages and text in Word, PowerPoint, HTML and Markdown files. Filter by format, date or folder, preview a result, then show the original in Finder.
- **Keep working while the index updates.** LocalFind skips unchanged files and pauses new work under memory pressure. Closing the window leaves the app in the menu bar, where you can check progress, pause indexing or quit.
- **Prioritize frequent folders.** Pin a folder to move its matches up while keeping other locations in the search.

## Manage storage by folder

Open **Manage Index → Manage by Folder** to see the estimated size of text and vectors for each folder. Clear one folder’s index while keeping the originals and favorites. Clearing pauses automatic indexing. When you resume, LocalFind indexes files in your search locations again.

For new or changed files, semantic search uses the first chunk of JSON, CSV, TSV, log and YAML files by default. For Excel workbooks over 64 chunks, it samples 24, including the beginning and end. Sampling may miss details. Keyword search still covers all extracted text. Turn on full semantic indexing for a folder to search deeper records by meaning.

Large, locked, unsupported or cloud-only files may be searchable by name alone. Semantic matches are approximate. If the model is unavailable, filename and keyword search still work.
