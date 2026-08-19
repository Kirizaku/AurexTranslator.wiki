AurexTranslator can speak translations through a TTS server you run yourself.
Pick **«Custom server»** on the **«Speech»** page and enter its address — any
server that answers the three requests below works. Inside it you can wrap any
TTS: a local model, a cloud API...

A ready example ships with the app:
[`src/python/edge_server.py`](https://github.com/Kirizaku/AurexTranslator/blob/HEAD/src/python/edge_server.py)
(Flask, Microsoft Edge voices).

## Address

You enter a host and port. `http://` is added if you leave the scheme out, and
trailing slashes are dropped — `localhost:5000` becomes `http://localhost:5000`.
Each request below is that address plus a path.

## The three requests

### `GET /info`

Return the current state as JSON. The app also uses this to check the server is
up: it calls `/info` right after connecting and waits for the first reply, so
answer it as soon as you can synthesize.

The app reads one field — the current voice:

```json
{ "name": "en-US-AriaNeural" }
```

`name` is the server's default voice. The app preselects it until the user
picks another.

### `GET /voices`

Return the voices you offer, as JSON keyed by voice id:

```json
{ "en-US-AriaNeural": {}, "ru-RU-DmitryNeural": {} }
```

Only the keys matter — those are the ids shown to the user and sent back in
`/synthesize`. The app requests this once, after the server is up.

### `POST /synthesize`

The main request. Body is JSON:

```json
{ "text": "Hello there.", "voice": "en-US-AriaNeural", "rate": "+0%" }
```

* **`text`** — what to speak.
* **`voice`** — the chosen voice id.
* **`rate`** — speed, like `"+50%"` or `"-25%"` — the value from the app's speed
  control. May be missing. The app cannot change speed itself, so ignore it if
  your server can't; the speed control then has no effect.

Reply with the audio bytes (WAV or MP3). If something goes wrong, reply with an
error status (for example 400 or 500) and a short text message — the app shows
it to the user.

## 🔊 Audio format

Prefer **WAV** — it needs no codec and always plays. MP3, OGG and others work too,
but only if the system has a codec for them, otherwise the audio won't play.

## 🧩 Minimal server

A whole server is under 40 lines. Fill in the one `TODO` with your TTS:

```python
from flask import Flask, Response, jsonify, request

DEFAULT_VOICE = "en_US_my-voice"
VOICES = {"en_US_my-voice": {}}

def my_tts(text, voice, rate):
    # TODO: synthesize `text` and return the audio bytes (WAV/MP3)
    return None

app = Flask(__name__)

@app.get("/info")
def info():
    return jsonify({"name": DEFAULT_VOICE})

@app.get("/voices")
def voices():
    return jsonify(VOICES)

@app.post("/synthesize")
def synthesize():
    payload = request.get_json(force=True, silent=True) or {}

    text = (payload.get("text") or "").strip()
    if not text:
        return Response("no text given", status=400)

    voice = payload.get("voice") or DEFAULT_VOICE
    rate = payload.get("rate") or "+0%"

    audio = my_tts(text, voice, rate)
    if not audio:
        return Response("no audio produced", status=502)

    return Response(audio, mimetype="audio/wav")

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000)
```

Run it, enter `http://127.0.0.1:5000` in the **«Custom server»** settings, and the
app starts using it.
