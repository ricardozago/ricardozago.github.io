+++
title = "Projects"
slug = ""
+++

## Drawer Editor

Editor de organizador e divisória de gaveta 3D paramétrico, 100% no navegador (Manifold3D WASM + Three.js), com exportação para STL e 3MF.

[![Drawer Editor](/images/drawer-editor.png)](https://ricardozago.github.io/drawer-editor/)

[Acessar Drawer Editor](https://ricardozago.github.io/drawer-editor/) · [Código no GitHub](https://github.com/ricardozago/drawer-editor)

---

## Agentic Document Translator

Agente de tradução de livros e documentos construído com **LangGraph**, utilizando a metodologia de *Agentic Translation* com suporte nativo a múltiplos provedores de LLM (**Ollama** local, **OpenAI** e **Anthropic**).

- **Fluxo cíclico em grafo:** divide documentos (`.md`, `.txt`, `.pdf` e `.docx`) em blocos lógicos, extrai um glossário dinâmico e executa o ciclo **Tradução → Revisão (Reflexão) → Refinamento** mantendo consistência terminológica e contexto entre blocos.
- **Resiliência e cache:** calcula hash SHA-256 do documento e salva o progresso em cache JSON em disco, permitindo retomar traduções interrompidas tanto via CLI quanto pela interface Web.

[Código no GitHub](https://github.com/ricardozago/Agentic-Document-Translator)

---

## Podcast Transcriber Indexer

Pipeline completo em Python, 100% local e offline, para baixar episódios de podcasts, transcrever áudios com aceleração por GPU e realizar busca semântica com timestamps exatos.

- **Downloader (`podcast_downloader.py`):** busca podcasts via iTunes Search API ou feeds RSS e baixa os episódios `.mp3` organizados em pastas.
- **Transcrição incremental (`podcast_transcriber.py`):** transcreve com `faster-whisper` (suporte a CUDA na GPU ou fallback para CPU em `int8`), gerando `.txt` e legendas `.srt` e pulando arquivos já processados.
- **Busca semântica local (`podcast_rag.py`):** indexa legendas `.srt` em janelas semânticas usando `sentence-transformers` (`paraphrase-multilingual-MiniLM-L12-v2`) com cache vetorial incremental, retornando os trechos mais relevantes com os tempos exatos no áudio.

[Código no GitHub](https://github.com/ricardozago/podcast-transcriber-indexer)
