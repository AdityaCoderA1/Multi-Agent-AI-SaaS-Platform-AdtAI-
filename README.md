# adtAI — Multi-Agent AI Workspace

adtAI is a full-stack, microservices-based multi-agent AI platform built with **React**, **Vite**, **Node.js**, **Express**, and **LangGraph**. It routes user prompts across specialized AI agents (chat, coding with live preview artifacts, web search, URL reader, PDF/PPT generation, image generation, vision, and PDF RAG) with real-time SSE streaming, multi-model fallback routing, Redis session & rate-limit management, AWS S3 file delivery, and Razorpay billing.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Specialized Agents & LangGraph Workflow](#specialized-agents--langgraph-workflow)
- [Models, Credits & Rate Limits](#models-credits--rate-limits)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [Installation & Running Locally](#installation--running-locally)
- [API Endpoints](#api-endpoints)

---

## Architecture Overview

```text
┌─────────────────────────┐
│   Frontend (Vite/React) │  http://localhost:5173
│   Firebase Auth + Redux │
└───────────┬─────────────┘
            │  HTTP / SSE + Cookies
            ▼
┌─────────────────────────┐
│    API Gateway (:8000)  │  CORS, Helmet, Rate Limiting, Auth Middleware, Download Proxy
└──┬─────┬─────┬─────┬────┘
   │     │     │     │
   │     │     │     └──────────────────────┐
   ▼     ▼     ▼                            ▼
┌──────┐ ┌──────┐ ┌───────────────┐   ┌──────────┐
│ Auth │ │ Chat │ │     Agent     │   │ Billing  │
│:8001 │ │:8002 │ │     :8003     │   │  :8004   │
└──┬───┘ └──┬───┘ └───────┬───────┘   └────┬─────┘
   │        │             │                │
   ▼        ▼             ▼                ▼
MongoDB  MongoDB   LangGraph + LLMs     MongoDB
+ Redis            + Qdrant + S3        + Razorpay
                   + Tavily + Redis
```

---

## Features

- **Intelligent Supervisor Routing (`LangGraph`)**: Automatically classifies prompts into the right agent (`chat`, `coding`, `search`, `read`, `pdf`, `ppt`, `image`, `vision`, `pdf_rag`), detects uploaded images/PDFs, and asks for clarification on ambiguous queries.
- **Quality Evaluator Loop**: Evaluates agent outputs and automatically retries (up to 2 attempts) if a response is empty or malformed.
- **Real-Time SSE Streaming & Stop Generation**: Streams tokens live to the UI with `AbortController` cancellation support.
- **Interactive Code Artifact Panel**:
  - Multi-file Monaco Editor (`@monaco-editor/react`) with copy-to-clipboard and syntax highlighting.
  - Live sandboxed `iframe` preview for generated `index.html` + `style.css` + `script.js` web projects.
  - Automatic extraction of multi-line markdown code blocks (3+ lines) into the artifact panel.
- **Multi-Model Selector with Automatic Fallbacks**: Switch between **Auto**, **Gemini 2.5 Flash**, **Llama 3.3 70B**, and **DeepSeek Chat**, backed by LangChain `.withFallbacks()` resilience.
- **Document & Multimodal Workflows**:
  - **PDF RAG**: Upload PDFs, chunk & embed with `gemini-embedding-001`, and query conversation-scoped collections in **Qdrant**.
  - **Vision**: Upload images for OCR, chart/table explanation, and visual Q&A.
  - **PDF & PPTX Generation**: Create styled PDFs (`pdfkit`) and PowerPoint decks (`pptxgenjs`), stored on **AWS S3** with 24-hour pre-signed download links.
  - **Web Search & URL Reader**: Live search via **Tavily** (with Redis caching) and clean Markdown extraction from URLs via **Cheerio** + **Turndown**.
- **Voice Input & Custom Instructions**: Browser Speech Recognition (`SpeechRecognition` / `webkitSpeechRecognition`) and persistent per-user custom system instructions.
- **Authentication, Themes & Billing**:
  - Google & GitHub OAuth via **Firebase**, verified by `firebase-admin` and backed by HttpOnly **Redis** session cookies.
  - Light / Dark / System theme support.
  - Credit-based usage and **Razorpay** checkout integration (`Free`, `Starter`, `Pro` plans).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Redux Toolkit, React Router v7, Tailwind CSS v4, Framer Motion, Monaco Editor, Lucide React, React Markdown (`remark-gfm`), React Syntax Highlighter, Firebase JS SDK, Axios |
| **API Gateway** | Node.js, Express 5, `express-http-proxy`, `express-rate-limit`, Helmet, Morgan, Cookie Parser, ioredis |
| **AI & Agents** | `@langchain/langgraph`, `@langchain/google-genai`, `@langchain/groq`, `@langchain/openrouter`, `@langchain/qdrant`, `@langchain/tavily`, `@langchain/textsplitters`, `pdf-parse`, `pdfkit`, `pptxgenjs`, `cheerio`, `turndown`, `multer` |
| **Auth & Data** | Firebase Admin SDK, MongoDB (Mongoose), Redis (`ioredis`), Qdrant Vector DB, AWS S3 (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`) |
| **Payments** | Razorpay (`razorpay` SDK + Web Checkout) |

---

## Project Structure

```text
adtAI/
├── backend/
│   ├── docker-compose.yml              # Redis container (maps 6179:6379)
│   ├── package.json                    # Root script to run all services concurrently
│   ├── start_all.bat                   # Windows batch launcher for all backend services
│   ├── shared/
│   │   └── redis/redis.js              # Shared ioredis client
│   ├── gateway/                        # API Gateway (Port 8000)
│   │   ├── index.js                    # Proxies, Helmet CSP, CORS, rate limiters, /api/download
│   │   ├── middlewares/auth.middleware.js
│   │   ├── controllers/user.controller.js
│   │   └── utils/proxyWithHeaders.js   # Injects x-user-id, email, avatar, custom instructions
│   └── services/
│       ├── auth/                       # Auth & User Service (Port 8001)
│       │   ├── config/firebase.js      # Firebase Admin initialization
│       │   ├── controllers/auth.controllers.js
│       │   ├── models/user.model.js
│       │   └── routes/auth.routes.js
│       ├── chat/                       # Conversations & Messages Service (Port 8002)
│       │   ├── controllers/chat.controller.js
│       │   ├── models/conversation.model.js
│       │   ├── models/message.model.js
│       │   └── routes/chat.routes.js
│       ├── agent/                      # LangGraph Multi-Agent Service (Port 8003)
│       │   ├── agents/                 # chat, coding, imageGen, pdf, pdfRag, ppt, read, search, vision
│       │   ├── config/                 # db.js, multer.js, agentRateLimit.js
│       │   ├── controllers/agent.controller.js
│       │   ├── graph/                  # supervisor.graph.js, router.node.js, evaluator.node.js, state.js
│       │   ├── routes/agent.route.js
│       │   └── utils/                  # model.js, memory.js, s3.js, uploadToS3.js, vectorStore.js, etc.
│       └── billing/                    # Razorpay Billing Service (Port 8004)
│           ├── config/                 # plans.js, credits.js, razorpay.js, db.js
│           ├── controllers/billing.controller.js
│           ├── models/payment.model.js
│           └── routes/billing.routes.js
└── frontend/                           # React + Vite Client (Port 5173)
    ├── firebase.js                     # Firebase client auth (Google & GitHub providers)
    ├── src/
    │   ├── components/                 # ArtifactPanel, BillingDrawer, ChatArea, ChatInput, MessageList, ModelSelector, SettingsModal, Sidebar, etc.
    │   ├── features/                   # agent.api.js, billing.api.js, conversation.api.js, message.api.js
    │   ├── hooks/useCurrentUser.jsx
    │   ├── pages/                      # Home, Chat, Privacy, Terms
    │   ├── redux/                      # store.js, user.slice.js, conversation.slice.js, message.slice.js
    │   └── utils/                      # axios.js, detectLanguage.js
    └── package.json
```

---

## Specialized Agents & LangGraph Workflow

The agent workflow in `backend/services/agent/graph/supervisor.graph.js` flows as:

`__start__` → `router` → `[Selected Agent]` → `evaluator` → `__end__` *(or retry agent on failure, max 2 retries)*  
*(Note: `search` routes its results into `chat` → `evaluator` → `__end__`.)*

| Agent | Node ID | Purpose |
| :--- | :--- | :--- |
| **Chat** | `chat` | General Q&A, conversation memory, and synthesis of `search` results. |
| **Coding** | `coding` | Generates multi-file HTML/CSS/JS web apps for the live preview panel or markdown code snippets. |
| **Web Search** | `search` | Rewrites contextual queries and searches via Tavily (with Redis result caching). |
| **Link Reader** | `read` | Scrapes URLs from prompts using Axios + Cheerio and converts HTML to Markdown with Turndown. |
| **PDF Generator** | `pdf` | Creates formatted PDF documents (from text or images) via `pdfkit` and uploads to S3. |
| **PPT Generator** | `ppt` | Builds styled `.pptx` slide decks via `pptxgenjs` and uploads to S3. |
| **Image Generator** | `image` | Enhances prompts via LLM, fetches generated images from Pollinations, and uploads to S3. |
| **Vision** | `vision` | Analyzes uploaded images (OCR, charts, tables, descriptions). Triggered automatically for image uploads. |
| **PDF RAG** | `pdf_rag` | Parses uploaded PDFs (`pdf-parse`), indexes chunks in Qdrant (`gemini-embedding-001`), and answers grounded questions. Triggered automatically for PDF uploads. |

---

## Models, Credits & Rate Limits

### Supported LLMs (`backend/services/agent/utils/model.js`)
- **Gemini 2.5 Flash** (`gemini-2.5-flash` via `@langchain/google-genai`)
- **Llama 3.3 70B** (`llama-3.3-70b-versatile` via `@langchain/groq`)
- **DeepSeek Chat** (`deepseek/deepseek-chat` via `@langchain/openrouter`)
- **Auto mode**: Uses DeepSeek Chat for `coding`, Gemini 2.5 Flash for `vision`, and Llama 3.3 70B for other agents, each with automatic cross-provider fallbacks.

### Credit Costs & Per-Minute Agent Rate Limits
| Agent | Credit Cost | Per-User Rate Limit (Redis) |
| :--- | :---: | :---: |
| `chat` | 1 | 20 req / min |
| `search` | 5 | 5 req / min |
| `coding` | 10 | 5 req / min |
| `pdf` | 10 | 5 req / min |
| `ppt` | 10 | 5 req / min |
| `image` | 10 | 3 req / min |

*Gateway-level IP limits (`express-rate-limit`): 100 requests / 15 min overall, and 30 requests / hour on `/api/agent`.*  
*File uploads (`multer`): PDF and image files only, up to 10 files per request, max 20 MB per file.*

### Billing Plans (`backend/services/billing/config/plans.js`)
| Plan | Price (INR) | Credits | Validity |
| :--- | :---: | :---: | :---: |
| **Free** | ₹0 | 100 | 30 days |
| **Starter** | ₹199 | 500 | 30 days |
| **Pro** | ₹499 | 1000 | 30 days |

---

## Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** (local or Atlas cluster)
- **Redis** (local instance or Docker via `backend/docker-compose.yml`)
- **Qdrant** (Cloud or local instance for PDF RAG)
- **Firebase Project** (Authentication enabled for Google/GitHub + Admin SDK service account)
- **API Keys**: Google Gemini, Groq, OpenRouter, Tavily, AWS S3 bucket credentials, and Razorpay test/live keys

---

## Environment Variables

Each service and the frontend includes a `.env.example` template. Copy each `.env.example` to `.env` and fill in your credentials:

### 1. Frontend (`frontend/.env`)
```env
VITE_FIREBASE_API_KEY="your-firebase-api-key"
VITE_FIREBASE_AUTH_DOMAIN="your-app.firebaseapp.com"
VITE_FIREBASE_PROJECT_ID="your-project-id"
VITE_FIREBASE_STORAGE_BUCKET="your-app.firebasestorage.app"
VITE_FIREBASE_MESSAGING_SENDER_ID="your-sender-id"
VITE_FIREBASE_APP_ID="your-app-id"
VITE_SERVER_URL="http://localhost:8000"
VITE_RAZORPAY_KEY="rzp_test_yourkey"
```

### 2. API Gateway (`backend/gateway/.env`)
```env
PORT=8000
REDIS_URL=redis://localhost:6379
AUTH_SERVICE=http://localhost:8001
CHAT_SERVICE=http://localhost:8002
AGENT_SERVICE=http://localhost:8003
BILLING_SERVICE=http://localhost:8004
```

### 3. Auth Service (`backend/services/auth/.env`)
```env
PORT=8001
MONGODB_URL=mongodb+srv://<username>:<password>@cluster0.mongodb.net/adtai?retryWrites=true&w=majority
FRONTEND_URL=http://localhost:5173
# Provide either FIREBASE_SERVICE_ACCOUNT_KEY (raw JSON or Base64) OR place serviceAccount.json in backend/services/auth/
FIREBASE_SERVICE_ACCOUNT_KEY=
```
*(See `backend/services/auth/serviceAccount.example.json` for the service account file format.)*

### 4. Chat Service (`backend/services/chat/.env`)
```env
PORT=8002
MONGODB_URL=mongodb+srv://<username>:<password>@cluster0.mongodb.net/adtai?retryWrites=true&w=majority
```

### 5. Agent Service (`backend/services/agent/.env`)
```env
PORT=8003
MONGODB_URL=mongodb+srv://<username>:<password>@cluster0.mongodb.net/adtai?retryWrites=true&w=majority
GOOGLE_API_KEY=your-gemini-api-key
GROQ_API_KEY=your-groq-api-key
OPENROUTER_API_KEY=your-openrouter-api-key
TAVILY_API_KEY=your-tavily-api-key
CHAT_SERVICE=http://localhost:8002
AUTH_SERVICE=http://localhost:8001
GATEWAY_URL=http://localhost:8000
AWS_ACCESS_KEY_ID=your-aws-access-key-id
AWS_SECRET_ACCESS_KEY=your-aws-secret-access-key
AWS_REGION=us-east-1
AWS_BUCKET_NAME=your-s3-bucket-name
QDRANT_URL=https://your-cluster.qdrant.io
QDRANT_API_KEY=your-qdrant-api-key
```

### 6. Billing Service (`backend/services/billing/.env`)
```env
PORT=8004
MONGODB_URL=mongodb+srv://<username>:<password>@cluster0.mongodb.net/adtai?retryWrites=true&w=majority
AUTH_SERVICE=http://localhost:8001
RAZORPAY_KEY_ID=your-razorpay-key-id
RAZORPAY_KEY_SECRET=your-razorpay-key-secret
```

> **Note on Redis Port:** `backend/docker-compose.yml` exposes Redis on host port `6179` (`6179:6379`), which matches the fallback in `backend/shared/redis/redis.js`. If running Redis via `docker-compose.yml`, set `REDIS_URL=redis://localhost:6179` in `backend/gateway/.env` (or wherever `REDIS_URL` is configured).

---

## Installation & Running Locally

### 1. Start Redis
Using Docker (from `backend/`):
```bash
cd backend
docker compose up -d
```
*(Or ensure a local Redis server is running and `REDIS_URL` matches its port.)*

### 2. Install Dependencies
Install packages for the backend root, gateway, all microservices, and the frontend:
```bash
# Backend root & microservices
cd backend && npm install
cd gateway && npm install
cd ../services/auth && npm install
cd ../chat && npm install
cd ../agent && npm install
cd ../billing && npm install

# Frontend
cd ../../../frontend && npm install
```

### 3. Run the Backend Services
From `backend/`, start all 5 services concurrently:
```bash
cd backend
npm run dev
```
Or on Windows, double-click / run `backend/start_all.bat` to launch each service in its own terminal window.

### 4. Run the Frontend
```bash
cd frontend
npm run dev
```
Open **http://localhost:5173** in your browser.

---

## API Endpoints

All client requests go through the API Gateway (`http://localhost:8000`). Protected routes require a valid `session` cookie stored in Redis.

### Gateway & User
- `GET /` — Gateway health check
- `GET /api/me` — Get current authenticated user session *(protected)*
- `GET /api/download?url=<encoded_url>` — Proxy file/image downloads with attachment headers

### Auth (`/api/auth` → Auth Service)
- `POST /api/auth/login` — Verify Firebase ID token and create Redis session cookie
- `GET /api/auth/logout` — Clear session from Redis and cookies
- `PATCH /api/auth/internal/update-instructions` — Save user custom instructions

### Chat (`/api/chat` → Chat Service, *protected*)
- `POST /api/chat/create-conversation` — Create a new conversation
- `GET /api/chat/get-conversations` — List user conversations
- `POST /api/chat/update-conversation` — Rename/update conversation
- `POST /api/chat/save-message` — Persist a message
- `GET /api/chat/get-messages/:id` — Fetch messages for a conversation
- `DELETE /api/chat/delete-conversation/:id` — Delete a single conversation
- `DELETE /api/chat/delete-conversations` — Delete all conversations

### Agent (`/api/agent` → Agent Service, *protected*)
- `POST /api/agent/chat` — Multipart/JSON endpoint (`files` up to 10) streaming SSE responses from LangGraph
- `POST /api/agent/title` — Generate a 3–5 word conversation title from the initial prompt

### Billing (`/api/billing` → Billing Service, *protected*)
- `POST /api/billing/create-order` — Create a Razorpay order for `starter` or `pro`
- `POST /api/billing/verify-payment` — Verify Razorpay signature and upgrade user plan/credits
