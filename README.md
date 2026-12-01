# Hi, I'm Ahmed

AI Engineering at **Bahçeşehir University**, Istanbul. I build deep learning models for problems where one signal is not enough (video + landmarks, comments + episode summaries), and I test what happens when an input is missing or noisy.

**Looking for:** an MSc / research position (2027) in multimodal learning, computer vision or speech.

---

## Research projects

### [Lip Reading on GRID](https://github.com/AhmedDatori/lipreading-grid)

[![Lip Reading on GRID](https://raw.githubusercontent.com/AhmedDatori/lipreading-grid/main/assets/poster.png)](https://github.com/AhmedDatori/lipreading-grid)

Reads whole sentences from silent video. I compare three models that share a BiGRU + CTC decoder and differ only in what they see: a **3D CNN** on mouth images, a **spatio-temporal graph network (ST-GCN)** on 40 lip landmarks, and a **fusion** of both.

- **3.5% word error rate** on 787 held-out test videos, with no language model.
- Robustness study with noise, occlusion and a missing input: the fusion model survives image damage better, but learned to depend on the landmarks.
- Per-word analysis: most errors are letters that look the same on the lips (`a`/`n`, `c`/`d`, `p`/`b`).

`PyTorch` `MediaPipe` `ST-GCN` `3D CNN` `CTC`

### [Progress-aware Spoiler Filter](https://github.com/AhmedDatori/progress-aware-spoiler-filter)

Hides a TV-show comment only from viewers who have not reached that episode yet. A two-stage retriever (fine-tuned ModernBERT bi-encoder + BM25, then a fine-tuned cross-encoder reranker) finds the episode a comment is about, and a plot classifier decides if it is about the story.

- **MRR 0.636 on shows never seen in training**, above the 0.611 reported in the original EMNLP 2023 paper.
- Hides **74% of spoilers vs 45%** for a classic yes/no spoiler detector, at the same rate of wrongly hidden comments.

`PyTorch` `Hugging Face` `sentence-transformers` `BM25` · team project with Hamza Khamach

---

## What I'm building

**Rafd AI**: an AI customer-support platform for e-commerce stores. LLM agents answer customers on WhatsApp and Chatwoot, look up live order and product data from the store, and send follow-up messages. Built with FastAPI, PostgreSQL, Docker and the Gemini API.

I have also built backend and full-stack systems in C# / .NET and TypeScript / React.

## Interests

Multimodal learning · visual speech recognition · graph neural networks · models that stay robust when an input is noisy or missing · retrieval

## Tools

| | |
| :--- | :--- |
| **Machine learning** | PyTorch, Hugging Face Transformers, sentence-transformers, MediaPipe, OpenCV, scikit-learn |
| **Languages** | Python, C#, TypeScript, SQL |
| **Engineering** | FastAPI, .NET, React, PostgreSQL, Docker, Linux |

## Contact

[LinkedIn](https://www.linkedin.com/in/ahmed-moussa-40b730290/)
