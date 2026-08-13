# Hi, I'm Nilesh 👋

### I build things people rely on. Not things that just demo well.

Software engineer based in Ahmedabad, India

[🌐 Portfolio](https://nileshkatariya.digital/) · [💼 LinkedIn](https://in.linkedin.com/in/nilesh-katariya-07b91b106)

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=061a23)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![Anthropic](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

</div>

<br>

I care more about whether something works at scale than whether it's new. Every one of these could've been built with a trendier stack or a heavier architecture: a bigger model, a fancier queue, a framework that solves problems I don't have yet. I didn't reach for those, because the job isn't to look impressive on day one. It's to still be running, still be cheap to operate, and still make sense to the next engineer a year from now.

That's the filter everything below passed through: does this solve the actual problem, at the actual scale it'll actually see, with nothing added because it was interesting to build and nothing skipped because it was inconvenient to build correctly.

None of what follows is a notebook or a proof of concept. Each is a whole application: schema, permissions, API surface, shipped UI. The interesting problems only show up once something has to survive a real user.

---

## 🎭 Nova
**[realtime-video-chatbot](https://github.com/nileshsilversky/realtime-video-chatbot)** · *React Native 0.86 · NestJS · WebRTC · OpenAI Realtime · HeyGen LiveAvatar*

A voice-and-text assistant that answers through a live, lip-synced talking face instead of a message list.

The orchestration is the point. The backend holds two upstream sessions per device, one for reasoning and one for the face, and bridges them by forwarding generated audio straight into the avatar renderer with no re-encoding, since both sides already speak PCM16 at 24kHz. The renderer does no thinking of its own; that separation keeps each provider swappable.

The phone never sees either API key. It holds one WebSocket to my backend, plus a direct WebRTC connection to the media servers using a scoped short-lived token. That's the one deliberate exception, because proxying realtime video through a backend isn't practical. Every payload in both directions is Zod-validated. Strict mode, no `any`.

---

## 🐟 FinScan
**[ml-fish-detection-system](https://github.com/nileshsilversky/ml-fish-detection-system)** · *PyTorch · FastAPI · YOLO · FAISS*

Identifies fish species from a single photograph, and knows when to say it can't.

A detector locates every subject in frame, the background is stripped and the subject re-oriented, then the result is embedded and matched by nearest-neighbour search against a reference library, ranked by taxonomic relationship with a confidence score per detection.

What matters to me is what it *refuses* to do. Two gates sit in the pipeline: one rejects non-photographic input before any inference runs, the other rejects detections that don't sufficiently resemble anything in the library. It withholds a result rather than returning a confident-sounding guess. Both thresholds are tunable by environment variable, so recalibrating doesn't need a redeploy.

---

## 🍽️ Gathered
**[sql-meal-planner-agent](https://github.com/nileshsilversky/sql-meal-planner-agent)** · *PostgreSQL · Express · React 19*

A meal planner you can talk to, and a study in granting write access without giving up control.

Three tools exist: inspect schema, select rows, propose an upsert. There is no delete tool. Tables, columns, filter operators, and conflict targets are allow-listed in code; values are always parameterized. A proposed write is intercepted before it reaches Postgres and returned to the browser as a field-by-field diff for a person to approve or decline.

Underneath all of it, the runtime database role simply lacks `DELETE`. The guarantee lives in permissions, not in a prompt. And relative dates like `this Thursday` resolve to exact ISO dates in one place on the server, so the grid, the shopping list, and the assistant can never disagree about which Thursday.

---

## 📚 ContextChat
**[rag-chatbot-with-memory](https://github.com/nileshsilversky/rag-chatbot-with-memory)** · *pgvector · React 19 · Docker*

Ask questions across your own documents, get answers with sources attached.

Upload a PDF, Markdown, or text file; it's chunked with overlap at paragraph boundaries, embedded, and stored in Postgres with `pgvector`. That keeps relational data and vector search in one database, with no separate vector store to operate.

At query time the question is embedded, nearest chunks are retrieved by cosine distance, filtered against a relevance threshold, and folded into the prompt as numbered blocks. Citations stream to the client *before* the answer text does. Provider-specific code sits behind one interface, with a mock implementation so the whole UI runs without an API key.

---

## Also worth a look

**[ContentGram](https://github.com/nileshsilversky/content-builder-ai)** turns a news category into a platform-native caption and matching infographic from one streamed request. Progress states come from the call's real lifecycle, not a canned list, and closing the tab aborts the upstream request so nobody pays for a result no one will read.

**[Blue](https://github.com/nileshsilversky/chatbot-with-memory)** is a companion app that remembers you across sessions, by text or live voice, shipping to web, Android, and iOS from one codebase. Structured memories are extracted in the background and rebuilt into context on later turns. Four tables, all under Row-Level Security.

---

Day to day I also work in React Native, Laravel, and Python, on multi-tenant SaaS architecture, and at the edge: Cloudflare WAF rules, rate limiting, webhook signing.

<div align="center">
<br>

📫 **[nileshkatariya.digital](https://nileshkatariya.digital/)** · **[LinkedIn](https://in.linkedin.com/in/nilesh-katariya-07b91b106)**
