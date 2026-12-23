# KLIE R90.7 Beta — Last-Option and Vision response correction

## Karbi Chat
- Keep verified/source-backed lookup first; Last-Option remains an explicit action in Karbi Chat.
- Repair which-object questions using the existing "which + noun + focus" example. An academic stream is not a watercourse. If its Karbi equivalent is unresolved, retain the English noun rather than omitting it.
- A coverage gate rejects legacy grammar results that silently drop source question words, arguments, tense, or modifiers. The meaning-first composer and supported partial-noun frames run before that legacy path.
- Compact sentence-specific explanations show the intended meaning, actual word choices and applied grammar; no long rule definitions or duplicated companion text.
- Add explicit reverse fallback for simple supported Karbi clauses. For incomplete passages, display a clearly marked partial vocabulary reading with unresolved Karbi words in brackets. This is not a fluent or verified translation.

## Vision and OCR
- Direct identity questions select the salient Mirage subject, e.g. a fire or a plant. The detailed raw observations remain available separately. Reduce overlapping detection labels in the display copy while keeping the original file and all raw candidate rows.
- Recognize photo-text translation, language identification, OCR reading, and summary as separate intents. Use the shared Last-Option translator for explicit OCR requests involving Karbi in either direction.
- Rejoin wrapped OCR lines into sentences and retain headings. Show incomplete and experimental sections honestly instead of repeating a generic failure for every photographed line.
- English OCR summaries use bounded offline text extraction; when the installed Qwen model is ready, an optional short experimental synthesis is checked against OCR evidence, with extractive fallback. No new cloud service or model download is required for extraction.

## Preserved and limitations
Preserve the R90.6 signed OTA, model files, native Mirage worker, Latin/Devanagari OCR, photo viewer, original-byte save, speech, Indic translation, app signing identity, third-party notices and privacy behavior. No Gemini Live. Karbi is a low-resource language: unknown words and complex morphology can still prevent complete translation; native-speaker review remains necessary. Mirage cannot certify object identities or species; OCR and summaries can be wrong. Bengali/Assamese-script OCR is not included. Local source and pure-Kotlin regression checks are not a signed Android build or device QA; complete both before release publication.
