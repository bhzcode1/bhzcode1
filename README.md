<img src="assets/banner-v3.svg" width="100%" alt="Bhavesh Seervi developer profile banner"/>

# Hi, I'm Bhavesh

I'm a Computer Science and Business Systems student at NMIT. I build AI applications end to end: retrieval and agents, small fine-tuned models, and the APIs and interfaces around them. I'm working towards a role as a Forward Deployed Engineer.

I measure what I build and publish the weak results along with the good ones.

[LinkedIn](https://www.linkedin.com/in/bhavesh-seervi-385618375/) · [LeetCode](https://leetcode.com/u/bhzcode1/) · [Email](mailto:bhaveshbarfa65@gmail.com)

## Featured projects

### [ResearchPilot](https://github.com/bhzcode1/researchpilot) · [live demo](https://web-production-c9ea902c.up.railway.app/)

A multi-agent research assistant that answers questions from your own sources. Every finding must quote its source, and the code checks that quote before showing it.

- **Results:** 0.97 groundedness and 0.93 answer correctness (LLM judge), 0.83 retrieval hit@5
- **Still working on:** supervisor routing, at 0.67 against a target of 0.80
- **Built with:** LangGraph, FastAPI, PostgreSQL with pgvector, Next.js

### [Resolvly](https://github.com/bhzcode1/resolvly)

A 0.5B-parameter model, fine-tuned with LoRA, that turns consumer finance complaints into validated JSON.

- **Results:** 100% schema-valid output, and issue accuracy up from 36.7% to 53.0% after I found and fixed a sampling bias in the training data
- **Limits:** it assists a human reviewer and doesn't replace one. The [model card](https://github.com/bhzcode1/resolvly/blob/main/MODEL_CARD.md) lists its known weaknesses
- **Built with:** Qwen2.5, LoRA, FastAPI, Docker

### [AuraNav](https://github.com/bhzcode1/auranav)

An offline sign reader for blind and low-vision users. It reads English and Hindi signs aloud, runs on a Raspberry Pi 5 and never saves camera frames.

- **Built with:** RapidOCR, ONNX Runtime, Piper

### [SpendGuard AI](https://github.com/bhzcode1/SpendGuard-AI)

Turns receipts and invoices into a searchable record of purchases, warranties and return deadlines, with Indian GST number validation.

- **Built with:** FastAPI, PostgreSQL, Tesseract OCR, Flutter, Docker

## More work

| Project | What it does |
|---|---|
| [Shortsmith](https://github.com/bhzcode1/shortsmith) | Finds highlights in live streams and cuts them into captioned YouTube Shorts |
| [Shelfcast](https://github.com/bhzcode1/shelfcast) | Forecasts daily sales for 1,115 stores with XGBoost (13.0% MAPE in time-series cross-validation) |
| [FireSight](https://github.com/bhzcode1/firesight) | Forest fire early warning prototype using NASA satellite data, built for a hackathon |
| [LeetCode solutions](https://github.com/bhzcode1/leetcode-solutions) | Data structures and algorithms practice, mostly in C++ |

## Tools I use

- **Languages:** Python, TypeScript, C++, SQL
- **AI and data:** LangChain, LangGraph, PyTorch, scikit-learn, XGBoost, pandas
- **Backend and web:** FastAPI, PostgreSQL, Redis, Next.js
- **Delivery:** Docker, GitHub Actions
