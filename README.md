# Hi, I'm Samarth 👋

AI and systems engineer. I build LLM agents and computer vision systems in Python, and write the fast bits in C and Rust. I like measuring things: most of my projects ship with an evaluation, not just a demo.

CS undergrad at RV University, Bengaluru.

[Email](mailto:samarthpyati@gmail.com) · [LinkedIn](https://www.linkedin.com/in/samarth-pyati) · [Codeforces](https://codeforces.com/profile/samarthpyati) · [LeetCode](https://leetcode.com/u/samarthpyati/) · [Resume](./SamarthPyatiResume.pdf)

### Experience

- **AI and full-stack engineering at [Signoff.Today](https://signoff.today)**, a hotel analytics platform:
  - **Morning Brief**: a daily dashboard for hoteliers, live in production. Flags anomalies first, lets users build and edit boards in plain English, and presents to a meeting-room TV. The daily refresh makes no LLM calls, so every number comes from a stored query. Built across FastAPI and React.
  - **Akira**: an internal multi-agent coding tool, built solo. Takes a task from plan to a single reviewed PR: a second model reviews the plan and the code, and lint, type checks and generated contract tests must pass before it publishes.
- **Agentic RAG at KPMG**: multimodal document search over large enterprise corpora. Made indexing ~20× faster and answers ~25% more relevant.
- **SaaS backend at Qalaa**: sole developer of a multi-tenant platform (~49K LOC, 308 REST endpoints) whose billing ledger reconciles to zero errors.
- **Sports CV at Visist AI**: court detection, player/shuttle tracking (YOLOv8) and pose estimation for badminton footage, up to ~98% detection accuracy.
- **ML pipelines at Jio**: ~10× inference speedup on large sequential datasets through profiling and parallelism.

### AI & ML projects

| Project | What it does | Built with |
| --- | --- | --- |
| [Open Source Scout](https://github.com/SamarthPyati/Open-Source-Scout) · [live](https://open-source-scout-jj43.onrender.com/) | Multi-agent assistant for first-time contributors: ranks good first issues, finds the relevant code, drafts the fix plan and PR | LangGraph, FastAPI, React, Postgres |
| [Unspoken](https://github.com/SamarthPyati/Unspoken) | LLM agents that pass their KV cache to each other instead of text. Cut output tokens and latency by 75% on GSM8K, at a cost of 7.3 accuracy points | PyTorch, Transformers, Qwen2.5 |
| [CV-Dial](https://github.com/SamarthPyati/CV-Dial) | Reads analog gauges from a phone photo. On a synthetic test set, perspective correction cuts error at steep angles from ~4% to ~1% of full scale | YOLO pose, OpenCV, ResNet-18 |
| [Likho](https://github.com/SamarthPyati/Likho) | Hinglish writing assistant: converts only the Hindi words to Devanagari, then rewrites and translates. 35/50 code-mixed sentences exactly right, vs 11/50 when transliterating every word | Param-1, IndicXlit, IndicTrans2, FastAPI |
| [MovieBox](https://github.com/SamarthPyati/moviebox) | Mood-first film and series recommender that learns from your ratings, using local embeddings | FastAPI, pgvector, Next.js |
| [DocClassifier](https://github.com/SamarthPyati/doc-classifier) | RAG chat over mixed document corpora (PDF, Office, EPUB…) with pluggable LLMs and embeddings | LangChain, ChromaDB, Streamlit |
| [MoleculeGNN](https://github.com/SamarthPyati/MoleculeGNN) | Predicts toxicity and solubility from molecular graph structure | PyTorch Geometric, RDKit |
| [leaf-music-classifier](https://github.com/SamarthPyati/leaf-music-classifier) | Genre classification from raw audio with a learnable frontend (LEAF) and a 2D CNN | PyTorch, torchaudio |

### Systems projects

| Project | What it does | Built with |
| --- | --- | --- |
| [DocSense](https://github.com/SamarthPyati/DocSense) | Local BM25 search engine with incremental re-indexing: 2–5 ms queries over 50k docs, single binary | Rust |
| [seam-carving](https://github.com/SamarthPyati/seam-carving) | Content-aware image resizing with a vectorized DP seam solver | C, OpenMP |
| [sp_arena](https://github.com/SamarthPyati/sp_arena) | Thread-safe arena allocator with scoped temp arenas, verified leak-free with Valgrind | C |
| [spda](https://github.com/SamarthPyati/spda) | Single-header generic dynamic array: plain `T *` access, bounds and overflow checks, pluggable allocator. [v2.0](https://github.com/SamarthPyati/spda/releases/tag/v2.0.0) released | C |
| [RPCraft](https://github.com/SamarthPyati/RPCraft) | RPC framework on raw TCP, plus live eavesdropping, replay and MITM attacks and the AES-CTR + HMAC version that stops them | Python, sockets |

Open source: a [macOS port of engine-sim](https://github.com/ange-yaghi/engine-sim/pull/473), a C++ combustion engine simulator (PR open).

Also: a [Lox interpreter](https://github.com/SamarthPyati/loxi), a [text editor](https://github.com/SamarthPyati/Grive) and [cellular automata](https://github.com/SamarthPyati/cellular-automata) in C, [arbitrary-precision integers](https://github.com/SamarthPyati/bigint) in C++, and my [competitive programming toolkit](https://github.com/SamarthPyati/cp-toolkit).

### Tools

- **Languages:** Python · C · C++ · Rust · SQL · TypeScript
- **AI/ML:** PyTorch · Transformers · LangGraph · LangChain · LoRA/PEFT · OpenCV · YOLO
- **Systems & backend:** Linux · OpenMP · CUDA · FastAPI · PostgreSQL · Redis · Docker
