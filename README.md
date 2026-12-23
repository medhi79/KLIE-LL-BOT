# KLIE

**KLIE LL-BOT · R90.7 Beta · Offline-first Android application**

KLIE is an experimental educational application for learning, preserving and using Modern Hills Karbi. It includes Karbi and Indic translation, English-first conversational voice and on-device camera-based assistance.

## R90.7 Beta

The signed Last-Option and vision response beta is available in [KLIE R90.8 Beta](https://github.com/medhi79/KLIE-LL-BOT/releases/tag/v1.0.90.8-beta). Download the APK and verify its SHA-256 checksum before installation. The release is marked as a pre-release. The repository's existing source and older releases remain available for their respective versions. This README describes the new beta candidate.

- **Karbi Chat:** verified/source-backed lookup first; manual Last-Option preserves question words, arguments and available grammar. Unknown nouns may be retained explicitly. Compact sentence-specific explanations replace lengthy rule dumps.
- **Indic Chat:** offline translation for available IndicTrans2 language packs, with a companion language option.
- **Voice Chat:** English-first conversation, text input, available speech recognition and synthesis, and translation on request.
- **Vision:** raw Mirage object labels and direct subject identification, original-photo view and byte-preserving save, close-up OCR, sentence-level requested Karbi translation, and English paragraph summaries. Detailed observations are available separately.
- **Chat layout:** profile/settings and speaker controls float at the top corners; messages scroll underneath them. Chat tabs remain at the bottom.
- **Camera input:** the preview becomes compact when typing, the text composer remains visible, and tapping the voice control dismisses the keyboard. A typed or spoken question can use the active camera.
- **Language updates:** official signed OTA feed, custom HTTPS dataset file and local signed JSON import. Available retained releases appear in rollback history.
- **Settings:** Language correction database, Companion Language, offline model management, appearance, voice, privacy, feedback, About and acknowledgements.

## Installation and requirements

Use the signed R90.7 beta ARM64 APK when published in Releases. Android 8.0 (API 26) or later is required (vision needs Android 9+, and gallery saving needs Android 10+); model availability and performance depend on device hardware, storage, Android version and installed speech providers. Download optional models from the app's model management page. The app is designed for offline workflows after required models are installed. System speech providers may have their own network requirements. Internet is also needed for downloads, OTA checks and external links. Gemini Live is not included.

If updating an existing recent KLIE experimental build, back up important app data and install the APK as an update. Do not uninstall to resolve a signature conflict; contact the maintainer. The beta retains package `com.karbi.llbot.experimental.voice21e` and its existing signing certificate.

## Vision workflow

Capture or choose a photo. In chat, the detected view shows raw Mirage object names and boxes; select **Show original photo** to see an unmarked image. Tap a photo for the responsive, scrollable viewer. Tap a small object or text region, then choose **Identify / read selected area**. **Save original photo** copies the original camera/gallery bytes into Pictures/KLIE with a checksum check.

The original Mirage worker analyses the full image and bounded detail crops. Ask **What is this object?** for a short tentative identification, or **Describe this photo** for detailed observations. Labels in the preview are limited to reduce obstruction; the raw candidate details remain available.

The app reads actual Mirage text and bundled on-device Latin/Devanagari OCR. Ask **Translate this page into English** or **Translate this text into Karbi** to use the shared Last-Option when Karbi is involved. Wrapped OCR lines are joined into complete sentences; incomplete translations retain unknown words and mark limitations. Ask **Summarize the paragraph** to get extractive English highlights or an experimental Qwen summary when that local model is installed. Check numbers and text against the original. Number plate strings are candidates, not authenticated registrations. Bengali/Assamese-script OCR is not included. Camera JPEG is preserved, not sensor DNG.

## Karbi translation and community corrections

The default engine checks existing source-backed records. When it cannot translate, tap **Use Last-Option Pipeline** to request a meaning-first experimental result. It identifies sentence roles and tense, applies available Karbi vocabulary and grammar, and may retain an isolated unfamiliar noun in English. It should not echo an entire unsupported English sentence as a Karbi translation. Unsupported constructions may still fail. A partial reverse vocabulary reading is explicitly labelled and must not be treated as a complete English translation.

The Last-Option results are experimental and can be wrong. **How this was translated** gives the available evidence and uncertainties. Use Language correction database and feedback to submit corrections; native-speaker and teacher review is important.

The maintainer publishes cumulative signed language-data releases through the official [Karbi OTA dataset](https://huggingface.co/datasets/medhi79/KLIE-Karbi-OTA). Users need no Hugging Face access token for the public feed. APK releases and language-data updates are separate. A language-data update does not require a new APK.

## Development and beta notice

KLIE is in its beta and developmental stage. Although every effort is made to improve accuracy, translations, explanations, speech and image interpretations may contain mistakes. Use KLIE as a supplementary educational resource, and learn from native speakers, language teachers and reliable references. Corrections and suggestions are welcome. KLIE is intended to support language education and preservation, with respect for individuals, communities and cultures.

Language information is developed from reference resources, structured language knowledge, reviewed contributions and community updates. Community submissions and other materials remain subject to their applicable rights and permissions.

## Third-party licenses and acknowledgements

KLIE acknowledges Karbi language teachers, native speakers, researchers, authors and community contributors, as well as AI4Bharat/IndicTrans2, Qwen, Cactus Compute/Mirage, Gradium/Phonon, llama.cpp, Paradee and Kokoro contributors, Indic Tiny TTS and Rasa contributors, Speech Core, ONNX Runtime, AndroidX, and other upstream developers.

Component-specific terms and third-party notices apply. The app includes a separate **Third-party licenses and acknowledgements** page with available notices and source links. The existing repository's [IndicTrans2 MIT notice](MIT_LICENSE_INDICTRANS2.txt), [architecture documentation](ARCHITECTURE.md), and [V7 integration documentation](KLIE_V7_INTEGRATION.md) relate to earlier source versions. Some model conversion provenance and licensing details still require maintainer review before redistribution. Attribution and a beta disclaimer alone do not establish redistribution rights.

## Building and publishing

The current integrated beta is built from the maintainer's private, complete source archive using the R90.7 Google Colab notebook and existing Android signing identity. The public repository's earlier source is not the complete R90.7 build input. The cloud build verifies package, version, signer, preserved native files, and OTA public-key identity; it keeps private signing material and build archives separate from public release assets.

The GitHub release is a pre-release. Public release assets include the verified signed APK, its SHA-256 checksum, release notes and the relevant third-party notices. Previous releases remain intact. Private keys, passwords, unpublished source archives and model repositories are not uploaded.

## Feedback

Email: [klie.app.feedback@zohomail.com](mailto:klie.app.feedback@zohomail.com)  
GitHub: [medhi79/KLIE-LL-BOT](https://github.com/medhi79/KLIE-LL-BOT)
