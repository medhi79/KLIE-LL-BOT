# KLIE (KLIE LL-Bot)

**Offline-first Android application for Modern Hills Karbi learning, translation, voice, and vision.**

KLIE (KLIE LL-Bot) is an experimental, non-commercial educational application for learning, preserving, and using Modern Hills Karbi (`mjw`), alongside isolated offline Indic translation, English-first conversational voice, and on-device camera-based assistance.

> **Community Notice:** The Karbi language belongs to the Karbi community, not to any individual or project. KLIE's original code, assets, and Karbi learning data are shared for personal learning, research, and non-commercial educational use only. See [LICENSE](https://www.google.com/search?q=LICENSE) and [THIRD\_PARTY\_NOTICES.md](https://www.google.com/search?q=THIRD_PARTY_NOTICES.md).

---

## Current Build Highlights

Download the latest signed ARM64 APK from **[Releases](https://github.com/medhi79/KLIE-LL-BOT/releases)** and verify its SHA-256 checksum before installing.

- **Karbi Chat (Rule-Based, Zero Neural Karbi Generation):** Runs direct lookup (`V7` snapshot / `Language correction database`) first. When direct lookup cannot translate, tap **Use Last-Option Pipeline** for an English-first semantic + grammar-rule draft with a **Best-of-N candidate-scoring loop** and a **How this was translated** evidence trace (including runner-up candidate).
- **Indic Chat (Isolated Sidecar):** Offline translation across Indic languages using optional quantized IndicTrans2 INT8 ONNX models (`en↔indic` and `indic↔indic`).
- **Voice Chat:** English-first conversation with optional on-device `Qwen3.5-0.8B` GGUF (`llama.cpp`), speech recognition, and neural/system TTS.
- **Vision & OCR:** On-device Mirage object labels, detail crops, original-photo byte-preserving save (`Pictures/KLIE`), bundled Latin/Devanagari OCR, sentence-level Karbi translation via the shared Last-Option Pipeline, and English paragraph summaries.
- **Language Updates (OTA):** Cumulative signed JSON updates delivered from the public [`medhi79/KLIE-Karbi-OTA`](https://huggingface.co/datasets/medhi79/KLIE-Karbi-OTA) dataset (no Hugging Face token required). APK releases and language-data updates are separate.
- **Settings & Corrections:** Local `Language correction database`, companion language selector, offline model management, voice gender/speed controls, privacy, feedback, and third-party acknowledgements.

---

## Detailed System Architecture

KLIE enforces a strict isolation boundary between **deterministic Hills Karbi translation** and **optional neural sidecars** (IndicTrans2, Qwen3.5-0.8B, Mirage, and speech models). Neural models never generate Karbi translations.

```text
                         User Input (Text / Voice / Camera)
                                         │
          ┌──────────────────────────────┼──────────────────────────────┐
          ▼                              ▼                              ▼
   [Karbi Chat]                    [Indic Chat]                [Voice & Live Vision]
          │                              │                              │
          ▼                              ▼                              ▼
  1. Direct Lookup               IndicSidecarClient            Mirage Object Detection
     ├─ V7 Offline Snapshot       ├─ Offline packs/caches       + Latin/Devanagari OCR
     ├─ Verified Sentences        ├─ OnnxIndicEngine (INT8)     + Qwen3.5-0.8B (GGUF)
     └─ Language Correction DB    └─ Script transliteration    (English-first replies;
          │                              │                      calls Last-Option only
    ┌─────┴──────┐                       ▼                      when Karbi requested)
    │            │                Indic Output + TTS                    │
  Match       No Match                                                  │
    │            │                                                      │
    ▼            ▼ (User taps "Use Last-Option Pipeline")               │
  Verified   ┌──────────────────────────────────────────────────────────┘
  Karbi      ▼
  Reply   [Last-Option Pipeline — GeneralEnglishKarbiComposer.kt]
          ├─ Stage 1: English-First Semantic Analysis
          │    ├─ Contraction expansion (with & without apostrophes)
          │    ├─ Weather / dummy-"it" detection (drops "it" -> "La")
          │    ├─ Question detection (with & without "?")
          │    ├─ -ly adverb derivation & phrasal/idiom normalization
          │    └─ Subject / tense / aspect / mood / polarity framing
          ├─ Stage 2: Grounded Karbi Vocabulary & Rules Lookup
          │    ├─ tier1_karbi_lexicon.json (1,603 entries)
          │    ├─ klie_runtime.snapshot (1,718 en-karbi entries)
          │    ├─ klie_induced_templates.json (230 cleaned templates)
          │    └─ approved_grammar_rules.json (121 grammar rules)
          ├─ Stage 3: Best-of-N Candidate-Scoring Loop
          │    ├─ Generates candidate clauses from attested frames
          │    ├─ Bonuses for attested collocations (+50)
          │    ├─ Penalties for unseen words (-15) & dummy-"it"->"la" (-100)
          │    └─ Selects highest-scoring Karbi output + runner-up
          └─ Output: Experimental Karbi Draft + Warning
                     + "How this was translated" trace
```

### Core Pipeline Modules

| Layer | Component | Role |
| :--- | :--- | :--- |
| **Karbi Direct Lookup** | `V7` snapshot + `Language correction database` | Returns exact verified/source-backed matches first; fails closed when unverified. |
| **Karbi Last-Option** | `GeneralEnglishKarbiComposer.kt` | English-first semantic analysis, rule-based realization from approved assets, and Best-of-N candidate scoring with transparent runner-up trace. |
| **Data Assets** | `tier1_karbi_lexicon.json`, `approved_grammar_rules.json`, `klie_runtime.snapshot`, `klie_induced_templates.json` | Real source-backed Karbi lexicon (1,603 entries), grammar rules (121), runtime snapshot (1,718 `en-karbi` entries), and cleaned templates (230/232). |
| **Indic Sidecar** | `OnnxIndicEngine.kt` + `IndicSidecarClient` | Isolated INT8 ONNX inference (`indictrans2-en-indic`, `indictrans2-indic-en`, `indictrans2-indic-indic`) with Devanagari-to-Assamese/Bengali/Tamil post-processing and local caching. |
| **Local LLM (English)** | `Qwen3.5-0.8B` (`Q4_K_M` GGUF via `llama.cpp`) | Optional on-device English conversation and paragraph summarization. Never generates Karbi. |
| **Vision & OCR** | Mirage + Cactus + bundled OCR | Object labels, detail crops, original JPEG byte-preserving save, and Latin/Devanagari OCR (Bengali/Assamese-script OCR is not included). |
| **Speech (TTS / STT)** | Paradee-8M v1.3, Indic Tiny TTS Assamese, Phonon, IndicConformer, Android Speech APIs | Optional offline neural TTS with gender/speed controls; falls back to Android `TextToSpeech` / `SpeechRecognizer`. |
| **OTA Updates** | `medhi79/KLIE-Karbi-OTA` | Signed cumulative `karbi_update.json` feed for updating Karbi data without reinstalling the APK. |

### Hosted Models & Dataset (`medhi79`)

| Repository | Purpose | License |
| :--- | :--- | :--- |
| [`medhi79/klie-qwen35-0.8b-karbi-gguf`](https://huggingface.co/medhi79/klie-qwen35-0.8b-karbi-gguf) | On-device English conversation (`Q4_K_M`, 547 MB) | `apache-2.0` |
| [`medhi79/indictrans2-en-indic-int8-onnx`](https://huggingface.co/medhi79/indictrans2-en-indic-int8-onnx) | English → Indic translation (INT8 ONNX) | `mit` |
| [`medhi79/indictrans2-indic-en-int8-onnx`](https://huggingface.co/medhi79/indictrans2-indic-en-int8-onnx) | Indic → English translation (INT8 ONNX) | `mit` |
| [`medhi79/indictrans2-indic-indic-int8-onnx`](https://huggingface.co/medhi79/indictrans2-indic-indic-int8-onnx) | Indic → Indic translation (INT8 ONNX) | `mit` |
| [`medhi79/KLIE-Karbi-OTA`](https://huggingface.co/datasets/medhi79/KLIE-Karbi-OTA) | Signed Karbi OTA update feed (`en`, `mjw`) | `non-commercial-educational-use-only` |

---

## Requirements and Installation

- **OS:** Android 8.0 (API 26) or later (vision requires Android 9+; gallery saving requires Android 10+).
- **Architecture:** ARM64 APK (`com.karbi.llbot.experimental.voice21e`).
- **Offline Usage:** Designed to work offline after optional models are downloaded from the in-app model manager. Internet is required for downloads, OTA checks, external links, and any device speech provider that uses the network.
- **Updating:** Back up important app data and install over an existing build signed with the same certificate. Do not uninstall to force a signature conflict.

---

## Beta & Accuracy Notice

KLIE (KLIE LL-Bot) is in active beta development. Translations, grammar explanations, speech output, and image readings may contain errors—especially from the experimental **Last-Option Pipeline**. Use KLIE as a supplementary learning tool alongside native speakers, Karbi teachers, and trusted references. Submit corrections through the in-app **Language correction database** or the feedback option inside the app.

## Documentation & Licenses

- [LICENSE](https://www.google.com/search?q=LICENSE) — KLIE (KLIE LL-Bot) licensing scope notice
- [THIRD\_PARTY\_NOTICES.md](https://www.google.com/search?q=THIRD_PARTY_NOTICES.md) — full third-party component and model attributions
- [MIT\_LICENSE\_INDICTRANS2.txt](https://www.google.com/search?q=MIT_LICENSE_INDICTRANS2.txt) — upstream AI4Bharat IndicTrans2 MIT license
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — earlier baseline architecture notes
- [KLIE\_V7\_INTEGRATION.md](https://www.google.com/search?q=KLIE_V7_INTEGRATION.md) — V7 offline snapshot integration notes
