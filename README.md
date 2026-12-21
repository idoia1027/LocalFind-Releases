![LocalFind — Find the file. Skip the name.](assets/cover-en.jpg)

# LocalFind for Mac

[简体中文](README.zh-CN.md) · [Download the latest version](https://github.com/idoia1027/LocalFind-Releases/releases/download/v1.8.0-beta.4/LocalFind-1.8.0-beta.4-arm64-notarized.zip) · [Privacy](PRIVACY.md)

**Forgot the filename? Start with what you remember.** “Orange sunset by the sea.” “The report I wrote about summer visitors.” LocalFind finds files in the folders you add by name, text, or what a picture shows. It doesn’t send your files or searches to a remote model.

> **1.8.0 Beta 4 · Build 34** · Apple silicon and macOS 14 or later. The download is notarized by Apple.

## Your first search

1. Unzip the download and drag **LocalFind Standalone** into Applications.
2. Open it and choose **Add Folder** (⌘O). Choose one or more folders you want to search. There’s no model to download or server to set up.
3. Search for what you remember. If indexing is still in progress, results are marked **Partial results**.

**Where does LocalFind search?** By default, only in the folders you’ve added and their subfolders. For example, adding Documents doesn’t include Downloads. To search Downloads too, add it separately.

## Search with the clue you have

- **Part of a name.** Type a few letters or paste an exact path. Searching for “Travel Plans” can take you straight to a folder with that name.
- **Words from a file.** Search for a term from a spreadsheet, a line from a PDF, or words on a screenshot. Add `.csv` to narrow to CSVs, or filter by date or folder.
- **An idea or an image.** Try “a report on summer visitor trends” or “orange sunset over the sea.” Preview a match before opening the original.

![Searching for a folder named Travel Plans](assets/folders-en.png)

![Searching for an orange sunset by describing the image](assets/semantic-en.png)

The screenshots use a demo library. Large, locked, or cloud-only files may be searchable by filename alone.

## How it works

- **Filename search** checks the local index and Spotlight in parallel. High-confidence name matches appear first and keep their place as semantic results arrive.
- **Full-text search** uses SQLite FTS5 for extracted text and Apple Vision for English and Chinese OCR in images and scanned PDFs. Matches show a snippet. Filename and keyword search still work if the model is unavailable.
- **Semantic search** uses a bundled EmbeddingGemma 2 440M worker to produce 768-dimensional embeddings over local process pipes. It compares vectors and ranks each file by its best-matching passage, so a description can find related documents or images without the exact words.
- **Incremental indexing** skips unchanged files, reuses duplicate vectors, and stores vectors in half precision. Updating one folder doesn’t rebuild the whole index. Large spreadsheets are sampled for semantic search by default. If a description misses, try the original wording or enable full semantic indexing for that folder.

## Index controls and upgrades

Use **Manage Index → Manage by Folder** to check storage or clear a folder’s index without deleting originals or favorites. Clearing pauses automatic indexing. Closing the window leaves LocalFind in the menu bar, where you can pause or quit.

To upgrade, quit LocalFind before replacing it in Applications. Migrating an older index may require extra disk space.

[Release notes and checksums](https://github.com/idoia1027/LocalFind-Releases/releases/tag/v1.8.0-beta.4)
