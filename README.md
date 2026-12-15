[![LocalFind — Find the file. Skip the name.](assets/cover-en.jpg)](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.1)

# LocalFind for Mac

[简体中文](README.zh-CN.md) · [Download the beta for Apple silicon](https://github.com/idoia1027/LocalFind-Releases/releases/download/v1.8.0-beta.1/LocalFind-1.8.0-beta.1-arm64.zip) · [Release notes and checksums](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.1) · [Privacy](PRIVACY.md)

**Describe a photo, quote a line from a spreadsheet, or type part of a project name.** LocalFind searches your Mac by filename, folder, text and meaning. It bundles Google's EmbeddingGemma 2 440M with a local engine built on Ollama and MLX. No separate Ollama installation, model download or server setup.

> **1.8.0 beta 1** requires an Apple silicon Mac with macOS 14 or later and Metal. This build has an ad hoc signature and has not been notarized by Apple. macOS may block it from opening.

## Get started

1. Download `LocalFind-1.8.0-beta.1-arm64.zip` from **Releases**. GitHub’s **Source code** archives contain the public documentation and images.
2. Unzip the archive, move **LocalFind Standalone** to Applications and open it. The interface follows your Mac’s language preference for English or Simplified Chinese.
3. Choose **Add Folder** (⌘O) and pick a folder to search. Filenames become searchable first. LocalFind indexes documents and images in the background.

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
- **Stay in control.** Start with the folders you choose. Pin frequently used folders to prioritize their matches. Manage the local index separately from your files and favorites.

Large, locked, unsupported or cloud-only files may be searchable by name alone. Semantic matches are approximate. If the model is unavailable, filename and keyword search still work.
