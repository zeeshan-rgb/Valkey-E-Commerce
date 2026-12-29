# VoiceCart AI

A voice shopping assistant on a React storefront. You speak or type, AI agents find products,
fill your cart and place orders, and [Valkey](https://valkey.io/) stores all of the data.

Built for the **Build Beyond Limits** hackathon (powered by Valkey, hosted by React Hyderabad) on top of
the [valkey-ecommerce-demo](https://github.com/opensource-for-valkey/valkey-ecommerce-demo) starter.

> This is a hackathon prototype, not a production shop. See [Limitations](#limitations).

## What it does

- **Shop by voice or text.** Ask for "wireless headphones under 30000", add one to the cart, apply a coupon and check out.
- **Search by meaning.** Products are matched with vector search, and can be filtered by brand, category and price.
- **Discover products.** Ask for trending items or recommendations.
- **Verify a speaker's voice.** Enroll a voice sample, then check a new recording against it.

## How it works

```
Browser (React)
  speech to text: Web Speech API
        |
        |  POST /api/agent/chat
        v
FastAPI backend
        |
        v
Orchestrator agent (Google ADK, gpt-oss-120b on Groq)
   |-- search_agent      find products, details, top rated
   |-- discovery_agent   trending, recently viewed, recommendations
   |-- cart_agent        add, remove, view, clear, coupons
   '-- order_agent       cart total, place order
        |
        v
Valkey (valkey-bundle: JSON and Search modules)
```

The orchestrator sends each request to one specialist agent, whose tools read and write Valkey. Voice verification
has its own endpoints and does not go through the agents.

### How Valkey is used

| Feature | Valkey feature | Keys |
| --- | --- | --- |
| Product catalog | JSON documents | `product:*` |
| Search by meaning | HNSW vector index, cosine distance, 384 dimensions | `idx:products` |
| Brand and category filters | Sets | `brand:*`, `category:*` |
| Price filter | Sorted set | `price_index` |
| Trending products | Sorted sets | `trending:global`, `trending:1h`, `trending:24h` |
| Cart and applied coupon | Hash and string, both expire | `cart:*`, `cart_coupon:*` |
| Coupons | JSON documents | `coupon:*` |
| Orders and order history | JSON documents and a sorted set | `order:*`, `user_orders:*` |
| Voice samples | Speaker embedding stored as a string | `voice:embedding:*` |

## Tech stack

| Part | Technologies |
| --- | --- |
| Frontend | React 18 (Create React App), React Router 6, Bootstrap 5, SCSS |
| Backend | Python, FastAPI, Google ADK, LiteLLM |
| Language model | `openai/gpt-oss-120b` on Groq |
| Product embeddings | `all-MiniLM-L6-v2` (sentence-transformers) |
| Voice verification | SpeechBrain ECAPA-TDNN |
| Data | Valkey 9 (`valkey/valkey-bundle`) |

## Getting started

You need [Node.js](https://nodejs.org/) 16 or newer, Python 3.10 or newer, [Docker](https://www.docker.com/) and a
[Groq API key](https://console.groq.com/keys).

### 1. Clone the repository

```bash
git clone https://github.com/zeeshan-rgb/Valkey-E-Commerce.git
cd Valkey-E-Commerce
```

### 2. Add your settings

Copy the example file, then put your key in `.env` as `GROQ_API_KEY`:

```bash
cp .env.example .env
```

| Variable | Default | Meaning |
| --- | --- | --- |
| `GROQ_API_KEY` | none | Required by the agents |
| `VALKEY_HOST`, `VALKEY_PORT` | `localhost`, `6379` | Where Valkey runs |
| `CART_TTL` | `604800` | Seconds before a cart expires (7 days) |

### 3. Start Valkey

```bash
docker compose up -d
```

This also starts Redis Insight at http://localhost:5540 for browsing the data.

### 4. Start the backend

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt bcrypt
cd backend
python seed_data.py
python main.py
```

`seed_data.py` loads 12 sample products, 3 coupons and 3 demo users, and builds the search index. The first run
downloads the embedding model. The API runs at http://localhost:8000, with its documentation at
http://localhost:8000/docs.

### 5. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm start
```

Open http://localhost:3000. The assistant is available on every page, and has its own page at `/voice-chat`.
Voice enrollment and verification are at `/voice-auth`.

Voice input needs a browser with the Web Speech API, such as Chrome or Edge, and permission to use the microphone.

### Try saying

- "Show me wireless headphones"
- "Find Samsung phones under 40000"
- "Add the Galaxy A54 to my cart"
- "Apply coupon SAVE10"
- "What's my total?" and then "Place the order"

Sample coupons: `SAVE10`, `FLAT500` and `VOICECART`.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Backend status and Valkey connection |
| `POST` | `/api/agent/chat` | Send `{ "message", "session_id" }` to the assistant |
| `POST` | `/api/voice/enroll` | Save a voice sample (at least 3 seconds) for a `user_id` |
| `POST` | `/api/voice/verify` | Compare a recording with the saved sample |
| `GET` | `/api/voice/status` | Whether a `user_id` has a saved sample |

## Project structure

```
backend/
  main.py             FastAPI app and chat endpoint
  orchestrator.py     Root agent that picks a specialist
  agents/             Search, discovery, cart and order agents
  tools/              Functions the agents call; these talk to Valkey
  voice_router.py     Voice enrollment and verification endpoints
  seed_data.py        Sample data and search index
frontend/             React storefront and voice components
documentation/        Documentation for the storefront template
docker-compose.yml    Valkey and Redis Insight
```

## Limitations

- The storefront pages (shop, cart, checkout, account) are still the starter's static pages. Only the voice assistant
  uses the live data, so an item it adds does not appear on the `/cart` page.
- Voice verification is a demo. It does not protect the assistant or any API route, and there is no account login.
- Product views, cart additions and purchases are not recorded yet, so trending scores stay at zero and
  "recently viewed" is empty.
- No payment is taken. "Place the order" only saves an order in Valkey.
- `backend/agent.py` is an earlier version of the orchestrator and is not used.

## More documents

- [Hackathon challenge areas](HACKATHON.md)
- [Team plan](TEAM_PLAN.md)
- [Voice verification plan](FRONTEND_VOICE_AUTH_PLAN.md)
- [Observability report](OBSERVABILITY_REPORT.md)

## License

[MIT](LICENSE)
