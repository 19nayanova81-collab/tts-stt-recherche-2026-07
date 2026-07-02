# TTS/STT Neuigkeiten & Tools – Juli 2026 (bewertete Übersicht)

Fokus: deutsche Sprache, lokale/latenzarme Ausführung, Integration in Pipelines.  
Recherchezeitraum: Juni/Juli 2026 (letzte 4–6 Wochen).

## TL;DR Empfehlungen
- **Lokale deutsche TTS (schnell, ressourcenschonend):** Kokoro-82M mit deutschen Voicepacks / Piper mit `de_DE-*`-Stimmen
- **Lokale deutsche STT (schnell, Home-Assistant-tauglich):** faster-whisper / wyoming-faster-whisper oder whisper.cpp (Apple Silicon / Intel GPU)
- **STT-Qualität + Diarisierung:** WhisperX
- **Cloud-API, Voice-Cloning, Emotion:** Cartesia Sonic-3, Orpheus-TTS

---

## TTS-Tools

| Tool | Typ | Neuigkeit (Juni/Juli 2026) | Stärken | Einschätzung |
|------|-----|---------------------------|---------|--------------|
| **Kokoro-82M** | Lokales TTS-Modell (82 M Params) | Deutsche Voicepacks/ONNX-Portierungen im Juni aktiv (z. B. `Kokoro-82M-ONNX-German-Martin`, `kikiri-tts` Finetuning-Rezept) | Extrem klein & schnell, Apache-2.0, ONNX, Home-Assistant-Wyoming-Bridge verfügbar | **Empfohlen ++** für lokale, latenzarme deutsche TTS |
| **Piper** | Lokales neuronales TTS | Stabil; viele deutsche Stimmen (`de_DE-thorsten`, `kerstin`, `ramona`, `mls`, …); OpenMandriva-Pakete aktuell | Sehr einfach, schnell, gute Wyoming-Integration, gut für Home Assistant | **Empfohlen ++** Baseline für lokale deutsche TTS |
| **CrispTTS** | CLI-Wrapper für mehrere TTS | Letztes Update Juni 2026; sammelt Piper, Orpheus, OuteTTS, Kokoro, CSM, Edge, Coqui, Kartoffelbox | Praktisch zum Vergleichen/Voice-Cloning; besonders für Deutsch ausgelegt | **Interessant +** als Abstraktionsebene |
| **Orpheus-TTS** (Canopy Labs) | TTS mit Emotion/Voice-Cloning | Wird in CrispTTS & Benchmarks mit deutscher Stimme (Orpheus DE) genutzt | Sehr natürlich, emotionale Tags, Zero-Shot-Voice-Cloning | **Interessant +**, aber GPU-lastig / oft cloud |
| **BookVoice-AI** | Audiobook-Studio | Juni 2026 released; EPUB → Hörbuch mit Voice-Cloning; unterstützt Deutsch | End-to-End-Workflow für lange deutsche Texte | **Beachten ~** für Content-Produktion |
| **OuteTTS** | Kleines lokales TTS | Via CrispTTS nutzbar; junge, leichtgewichtige Alternative | Simpler Aufbau, geeignet für Edge/Embedded | **Beachten ~** |
| **German TTS Modal Benchmark** | Benchmark-Sammlung | Mai 2026: Piper / MMS / XTTS-v2 / Orpheus DE mit Latenzen & Samples | Gut, um objektiv deutsche Modelle zu vergleichen | **Nutzbar ~** als Entscheidungshilfe |
| **Cartesia Sonic-3 / Sonic-2** | Cloud-API-TTS | Home-Assistant-Integration mit 660 Stimmen / 42 Sprachen (Juni aktiv) | Sehr hohe Qualität, Echtzeit, viele Sprachen | **Interessant +** wenn Cloud/Preis akzeptabel |
| **XTTS-v2** (Coqui) | Voice-Cloning TTS | Weiterhin Referenz für Voice-Cloning; im deutschen Benchmark enthalten | Gutes Voice-Cloning, open-weight | **Beachten ~** – Coqui-Projekt eingeschlafen |
| **StyleTTS2 / Bark / Fish Speech** | Generative/Style-TTS | Keine relevanten deutschen Neuigkeiten der letzten Wochen | Stark für Englisch/Mehrsprachigkeit | **Nicht priorisieren** für reine deutsche Lokallösung |
| **ElevenLabs Open-Weights** | Cloud/API | Keine nachweisbaren Open-Weight-Releases Juni/Juli 2026 | API-Qualität führend | **Nicht für lokale Pipelines geeignet** |

---

## STT-Tools

| Tool | Typ | Neuigkeit (Juni/Juli 2026) | Stärken | Einschätzung |
|------|-----|---------------------------|---------|--------------|
| **faster-whisper** (SYSTRAN) | Whisper-Portierung (CTranslate2) | `wyoming-faster-whisper` wurde am 1. Juli 2026 aktualisiert (VAD, FunASR-Backend, Parakeet-Support) | Sehr schnell, viele Modelle, gute deutsche Ergebnisse, Wyoming/Home Assistant ready | **Empfohlen ++** für lokale STT-Pipelines |
| **whisper.cpp** | C/C++-Whisper | `wyoming-whisper-intel-gpu` (Juni 2026) ermöglicht ~3 s deutsche Sprachbefehle auf Intel Iris Xe/Arc | Extrem breite Hardwareunterstützung, Edge, Apple Silicon, Intel GPU | **Empfohlen ++** für Embedded/Apple/Intel |
| **Whisper large-v3-turbo** (OpenAI) | Whisper-Modell | Bleibt Standard für schnelle hochwertige STT; viele lokale Wrapper (Realtime, Whisper-Input, MLX) | Deutlich schneller als large-v3, fast gleiche Qualität | **Empfohlen ++** als Modellwahl innerhalb faster-whisper/whisper.cpp |
| **NVIDIA Parakeet / Canary** | NeMo-STT | Viele neue lokale Wrapper: `parakeet-cli`, `parakeet-stt`, `dictee`, `swictation`, `ParaSTT` | NVIDIA-optimiert, sehr schnell, gute Multilingual-Werte | **Empfohlen ++** wenn NVIDIA-GPU verfügbar |
| **WhisperX** | ASR + Diarisierung | Wenig Release-Aktivität, aber weiterhin State-of-the-Art für Wort-Timestamps + Speaker-Diarization | Beste Wahl für Transkription mit mehreren Sprechern | **Empfohlen ++** für Meeting-Transkription |
| **MLX Whisper** | Apple-Silicon-Whisper | `meeting-transcriber` (Schweizerdeutsch), `audio2text` für M1/M2/M3 | Extrem schnell auf Apple Silicon | **Interessant +** für reine macOS-Pipelines |
| **wyoming-parakeet-silero-wrapper** | Wyoming-Wrapper | Drop-in-Ersatz für faster-whisper in Home Assistant | Ermöglicht Parakeet/Silero in HA Voice Pipeline | **Interessant +** für HA-Integration |
| **Nova-2 / Deepgram** | Cloud-API | Nicht explizit neu in den letzten 4–6 Wochen recherchiert; weiterhin cloud-first | Sehr gute Echtzeit-Qualität | **Cloud-Alternative**, nicht lokal |

---

## Integrations- & Pipeline-Relevanz

- **Home Assistant Voice Pipeline:** `wyoming-faster-whisper` + `wyoming-piper` bzw. `wyoming-kokoro` sind die aktuellsten, lokal ausführbaren Kombinationen für deutschsprachige Sprachassistenten.
- **Alternative deutsche Lokallösung:** `Hannah` (Juni/Juli 2026 aktiv) – lokaler, deutscher Smart-Home-Voice-Assistant, ioBroker-nativ.
- **Benchmark:** `german-tts-modal-benchmark` bietet Latenz- & Audio-Vergleiche für Piper, MMS, XTTS-v2, Orpheus DE.

---

## Hinweise zur Recherche
- Quellen: GitHub-Suche, Hugging Face, Projekt-Seiten/Readmes, Home-Assistant-Ökosystem.
- Keine exklusiven „Juni/Juli 2026“-Major-Releases bei den großen Basismodellen (Whisper, Piper, Bark, StyleTTS2) gefunden; die spannendste Bewegung passiert im **deutschen Kokoro-Ökosystem**, bei **Wyoming-Integrationen** und bei **NVIDIA Parakeet**.
- Für Cloud-APIs (ElevenLabs, Cartesia Sonic) gelten weiterhin Preis-/Datenschutzabwägungen.
