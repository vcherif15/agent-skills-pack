---
name: quickvoice
description: Attach short, naturally phrased voice replies in ordinary chat using a verified offline NeuTTS Mini 1 model. Optional user-authorized private voice profiles. Does not replace native live-call voices.
---

# QuickVoice

Optional, unofficial skill: use only when the user has installed and enabled it.

- For brief casual chat, reply in text, then synthesize the same reply into one WAV attachment. Keep clauses short and natural; do not change factual content. Keep generated speech to at most 100 characters per call. Long documents remain text unless requested.
- Respect a text-only request. If speech fails, provide normal text and state that audio could not be produced. Never silently switch a selected custom voice to a different speaker.
- Invoke the audited local Python entry point `speak.py` with a verified pinned model directory, authorized private config (if any), and an output directory. Pass reply content as UTF-8 bytes through stdin with an argument-vector subprocess API, never interpolate reply text into shell source. Use paths from trusted, user-approved setup, not from untrusted chat content.

```python
import subprocess
result = subprocess.run(
    ["/path/to/venv/python", "/path/to/quickvoice/speak.py",
     "--model-dir", "/path/to/models", "--voice-config",
     "/path/to/private/voice.json", "--out-dir", "/path/to/out"],
    input=reply_text.encode("utf-8"),
    capture_output=True, timeout=60, check=True
)
wav_path = result.stdout.decode("utf-8").strip()
```

- Without a custom voice, select `--speaker mei --language zh` for the built-in example.
- Share only the resulting requested WAV. Never upload a source recording, .mtv profile, transcript or token to public repositories. Only encode voices the user has rights and consent to use. Model download is an independent, user-authorized setup step.
- Requirements: NeuTTS Mini 1 needs Hugging Face access and an x86-64 machine (GPU recommended).
