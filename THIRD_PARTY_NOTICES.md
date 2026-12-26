KLIE (KLIE LL-Bot) — Third-Party Notices and Acknowledgements
​KLIE (KLIE LL-Bot) acknowledges the researchers, developers, organizations, language educators, and community contributors whose work supports this application. All third-party software, models, datasets, and associated resources remain subject to their respective licenses and copyright notices.
​Scope Notice: The Karbi language belongs to the Karbi community, not to any individual or project. These notices apply only to the third-party components listed below; they do not grant a license to KLIE (KLIE LL-Bot)'s own source code, assets, or Karbi learning data (see LICENSE).
​Translation and Language Models
​IndicTrans2 (Translation Sidecar)
​Contributors: AI4Bharat, IIT Madras, and contributors
​License: MIT License (see MIT_LICENSE_INDICTRANS2.txt)
​Upstream: https://github.com/AI4Bharat/IndicTrans2
​Mirrors Used (not official AI4Bharat releases):
​medhi79/indictrans2-en-indic-int8-onnx — based on ai4bharat/indictrans2-en-indic-dist-200M (legacy export; exact conversion tool/revision confirmation and redistribution review noted in model card).
​medhi79/indictrans2-indic-en-int8-onnx — based on ai4bharat/indictrans2-indic-en-dist-200M via hari31416/indictrans2-indic-en-dist-200M-ONNX-int8 (revision a7ecdc0ba73148c6e1d051ca372332471d8aff4f).
​medhi79/indictrans2-indic-indic-int8-onnx — based on ai4bharat/indictrans2-indic-indic-dist-320M via hari31416/indictrans2-indic-indic-dist-320M-ONNX-int8 (revision b04956dee2f2a3e06e44bf09f8d654a6b81af99a).
​Qwen3.5-0.8B
​Contributors: Qwen Team / Alibaba Cloud
​License: Apache-2.0
​Upstream: https://huggingface.co/Qwen/Qwen3.5-0.8B
​Mirror Used: medhi79/klie-qwen35-0.8b-karbi-gguf (Q4_K_M, 547 MB quantized GGUF for on-device inference via llama.cpp; full Apache-2.0 LICENSE retained).
​Mirage and Cactus
​Contributors: Cactus Compute and contributors
​License: Apache-2.0
​Upstream: https://huggingface.co/Cactus-Compute/mirage
​Usage: On-device image identification.
​llama.cpp
​Contributors: ggml-org and contributors
​License: MIT License
​Upstream: https://github.com/ggml-org/llama.cpp
​Usage: Local language-model inference.
​Speech Models and Platform APIs
​Paradee-8M v1.3
​Contributors: Sahil Mahendrakar and Kokoro-82M contributors
​License: Apache-2.0
​Upstream: https://huggingface.co/sahilmahendrakar/Paradee-8M-v1.3 | https://github.com/sahilmahendrakar/paradee
​Usage: Lightweight speech synthesis. Karbi playback is experimental phonetic use, not a native Karbi voice.
​Indic Tiny TTS — Assamese
​Contributors: Sulabh Katiyar; AI4Bharat Rasa dataset contributors (Praveen Srinivasa Varadhan, Ashwin Sankar, Giri Raju, Mitesh M. Khapra, and contributors)
​License: CC BY 4.0 (weights); MIT (code); Matcha-TTS and Vocos upstream notices retained
​Upstream: https://huggingface.co/sulabhkatiyar/indic-tiny-tts-assamese | https://huggingface.co/datasets/ai4bharat/Rasa
​Phonon
​Contributors: Gradium and contributors
​License: MIT OR Apache-2.0 (runtime); Apache-2.0 (English weights); CC BY-NC 4.0 (optional Hindi checkpoint — non-commercial only)
​Upstream: https://github.com/gradium-ai/xn-ptts
​Assamese Speech Recognition (IndicConformer / sherpa-onnx)
​Contributors: IndicConformer / sherpa-onnx export contributors (parismitaglobalsolutions)
​License: Exact export license pending confirmation — verify upstream model terms and conversion provenance before redistribution.
​Upstream: https://huggingface.co/parismitaglobalsolutions/indicconformer-sherpa-onnx
​Android STT / TTS
​Provider: Android platform APIs (SpeechRecognizer, TextToSpeech)
​Terms: Subject to device speech provider and installed language-pack terms. No separately distributed STT model.
​Docs: https://developer.android.com/reference/android/speech/SpeechRecognizer | https://developer.android.com/reference/android/speech/tts/TextToSpeech
​Runtime and Android Libraries
​ONNX Runtime: Microsoft and contributors — MIT License (https://github.com/microsoft/onnxruntime/blob/main/LICENSE)
​AndroidX / Jetpack Compose: Android Open Source Project — Apache-2.0 (https://developer.android.com/jetpack/androidx)
​Java Native Access (JNA): JNA contributors — Apache-2.0 OR LGPL-2.1 (https://github.com/java-native-access/jna)
​OTA Update Dataset
​medhi79/KLIE-Karbi-OTA: https://huggingface.co/datasets/medhi79/KLIE-Karbi-OTA (en, mjw) — non-commercial educational use only within KLIE (KLIE LL-Bot).
​Language Resources and Community
​Special appreciation is extended to Karbi language teachers, native speakers, researchers, authors, and community contributors who support the learning and preservation of the Karbi language. Community contributions remain subject to their respective rights and permissions. Experimental output is not teacher-verified.
​Rights and Disclaimer
​Third-party rights remain with their respective owners. Inclusion in KLIE (KLIE LL-Bot) does not imply affiliation or endorsement. This notice file does not replace the full text of any upstream license.
