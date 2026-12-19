# 👗 Twinish

### Your wardrobe, reimagined with AI.

\<p align="center">   \<img width="180" alt="Twinish logo" src="[https://github.com/user-attachments/assets/c63629ab-69e7-4848-bf8c-b9f0a435989b](https://github.com/user-attachments/assets/c63629ab-69e7-4848-bf8c-b9f0a435989b)" /> \</p>

\<p align="center">   \<strong>Wear smarter. Discover more. Make every piece count.\</strong> \</p>

An AI-powered wardrobe companion that transforms the clothes you already own into personalized outfits, meaningful insights, and smarter shopping decisions.

\<p align="center">   \<a href="[https://twinish.akroutyosr.workers.dev/](https://twinish.akroutyosr.workers.dev/)">\<strong>🌐 Live Application\</strong>\</a>   \&nbsp; · \&nbsp;   \<a href="[https://wardrobe-app-2.onrender.com/api/health](https://wardrobe-app-2.onrender.com/api/health)">\<strong>⚡ API Health\</strong>\</a> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white](https://img.shields.io/badge/React-19-61DAFB?logo=react\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?logo=fastapi\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Gemini-AI-8E75B2](https://img.shields.io/badge/Gemini-AI-8E75B2)" />   \<img src="[https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare\&logoColor=white)" /> \</p>

---

## ✨ The idea

What if your wardrobe could do more than store clothes?

**Twinish** turns your real-world closet into an intelligent styling companion. It understands your clothing items, discovers combinations, learns from what you actually wear, and helps you make better fashion and purchasing decisions.

Instead of endlessly wondering what to wear or buying things you don't need, Twinish helps you get more out of what you already own.

**Making your existing wardrobe work smarter for you.**


## ✨ The idea

What if your wardrobe could do more than store clothes?

**Twinish** turns your real-world closet into an intelligent styling companion. It understands your clothing items, discovers combinations, learns from what you actually wear, and helps you make better fashion and purchasing decisions.

Instead of endlessly wondering what to wear or buying things you don't need, Twinish helps you get more out of what you already own.

From AI-generated outfit recommendations to virtual try-ons, wardrobe analytics, and personalized shopping verdicts, everything revolves around one idea:

**Making your existing wardrobe work smarter for you.**

---

## 💫 What can you do with Twinish?

\<table>
\<tr>
\<td width="50%" valign="top">

### 👚 AI-powered styling

Generate personalized, weather-aware outfit recommendations using your actual wardrobe.

- AI-generated daily outfit decks
- Weather-aware styling context
- Outfit shuffling and discovery
- Shareable, deep-linkable outfit pages

\</td>
\<td width="50%" valign="top">

### 📸 Intelligent closet

Turn clothing photos into structured, searchable wardrobe items.

- AI-powered image tagging
- Clothing attribute extraction
- Semantic embeddings
- Cached image processing

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

### 📅 Weekly outfit planner

Plan your outfits ahead of time and organize your wardrobe around your schedule.

- Assign outfits to specific days
- Persistent server-side planning
- Shared recommendations across app surfaces

\</td>
\<td width="50%" valign="top">

### 🔥 Wear tracking & challenges

Make wardrobe usage measurable and engaging.

- One-tap outfit logging
- Automatic daily suggestions
- Personalized wardrobe challenges
- Streak tracking and progress celebrations
- Outfit ratings and wear history

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

### 💰 Cost-per-wear analytics

Understand the actual value of your clothing.

- Individual item cost-per-wear
- Wardrobe-wide average
- Price tracking and bulk price updates
- Wear-based value projections

\</td>
\<td width="50%" valign="top">

### 🛍️ AI shopping assistant

Before purchasing something new, let your wardrobe weigh in.

A tool-using AI agent evaluates:

- Item characteristics and compatibility
- Existing wardrobe duplicates
- Styling versatility
- Cost-per-wear projections
- Your wardrobe's actual spending patterns

\</td>
\</tr>
\<tr>
\<td colspan="2" valign="top">

### 🪞 Virtual fitting room

Experiment with outfits before wearing them through AI-powered virtual try-on.

- IDM-VTON integration through Hugging Face Spaces
- Sequential garment compositing
- Live processing progress
- Before-and-after visualization

\</td>
\</tr>
\</table>

---

## 🧠 How it works

Twinish combines a modern web application, a Python API, a vector-enabled database, and multiple AI-powered pipelines.

### System architecture

```mermaid
flowchart TB
    U["👤 User"]

    subgraph FRONT["Frontend · Cloudflare Workers"]
        UI["TanStack Start · React 19"]
        Q["TanStack Query"]
        UI <--> Q
    end

    subgraph BACK["Backend · Render"]
        API["FastAPI REST API"]
        TAG["AI Image Tagging"]
        REC["Outfit Recommendation Engine"]
        AGENT["Shopping Decision Agent"]
        METER["Usage Metering & Caching"]
        API --> TAG
        API --> REC
        API --> AGENT
        API --> METER
    end

    subgraph DATA["Data Layer · Supabase"]
        DB[("PostgreSQL + pgvector")]
        DB1["Wardrobe Items & Embeddings"]
        DB2["Outfits & Wear Logs"]
        DB3["Challenges & Planner"]
        DB4["Caches & Usage Records"]
        DB --> DB1
        DB --> DB2
        DB --> DB3
        DB --> DB4
    end

    subgraph AI["External AI Services"]
        GEM["Google Gemini"]
        VTON["IDM-VTON · Hugging Face Spaces"]
    end

    U <--> UI
    Q <-->|REST API| API
    TAG <--> GEM
    REC <--> GEM
    AGENT <--> GEM
    TAG <--> DB
    REC <--> DB
    AGENT <--> DB
    METER <--> DB
    API <--> VTON
```

### The AI behind the experience

| Component               | Implementation                                |
| ----------------------- | --------------------------------------------- |
| Clothing recognition    | Gemini vision-based tagging                   |
| Semantic representation | all-MiniLM embeddings + pgvector              |
| Outfit generation       | Gemini + wardrobe retrieval                   |
| Shopping intelligence   | Tool-using Gemini agent                       |
| Virtual try-on          | IDM-VTON via Hugging Face Spaces              |
| Recommendation caching  | Weather-bucketed, reusable generation context |

---

## ⚙️ Engineering highlights

Beyond the user-facing features, Twinish incorporates several engineering decisions designed to make the application efficient, consistent, and maintainable.

**1. One generation context, multiple experiences**

Home, Ideas, Planner, and Fitting Room reuse a shared weather-bucketed recommendation context. TanStack Query deduplicates requests, avoiding unnecessary LLM generation within the same day.

**2. AI usage metering and budget guardrails**

Expensive AI endpoints are tracked through an `api_usage` system with configurable daily limits. Requests exceeding their limits receive explicit HTTP 429 responses instead of silently generating additional costs.

**3. Content-hash-based tagging cache**

Repeated uploads of identical images skip the vision model entirely. The tagging cache uses content hashes, while shopping checks reuse existing tag results rather than repeating image analysis.

**4. Consistent application state**

Generated outfit decks, persisted planner selections, wear logs, and challenges have distinct responsibilities. Planning an outfit never counts as actually wearing it.

**5. Truthful failure handling**

The UI distinguishes between successful operations, unavailable AI services, exhausted recommendation decks, and usage-limit errors. Failed operations are never presented as successful actions.

**6. Automated quality checks**

GitHub Actions runs linting, type checking, production builds, and credential-free backend smoke tests.

---

## 🛠️ Technology stack

| Layer               | Technologies                                              |
| ------------------- | --------------------------------------------------------- |
| Frontend            | React 19, TanStack Start, TanStack Router, TanStack Query |
| Styling             | Tailwind CSS v4                                           |
| Rendering & Hosting | SSR, Cloudflare Workers                                   |
| Backend             | Python, FastAPI, psycopg 3                                |
| Database            | Supabase PostgreSQL, pgvector                             |
| Generative AI       | Google Gemini                                             |
| Embeddings          | all-MiniLM, vector similarity search                      |
| AI Agent            | Gemini + custom tools and orchestration                   |
| Virtual Try-on      | IDM-VTON, Hugging Face Spaces                             |
| CI/CD               | GitHub Actions                                            |
| Backend Hosting     | Render                                                    |

---

## 📁 Project structure

```text
Twinish/
│
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI application and routes
│   │   ├── storage/
│   │   │   └── db.py            # Database, caches, metering, challenges
│   │   ├── recommend/           # Retrieval and outfit generation
│   │   ├── agent/               # Shopping agent and custom tools
│   │   └── tagging/             # Vision tagging and evaluation
│   │
│   └── tests/                   # Backend smoke tests
│
├── frontend/
│   └── src/
│       ├── routes/              # Application pages and routes
│       └── lib/
│           └── api.ts           # Typed REST API client
│
└── .github/
    └── workflows/
        ├── ci.yml               # Automated quality checks
        └── keepalive.yml        # Service keepalive ping
```

---

## 🚀 Getting started

Want to run Twinish locally or explore its implementation? Follow the steps below.

### Prerequisites

- Python and pip
- Node.js and npm (or Bun)
- A [Google AI Studio API key](https://aistudio.google.com/apikey)
- A [Supabase](https://supabase.com/) project with PostgreSQL

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Twinish
```

### 2. Configure the backend

```bash
cd backend

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt

cp .env.example .env
```

Configure the required environment variables:

```env
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=your_supabase_database_url
```

Enable the PostgreSQL vector extension in Supabase:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

For an existing dataset, run the migration script when applicable:

```bash
python -m app.scripts.migrate_to_postgres
```

Start the API:

```bash
uvicorn app.main:app --reload --port 8000
```

API documentation will be available at:

`http://localhost:8000/docs`

Run the backend smoke tests:

```bash
python -m pytest tests -q
```

### 3. Configure the frontend

Open another terminal:

```bash
cd frontend

npm install
npm run dev
```

By default, the frontend API client uses:

```text
http://localhost:8000
```

You can override the API URL through `VITE_API_URL`.

---

## 🔌 API overview

The backend exposes a REST API for wardrobe management, outfit recommendations, analytics, and AI-powered operations.

| Method  | Endpoint                      | Description                                    |
| ------- | ----------------------------- | ---------------------------------------------- |
| GET     | `/api/stats`                  | Wardrobe statistics and cost-per-wear insights |
| GET     | `/api/wear-log/suggest-today` | Suggested outfit for today                     |
| POST    | `/api/wear-log/quick-log`     | Log an outfit and update challenges            |
| GET/PUT | `/api/planner/week`           | Weekly planner                                 |
| GET/PUT | `/api/planner/day`            | Daily outfit planning                          |
| GET     | `/api/challenges`             | Retrieve active challenges                     |
| PATCH   | `/api/items/{id}/price`       | Update item price                              |
| GET     | `/api/items/{id}/cpw`         | Calculate item cost-per-wear                   |
| POST    | `/api/items/upload`           | Upload and tag a wardrobe item                 |
| POST    | `/api/outfits/generate`       | Generate personalized outfits                  |
| POST    | `/api/outfits/{id}/rate`      | Rate a generated outfit                        |
| POST    | `/api/should-i-buy`           | Get an AI-powered shopping verdict             |
| POST    | `/api/fitting-room/tryon`     | Start a virtual try-on session                 |

For the authoritative endpoint definitions and request schemas, see `backend/app/main.py`.

---

## 📚 Documentation

| Document                               | Description                                                          |
| -------------------------------------- | -------------------------------------------------------------------- |
| [MASTERPLAN.md](MASTERPLAN.md)         | Product roadmap, architecture decisions, and project evolution       |
| [README-backend.md](README-backend.md) | AI tagging pipeline, technical deep-dive, and evaluation methodology |

---

## 🌱 What's next?

Twinish is an evolving project, with room to expand across personalized recommendations, wardrobe intelligence, and AI-powered fashion experiences.

The goal is simple: build technology that makes everyday decisions a little smarter, more personal, and more enjoyable.

---

\<p align="center">
&#x20; \<strong>Built with curiosity, AI, and a love for making things smarter. 💜\</strong>
&#x20; \<br/>
&#x20; \<sub>Twinish · A personal project by Yosr Akrout\</sub>
\</p>
