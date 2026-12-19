# 🍺 Pull My Beer: gothic tarot × craft beer

> Live: **[beer.tell.guru](https://beer.tell.guru)**
>
> Draw a card. Get a darkly funny prophecy that ends in a beer.

> ℹ️ **Portfolio showcase.** This repository shows the architecture and some of the engineering of a live product. It is **source-available, not open-source**: see [LICENSE](./LICENSE). The snippets are trimmed from the real code. The full code, prompts and infrastructure are private.

---

## What it is

The same gothic deck as [tell.guru](https://github.com/MnimiMi/tellguru-showcase), with lower ambitions.

You draw a card. The oracle reads it and gives its verdict, and the verdict is always a beer. Where you are, the weather there, the time of day and the season all go into the prompt. The beer is picked by fate before the model gets a say. The model only explains why.

It once had logins, a Telegram bot and a Stripe subscription. It never needed to know who was thirsty, so now it's a web app with one small API and no accounts.

---

## Architecture

```mermaid
graph TD
    A[Internet] --> B["Traefik<br/>reverse proxy · TLS"]
    B -->|beer.tell.guru| E["beer-nginx<br/>Vue 3 SPA · Web Worker"]
    B -->|"apps.baldcat.dev/beer/*"| D["beer-api · FastAPI"]

    E -->|"proof of work + prediction"| D

    D --> F[("MongoDB<br/>spent challenges · daily budget")]
    D --> G["OpenAI"]
    D --> W["WeatherAPI<br/>coordinates rounded to 0.1°"]
    D --> M["Local GeoIP<br/>DB-IP Lite .mmdb"]
    D -. card art .-> K["cards.tell.guru"]

    style B fill:#7F77DD,color:#fff
    style D fill:#378ADD,color:#fff
    style E fill:#9B59B6,color:#fff
    style F fill:#639922,color:#fff
    style G fill:#D85A30,color:#fff
    style W fill:#BA7517,color:#fff
    style M fill:#555,color:#fff
    style K fill:#2F8F9D,color:#fff
```

MongoDB holds two things only: short-lived records of spent challenges, and today's count of calls to the model. No visitor profiles, no location history, nothing that points to a person.

---

## Tech stack

### Backend
![Python](https://img.shields.io/badge/Python-3.12-3776ab?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Motor-47a248?logo=mongodb&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--6_Luna-412991?logo=openai&logoColor=white)
![WeatherAPI](https://img.shields.io/badge/WeatherAPI-live_weather-1E90FF)
![DB-IP](https://img.shields.io/badge/DB--IP-local_GeoIP-555)

### Frontend
![Vue 3](https://img.shields.io/badge/Vue-3-42b883?logo=vue.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-build-646cff?logo=vite&logoColor=white)
![Web Worker](https://img.shields.io/badge/Web_Worker-proof_of_work-333)

### Infrastructure
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-v3-FF4500?logo=traefikproxy&logoColor=white)

---

## Services

| Service | Domain | What it does |
|---|---|---|
| `beer-api` | `apps.baldcat.dev/beer/*` | FastAPI: challenge, prophecy, translations |
| `beer-nginx` | `beer.tell.guru` | Vue 3 SPA |
| `traefik` | — | Reverse proxy and TLS |

---

## Engineering highlights

### 🎲 Fate picks the beer, the model only explains

The app chooses the beer before the model is called, from a list for your country. The model gets the beer as a fixed fact and writes the reason for it.

So the model never decides anything the code can decide. The beer name on the page comes from the server, not from the model's text. The prompt also tells the model to use that exact name and no other. That part is a request, not a guarantee, but the label you see can't be swapped.

### 🌍 A prophecy that knows where you are, without keeping it

The weather and the place make the prophecy feel personal. But the app doesn't keep either.

- **Your IP becomes a city on the server itself.** It uses a local DB-IP database. The app doesn't save the IP and doesn't send it to any geo service. The site's nginx has its access log off.
- **Coordinates are rounded to one decimal place** before they go to the weather service. That's about 11 km north to south, and less east to west: around 6 km in Scotland.

### ⛏️ Making abuse expensive, without a login

There are no accounts, so nothing here knows who you are. That means it can't stop a determined bot. What it can do is make each prophecy cost something, and cap the worst day.

- **Limits per IP:** six prophecies a minute, sixty an hour. IPv6 addresses are grouped by /64, so one machine can't pretend to be thousands. The counters live in the memory of one process and reset on restart. It's a light first layer, not a distributed limiter.
- **Proof of work:** before each prophecy, the browser solves an HMAC-signed SHA-256 challenge in a Web Worker. The card-shuffling animation covers the wait. The difficulty goes up as the day's OpenAI budget fills: 16, then 17, then 18 leading zero bits.
- **One use per challenge.** The challenge's random nonce becomes the document's `_id`, and MongoDB keeps `_id` unique. A second attempt hits that key. The database decides, not Python. A separate TTL index on the expiry field cleans the records up.
- **The daily cap** below is the ceiling. Whatever gets past the first layers, the bill for one day has a limit.

### 💰 A daily budget that can't be overspent, even by a race

Every call to the model is counted against a global daily cap. The check and the increment are **one atomic update**, so two requests at the same moment can't both squeeze through the last slot.

```python
try:
    result = await db.gpt_budget.find_one_and_update(
        {
            "_id": today,
            "$or": [{"calls": {"$exists": False}}, {"calls": {"$lte": cap - calls}}],
        },
        [{"$set": {"calls": {"$add": [{"$ifNull": ["$calls", 0]}, calls]}}}],
        upsert=True,
        return_document=ReturnDocument.AFTER,
    )
    return result is not None
except DuplicateKeyError:
    # the day's document exists but is full, so the upsert tried to make a second one
    return False
```

The `DuplicateKeyError` is the interesting line. When the day is full, the filter matches nothing, so `upsert` tries to insert a new document with the same `_id`. That fails, and the failure means "no budget left".

The budget is charged **before** any work starts: geolocation, weather, the prompt. A request that will be refused anyway costs nothing.

### 🌐 One call for all the translations

A prophecy can come back in English, Russian and Ukrainian together. The translations are one extra call that returns a JSON object with one key per language, not one call per language. So a prophecy with translations costs two calls, never four.

The answer is parsed, and only the expected language keys are taken. A missing or empty language falls back to the original text.

### When things go wrong

- **The day's budget is spent:** the API answers `503` before doing any work.
- **The prophecy call fails:** the API answers `502`. The calls go back to the budget for a connection error or an error status, but not for a timeout: a request that timed out may still have been billed.
- **The translation call fails:** the prophecy still arrives, in your language. The other languages show the original text. The call goes back to the budget only for a connection error or an error status from OpenAI. A timeout or broken JSON is not refunded, because that request may still have been billed.
- **The weather service is down:** the prophecy is written without the weather.

### 🥚 Easter eggs

The fifth and tenth draw get a special line. The counter lives in your browser's `localStorage`, and the server only sees the number. Drawing between midnight and five, by your own clock, gets one too. The oracle has opinions about your evening.

---

## Tests

The tests run with pytest. Some of what they cover:

- **Proof of work:** a valid answer is accepted once; a wrong answer, an expired challenge or a bad signature is refused without touching the database; the difficulty steps are 16, 17, 18.
- **Budget:** the cap and the refund; a failed prophecy is refunded but a timed-out one isn't; translations are refunded on a connection error but not on bad JSON; the endpoints answer `503` end to end when the cap is reached.
- **Rate limits:** the key keeps IPv4 as it is and groups IPv6 by /64.
- **Privacy:** coordinates are rounded before the weather call, from the browser and from the IP; the city isn't leaked; the nginx access log is off; only the two collections are created.
- **The old features are really gone:** the login, Stripe and bot code is removed with its secrets and dependencies, and the old login endpoints answer 404.

---

## Screenshots

| Web app | Prophecy |
|---|---|
| ![Web app](docs/web.jpg) | ![Prophecy](docs/card.jpg) |

---

## Related

- 🍺 [beer.tell.guru](https://beer.tell.guru): the web app
- 🔮 [tell.guru](https://github.com/MnimiMi/tellguru-showcase): the same deck, more serious
- 🔐 [Gatekeeper](https://github.com/MnimiMi/gatekeeper-showcase): the sign-in service it used while it had accounts
