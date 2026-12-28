---
title: "জাপানি Speech থেকে English: Whisper + MarianMT"
date: 2026-12-28
layout: single
categories:
  - notes
tags:
  - ai
  - whisper
  - python
---

জাপানি audio থেকে English text আর voice বানানোর ছোট একটা Python project।

```text
জাপানি audio → Whisper → জাপানি text → MarianMT → English text → gTTS → English audio
```

---

## 1. Install

macOS:

```bash
brew install ffmpeg portaudio
python3 -m venv venv
source venv/bin/activate
pip install openai-whisper transformers sentencepiece sacremoses gTTS pyaudio
```

- `ffmpeg` একটা program, `pip` দিয়ে নয়, `brew` দিয়ে install করতে হয়।
- `portaudio` আগে না থাকলে `pyaudio` build হয় না।
- Windows-এ venv চালু করতে: `venv\Scripts\activate`

---

## 2. Voice record করা

`record.py`: 5 সেকেন্ড record করে `input.wav` বানায়।

```python
import wave

import pyaudio

CHUNK = 1024
RATE = 16000
SECONDS = 5

audio = pyaudio.PyAudio()
sample_width = audio.get_sample_size(pyaudio.paInt16)
stream = audio.open(format=pyaudio.paInt16, channels=1, rate=RATE,
                    input=True, frames_per_buffer=CHUNK)

print("Recording...")
frames = [stream.read(CHUNK) for _ in range(int(RATE / CHUNK * SECONDS))]
print("Done.")

stream.stop_stream()
stream.close()
audio.terminate()

with wave.open("input.wav", "wb") as wav:
    wav.setnchannels(1)
    wav.setsampwidth(sample_width)
    wav.setframerate(RATE)
    wav.writeframes(b"".join(frames))
```

---

## 3. Text, translation আর voice

`translate.py`:

```python
import sys

import whisper
from gtts import gTTS
from transformers import MarianMTModel, MarianTokenizer

AUDIO_FILE = sys.argv[1] if len(sys.argv) > 1 else "input.wav"
TRANSLATION_MODEL = "Helsinki-NLP/opus-mt-ja-en"

speech_model = whisper.load_model("base")
japanese_text = speech_model.transcribe(AUDIO_FILE, language="ja")["text"]
print("Japanese:", japanese_text)

tokenizer = MarianTokenizer.from_pretrained(TRANSLATION_MODEL)
translator = MarianMTModel.from_pretrained(
    TRANSLATION_MODEL, revision="refs/pr/5", use_safetensors=True
)
inputs = tokenizer(japanese_text, return_tensors="pt", padding=True)
output = translator.generate(**inputs)
english_text = tokenizer.decode(output[0], skip_special_tokens=True)
print("English:", english_text)

gTTS(text=english_text, lang="en").save("output.mp3")
print("Saved: output.mp3")
```

```bash
python record.py
python translate.py input.wav
```

একটা test audio দিয়ে পেয়েছি:

```text
Japanese: こんにちは、元気ですか。今日はとても寒いです。
English: Hello, how are you? It's very cold today.
Saved: output.mp3
```

প্রথমবার model download হয়, তাই internet আর একটু সময় লাগে।

---

## 4. যে সমস্যায় পড়তে পারেন

**`UnpicklingError: Cannot use weights_only=True`**

এই translation model-এর মূল file পুরনো format-এর, নতুন PyTorch সেটা load করে না। তাই code-এ `revision="refs/pr/5"` দিয়ে একই model-এর `safetensors` version নিয়েছি।

**`FP16 is not supported on CPU`**

শুধু warning। CPU-তে Whisper নিজেই FP32 ব্যবহার করে।

---

## 5. আরও সহজ পথ

Whisper নিজেই জাপানি থেকে English করতে পারে:

```python
result = speech_model.transcribe("input.wav", language="ja", task="translate")
print(result["text"])
```

একই audio-তে এটা দিয়েছে: `Hello, how are you? Today is very cold.`

👉 শুধু English চাইলে এটাই যথেষ্ট। জাপানি text-ও দেখতে চাইলে বা translation model বদলাতে চাইলে ওপরের দুই ধাপের পদ্ধতি ভালো।

---

## 🔒 Privacy

- Whisper আর MarianMT নিজের computer-এ চলে।
- **gTTS চলে না।** এটা text Google-এ পাঠায়, তাই গোপন কথাবার্তায় এই ধাপ বাদ দিন।
