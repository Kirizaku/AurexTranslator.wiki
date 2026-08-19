AurexTranslator может озвучивать перевод через TTS-сервер, который вы запускаете
сами. Выберите на странице **«Озвучка»** пункт **«Пользовательский сервер»** и
введите его адрес — подойдет любой сервер, отвечающий на три запроса ниже. Внутри можно
обернуть любой TTS: локальную модель, облачный API...

Готовый пример идет с приложением:
[`src/python/edge_server.py`](https://github.com/Kirizaku/AurexTranslator/blob/HEAD/src/python/edge_server.py)
(Flask, голоса Microsoft Edge).

## Адрес

Вы вводите хост и порт. Если не указать схему — добавится `http://`, завершающие
слэши отбрасываются: `localhost:5000` → `http://localhost:5000`. Каждый запрос
ниже — это адрес плюс путь.

## Три запроса

### `GET /info`

Верните текущее состояние в JSON. По нему приложение еще и проверяет, что сервер
поднялся: оно опрашивает `/info` сразу после подключения и ждет первый ответ —
поэтому отвечайте, как только можете синтезировать.

Приложение читает одно поле — текущий голос:

```json
{ "name": "en-US-AriaNeural" }
```

`name` — голос сервера по умолчанию. Приложение подставит его как выбранный,
пока пользователь не выберет другой.

### `GET /voices`

Верните голоса, которые предлагаете, в JSON с ключами по id голоса:

```json
{ "en-US-AriaNeural": {}, "ru-RU-DmitryNeural": {} }
```

Важны только ключи — это id, которые показываются пользователю и возвращаются в
`/synthesize`. Приложение запрашивает это один раз, после подъема сервера.

### `POST /synthesize`

Главный запрос. Тело — JSON:

```json
{ "text": "Привет.", "voice": "ru-RU-DmitryNeural", "rate": "+0%" }
```

* **`text`** — что произнести.
* **`voice`** — выбранный id голоса.
* **`rate`** — скорость, вроде `"+50%"` или `"-25%"` (значение регулятора из
  приложения). Может отсутствовать. Само приложение скорость не меняет — если
  сервер не умеет, игнорируйте, но тогда регулятор ни на что не влияет.

В ответ верните байты аудио (WAV или MP3). Если что-то пошло не так — верните код
ошибки (например 400 или 500) и короткое текстовое сообщение; приложение покажет
его пользователю.

## 🔊 Формат аудио

Лучше всего **WAV** — он не требует кодеков и играет всегда. MP3, OGG и другие
тоже сработают, но только если в системе есть кодек для них, иначе аудио не
воспроизведется.

## 🧩 Минимальный сервер

Весь сервер — меньше 40 строк. Заполните единственный `TODO` своим TTS:

```python
from flask import Flask, Response, jsonify, request

DEFAULT_VOICE = "en_US_my-voice"
VOICES = {"en_US_my-voice": {}}

def my_tts(text, voice, rate):
    # TODO: синтезировать `text` и вернуть байты аудио (WAV/MP3)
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
        return Response("текст не передан", status=400)

    voice = payload.get("voice") or DEFAULT_VOICE
    rate = payload.get("rate") or "+0%"

    audio = my_tts(text, voice, rate)
    if not audio:
        return Response("не удалось синтезировать", status=502)

    return Response(audio, mimetype="audio/wav")

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000)
```

Запустите, укажите `http://127.0.0.1:5000` в настройках движка **«Пользовательский
сервер»** — и приложение начнет им пользоваться.
