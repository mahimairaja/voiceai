<div align="center">

<picture>
<source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.webp">
<source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.webp">
<img src="docs/assets/banner-light.webp" alt="Voice AI: a curated learning path for building real-time voice agents" width="100%" />
</picture>

**A curated, developer-friendly learning path for building real-time voice AI agents, from your first STT call to scaling production telephony.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/github/license/mahimairaja/voiceai?style=flat-square&color=blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/mahimairaja/voiceai?style=flat-square&logo=github&color=yellow)](https://github.com/mahimairaja/voiceai/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/mahimairaja/voiceai?style=flat-square&color=informational)](https://github.com/mahimairaja/voiceai/commits/main)
[![Resources](https://img.shields.io/badge/resources-200%2B-5b21b6?style=flat-square)](#table-of-contents)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#contributing)

**English** · [中文版本](./README_zh.md)

</div>

<div align="center">

<sub>From the maintainer of this list</sub>

<a href="https://github.com/shipvoicekit/shipvoice"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/shipvoice-lockup-dark.svg"><img src="docs/assets/shipvoice-lockup-light.svg" alt="ShipVoice" height="40"></picture></a>

**The open source toolkit for LiveKit voice agents.** `pip install shipvoice` [![shipvoice on PyPI](https://img.shields.io/pypi/v/shipvoice?style=flat-square&label=shipvoice&color=79c0ff)](https://pypi.org/project/shipvoice/)

<sub>Sponsors · 0 of 3 logo spots taken</sub>

**Your logo, in front of developers building voice agents.**

<a href="https://github.com/sponsors/mahimairaja"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/sponsor-board-dark.svg"><img src="docs/assets/sponsor-board-light.svg" alt="Sponsor spots: one headline, two featured, and a backers list" width="640"></picture></a>

<sub>[Sponsor this list](https://github.com/sponsors/mahimairaja) from $5 a month. The top monthly sponsor gets the headline spot, the next two get featured spots. Sponsors never change what goes in the list. [How it works](SPONSORS.md)</sub>

</div>

Voice AI has moved from research demos into shipping product in under three years. **The modern stack is converging around a clear pattern**: a real-time transport layer (WebRTC or telephony), a streaming pipeline of speech-to-text → LLM → text-to-speech, and a turn-taking model that decides when the agent should speak. This list is structured to mirror that learning order: start with the foundations, pick a framework, then drill into individual components and production concerns.

Learning resources are tagged **🟢 Beginner**, **🟡 Intermediate**, or **🔴 Advanced** (blogs, podcasts, communities, and conferences in sections 17-20 are intentionally left untagged). Prefer free official docs and vendor-neutral guides; flag where authors have commercial interests.

---

## How to use this list

Read top-to-bottom if you're brand new. The recommended path:

1. **Foundations** → understand the pipeline and latency budget
2. **Frameworks** → pick one (LiveKit Agents or Pipecat are the safest open-source bets) and ship a hello-world
3. **Components** (STT, TTS, LLM, VAD, turn detection) → swap pieces to learn what each layer does
4. **Transport & telephony** → connect to a real phone number
5. **Evaluation, production, ethics** → make it safe enough to ship

---

## 📘 Companion book: Voice Agents Handbook

If you want this material in a tighter, opinionated, production-grade form, I wrote the **[Voice Agents Handbook](https://handbook.mahimai.ca)**: building production voice AI with LiveKit, plus appendices on choosing your stack and the LiveKit ecosystem beyond agents. Available now on Kindle (and in paperback).

The README you're reading collects the field's best free resources. The book is the curated path through them, with the patterns I've used shipping voice agents for trade people, lawyers, and immigration consultants.

If you run voice agents for clients, I also build **[ShipVoice Pro](https://shipvoice.dev/)**, a white-label kit on LiveKit Agents that lets an agency run voice agents for each client on its own accounts, with inbound calls, outbound campaigns, client logins and per-client billing (one-time $899; core is closed source).

> _Disclosure: I maintain this repo, authored the handbook, and build ShipVoice Pro. Free sample (Introduction + Chapter 1) at [handbook.mahimai.ca](https://handbook.mahimai.ca)._

---

## Table of contents

<details>
<summary><b>📖 Expand the 21 sections</b></summary>

1. [Foundational concepts and learning paths](#-1-foundational-concepts-and-learning-paths)
2. [Frameworks and orchestration platforms](#-2-frameworks-and-orchestration-platforms)
3. [Speech-to-text (STT / ASR)](#-3-speech-to-text-stt--asr)
4. [Text-to-speech (TTS)](#-4-text-to-speech-tts)
5. [LLMs for voice and real-time AI](#-5-llms-for-voice-and-real-time-ai)
6. [Voice activity detection and turn-taking](#-6-voice-activity-detection-and-turn-taking)
7. [Audio enhancement and noise suppression](#-7-audio-enhancement-and-noise-suppression)
8. [WebRTC fundamentals](#-8-webrtc-fundamentals)
9. [Telephony and SIP](#-9-telephony-and-sip)
10. [Tutorials and hands-on projects](#-10-tutorials-and-hands-on-projects)
11. [GitHub starter repos and awesome lists](#-11-github-starter-repos-and-awesome-lists)
12. [Datasets and benchmarks](#-12-datasets-and-benchmarks)
13. [Beginner-accessible research papers](#-13-beginner-accessible-research-papers)
14. [Evaluation and testing](#-14-evaluation-and-testing)
15. [Production, deployment, and scaling](#-15-production-deployment-and-scaling)
16. [Ethics, safety, and regulation](#-16-ethics-safety-and-regulation)
17. [Blogs and newsletters](#-17-blogs-and-newsletters)
18. [Podcasts](#-18-podcasts)
19. [Communities](#-19-communities)
20. [Conferences and events](#-20-conferences-and-events)
21. [Hackathons and competitions](#-21-hackathons-and-competitions)

</details>

---

## 🧭 1. Foundational concepts and learning paths

Start here. These resources establish the **mental model of the voice agent pipeline** and the latency budget you'll fight for the rest of your career.

Voice agents are built in one of **three architectures**. Most production agents still run a cascaded pipeline; the newest realtime models use the third.

| Architecture | How it works | Trade-off |
|------|------|------|
| **Cascaded pipeline** | Streaming STT, then an LLM, then streaming TTS | Most control and vendor choice; latency adds up at each hop |
| **Speech-to-speech** | One model hears audio and speaks back | Lowest latency and keeps tone of voice; less control and harder to debug |
| **Duplex front-end + backend** | A fast full-duplex voice model stays on the call and hands reasoning and tool calls to a larger model | Keeps talking while work runs in the background (for example GPT-Live); newest and least mature |

<details>
<summary><b>6 resources</b></summary>

- 🟢 [Voice AI & Voice Agents: An Illustrated Primer](https://voiceaiandvoiceagents.com/): Kwindla Hultman Kramer's free, regularly-updated long-form primer. The de facto textbook for the field.
- 🟢 [Voice Agent Architecture: STT, LLM, and TTS Pipelines Explained (LiveKit)](https://livekit.com/blog/voice-agent-architecture-stt-llm-tts-pipelines-explained): Visual walkthrough of streaming patterns, turn detection, and where latency accumulates.
- 🟢 [Everything You Need to Know About Voice AI Agents (Deepgram)](https://deepgram.com/learn/everything-about-voice-ai-agents): End-to-end primer covering feature extraction, ASR, LLM reasoning, and synthesis.
- 🟢 [AI Voice Agents (LiveKit Docs)](https://docs.livekit.io/agents/): The canonical "what is a voice agent" reference, covering the Agents framework, sessions, and the STT-LLM-TTS pipeline vs realtime model split.
- 🟢 [Core Latency in AI Voice Agents (Twilio)](https://www.twilio.com/en-us/blog/developers/best-practices/guide-core-latency-ai-voice-agents): Visual explanation of end-of-turn detection, silence thresholds, and smart endpointing.
- 🟡 [How Intelligent Turn Detection Solves the Biggest Challenge in Voice Agents (AssemblyAI)](https://www.assemblyai.com/blog/turn-detection-endpointing-voice-agent): Endpointing is the most underestimated problem; this is the clearest deep-dive.

</details>

## 🧩 2. Frameworks and orchestration platforms

The frameworks below all let you wire STT, an LLM, and TTS together. **For open-source production work, LiveKit Agents and Pipecat are the two safest bets**; for managed dashboards, Vapi, Retell, and Bland win on time-to-first-call. The **OpenAI Realtime API has also become a shared interface**: ElevenLabs, ThunderPhone, and PolyAI offer compatible endpoints, so for a WebSocket client, switching speech-to-speech providers often means changing only the endpoint and key (WebRTC support and audio formats vary by provider).

| Pick | Type | Best for |
|------|------|----------|
| **LiveKit Agents** | Open source | Production, WebRTC-native |
| **Pipecat** | Open source | Vendor-neutral pipelines |
| **Vapi / Retell / Bland** | Managed | Fastest first call |
| **OpenAI Realtime / GPT-Live / Gemini Live** | Realtime API | Speech-to-speech |

<details>
<summary><b>26 resources</b></summary>

### Open-source frameworks

- 🟢 [LiveKit Agents: Voice AI Quickstart](https://docs.livekit.io/agents/start/voice-ai/): Working assistant in <10 min via Python or TypeScript, runs on top of WebRTC.
- 🟢 [Pipecat: Quickstart](https://docs.pipecat.ai/pipecat/get-started/quickstart): Scaffolds a Deepgram + OpenAI + Cartesia pipeline via the Pipecat CLI (`uv tool install "pipecat-ai[cli]"`, then `pipecat init quickstart`); talk to it in the browser in ~5 minutes.
- 🟡 [livekit-any-sfu](https://github.com/shipvoicekit/livekit-any-sfu): Runs an unchanged LiveKit Agents agent on other media layers (Daily and Cloudflare Realtime today) by changing one line, including phone calls through Twilio (inbound on both, outbound and transfer on Daily); room RPC, data streams and noise cancellation are ignored on a call; Apache-2.0, built by this list's maintainer.
- 🟡 [Real-time Context Standard (RCS)](https://docs.pipecat.ai/api-reference/standards/real-time-context-standard): Open standard, developed by Deepgram with the Pipecat team, that carries how the user sounded and how the reply should be spoken between STT, LLM, and TTS in the same text stream; RCS 0.1 (October 2026) is an alpha and may change in ways that are not backward compatible.
- 🔴 [Ultravox (fixie-ai/ultravox)](https://github.com/fixie-ai/ultravox): Open-weight speech LLM (a Whisper encoder feeding an LLM backbone; v0.7 runs on GLM-4.6, earlier releases on Llama, Gemma, and Qwen) that skips the separate ASR stage.
- 🟡 [qwen-audio-agent](https://github.com/QwenAudio/qwen-audio-agent): Full-duplex voice runtime that drives coding agents (OpenCode, Claude Code, Codex, and other ACP backends) with barge-in, parallel background tasks, and a local wake word.
- 🟡 [TEN Framework](https://github.com/TEN-framework/ten-framework): Open-source framework for real-time multimodal (voice, video, text) agents with pluggable ASR, LLM, and TTS extensions; licensed Apache 2.0 with additional restrictions and backed by Agora.
### Managed platforms

- 🟢 [Vapi: Quickstart](https://docs.vapi.ai/quickstart/introduction): Dashboard-first; ship an agent on a free US phone number in under 5 minutes.
- 🟢 [Retell AI: Introduction & Quickstart](https://docs.retellai.com/general/introduction): Phone-agent platform with $10 free credit on signup.
- 🟢 [Bland AI: Send Your First Phone Call](https://www.bland.ai/blog/the-bland-ai-voice-call-api): Minimal API tutorial for placing your first AI phone call.
- 🟢 [ElevenLabs Agents: Quickstart](https://elevenlabs.io/docs/eleven-agents/quickstart): Build and embed a voice agent widget on any website in 5 minutes (formerly branded "Conversational AI," now ElevenAgents).
### Realtime / speech-to-speech APIs

- 🟡 [OpenAI Realtime API: Guide](https://developers.openai.com/api/docs/guides/realtime): Official guide to `gpt-realtime-2.1` and `gpt-realtime-2.1-mini` (GA; configurable reasoning) over WebRTC, WebSockets, or SIP.
- 🟡 [OpenAI GPT-Live: Guide](https://developers.openai.com/api/docs/guides/live): Full-duplex voice model (now `gpt-live-1.2`, which adds live video input; `gpt-live-1` shuts down on June 1, 2027) that listens and speaks at once, decides when to yield or interrupt, and hands reasoning and tool calls to a backend text model; over WebRTC, WebSockets, or SIP.
- 🟡 [Google Gemini Live API: Overview](https://ai.google.dev/gemini-api/docs/live-api): Low-latency, bidirectional voice + vision agents with barge-in and tool use; `gemini-live-1` (GA, December 2026) is the production model over WebRTC or WebSocket, `gemini-4-live` adds selectable reasoning levels with async tool use, `gemini-live-duplex-1` (beta) is full duplex, and `gemini-4-live-translate` does speech-to-speech translation across 70+ languages.
- 🟡 [Twilio ConversationRelay](https://www.twilio.com/docs/voice/conversationrelay): WebSocket bridge that handles STT/TTS so you focus on LLM logic; works with any LLM.
- 🟡 [ThunderPhone Realtime API](https://thunderphone.com/docs/api-reference/realtime): OpenAI-Realtime-compatible speech-to-speech WebSocket for phone agents (47 languages, telephony support), with official Pipecat and LiveKit Agents plugins.
- 🟡 [Eleven Realtime (ElevenLabs)](https://elevenlabs.io/docs/eleven-agents/guides/openai-realtime-compatibility): OpenAI-Realtime-compatible API (October 2026) with `eleven_realtime_v1_mini` and `eleven_realtime_v1_max`, a cascade of distinct models behind one WebSocket; a WebSocket OpenAI client can switch by changing the endpoint and key (no WebRTC, and the app captures and plays 24 kHz PCM16 audio itself).
- 🟡 [Meta Muse Realtime Voice](https://dev.meta.ai/docs/muse-realtime-voice): Speech-to-speech model on the Meta Model API (December 2026, `muse-realtime-voice-1.0`, $0.02 per minute of session time) that hands lookups and tool calls to your own agent or a Muse model while it keeps talking; 11 languages, WebSocket only, and turn-based rather than full duplex; also available in LiveKit Agents and Pipecat.
- 🟡 [Qwen-Audio-3.1-Live](https://docs.qwencloud.com/models/qwen-audio-3-1-live): Alibaba's full-duplex speech-to-speech service (November 2026, API only) that keeps talking while a configurable backend model or your own agent runs tasks and tool calls, then speaks the results; billed per second of session time.
- 🟡 [Phonic-1.1](https://docs.phonic.ai/): Speech-to-speech model for agentic phone calls (November 2026, `phonic-1.1`) that can call tools while the caller is still talking, with 50+ languages and mid-call language switching, $0.07 per minute; ranked at or near the top of the Artificial Analysis Speech to Speech Index in December 2026, with a LiveKit Agents plugin.
- 🟡 [xAI Grok Voice 3.0](https://docs.x.ai/developers/model-capabilities/audio/speech-to-speech): Speech-to-speech model (`grok-voice-3.0`, October 2026) over WebSocket or SIP with server VAD or manual turns, uninterruptible forced messages, and 8 kHz G.711; `grok-voice-2.0` is deprecated.
- 🟡 [PolyAI Dialog-RSN-1](https://docs.poly.ai/dialog-rsn-1/quickstart): Audio-native reasoning model for calls behind an OpenAI-Realtime-compatible WebSocket; it returns speech, or text only so you keep your own TTS voice.
### Vendor-neutral comparisons

- 🟡 [Vapi vs Pipecat vs LiveKit (AssemblyAI)](https://www.assemblyai.com/blog/vapi-vs-pipecat-vs-livekit): Architecture-focused comparison of pipeline control and transport choices.
- 🟢 [12 Voice Agent Platforms Compared (Softcery)](https://softcery.com/lab/choosing-the-right-voice-agent-platform-in-2026): Broad 2026 market map with use-case recommendations; note the commercial author (a development agency).
- 🟡 [Best Voice Agent Stack (Hamming AI)](https://hamming.ai/resources/best-voice-agent-stack): Buy-vs-build framework with concrete cost, latency, and time-to-launch numbers.
- 🟡 [Cozzo Voice AI Benchmarks](https://cozzo.io/benchmarks): Dated results from scripted test phone calls to eight voice agent platforms, plus a free cost calculator; ad-supported, note the commercial author.

</details>

## 🎧 3. Speech-to-text (STT / ASR)

Pick **one streaming STT** and learn it deeply before shopping around. Deepgram, AssemblyAI, and Whisper-derivatives cover most use cases. (All-in-one ASR + end-of-turn models like Deepgram Flux are covered under [turn-taking](#-6-voice-activity-detection-and-turn-taking).)

| Pick | Type | Best for |
|------|------|----------|
| **Deepgram Nova-3** | Commercial | General-purpose, 36+ languages |
| **AssemblyAI STT-3.7** | Commercial | Accuracy, diarization |
| **Speechmatics Agent STT** | Commercial | Agent turns: names, numbers |
| **Soniox** | Commercial | Multilingual + built-in translation |
| **faster-whisper** | Open source | Self-hosted Whisper |
| **NVIDIA Parakeet (NeMo)** | Open source | Top-of-leaderboard accuracy |

<details>
<summary><b>31 resources</b></summary>

### Commercial APIs

- 🟢 [Deepgram Nova-3: STT benchmarks](https://deepgram.com/learn/speech-to-text-benchmarks): Primer on WER, latency, and cost alongside Deepgram's product reference; Nova-3 spans 36+ languages with multilingual code-switching.
- 🟡 [AssemblyAI STT-3.7](https://www.assemblyai.com/blog/introducing-assemblyai-stt-3-7): Flagship STT family (November 2026): `-Realtime` for live calls, `-Realtime-Agent` tuned for voice agents (short replies, numbers, and partials an agent can act on), and a batch model; 32 languages in one stream with automatic language detection.
- 🟢 [OpenAI Speech-to-Text (gpt-transcribe / gpt-live-transcribe)](https://developers.openai.com/api/docs/guides/speech-to-text): Easiest cloud STT if you already use OpenAI; `gpt-transcribe` ($0.0045/min) and the streaming `gpt-live-transcribe` (July 2026) succeed gpt-4o-transcribe.
- 🟢 [Cartesia Ink 2](https://docs.cartesia.ai/build-with-cartesia/stt/latest): GA streaming STT with built-in eager turn detection and noise robustness, paired with Sonic TTS for a single-vendor low-latency stack.
- 🟢 [Soniox Speech-to-Text](https://soniox.com/docs/stt/get-started): One model spanning 60+ languages with real-time WebSocket streaming and async APIs, speaker diarization, language identification, endpoint detection, and built-in real-time speech translation (one-way or two-way).
- 🟡 [Speechmatics Melia](https://www.speechmatics.com/company/articles-and-news/introducing-melia-multilingual-speech-to-text-model): Single-pass multilingual STT with native code-switching across 55+ languages (batch, production preview).
- 🟡 [Speechmatics Agent STT](https://www.speechmatics.com/voice-agents): Streaming STT for voice agents (September 2026) on the Linden model, tuned for names, numbers, negations, and one-word confirmations; 369 ms median finalization in the open Pipecat benchmark.
- 🟡 [Gladia Solaria-3](https://www.gladia.io/blog/solaria-3-speech-to-text-model-for-european-languages): STT tuned for noisy, multi-speaker European business audio (9.6% WER on English production calls).
- 🟢 [Gradium STT](https://docs.gradium.ai/guides/speech-to-text): Streaming STT with built-in semantic VAD; step messages every 80 ms carry end-of-turn probabilities so agents can decide when a speaker has finished.
- 🟡 [Meta Muse Voice Transcribe](https://developer.meta.com/ai/models/muse-voice-transcribe/): One streaming model for ASR, diarization (20+ speakers), and endpointing across 25 languages with code-switching (September 2026); the most accurate model in the Pipecat streaming benchmark, though with slower P95 finalization.
- 🟢 [Gemini Transcribe 1](https://ai.google.dev/gemini-api/docs/transcribe): Google's dedicated STT (December 2026), drop-in upgrades from Gemini 3.5 Transcribe: batch `gemini-transcribe-1` (93 languages, diarization, word timestamps) and streaming `gemini-transcribe-live-1` on the Live API (88 languages, tuned for 8 kHz and 16 kHz phone audio).
- 🟢 [ElevenLabs Scribe v3 and Scribe v3 Live](https://elevenlabs.io/docs/overview/capabilities/speech-to-text): Batch (`scribe_v3`) and streaming (`scribe_v3_live`) STT (November 2026) across 90+ languages; the Live model adds turn prediction and mid-sentence language switching, with ~150 ms latency and 44% lower semantic WER than Scribe v2 Realtime (vendor figures).
- 🟡 [Cohere Transcribe 2 and Transcribe 2 Nano](https://docs.cohere.com/docs/transcribe): Open-weight (Apache-2.0) batch ASR (December 2026) in 2B and 450M sizes covering 14 languages, with word timestamps, language detection, and verbatim or clean transcripts; the Nano model targets edge devices.
- 🟢 [Inworld Realtime STT-1.5](https://inworld.ai/blog/introducing-realtime-stt-1-5): Streaming STT for voice agents (December 2026) in 30 languages at $0.10 per audio hour, with turn detection from SAVA, Inworld's open-source speech and end-of-turn model (Apache-2.0 code and weights); accuracy figures are vendor-reported.
- 🟢 [Mistral Voxtral Transcribe 3](https://docs.mistral.ai/studio/audio/speech-to-text/overview): Batch Small and Mini models across 50+ languages from $0.0035/min, plus the streaming `voxtral-mini-transcribe-realtime-3-0` with sub-500 ms latency (vendor figure) at $0.008/min (October 2026).
- 🟢 [Velma Transcribe (Modulate)](https://docs.modulate.ai/quickstart): Batch and streaming speech-to-text API with diarization and emotion and accent detection.
### Open source

- 🟢 [openai/whisper](https://github.com/openai/whisper): The original repo and the de facto starting point for any DIY ASR project.
- 🟡 [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper): CTranslate2 reimplementation up to 4× faster with INT8; recommended for self-hosted Whisper.
- 🔴 [NVIDIA NeMo (Parakeet / Canary)](https://github.com/NVIDIA-NeMo/Speech): Top-of-leaderboard open ASR models with streaming inference recipes.
- 🟡 [FunASR](https://github.com/modelscope/FunASR): Industrial open-source ASR toolkit with Paraformer, SenseVoice, VAD, punctuation, diarization, streaming services, and an OpenAI-compatible API for self-hosted voice agents.
- 🟡 [SenseVoice](https://github.com/FunAudioLLM/SenseVoice): Multilingual speech understanding model for ASR, language identification, emotion recognition, and audio event detection, with FunASR integration and ONNX/libtorch export examples.
- 🟡 [Moonshine](https://github.com/moonshine-ai/moonshine): On-device voice toolkit (STT, TTS, and an agent loop) with MIT models from 1 MB up to beyond Whisper Large V3 accuracy, running in Python, WASM, iOS, Android, and on Raspberry Pi.
- 🔴 [NVIDIA Nemotron 3.5 ASR Streaming 0.6B](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b): Open-weights cache-aware FastConformer streaming ASR across 40 locales, with runtime-configurable latency (80 ms to 1.1 s).
- 🟡 [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR): Open-weight ASR from the Qwen team covering 52 languages with streaming inference; a strong self-hosted multilingual option.
### Benchmarks and explainers

- 🟢 [Open ASR Leaderboard (HuggingFace)](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard): Community leaderboard with English short-form, long-form, multilingual, and private held-out tracks (WER plus RTFx): your reference for open-source picks.
- 🟢 [Artificial Analysis: Speech-to-Text](https://artificialanalysis.ai/speech-to-text): Independent leaderboard ranking 50+ STT models (batch and streaming) by WER, speed, and cost.
- 🟡 [pipecat-ai/stt-benchmark](https://github.com/pipecat-ai/stt-benchmark): Open streaming STT benchmark scoring 23 models on 1,000 real voice-agent utterances by semantic WER and time to final segment (median, P95, P99), with code and data to rerun it; note the commercial author.
- 🟡 [Best Speech-to-Text Providers in 2026 (Coval)](https://www.coval.ai/blog/best-speech-to-text-providers-in-2026-independent-benchmarks-and-how-to-choose/): Independent benchmark across 14 providers (WER, latency, end-of-turn, cost), with guidance on testing against your own traffic.
- 🟢 [Best Speech-to-Text APIs in 2026 (Deepgram)](https://deepgram.com/learn/best-speech-to-text-apis-2026): Provider comparison guide; note the commercial author.
- 🟡 [Streaming vs Batch ASR (Arun Baby)](https://www.arunbaby.com/speech-tech/0001-streaming-asr/): Engineer-friendly explainer of RNN-T and Conformer streaming architectures.
- 🟡 [modulate-ai/speech-to-text-benchmark](https://github.com/modulate-ai/speech-to-text-benchmark): Reproducible MIT-licensed benchmark of seven STT services and models (Velma, Deepgram, AssemblyAI, Chirp 3, MAI-Transcribe 2, Moonshine, whisper.cpp) on WER, latency, and cost; note the commercial author (Modulate makes Velma).

</details>

## 🗣️ 4. Text-to-speech (TTS)

**Latency, not raw quality, is what kills voice agents**: prioritize providers offering true streaming with first-byte under 200 ms.

| Pick | Type | Best for |
|------|------|----------|
| **ElevenLabs** | Commercial | Quality, voice cloning |
| **Cartesia Sonic** | Commercial | Lowest latency for agents |
| **Deepgram Flux TTS** | Commercial | Pairs with Deepgram STT |
| **Kokoro** | Open source | Tiny, CPU-friendly |
| **Chatterbox** | Open source | Cloning + emotion control |

<details>
<summary><b>29 resources</b></summary>

### Commercial APIs

- 🟢 [ElevenLabs Docs](https://elevenlabs.io/docs): TTS, voice cloning, and the Agents platform in one SDK; the current TTS models are Eleven v4 (`eleven_v4`) and the real-time Eleven v4 Turbo (`eleven_v4_turbo`, ~100 ms median inference latency, vendor figure), both covering 90+ languages (September 2026).
- 🟢 [Cartesia Sonic Quickstart](https://docs.cartesia.ai/build-with-cartesia/tts-models/latest): Sonic 3.6 (44 languages, dated snapshots, native turn detection), sub-90 ms first-byte latency, designed specifically for voice agents.
- 🟢 [Deepgram Flux TTS](https://developers.deepgram.com/docs/flux-tts/overview): Deepgram's voice-agent-first streaming TTS (GA August 2026) on `/v2/speak`; the WebSocket transport is turn-based and interruptible with cross-turn context (REST is stateless batch); Aura-2 is still available.
- 🟢 [OpenAI TTS (gpt-4o-mini-tts)](https://developers.openai.com/api/docs/guides/text-to-speech): **Migrate now:** `gpt-4o-mini-tts`, `tts-1`, and `tts-1-hd` shut down on January 6, 2027; OpenAI's listed replacement is `gpt-realtime-2.1-mini` on the Realtime API, which is not a drop-in for `/v1/audio/speech`.
- 🟢 [Soniox Text-to-Speech](https://soniox.com/docs/tts/get-started): Low-latency streaming TTS over WebSocket with multilingual voices; pairs with Soniox STT and translation.
- 🟢 [Gradium TTS](https://docs.gradium.ai/guides/text-to-speech): Streaming WebSocket TTS whose new default model (December 2026) reaches first audio in about 50 ms (vendor figure), with instant voice cloning in 15 languages.
- 🟢 [Fish Audio S3 Pro](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro): Fish Audio's recommended TTS for voice agents (December 2026), API only with closed weights, tuned to read names, numbers, codes, and addresses correctly; 68 languages, with text normalization in the 11 top-tier ones.
- 🟢 [AssemblyAI-TTS-1.1](https://www.assemblyai.com/blog/introducing-assemblyai-tts-1-1): Streaming TTS for voice agents (December 2026) in 25 languages, with an inaudible watermark on every clip and $15 per 1M characters; pairs with AssemblyAI STT on one API key.
- 🟢 [Higgs TTS 3.1 (Boson AI)](https://www.boson.ai/blog/higgs-tts-3-1): Hosted streaming TTS for voice agents (December 2026) in 197 languages (110 benchmarked by Boson) with token timestamps and voice cloning, on an OpenAI-compatible API; ranked first for naturalness on Cekura's TTS benchmark. Only the older Higgs TTS 3 has weights (non-commercial).
- 🟡 [Phonon (Gradium)](https://huggingface.co/collections/gradium/phonon): Open-weight on-device TTS of about 40M parameters per language, now in 15 languages (December 2026), running on CPU in a phone, laptop, or browser tab, with voice cloning; weights are CC BY-NC 4.0 (non-commercial), and the Rust inference engine ptts is open source.
- 🟢 [Gandr TTS](https://gandr.ai/docs): Streaming TTS over SSE or WebSocket with 116 ms p50 time to first audio (vendor figure), six multilingual voices across 23 languages, and watermarked output; ships LiveKit Agents and Pipecat integrations.
- 🟢 [Speechify Text-to-Speech API (Simba 3.5)](https://docs.speechify.ai/build/guides/get-started/quickstart): Streaming TTS over HTTP; `simba-3.5` covers 48 languages under one model ID, Simba 3.2 and 3.0 add SSML and emotion control, and Simba 3.2 had a 106 ms median time to first audio on Coval's independent benchmark (September 2026).
- 🟢 [Mistral Voxtral TTS 3](https://docs.mistral.ai/studio/audio/text-to-speech/overview): Voxtral Mini TTS 3 (October 2026) with voice cloning across 35+ languages at $13 per 1M characters; Mistral's voice agent SDK, built on LiveKit, pairs it with Voxtral realtime STT.
- 🟢 [Mira TTS (Voice Infra by miraiminds)](https://docs.miraiminds.co/v2/tts-quickstart): TTS for Hindi, English, Hinglish, and seven more Indian languages on the OpenAI speech API, plus a streaming WebSocket with 8 kHz μ-law and A-law output for phone lines and a Pipecat plugin (`pipecat-mirai`).
- 🟢 [Artificial Analysis: TTS leaderboard](https://artificialanalysis.ai/text-to-speech/models): ELO, price, and speed comparison covering Cartesia, ElevenLabs, Google, Inworld, Rime, Hume, and open-weights models.
- 🟢 [Voice Arena TTS Leaderboard](https://voicearena.com/tts-leaderboard): Blind human-vote Elo for TTS models per language, with measured time to first audio and a real-time-only filter, so naturalness and speed can be read together.
- 🟢 [Cekura TTS Benchmark](https://benchmarks.cekura.ai/text-to-speech): Tests 39 TTS models the way voice agents use them (104 agent sentences, text streamed word by word, a stop mid-sentence) for latency, stopping, reading accuracy, and estimated naturalness, with audio for every model; note the commercial author, a voice-agent testing vendor.
- 🟡 [Best Text-to-Speech Providers in 2026 (Coval)](https://www.coval.ai/blog/best-text-to-speech-providers-in-2026-how-to-choose-%28and-why-vendor-benchmarks-lie%29/): Independent head-to-head of 14 TTS providers on latency, naturalness, and cost; note the commercial author.
### Open source

- 🟡 [Chatterbox (resemble-ai/chatterbox)](https://github.com/resemble-ai/chatterbox): Resemble AI's MIT-licensed TTS (vendor-reported to beat ElevenLabs in blind preference tests); ~5 s zero-shot voice cloning, emotion-exaggeration control, and a built-in PerTh watermark. Turbo (350M) hits sub-150 ms first audio, Nano (110M) runs 3× real time on CPU, and Multilingual (V3, 0.5B) covers 23+ languages.
- 🔴 [Fish Audio Drama 3](https://huggingface.co/fishaudio/drama-3): Open-weight 35B MoE TTS (about 3B active) across 83 languages (October 2026), with 88.9 ms median first audio on one H200 (vendor figure); its community license requires a paid license above $500K annual revenue.
- 🟢 [Kokoro 82M (kokoro-onnx)](https://github.com/thewh1teagle/kokoro-onnx): Maintained ONNX runtime for the tiny Apache-licensed Kokoro model that tops community ELO arenas; runs on CPU (the upstream weights have not changed since 2025).
- 🟢 [Piper (OHF-Voice/piper1-gpl)](https://github.com/OHF-Voice/piper1-gpl): Fast local neural TTS optimized for Raspberry Pi; perfect for offline projects.
- 🟡 [Coqui TTS (idiap fork)](https://github.com/idiap/coqui-ai-TTS): Maintained fork of Coqui-TTS / XTTS v2; still battle-tested, though Chatterbox now leads on zero-shot cloning quality.
- 🟡 [Orpheus-TTS](https://github.com/canopyai/Orpheus-TTS): Llama-3B-based emotive TTS with ~200 ms streaming and emotion tags.
- 🔴 [Sesame CSM (sesame/csm-1b)](https://huggingface.co/sesame/csm-1b): Conversational, context-aware multi-speaker TTS using a Llama backbone with the Mimi codec; runs natively in HF Transformers.
- 🟡 [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS): Apache-2.0 open-weight TTS from the Qwen team with streaming output across 10 languages.
- 🟢 [LinnetTTS](https://github.com/VoxRT/LinnetTTS): Streaming on-device English TTS with voice cloning (41M params) that runs on phones and a Raspberry Pi Zero 2 W; Apache-2.0 runtime, but the weights need a paid license for TTS services or cloning; note the commercial author.
### Streaming and ethics

- 🟡 [Streaming TTS for Low-Latency Agents (Picovoice)](https://picovoice.ai/blog/streaming-text-to-speech-for-ai-agents/): Clear taxonomy of single, output-streaming, and dual-streaming TTS.
- 🟢 [Ethics of Voice Cloning & Deepfakes (Deepgram)](https://deepgram.com/learn/ethics-of-voice-cloning-and-deepfakes): Vendor-neutral discussion of misuse, regulation, and developer responsibility.

</details>

## 🧠 5. LLMs for voice and real-time AI

A voice agent's perceived intelligence is bounded by **how fast the LLM streams its first token**. Sub-300 ms TTFT changes the conversation feel entirely.

<details>
<summary><b>21 resources</b></summary>

### Low-latency inference

- 🟢 [Groq](https://groq.com/): LPU-based inference cloud; among the lowest time to first token on mainstream open models in 2026 benchmarks.
- 🟢 [Cerebras Inference](https://www.cerebras.ai/inference): Wafer-scale chip inference with very high throughput on Llama models.
- 🟢 [SambaCloud (SambaNova)](https://cloud.sambanova.ai/): Reconfigurable Dataflow inference; stable throughput at low latency.
- 🔴 [PhoneLLM Alpha 1 (Pipecat)](https://huggingface.co/pipecat-ai/phonellm-alpha-1): Open-weight (BSD-2) fine-tune of Nemotron 3 Nano 30B-A3B (3.5B active parameters) built for phone agents, with P95 time to first token under 100 ms on one B200; note the commercial author.
### Speech-to-speech models

- 🟡 [OpenAI Realtime API guide](https://developers.openai.com/api/docs/guides/realtime): Flagship S2S product with WebRTC/WebSocket transport (`gpt-realtime-2.1`, GA).
- 🟡 [Google Gemini Live](https://ai.google.dev/gemini-api/docs/live-api): Real-time multimodal voice/video with barge-in and 70+ languages on `gemini-live-1`, with the full-duplex `gemini-live-duplex-1` in beta.
- 🔴 [Moshi (kyutai-labs)](https://github.com/kyutai-labs/moshi): Open full-duplex speech-text foundation model (~200 ms, Mimi codec). Kyutai's broader stack now includes Unmute (cascaded STT+LLM+TTS with tool use), Kyutai STT/TTS, and Hibiki (streaming translation).
- 🔴 [NVIDIA NemotronLabs VoiceChat 11B](https://huggingface.co/nvidia/NVIDIA-NemotronLabs-VoiceChat-11B): Open-weight English full-duplex speech model (August 2026) with tool calling and about 450 ms turn-taking (vendor figure); weights under the OpenMDW 1.1 license, inference code in NeMo Speech.
- 🟡 [Speech-to-Speech Models in 2026: Three Architectural Bets (Krzysztof Sopyla)](https://ai.ksopyla.com/posts/voice-to-voice-models-2026-review/): Vendor-neutral comparison of full-duplex (Moshi), near-duplex multimodal (Qwen-Omni), and cascade approaches, with FullDuplexBench numbers and tradeoffs.
- 🟢 [Artificial Analysis: Speech-to-Speech](https://artificialanalysis.ai/speech-to-speech): Independent leaderboard whose Speech to Speech Index weights four parts equally: reasoning (Big Bench Audio), agentic tool use on customer-service calls (τ-Voice 2.0), blind-arena preference, and arena task success; conversational dynamics (Full-Duplex-Bench), latency, and price are shown alongside.
- 🟢 [Artificial Analysis: Speech Agent Arena](https://artificialanalysis.ai/speech-to-speech/arena): People complete the same task (such as ordering takeout) in live calls with two hidden speech-to-speech models or cascaded systems and pick one; reports preference Elo and, for tool-calling tasks, the share of calls that end in the correct tool call.
### Decision models

- 🟢 [Decisions and guardrails (LiveKit Docs)](https://docs.livekit.io/agents/logic/decisions/): How to ask a small model yes/no, multiple-choice, or score questions about the call, and let the answer block a reply, steer it, or start a transfer; note the commercial author.
- 🟡 [NVIDIA Nemotron 3.5 Decision 8B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16): Open-weight (OpenMDW 1.1) 8B model that returns choices, yes/no probabilities, and scores in one forward pass; needs an NVIDIA GPU with room for about 17 GB of weights; note the commercial author.
- 🟡 [Strands Decider v2 E4B](https://huggingface.co/StrandsAgents/strands-decider-E4B-gemma4-v2-2611): Apache-2.0 decision model built on Gemma 4, with a probability for every option; the makers advise one 40 GB GPU, and the smaller E2B version can run without a GPU.
- 🟡 [MOBIUS-1 Flash (vLLM Semantic Router)](https://huggingface.co/vllm-sr/mobius-1-flash): Apache-2.0 9B model (December 2026) that answers many questions about one text in a single read; the INT4 version fits a 12 GB graphics card.
- 🟡 [vela3.1-pico-150m (vLLM Semantic Router)](https://huggingface.co/vllm-sr/vela3.1-pico-150m): Apache-2.0 model with 153M parameters, small enough for a CPU, that answers choice and yes/no questions and finds personal data in 15 languages.

### Voice-specific prompting and tools

- 🟢 [OpenAI Voice Agents Guide](https://developers.openai.com/api/docs/guides/voice-agents): Compares GPT-Live (full duplex), Realtime sessions, and chained pipelines, with prompt and tool best practices.
- 🟡 [ElevenLabs Voice Agent Prompting Guide](https://elevenlabs.io/docs/eleven-agents/best-practices/prompting-guide): Production-grade prompt structure tuned for voice; vendor-neutral lessons.
- 🟢 [Voice AI Prompt Engineering Guide (VoiceInfra)](https://voiceinfra.ai/blog/voice-ai-prompt-engineering-complete-guide): Explains why voice prompts must be 60–70% shorter than chat prompts, with templates.
- 🟡 [Tool Definition and Use for Voice Agents (LiveKit Docs)](https://docs.livekit.io/agents/logic/tools/definition/): Defining `@function_tool` tools and raw-schema tools inside a voice agent.
- 🟡 [LLM Benchmarks for Voice Agents (Pipecat)](https://www.pipecat.ai/benchmarks): 46 model configurations from 7 providers run through scripted 30-turn conversations, scoring tool use, instruction following, and grounding inside a voice latency budget; note the commercial author.

</details>

## 🔀 6. Voice activity detection and turn-taking

Pure VAD is no longer enough: modern agents combine **acoustic VAD with a small semantic model** that predicts end-of-utterance from words and prosody.

<details>
<summary><b>17 resources</b></summary>

- 🟡 [TEN VAD](https://github.com/ten-framework/ten-vad): Low-latency frame-level voice activity detection model for real-time voice agents; backed by Agora, check the license terms.
- 🟡 [TEN Turn Detection](https://github.com/ten-framework/ten-turn-detection): Model that predicts when a speaker has finished their turn, for natural back-and-forth with voice agents; backed by Agora, check the license terms.
- 🟢 [Silero VAD](https://github.com/snakers4/silero-vad): MIT-licensed pre-trained VAD; <1 ms per chunk on CPU. The de facto VAD inside LiveKit and Pipecat.
- 🟡 [LiveKit Turn Detector v1.0](https://livekit.com/blog/solving-end-of-turn-detection): Audio-native end-of-turn model (fused semantic + acoustic, no transcript) across 14 languages; now the LiveKit default.
- 🟡 [Deepgram Flux](https://deepgram.com/learn/fluxing-conversational-state-and-speech-to-text): All-in-one conversational STT with built-in end-of-turn detection (English median EOT <300 ms); Flux v1.5 (December 2026, opt in with `flux-general-en-v1.5` or `flux-general-multi-v1.5`) uses earlier turns as context and takes Flux Multilingual from 10 to 55 languages; integrated with Deepgram's Voice Agent API; collapses STT and turn detection into a single model.
- 🟡 [Pipecat Smart Turn v3.2](https://www.daily.co/blog/smart-turn-v3-2-handling-noisy-environments-and-short-responses/): Open BSD-2 audio-native turn detection covering 23 languages; the 8 MB int8 CPU build runs in about 10 ms on fast CPUs, with better handling of background noise and short replies.
- 🟡 [pipecat-ai/smart-turn](https://github.com/pipecat-ai/smart-turn): Repo with model code, training scripts, and integration examples (~8M params, Whisper-Tiny base).
- 🟡 [SAVA (Inworld)](https://github.com/inworld-ai/sava): Open-weight (Apache-2.0) model that does voice activity and end-of-turn detection together, returning both probabilities every 40 ms from 16 kHz audio; 25.5M parameters, runs on one CPU thread; the repo benchmarks it against Silero VAD and Smart Turn v3.2 (vendor-run, results mixed by dataset).
- 🟡 [Krisp Turn-Taking v2 (VIVA SDK)](https://krisp.ai/blog/krisp-turn-taking-v2-voice-ai-viva-sdk/): Commercial audio-only turn-taking model with interruption prediction that separates barge-ins from backchannels; works with any STT/LLM/TTS stack.
- 🟢 [The Complete Guide to AI Turn-Taking (Tavus)](https://www.tavus.io/blog/ai-turn-taking): Reader-friendly overview of why pure VAD fails in real conversations.
- 🟡 [Tackling Turn Detection in Voice AI (Notch)](https://www.notch.cx/post/turn-detection-in-voice-ai): Engineer-first walkthrough combining VAD probability, volume, and TTS markers.
- 🟡 [What Is Endpointing in Voice AI? (Cekura)](https://www.cekura.ai/blogs/endpointing-in-voice-ai-turn-detection): Explainer on the three-signal endpointing stack with a testing angle; note the commercial author.
- 🟡 [Evaluating End-of-Turn Detection Models (Deepgram)](https://deepgram.com/learn/evaluating-end-of-turn-detection-models): Methodology plus a head-to-head of Flux, Pipecat Smart Turn, and LiveKit EOU; note the commercial author.
- 🟡 [eot-bench (LiveKit)](https://github.com/livekit/eot-bench): Open, reproducible end-of-turn benchmark that scores models at real pauses under latency and false-cutoff budgets, with an Apache-2.0 dataset of real human-to-agent turns in 14 languages; note the commercial author.
- 🟡 [DuplexJev](https://github.com/adventists-ai/duplexjev): Open-weights model that reads turn state, barge-in, and non-verbal cues straight from audio, with no transcript; ships LiveKit and Pipecat plugins; the 27B model is Apache-2.0, the 32B and 4B models are CC BY-NC 4.0; note the commercial author.
- 🟡 [Semantic VAD (Gradium)](https://gradium.ai/blog/semantic-vad): Explainer on multi-horizon end-of-utterance prediction, with streaming inactivity probabilities every 80 ms and guidance on tuning the latency vs interruption tradeoff; note the commercial author.
- 🟢 [ai-coustics VAD](https://developers.ai-coustics.com/): VAD bundled with real-time speech enhancement, noise suppression, and voice isolation in a single audio preprocessing SDK; useful when you want cleanup and turn-taking signals from the same component.

</details>

## 🔊 7. Audio enhancement and noise suppression

The audio reaching your VAD and STT is often noisy, reverberant, or mixed with background voices. **Cleaning the signal before the rest of the pipeline** is frequently the difference between an agent that ships and one that frustrates users in real-world conditions (cars, cafés, call centres). In 2026 every major voice-AI vendor ships a deep-learning suppressor on top of WebRTC's classic noise-suppression chain.

<details>
<summary><b>6 resources</b></summary>

- 🟢 [ai-coustics](https://ai-coustics.com/): Real-time speech enhancement SDK covering noise cancellation, voice isolation, and VAD; on-device and cloud deployment. See the [docs](https://docs.ai-coustics.com/) and [developer platform](https://developers.ai-coustics.com/).
- 🟢 [Krisp VIVA SDK](https://krisp.ai/developers/): Commercial-grade real-time noise and background-voice cancellation, with VAD and turn-taking in the same SDK; the de facto standard for voice comms. LiveKit's background voice cancellation and Pipecat Cloud both build on Krisp.
- 🟡 [DPDFNet (ceva-ip/DPDFNet)](https://github.com/ceva-ip/DPDFNet): Apache-2.0 real-time speech enhancement that extends DeepFilterNet2 with dual-path RNN blocks; 2.3M to 3.6M-parameter models for 8, 16, and 48 kHz audio with ONNX and TFLite exports; note the commercial author.
- 🟡 [GTCRN (Xiaobin-Rong/gtcrn)](https://github.com/Xiaobin-Rong/gtcrn): Ultra-light speech enhancement model (48.2K parameters, 33 MMACs/s, ICASSP 2024, MIT); a tiny, well-understood baseline for constrained devices.
- 🟢 [Koala Noise Suppression (Picovoice)](https://picovoice.ai/platform/koala/): On-device, cross-platform voice isolation with self-serve access (browser, mobile, desktop, Raspberry Pi).
- 🟡 [Noise Suppression Guide 2026 (Picovoice)](https://picovoice.ai/blog/complete-guide-to-noise-suppression/): Algorithms, intelligibility metrics (SII / STI / STOI), and implementation tradeoffs; note the commercial author.

</details>

## 🌐 8. WebRTC fundamentals

WebRTC is the **default transport for voice agents** that don't run over the phone network. Understanding ICE, STUN, TURN, and SFU architecture is non-negotiable for production work.

<details>
<summary><b>10 resources</b></summary>

- 🟢 [MDN WebRTC API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API): Authoritative free reference for `RTCPeerConnection`, `getUserMedia`, and signaling.
- 🟢 [MDN: Introduction to WebRTC Protocols](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols): Beginner-friendly explanation of ICE, STUN, TURN, and SDP.
- 🟢 [WebRTC.org Getting Started](https://webrtc.org/getting-started/overview): Official Google-maintained intro, splitting WebRTC into media-capture and connectivity.
- 🟢 [GetStream: WebRTC for the Brave](https://getstream.io/resources/projects/webrtc/): Free multi-module tutorial covering networking basics through advanced topics.
- 🟡 [Why WebRTC Beats WebSockets for Voice AI (LiveKit)](https://livekit.com/blog/why-webrtc-beats-websockets-for-voice-ai-agents): 2025 explainer aimed at AI builders, comparing transports in plain English.
- 🟢 [Daily Docs: Intro to Video Architecture (P2P vs SFU)](https://docs.daily.co/guides/architecture-and-monitoring/intro-to-video-arch): One of the clearest beginner write-ups of P2P vs SFU.
- 🟡 [P2P, SFU, MCU, Hybrid: WebRTC Architecture Guide (Forasoft)](https://www.forasoft.com/blog/article/webrtc-architecture-guide-for-business-2026): 2026 breakdown of the four architectures with current OSS tooling (mediasoup, Janus, Jitsi); note the commercial author (a development agency).
- 🟢 [Agora: How WebRTC Works](https://www.agora.io/en/blog/how-does-webrtc-work/): Side-by-side WebRTC vs WebSockets walkthrough with signaling diagrams.
- 🔴 [How OpenAI Delivers Low-Latency Voice AI at Scale](https://openai.com/index/delivering-low-latency-voice-ai-at-scale/): OpenAI's production WebRTC design, with a stateless edge relay and a stateful transceiver that owns ICE, DTLS, and SRTP so media runs in Kubernetes behind a small fixed UDP surface; note the commercial author.
- 🔴 [OpenAI's WebRTC Problem (moq.dev)](https://moq.dev/blog/webrtc-is-the-problem/): Counterpoint from the Media over QUIC project arguing that WebRTC's multi-round-trip setup and aggressive packet dropping fit voice AI poorly, and sketching a MoQ alternative.

</details>

## ☎️ 9. Telephony and SIP

The phone network has its own physics. Once you know which **SIP trunk provider** to point at LiveKit or Pipecat, you can ship.

| Pick | Type | Best for |
|------|------|----------|
| **Twilio** | Commercial | Default, largest ecosystem |
| **Telnyx / Plivo** | Commercial | Cost-effective SIP trunks |
| **SignalWire** | Commercial | FreeSWITCH-based, programmable |
| **LiveKit SIP / Pipecat** | Framework | Wire trunks into your agent |

<details>
<summary><b>12 resources</b></summary>

- 🟢 [Twilio Programmable Voice](https://www.twilio.com/en-us/voice): TwiML, Voice API, and PSTN connectivity in one hub; the default starting point.
- 🟢 [Twilio: Voice AI Assistant with OpenAI Realtime + Python](https://www.twilio.com/en-us/blog/voice-ai-assistant-openai-realtime-api-python): Step-by-step junior-friendly tutorial wiring Twilio Media Streams to an LLM.
- 🟢 [Twilio SIP Quickstart](https://www.twilio.com/docs/voice/sip/quickstart): Clearest beginner explainer of SIP basics, SIP Domains, and softphone setup.
- 🟢 [Telnyx Voice API](https://telnyx.com/products/voice-api): Strong Twilio alternative with WebSocket media streaming and AI Assistant tooling.
- 🟢 [Telnyx: How to Set Up a SIP Trunk](https://support.telnyx.com/en/articles/8096455-how-to-configure-a-sip-trunk): Friendly walkthrough of SIP trunking architecture, codecs, and authentication.
- 🟢 [Plivo Voice API Documentation](https://www.plivo.com/docs/voice/): XML call control and audio-streaming integrations for AI agents.
- 🟡 [SignalWire Voice Docs](https://signalwire.com/docs/platform/voice): Built on FreeSWITCH; SWML, TwiML-compatible API, and an AI Agents SDK.
- 🟢 [LiveKit SIP Primer](https://docs.livekit.io/reference/telephony/sip-primer/): Best diagram of how a call flows from PSTN → trunk → SIP service → agent.
- 🟡 [LiveKit SIP Trunk Setup](https://docs.livekit.io/telephony/start/sip-trunk-setup/): Practical guide for wiring Twilio/Telnyx/Plivo/Wavix/Sinch trunks into LiveKit.
- 🟡 [OpenAI Realtime API with SIP](https://developers.openai.com/api/docs/guides/voice-sip): Point a SIP trunk at OpenAI's SIP endpoint and accept each call from a webhook, configuring the session per call with no media bridge server; an EU endpoint is available.
- 🟡 [Pipecat Telephony Overview](https://docs.pipecat.ai/pipecat/telephony/overview): Differences between WebSocket-based telephony and SIP-based call control.
- 🟡 [baresip-python](https://github.com/daily-co/baresip-python): Asyncio SIP client for Python with baresip bundled in the wheels (pip install only); registers, places, and answers calls with PCM audio in and out, and powers Pipecat's SIPTransport; note the commercial author (Daily).

</details>

## 🛠️ 10. Tutorials and hands-on projects

Pick **one tutorial and finish it before starting another**. Voice AI is unforgiving of half-built pipelines.

<details>
<summary><b>8 resources</b></summary>

- 🟢 [Build Your First AI Voice Agent in Python (LiveKit)](https://livekit.com/blog/build-your-first-ai-voice-agent-python): End-to-end Python tutorial covering streaming, latency, and deployment.
- 🟡 [How to Build a Real-Time Voice Agent with Pipecat (AssemblyAI)](https://www.assemblyai.com/blog/building-a-voice-agent-with-pipecat): Production-oriented walkthrough including local testing and Pipecat Cloud deployment.
- 🟡 [Build a Voice Agent with LiveKit (AssemblyAI)](https://www.assemblyai.com/blog/build-voice-agent-livekit): End-to-end walkthrough wiring LiveKit Agents + AssemblyAI Universal-3 Pro + Cartesia, run locally then on the Agents Playground.
- 🟢 [Deepgram: Build a Voice AI Agent](https://deepgram.com/learn/how-to-build-a-voice-ai-agent): Step-by-step guide wiring Deepgram STT, GPT, and Aura TTS.
- 🟡 [Build a Voice Assistant with Twilio ConversationRelay + LiteLLM](https://www.twilio.com/en-us/blog/developers/tutorials/product/voice-ai-assistant-conversationrelay-litellm-python): Provider-agnostic tutorial supporting OpenAI, Anthropic, or DeepSeek.
- 🟢 [freeCodeCamp: Build Advanced AI Agents (LiveKit, Exa, LangChain)](https://www.youtube.com/watch?v=B0TJC4lmzEM): Free 3-part video course covering interactive voice agents end-to-end.
- 🟡 [freeCodeCamp: Build a Voice AI Agent with Open-Source Tools](https://www.freecodecamp.org/news/how-to-build-a-voice-ai-agent-using-open-source-tools/): Hands-on local stack covering open-source STT, a local LLM, and system TTS, plus the cascaded vs end-to-end tradeoff.
- 🟢 [DeepLearning.AI: Voice for AI Agents and Applications](https://www.deeplearning.ai/courses/voice-for-ai-agents-and-applications): Free short course (June 2026) on three voice integration patterns: embedded, layered on a text agent, and voice as a callable tool.

</details>

## 📦 11. GitHub starter repos and awesome lists

Clone these instead of writing boilerplate from scratch.

<details>
<summary><b>7 resources</b></summary>

- 🟢→🔴 [livekit/agents](https://github.com/livekit/agents): The flagship open-source Python/Node framework for production voice agents (tip: pair it with the LiveKit Docs MCP server and Agent Skill for AI-assisted builds).
- 🟢→🔴 [pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat): Vendor-neutral, BSD-2-licensed framework with 200+ service integrations; Deepgram bought its maker Daily in October 2026, and an independent Pipecat Foundation is being set up to steer it.
- 🟢 [livekit-examples/agent-starter-python](https://github.com/livekit-examples/agent-starter-python): Production-ready starter with Dockerfile, CI-run conversation simulations, a multilingual turn detector, and core plugins.
- 🟢 [livekit-examples (org)](https://github.com/livekit-examples): Official collection of LiveKit Python/React/Swift/Android starters.
- 🟢→🟡 [pipecat-ai/pipecat-examples](https://github.com/pipecat-ai/pipecat-examples): Sample apps for push-to-talk, websocket, telephony, and multimodal use cases.
- 🟢 [elevenlabs/elevenlabs-examples](https://github.com/elevenlabs/elevenlabs-examples): Runnable Next.js and Python examples for TTS, STT, and real-time agents.
- 🟢 [wildminder/awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice): Actively maintained 2026 list of open-source TTS, voice-cloning, and audio/music-generation models.

</details>

## 🗂️ 12. Datasets and benchmarks

You'll rarely train from scratch, but knowing **which dataset a model was trained on** explains its accents, languages, and failure modes.

<details>
<summary><b>8 resources</b></summary>

- 🟢 [LibriSpeech ASR Corpus](https://www.openslr.org/12): ~1,000 hours of English audiobooks; nearly every ASR paper benchmarks against it.
- 🟢 [Mozilla Common Voice](https://commonvoice.mozilla.org/): Crowdsourced multilingual dataset (295 languages in v27.0, CC0); the easiest legal way to fine-tune ASR.
- 🟢 [Common Voice on Mozilla Data Collective](https://mozilladatacollective.com/organization/cmfh0j9o10006ns07jq45h7xk): The official home of Common Voice downloads since October 2025 (Scripted Speech 27.0 and Spontaneous Speech 5.0), via browser, API, or a Python SDK; free account required.
- 🟢 [LJSpeech Dataset](https://keithito.com/LJ-Speech-Dataset/): ~24 hours of single-speaker English audio; baseline corpus for Tacotron 2 and VITS.
- 🟡 [VCTK Corpus](https://datashare.ed.ac.uk/handle/10283/3443): ~110 English speakers with diverse accents; widely used for multi-speaker TTS.
- 🟡 [VoxCeleb (Oxford VGG)](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/): Million-utterance "in the wild" dataset for speaker identification and verification.
- 🟡 [TurnBench](https://github.com/SesameAILabs/turnbench): Hand-labeled benchmark for end-of-turn and interruption detection (August 2026), with a 30 h two-channel test set (154 conversations, 106 speakers) and a 104 h training set, scored across 14 systems; the data is non-commercial.
- 🟢 [Coval Voice AI Benchmarks](https://benchmarks.coval.ai/): Continuously updated, reproducible STT, TTS, and speech-to-speech latency and accuracy benchmarks on call-like audio across about 40 providers, with open code; note the commercial author.

</details>

## 📄 13. Beginner-accessible research papers

These are the **landmark papers behind the models you'll actually use**. Read the Whisper and Common Voice papers first: they're unusually approachable.

<details>
<summary><b>12 resources</b></summary>

- 🟡 [Whisper: Robust Speech Recognition via Large-Scale Weak Supervision (2022)](https://arxiv.org/abs/2212.04356): Behind the most popular open ASR model; unusually clear prose for an ML paper.
- 🟢 [HuggingFace Whisper fine-tuning blog (companion)](https://huggingface.co/blog/fine-tune-whisper): Hands-on walkthrough that lets you "feel" the Whisper paper in code.
- 🟡 [VITS: Conditional VAE with Adversarial Learning for End-to-End TTS (2021)](https://arxiv.org/abs/2106.06103): The single-stage TTS model behind many open-source voice cloners.
- 🟡 [Tacotron 2: Natural TTS Synthesis (2017)](https://arxiv.org/abs/1712.05884): Landmark seq2seq + WaveNet-vocoder paper that made neural TTS sound natural.
- 🟡 [Conformer: Convolution-augmented Transformer for ASR (2020)](https://arxiv.org/abs/2005.08100): The architecture inside NVIDIA Parakeet, Canary, and many leaderboard models.
- 🟡 [wav2vec 2.0: Self-Supervised Learning of Speech Representations (2020)](https://arxiv.org/abs/2006.11477): Showed that pretraining on unlabeled audio drastically reduces labeled-data needs.
- 🟢 [Common Voice: A Massively-Multilingual Speech Corpus (2020)](https://arxiv.org/abs/1912.06670): Short, accessible paper describing how Common Voice is built and validated.
- 🔴 [Moshi: A Speech-Text Foundation Model for Real-Time Dialogue (2024)](https://arxiv.org/abs/2410.00037): The first real-time full-duplex spoken LLM; introduces the Mimi codec and the "Inner Monologue" method (time-aligned text before audio tokens).
- 🟡 [Open ASR Leaderboard preprint (2025)](https://arxiv.org/abs/2510.06961): Reproducible benchmark of 60+ ASR models across 11 datasets; the modern landscape map.
- 🟡 [Full-Duplex-Bench: Evaluating Full-Duplex Spoken Dialogue Models on Turn-Taking (2025)](https://arxiv.org/abs/2503.04721): A reproducible benchmark for interruption handling and turn-taking in speech-to-speech models.
- 🟡 [A Frontend-Backend Architecture for Tool Calls in Full-Duplex Speech Models (2026)](https://arxiv.org/abs/2609.19334): A duplex voice model hands tool calls to a text LLM backend and speaks the result, keeping turn-taking and interruption handling intact.
- 🟡 [Full-Duplex-Bench-v3: Tool Use Under Real-World Disfluency (2026)](https://arxiv.org/abs/2604.04847): Tests GPT-Realtime, Gemini Live, Grok, Ultravox, and a cascaded pipeline on multi-step tool calls with real human speech; self-corrections and multi-step reasoning remain the most consistent failures.

</details>

## ✅ 14. Evaluation and testing

You can't ship what you can't measure. **Voice-agent evaluation is fundamentally probabilistic**: a single transcript can pass and fail across runs, so simulation and statistics matter more than fixed test cases.

<details>
<summary><b>15 resources</b></summary>

- 🟢 [Coval: Voice AI Testing Platform](https://www.coval.ai/): Defines the core voice-agent metrics: TTFB, WER, resolution rate, simulated accents, and interruptions.
- 🟢 [Coval: How to Evaluate Voice Agents (Practical Guide)](https://www.coval.ai/blog/how-to-evaluate-voice-agents-a-practical-guide-to-testing-and-quality-assurance): One of the most cited 2025 guides on probabilistic vs deterministic evaluation.
- 🟢 [Cekura: Metrics Overview](https://docs.cekura.ai/documentation/key-concepts/metrics/overview): Predefined metrics, instruction-following checks, and simulation framework.
- 🟡 [Cekura: Performance Testing for Voice Agents](https://www.cekura.ai/blogs/performance-testing-voice-agents-practical-guide-cekura): Practical 2025 guide on multi-turn simulation and edge-case generation.
- 🟡 [Hamming AI](https://hamming.ai/): Production-focused QA platform with simulation, load testing, and 50+ metrics.
- 🟡 [Hamming: Voice Agent Evaluation Metrics Guide](https://hamming.ai/resources/voice-agent-evaluation-metrics-guide): Reference of latency percentiles, WER, MOS-style quality, and task completion with formulas.
- 🟡 [LiveKit: Understand and Improve Agent Latency](https://livekit.com/blog/understand-and-improve-agent-latency): Per-turn latency metrics (e2e, LLM TTFT, TTS TTFB) and where to optimize.
- 🟢 [Twilio: How Do You Know if Your Voice AI Agents Are Working?](https://www.twilio.com/en-us/blog/developers/evaluating-voice-ai-agents): 2025 guide arguing for business-outcome metrics over raw WER/latency; note the commercial author.
- 🟡 [Future AGI](https://github.com/future-agi/future-agi): Open-source platform to simulate, evaluate, trace, guardrail, and optimize voice and AI agent apps in one feedback loop, with persona-driven simulation (through its Simulate SDK) and 50+ eval metrics.
- 🟡 [Roark](https://roark.ai/): Voice-AI QA and observability (YC W25) that turns failed production calls into replayable regression tests.
- 🟡 [hotato](https://github.com/attenlabs/hotato): Open-source (MIT) offline tester for two-channel call recordings that finds talk-overs and missed interruptions, suggests the Vapi, Retell, LiveKit or Pipecat setting to change, and pins each one as a CI test; note the commercial author.
- 🟡 [Cekura for Agents (MCP server)](https://www.cekura.ai/blogs/cekura-for-agents): MCP server that lets coding agents (Claude Code, Cursor, Codex) trigger and schedule voice-agent test runs.
- 🟡 [EVA (ServiceNow)](https://github.com/ServiceNow/eva): Open-source bot-to-bot framework that scores cascaded and speech-to-speech voice agents on accuracy and experience across 213 enterprise scenarios; none of the 12 systems tested clears 0.5 on both; note the commercial author.
- 🟡 [LiveKit Agent Simulations](https://docs.livekit.io/testing/simulations/): Runs an agent against LLM-driven simulated users that follow a scenario, in text mode on every commit or audio mode before release, and returns a pass or fail verdict with the transcript; in beta on LiveKit Cloud, note the commercial author.
- 🟡 [Noveum: Voice Agent Testing Sample Size](https://noveum.ai/en/blog/zero-failures-voice-agent-test-sample-size): How many test calls a release needs, with exact binomial bounds for zero-failure runs, a chart, and runnable Python; note the commercial author.

</details>

## 🚀 15. Production, deployment, and scaling

Real production voice infrastructure is **the hardest unsolved problem in this space**. Read these before quoting anyone a per-minute price.

<details>
<summary><b>11 resources</b></summary>

- 🟡 [LiveKit: Deploy and scale agents on LiveKit Cloud](https://livekit.com/blog/deploy-and-scale-agents-on-livekit-cloud/): Real-world write-up on stateful load balancing, autoscaling, and warm pools.
- 🟡 [LiveKit: Why You Shouldn't Build Voice Agents Directly on Model APIs](https://livekit.com/blog/real-time-voice-agents-vs-model-apis): Honest breakdown of what raw model APIs don't give you.
- 🟡 [Latent Space: OpenAI Realtime API: The Missing Manual (2024)](https://www.latent.space/p/realtime-api): Field-tested guide from Pipecat's creator on Realtime API production realities; written for the 2024 preview, but its lessons on state, interruptions, and cost still apply.
- 🟡 [TWIML: Building Voice AI Agents That Don't Suck (Kwindla Kramer)](https://twimlai.com/podcast/twimlai/building-voice-ai-agents-that-dont-suck): One-hour discussion on real production architecture and turn-taking.
- 🟡 [AWS: Voice Agents with Pipecat and Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/building-intelligent-ai-voice-agents-with-pipecat-and-amazon-bedrock-part-1/): Full architecture walkthrough including latency optimization and Nova Sonic.
- 🟢 [Deepgram: STT API Pricing Breakdown](https://deepgram.com/learn/speech-to-text-api-pricing-breakdown-2025): Vendor-by-vendor per-minute economics: required reading before signing any contract.
- 🟡 [Sierra: Shipping and Scaling AI Agents](https://sierra.ai/blog/shipping-and-scaling-ai-agents): Case-study on Sonos, SiriusXM, and OluKai voice deployments.
- 🟡 [Sierra: Constellation of Models](https://sierra.ai/blog/constellation-of-models): How a leading CX company composes 15+ models per agent.
- 🟢 [LiveKit Agent Observability](https://livekit.com/products/agent-observability): Built-in tracing, transcripts, and per-stage latency for LiveKit Cloud.
- 🟡 [LiveKit: OpenTelemetry Traces](https://docs.livekit.io/testing/observability/tracing/): Exports each agent session's spans (turns, STT/LLM/TTS stages, tool calls) to any OTLP backend, with a Langfuse walkthrough; note the commercial author.
- 🟡 [Agnost AI](https://agnost.ai/): Production monitoring for voice agents that reads LiveKit Agents OpenTelemetry traces (plus Vapi, Retell, and Telnyx), flags failed calls and broken tool calls, and alerts in Slack; has a free tier; note the commercial author.

</details>

## ⚖️ 16. Ethics, safety, and regulation

If you're shipping a voice agent in 2026, **disclosure and consent are no longer optional**. EU AI Act Article 50 has applied since 2 August 2026, and the FCC treats AI voices as artificial under the TCPA.

<details>
<summary><b>13 resources</b></summary>

- 🟢 [FCC: AI-Generated Voices in Robocalls Illegal (Feb 2024)](https://www.fcc.gov/document/fcc-makes-ai-generated-voices-robocalls-illegal): The landmark TCPA ruling every U.S. voice-agent dev must read.
- 🟡 [FCC: Proposed AI-Generated Call Disclosure Rules (Federal Register, Sept 2024)](https://www.govinfo.gov/content/pkg/FR-2024-09-10/html/2024-19028.htm): Would require callers to say at the start of each call that it uses AI; still only a proposal (the FCC's regulatory agenda lists its next step as undetermined, and no final rule had been published as of December 2026), so plan for it but don't cite it as law.
- 🟡 [EU AI Act: Article 50 (Transparency for Deepfakes & AI Interactions)](https://artificialintelligenceact.eu/article/50/): Authoritative text of EU disclosure rules; the obligations have applied since 2 August 2026 (the only grace period, for the Article 50(2) machine-readable marking duty on generative systems already on the market, ended on 2 December 2026).
- 🟡 [European Commission: Guidelines on Article 50 Transparency Obligations](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems): Official non-binding guidelines (20 July 2026) on when users must be told they are talking to an AI, how to mark synthetic audio, and how to label deep fakes.
- 🟡 [European Commission: Code of Practice on AI-Generated Content](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content): Official EU implementation guidance on watermarking and labelling; the finalized Code was published on 10 June 2026.
- 🟡 [Digital Omnibus on AI: Regulation (EU) 2026/1744 (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng): In force since 27 July 2026; delays high-risk AI Act obligations to 2027 and 2028 but leaves the Article 50 disclosure rules on their 2 August 2026 schedule.
- 🟢 [FTC: Approaches to Address AI-Enabled Voice Cloning](https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2024/04/approaches-address-ai-enabled-voice-cloning): Plain-English summary of the Voice Cloning Challenge winners and Impersonation Rule.
- 🟢 [FTC: Proposed Rule on AI Impersonation of Individuals (Feb 2024)](https://www.ftc.gov/news-events/news/press-releases/2024/02/ftc-proposes-new-protections-combat-ai-impersonation-individuals): Direct source on U.S. impersonation-fraud rules covering AI deepfakes.
- 🟢 [Pindrop: Voice Intelligence & Security Report](https://www.pindrop.com/research/report/voice-intelligence-security-report/): Industry report documenting the sharp rise in deepfake fraud attempts.
- 🟢 [Voice Cloning Ethics (CAMB.AI)](https://www.camb.ai/blog-post/voice-cloning-ethics-consent-deepfakes-responsible-ai-voice-use): Practical overview of consent frameworks, ELVIS Act, and EU AI Act.
- 🟢 [What Is SynthID, and Why Is ElevenLabs Using It? (ElevenLabs Docs)](https://elevenlabs.io/docs/help-center/legal/audio-detector/what-is-synth-id-and-why-is-eleven-labs-using-it): ElevenLabs adopts Google DeepMind's inaudible SynthID watermark across generated audio and ships a free public Audio Detector.
- 🟡 [NCLC: Top Six TCPA/Robocall Developments 2024/2025](https://library.nclc.org/article/top-six-tcparobocall-developments-20242025): Consumer-protection lens on what's actually being enforced.
- 🟡 [Velma Deepfake Detect (Modulate)](https://www.modulate.ai/api/deepfake-detection-model): Synthetic voice detection API for batch and streaming audio; ranked first on Hugging Face's Speech Deepfake Arena; note the commercial author.

</details>

## 📰 17. Blogs and newsletters

Subscribe to two or three to stay current: the field moves quickly.

<details>
<summary><b>9 resources</b></summary>

- [LiveKit Blog](https://livekit.com/blog/): Engineering deep-dives on WebRTC, agents framework releases, and production patterns.
- [Deepgram Learn](https://deepgram.com/learn): Tutorials on STT/TTS, voice agent design, evals, and pipeline architecture.
- [Cartesia Blog](https://cartesia.ai/blog): State-space TTS models, Sonic releases, and yearly "State of Voice AI" reports.
- [ElevenLabs Blog](https://elevenlabs.io/blog): Product and research announcements with implementation notes.
- [Daily.co Blog (Pipecat)](https://www.daily.co/blog/): Posts from Pipecat's maintainers (Daily has been part of Deepgram since October 2026) covering scaling and feature releases.
- [Voice AI & Voice Agents: An Illustrated Primer](https://voiceaiandvoiceagents.com/): Free, regularly-updated long-form primer.
- [Voice AI Space](https://www.voiceaispace.com/): Vendor-neutral hub for the voice AI ecosystem: a curated product and tool directory, the Voice AI Newsroom, tutorials and repos, a jobs board, and community meetups.
- [Voice AI Newsletter (Krisp)](https://voice-ai-newsletter.krisp.ai/): "Future of Voice AI" interview series with founders.
- [Voice AI Weekly (Vapi)](https://vapivoice.substack.com/): Weekly Substack rounding up news, products, and tools.

</details>

## 🎙️ 18. Podcasts

<details>
<summary><b>4 resources</b></summary>

- [Deepgram AI Minds](https://deepgram.com/podcast): Founder and builder interviews across the voice AI ecosystem.
- [The Future of Voice AI (Krisp)](https://podcasts.apple.com/us/podcast/the-future-of-voice-ai/id1809847184): Weekly founder interviews focused on enterprise voice AI architecture.
- [TWIML AI Podcast: voice episodes](https://podcasts.apple.com/us/podcast/building-voice-ai-agents-that-dont-suck-with-kwindla-kramer/id1116303051?i=1000717421464): Strong technical interviews; the Kwin Kramer episode is a great starting point.
- [This Week In Voice (Project Voice)](https://thisweekinvoice.substack.com/): News-roundtable format covering conversational AI.

</details>

## 💬 19. Communities

<details>
<summary><b>9 resources</b></summary>

- [LiveKit Community Slack](https://livekit.io/join-slack): Direct access to maintainers and other agent builders.
- [Pipecat Discord](https://discord.com/invite/pipecat): Active community with weekly office hours; invite link from the homepage.
- [HuggingFace Discord: #ml-for-audio-and-speech](https://hf.co/join/discord): 200k-member server with strong audio/speech channels.
- [Vapi Discord](https://discord.vapi.ai/): Builder community for Vapi voice agents; invite from the homepage.
- [Retell AI Community](https://community.retellai.com/): Forum for Retell developers building phone-call voice agents.
- [ElevenLabs Discord](https://discord.gg/elevenlabs): Large TTS, voice cloning, and Conversational AI community with daily help threads.
- [Deepgram Discord](https://discord.com/invite/deepgram): STT/TTS/Voice Agent API support and build-with-us threads.
- [Reddit: r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/): Active threads on local Whisper/Parakeet, on-device TTS, and end-to-end voice stacks.
- [Reddit: r/AI_Agents](https://www.reddit.com/r/AI_Agents/): General AI-agent community where voice topics surface frequently.

</details>

## 📅 20. Conferences and events

<details>
<summary><b>6 resources</b></summary>

- [AI Engineer World's Fair](https://www.ai.engineer/worldsfair): Biggest AI-engineering conference; the Voice track has hosted major launches from ElevenLabs, Vapi, LiveKit, Pipecat, and Cartesia. The 2026 edition ran 29 June - 2 July 2026 at Moscone West, San Francisco; session recordings post free to the AI Engineer YouTube channel.
- [AI Engineer YouTube channel](https://www.youtube.com/@aiDotEngineer): All World's Fair and Summit talks are posted free; the best library of recent voice-AI talks.
- [AI Engineer Summit Online 2025: Voice playlist](https://www.youtube.com/playlist?list=PLcfpQ4tk2k0VetQVGT1EqTbcr-qcgbfFs): Curated playlist including voice-track sessions from leading labs.
- [AIEWF 2026 Trends (Latent Space)](https://www.latent.space/p/aiewf26trends): Written recap of the five trends that defined the 2026 World's Fair (29 June - 2 July, San Francisco).
- [AGENTIC AI Summit (Modev, formerly VOICE & AI)](https://gotoagentic.ai/): Long-running Modev voice conference, now broadened to agentic AI; a one-day event on 7 October 2026 at the Carahsoft Conference Center, Reston, Virginia.
- [Interspeech 2026](https://interspeech2026.org/): Top academic speech-science conference; intimidating but worth knowing, since most landmark papers debut here. Sydney, Australia, 27 September - 1 October 2026; Interspeech 2027 moves to São Paulo, Brazil (29 August - 2 September 2027).

</details>

## 🏆 21. Hackathons and competitions

<details>
<summary><b>3 resources</b></summary>

- 🟢 [ElevenHacks](https://hacks.elevenlabs.io/): A season of 11 weekly themed hackathons (spring 2026, $240K+ in prizes); the archive of briefs and winning projects is a good source of voice-agent project ideas.
- 🟢 [lablab.ai AI Hackathons](https://lablab.ai/event): Continuous calendar of short online hackathons frequently sponsored by voice-AI vendors.
- 🟢 [Devpost: Voice AI Hackathons](https://devpost.com/hackathons?search=voice+ai): Centralized search for active voice-AI hackathons; the best way to find what's open right now.

</details>

---

## Suggested learning path

1. **Week 1: Foundations:** Read the LiveKit pipeline post and Voice AI Illustrated Primer (sections 1, 8).
2. **Week 2: First agent:** Finish the LiveKit _or_ Pipecat quickstart end-to-end (sections 2, 10).
3. **Week 3: Components:** Swap STT, TTS, and LLM providers; benchmark latency (sections 3, 4, 5).
4. **Week 4: Turn-taking, audio cleanup & telephony:** Add Silero VAD, a turn detector, and a speech-enhancement pass; connect a SIP trunk (sections 6, 7, 9).
5. **Week 5: Production:** Add evaluation, observability, and read the FCC/EU AI Act material (sections 14, 15, 16).
6. **Ongoing:** Subscribe to two newsletters, follow Voice AI Space, and join the Voice AI community on [LinkedIn group](https://www.linkedin.com/groups/14269127/) (sections 17, 18, 19).

## Contributing

Pull requests welcome. Resources must be **active in the last 12 months**, **accessible to developers**, and **vendor-neutral or clearly labeled** when authored by a commercial party. Open an issue to suggest additions or removals. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution guide.

## ⭐ Stargazers and contributors

[![Star History Chart](https://star-history.dera.page/svg?repos=mahimairaja/voiceai&type=Date)](https://star-history.dera.page/#mahimairaja/voiceai&Date)

<a href="https://github.com/mahimairaja/voiceai/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=mahimairaja/voiceai&max=40&columns=10&anon=0" alt="Contributors" />
</a>

## 📜 License

[MIT](LICENSE). Fork it, ship it.
