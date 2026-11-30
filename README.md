<div align="center">

# Pico

**A voice agent that runs entirely on a Raspberry Pi 4 and acts on the world: you talk, it confirms, it books the meeting in Google Calendar.**

No GPU. No cloud model. 3.7 GB of RAM.

<img src="assets/demo.gif" width="260" alt="Pico demo: voice command to calendar event"/> &nbsp; <img src="assets/how-it-works.gif" width="300" alt="Animated wiring: the request travels from mic to Pi to calendar to speaker"/>

[Full demo video (43 s)](assets/pico_demo.mp4)

</div>

---

## What it does

```
Me:    "Schedule a meeting 14 November with Faruk, 7 PM"
Pico:  "Add meeting with Faruk, Saturday 14 November at 7 PM?"
Me:    "Yeah."
Pico:  "Done! It's on your calendar."        → event appears in Google Calendar
```

Pico is a small desk companion with an animated emoji face. It holds short conversations and, more interestingly, performs **tasks**: it turns free-form speech into a structured action, asks before acting, and calls a real API.

The goal was to see how far a **fully on-device** speech → language → action → speech loop can be pushed on a $50-class board, and where it breaks.

## System

```mermaid
flowchart LR
    U((You)) -- voice --> MIC[INMP441 mic]
    MIC -- I2S --> STT
    subgraph PI[Raspberry Pi 4 · 3.7 GB RAM · no GPU]
        STT[faster-whisper<br/>tiny.en] --> R{task or chat?}
        R -- task --> P[pico_tasks.py<br/>rule-based date/time/title parser]
        P --> C[confirm out loud<br/>wait for yes/no]
        R -- chat --> L[Qwen 2.5 0.5B<br/>via Ollama, streamed]
        C -- yes --> API[Google Calendar API]
        L --> TTS[Piper TTS<br/>en_US-lessac-low]
        C --> TTS
        API --> TTS
        FACE[face thread<br/>mood state machine]
    end
    API -. Wi-Fi .-> GC[(Google Calendar)]
    TTS -- I2S --> AMP[MAX98357A amp] --> SPK[8 Ω speaker]
    FACE -- SPI --> LCD[ST7789 1.3'' IPS]
```

<img src="docs/wiring.png" width="360" alt="Real parts and wiring"/>

| Part | Role | Bus |
|---|---|---|
| Raspberry Pi 4 (3.7 GB usable) | runs all models + orchestration | |
| INMP441 | MEMS microphone | I2S in |
| MAX98357A + 8 Ω 1 W speaker | audio out | I2S out (shares clock lines with the mic) |
| ST7789 1.3" 240×240 IPS | animated face (listen / think / speak / surprised) | SPI, mode 3 (board has no CS pin) |

## Measured latency (Pi 4, official 5 V 3 A supply)

| Stage | Model | Time |
|---|---|---|
| Speech → text | faster-whisper `tiny.en` | ~2.5 s |
| Reply (chat path) | Qwen 2.5 0.5B, stopped at first full sentence | 3–7 s |
| Text → speech | Piper `en_US-lessac-low`, model kept loaded | ~1 s |
| Perceived wait | instant filler sound ("Hmm!") when you stop talking | <0.5 s |

## Findings

1. **A 0.5B LLM is good enough to chat, not to act.** Qwen 2.5 0.5B extracted dates and times unreliably, and larger models (1.5B, 3B) took 15–20 s on the Pi. Task slots are therefore parsed with deterministic rules ("tomorrow", weekdays, "next Monday", "14 November", 12/24 h times), and the LLM only handles open conversation. Routing between a cheap reliable parser and a small generative model beat using either alone.
2. **Confirm-before-act is a necessity, not a nicety.** Whisper `tiny.en` heard *"Faruk Al Mahmud"* as *"Faruk Alma Moo"*. Small ASR models struggle with South Asian names, so every action is read back and needs an explicit "yes".
3. **Short answers are the hardest utterances.** A bare "yes" was often dropped. Padding short clips with silence, a yes/no hint for the decoder, a longer listen window and one re-ask fixed it.
4. **Power is a performance parameter.** On a phone charger the Pi reported `throttled=0x50005` (undervoltage) and every AI stage ran **3–5× slower**. An official 5 V 3 A supply gave `throttled=0x0`. Edge-AI latency numbers are meaningless without the power setup.
5. **Latency is mostly a UX problem.** Streaming the LLM and cutting at the first sentence, loading the TTS voice once, a shorter end-of-speech window (0.5 s) and an instant filler sound made a 5–10 s pipeline feel responsive.

## Open questions I want to study next

- **Slot extraction on the edge:** can sub-1B models match rule-based parsers on unseen phrasings if decoding is constrained to a JSON schema? What does a tiny fine-tuned extractor cost in latency and energy?
- **Accent- and name-robust ASR:** how much do contact-list biasing and confidence-gated confirmation cut entity errors for Bangladeshi speakers, in English, Bangla and code-mixed commands?
- **Systems:** stage-level latency and energy on the Pi under different power and thermal conditions, and overlapping STT/LLM/TTS to reduce time-to-first-audio.

## Repo layout

```
src/
  bot.py            main loop: record → STT → route → act/chat → TTS, face thread
  pico_tasks.py     Google Calendar tasks + rule-based date/time/title parser
  calendar_auth.py  one-time OAuth login (run on a laptop, copy token.json to the Pi)
config/asound.conf  system-wide ALSA config with volume-limited playback
assets/             demo video and GIFs
docs/               wiring image
```

## Run it

```bash
python3 -m venv ~/botenv && ~/botenv/bin/pip install -r requirements.txt
ollama pull qwen2.5:0.5b
# Google Calendar: create an OAuth "Desktop app" client, save as credentials.json,
# run src/calendar_auth.py on a machine with a browser, copy token.json to ~/ on the Pi
~/botenv/bin/python src/bot.py
```

`credentials.json` and `token.json` are git-ignored. Never commit them.

## Author

**Md. Shafiqul Hasan** · CSE, Chittagong University of Engineering and Technology · interested in ML systems and efficient on-device AI.
