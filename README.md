# Amit Bhakt

PM who builds and deploys. Focusing on real-time voice AI, telephony (SIP, PSTN, WhatsApp, WebRTC), and low-latency audio pipelines.

Creator of **[WAVoice](https://github.com/amitbhakt/wavoice)**

<picture>
  <img src="assets/voice-pipeline.svg" alt="Real-Time Voice AI Pipeline Architecture" width="100%">
</picture>

**What I work on**
- **Conversational AI Strategic Deployment**: Taking voice and AI agents from early architecture to scalable production rollouts
- **Prompt Engineering & System Architecture**: Persona steerability, dynamic context management, multi-turn state machines, and evaluation guardrails
- **System Integration & Telephony Ingress**: Bridging real-time protocols (SIP, PSTN, WhatsApp, WebRTC/SRTP) into AI agent runtimes
- **Real-Time Voice Pipelines**: Low-latency voice orchestration using [Pipecat](https://github.com/pipecat-ai/pipecat) and [LiveKit](https://github.com/livekit/agents)

---

### Projects

- **[WAVoice](https://github.com/amitbhakt/wavoice)** — Zero-friction pipeline for WhatsApp Voice AI. Bridges WhatsApp Calling to LiveKit Cloud or Pipecat over WebRTC in one command (`uv run wavoice livekit dev`).
- **[SplitCart](https://github.com/amitbhakt/splitcart)** — Collaborative cart building and split billing for flatmates.

---

### Pull Requests & Contributions

| Project | Impact & Capability | PRs |
|:---|:---|:---|
| **[idiap/sdialog](https://github.com/idiap/sdialog)** | **Native WhatsApp serving & faster dialogue graphs** — Added WhatsApp Cloud API serving with SQLite persistence; sped up `dialog2flow` utterance encoding and large-dataset clustering | [🟣 #135](https://github.com/idiap/sdialog/pull/135) · [🟣 #142](https://github.com/idiap/sdialog/pull/142) · [🟣 #143](https://github.com/idiap/sdialog/pull/143) |
| **[OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl)** | **Configurable sentence pause in Python & HTTP APIs** — Added `sentence_silence` to `SynthesisConfig` and `/synthesize`, unifying silence pacing across CLI, HTTP, and Python (v1.9.0) | [🟣 47d32c6](https://github.com/OHF-Voice/piper1-gpl/commit/47d32c6fdd8e2134d072090265521a5671333a1a) |
| **[dograh-hq/dograh](https://github.com/dograh-hq/dograh)** | **WhatsApp voice ingress & Sarvam AI integration** — Shipped inbound WhatsApp calling, Sarvam LLM routing, and Bulbul v4 Flash TTS support | [🟣 #732](https://github.com/dograh-hq/dograh/pull/732) · [🟣 #839](https://github.com/dograh-hq/dograh/pull/839) · [🟣 #909](https://github.com/dograh-hq/dograh/pull/909) |
| **[pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat)** | **Clean barge-in audio & shutdown reliability** — Fades in-flight playout audio on user interruption to prevent audio pops and resolves transport shutdown hangs | [🟢 #6260](https://github.com/pipecat-ai/pipecat/pull/6260) |
| **[idiap/coqui-ai-TTS](https://github.com/idiap/coqui-ai-TTS) & [Trainer](https://github.com/idiap/coqui-ai-Trainer)** | **XTTS fine-tuning reliability & loss masking** — Fixed conditioning prompt loss masking across batches and eliminated eval/file-lock crashes during speaker adaptation | [🟢 #602](https://github.com/idiap/coqui-ai-TTS/pull/602) · [🟣 #29](https://github.com/idiap/coqui-ai-Trainer/pull/29) · [🟣 #31](https://github.com/idiap/coqui-ai-Trainer/pull/31) |

<!-- prs_count starts -->
[![See all 22 contributions →](https://img.shields.io/badge/See_all_22_contributions_%E2%86%92-0969da?style=flat-square)](contributions.md)
<!-- prs_count ends -->

---

### Get in Touch

- **GitHub**: [@amitbhakt](https://github.com/amitbhakt)
- **Email**: [yashubhakt@gmail.com](mailto:yashubhakt@gmail.com)
