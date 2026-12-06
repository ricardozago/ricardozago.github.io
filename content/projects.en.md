+++
title = "Projects"
slug = ""
+++

## Drawer Editor

A 3D parametric drawer organizer and divider editor running 100% in the browser (Manifold3D WASM + Three.js), with STL and 3MF export.

[![Drawer Editor](/images/drawer-editor.png)](https://ricardozago.github.io/drawer-editor/)

[Open Drawer Editor](https://ricardozago.github.io/drawer-editor/) · [Source on GitHub](https://github.com/ricardozago/drawer-editor)

---

## Agentic Document Translator

An agentic document and book translation tool built with **LangGraph**, supporting multiple LLM providers (**Ollama** local models, **OpenAI**, and **Anthropic**).

- **Cyclic graph workflow:** splits documents (`.md`, `.txt`, `.pdf`, and `.docx`) into logical chunks, extracts a dynamic glossary, and runs a **Translation → Review (Reflection) → Refinement** loop to preserve terminology and context across blocks.
- **Resilience & caching:** computes a SHA-256 hash of the document and stores progress in a local JSON cache, allowing interrupted translations to resume via CLI or Web UI.

[Source on GitHub](https://github.com/ricardozago/Agentic-Document-Translator)

---

## Podcast Transcriber Indexer

A 100% local and offline Python pipeline to download podcast episodes, transcribe audio with GPU acceleration, and run semantic search with exact timestamps.

- **Downloader (`podcast_downloader.py`):** searches podcasts via the iTunes Search API or RSS feeds and downloads `.mp3` episodes organized into folders.
- **Incremental Transcription (`podcast_transcriber.py`):** transcribes audio using `faster-whisper` (CUDA GPU acceleration or `int8` CPU fallback), generating `.txt` and `.srt` files while skipping already processed episodes.
- **Local Semantic Search (`podcast_rag.py`):** indexes `.srt` subtitles into semantic windows using `sentence-transformers` (`paraphrase-multilingual-MiniLM-L12-v2`) with incremental vector caching, returning the top matching segments with exact audio timestamps.

[Source on GitHub](https://github.com/ricardozago/podcast-transcriber-indexer)
