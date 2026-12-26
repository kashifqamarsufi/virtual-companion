# Virtual Companion

**A voice-interactive MetaHuman in Unreal Engine 5.6** 

[Watch the project demo on YouTube](https://youtu.be/58Q1ojUgrp4) · [Python backend](bot_backend/) · [Unreal Blueprints and expression data](Content/BotSystem/)

A player tells the character, “I feel sad.” The companion can reply, “I'm here for you,” and send a **concerned** expression to the character. The distinction matters. Sadness describes what the player said. Concern describes how the companion responds.

I built Virtual Companion to connect spoken dialogue, synthetic speech and facial expression in a single interaction. Python handles the microphone, transcription, dialogue and voice. Unreal Engine presents the character. A local HTTP interface lets the same dialogue rules serve both spoken and typed input.

## How a conversation works

1. **Capture.** Unreal sends start and stop requests to FastAPI. Python records mono, 16-bit audio at 48 kHz on the backend machine. When recording stops, the server writes the buffered samples to `C:/temp/recording.wav`.
2. **Transcribe.** [WhisperSTT](bot_backend/stt/whisper_stt.py) uses faster-whisper with the `tiny` model, English transcription, voice activity detection and a beam size of one. Typed requests skip capture and transcription.
3. **Choose a reply.** [RuleNLP](bot_backend/nlp/rule_nlp.py) lowercases the text and checks 44 keywords and phrases across nine intents in order. The first substring match wins. Each intent and the fallback have three possible replies. The wording varies randomly while the expression and intensity stay fixed for that intent.
4. **Speak and animate.** [FastAPI](bot_backend/server/main.py) starts speech synthesis in a background thread and returns JSON to Unreal. [CoquiTTS](bot_backend/tts/coqui_tts.py) uses the VCTK VITS model and speaker `p226`. Python plays the waveform locally at 22,050 Hz. The HTTP response carries the character cue, with no audio file attached.

### Dialogue rules

| Example input | Internal intent | Character expression | Intensity |
| --- | --- | --- | ---: |
| Hello | greeting | happy | 0.7 |
| Goodbye | farewell | sad | 0.5 |
| How are you? | how_are_you | happy | 0.8 |
| I'm frustrated | angry | concerned | 0.6 |
| I feel sad | sad | concerned | 0.7 |
| Wow! | surprise | surprised | 0.9 |
| I'm scared | fear | concerned | 0.6 |
| You look lovely | compliment | happy | 0.9 |
| Where are we? | question | neutral | 0.4 |
| Pineapple | default | neutral | 0.3 |

The dialogue is rule-based and each turn is independent. For example, “Hello, I feel sad” matches the greeting first. Even “this” contains “hi” and can trigger a greeting. Punctuation, emphasis and vocal tone do not change the intensity. A question triggers a conversational acknowledgment rather than a factual lookup.

### Character expression

[BP_BotController](Content/BotSystem/BP_BotController.uasset) contains the HTTP requests and references the [npc1 MetaHuman](Content/MetaHumans/npc1/BP_npc1.uasset). The character Blueprint includes a `SetEmotion` event and morph target controls.

The [EmotionCurve data table](Content/BotSystem/EmotionCurve.uasset) pairs facial control names with weights using [S_EmotionCurveRow](Content/BotSystem/S_EmotionCurveRow.uasset). For example, the happy expression uses left and right mouth-corner pulls and cheek raisers. Keeping these values in Unreal lets the character's expression be tuned separately from the Python response text.

## Try the dialogue rules first

With Git LFS installed, run these commands in PowerShell. The rule engine alone needs only Python's standard library.

```powershell
git lfs install
git clone https://github.com/kashifqamarsufi/virtual-companion.git
cd virtual-companion
git lfs pull
Get-Content bot_backend/nlp/rule_nlp.py -TotalCount 1
```

The first line should be `class RuleNLP:`. If you see a Git LFS pointer, retrieve the underlying files before running Python or opening Unreal. This repository also stores Python source and project settings in LFS.

```powershell
python -c "from bot_backend.nlp.rule_nlp import RuleNLP; print(RuleNLP().process('I feel sad'))"
```

Expect the intent `sad`, emotion `concerned` and intensity `0.7`. The selected reply can change between runs.

## Run the local demo

The full application targets Windows with an NVIDIA GPU, a microphone and audio output. The speech recognizer explicitly requests CUDA and FP16, even when using the text endpoint, because the server loads both speech models at startup.

### 1. Prepare the backend

Use a fresh Python environment. The following is a starting point based on the imports. The repository does not pin dependency versions. Use a CUDA runtime compatible with your installed CTranslate2 and PyTorch versions. Allow time for the initial model downloads.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install fastapi uvicorn pydantic numpy scipy sounddevice torch faster-whisper TTS
.\.venv\Scripts\python.exe -m sounddevice
```

In [server/main.py](bot_backend/server/main.py), replace the microphone selector `Microphone Array (Intel` with a unique input device name from the listing if needed. The input must support 48 kHz mono recording.

### 2. Start the server

From the repository root, bind the service to the local machine. The recording endpoints have no authentication.

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --app-dir bot_backend/server --host 127.0.0.1 --port 8765
```

Open [the interactive API documentation](http://127.0.0.1:8765/docs) or use a second PowerShell window.

```powershell
$base = 'http://127.0.0.1:8765'
Invoke-RestMethod "$base/health"
Invoke-RestMethod "$base/bot/text" -Method Post -ContentType 'application/json' -Body '{"text":"I feel sad"}'
```

One possible response is shown below.

```json
{
  "response_text": "I'm here for you.",
  "animation_trigger": "concerned",
  "intensity": 0.7
}
```

| Method | Path | Behaviour |
| --- | --- | --- |
| GET | `/health` | Returns `{"status":"ok"}` once the app is running. |
| POST | `/bot/text` | Accepts a JSON object with a `text` string and starts local speech output. |
| POST | `/bot/start_recording` | Starts a capture thread and acknowledges the request. |
| POST | `/bot/stop_recording` | Stops capture, waits half a second, then processes buffered audio and returns the reply and expression cue. |

When audio exists but the transcript is empty, the companion asks the player to repeat with a `concerned` cue at `0.5`. If no frames were captured, the endpoint can return JSON `null`. Check the input device and server log in that case.

### 3. Open the Unreal project

1. Open [Main.uproject](Main.uproject) in Unreal Engine 5.6. Make sure the listed plugins are available, including MetaHuman Character, HTTP Blueprint and VaRest.
2. Check the project levels [NewMap](Content/NewMap.umap) and [Untitled](Content/Untitled.umap) for the scene with `BP_BotController` and `BP_npc1`. The configured game default points to the engine's Open World template.
3. In `BP_BotController`, inspect the R and T input events and confirm the HTTP URLs point to `127.0.0.1:8765`. Start Play in Editor with the backend running.
4. Test a greeting and a farewell. Listen for the spoken reply and compare the character cues with the table above.

## Operating limits

- The server shares one recording buffer across requests. Use one recording session at a time.
- The most recent recording remains at `C:/temp/recording.wav` until overwritten or deleted. The server also prints transcripts to its console.
- Speech playback runs independently of the HTTP response. A successful request does not confirm that playback finished.
- When tuning expressions, check the neutral mapping. The backend emits `neutral` while the data table contains a row named `natural`.

## Academic credits

**[Kashif Qamar](https://github.com/kashifqamarsufi)**  
B.Tech in Computer Science and Engineering, Islamic University of Science & Technology, Awantipora, Kashmir  
Major final-year project, 2025–2026

**Supervisor** · Dr. Asif Ali Banka, Assistant Professor, Department of CSE  
**Co-supervisor** · Dr. Insha Altaf, Assistant Professor, Department of CSE
