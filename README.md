# llm-brain — AI-Augmented Digital Brain

See demo and full case study: [pedrorodas.com/projects](https://www.pedrorodas.com/#projects)

Encefalus is a local, multi-tenant personal knowledge system. A person uploads the files that make up their life — notes, mail, spreadsheets, images, and video — and the system turns them into memory the model can search, answer from, and reason over. The same account can chat in the browser or on an iPhone. Free chat uses the base model. Premium chat uses that person’s memory. Premium on the phone can also run a LoRA pack trained on that person’s records, with no network.

This repository is the MVP for the UPS MSc thesis *AI-Augmented Digital Brain*.

**Authors:** Pedro David Rodas Mantilla · Giovanny Daniel Jácome Cajamarca
**Tutor:** Ing. Rodolfo Bojorque, PhD
**Institution:** Universidad Politécnica Salesiana
**Research line:** Sistemas Informáticos e Inteligencia Artificial en Ciencia de Datos

## Table of contents

- [Goal](#goal)
- [Key features](#key-features)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Tech stack](#tech-stack)
- [Requirements](#requirements)
- [Run the project](#run-the-project)
- [Request paths](#request-paths)
- [Security](#security)
- [Tests and CI](#tests-and-ci)
- [Thesis evidence](#thesis-evidence)
- [OpenSpec](#openspec)
- [Contributing](#contributing)

## Goal

The product goal is a Brain–LLM symbiosis for one person: infinite-feeling memory, personal knowledge management, and decision support, without sending that memory to a hosted model API.

The engineering goal is a system you can run on one machine. Docker Compose runs the application services. Two processes stay on the host, because they hold the model weights: Qwen3.5-4B on port **8003**, and LoRA training on port **8004**. The iPhone runs a quantized GGUF with `llama.rn` on the GPU through Metal. AWS (Bedrock, ECS, API Gateway) is out of scope for this MVP.

## Key features

- **One-tap memory.** An upload is stored, parsed, and distilled into subject–predicate–object triples. Those triples become the passages retrieval can search.
- **Personal RAG.** Premium answers are conditioned on that user’s chunks. Retrieval asks for the top 8 neighbors (`RAG_TOP_K`). Chunk text is encrypted with Fernet before it is written into Chroma. The HNSW index keeps the raw float vectors, because it cannot search ciphertext.
- **Three ways to answer.**
  - Web, free: base Qwen3.5-4B, no memory.
  - Web, premium: the same base model, with retrieved context added by the agents service.
  - iPhone, on device: a GGUF Q4_K_M pack. Free uses the base pack. Premium can use that user’s LoRA pack. Digital Brain mode leaves the phone and calls the host model plus that user’s memory.
- **Local LoRA.** Training is a manual `POST /train`. The host fine-tune process writes an adapter and can export a Q4 pack for the phone. The chat process on port 8003 does not load that adapter.
- **Decision support.** A what-if question returns an optimistic, a baseline, and a pessimistic scenario, each with assumptions and the memory files it used.
- **Life analytics.** Daily metrics (sleep, productivity, meetings, focus) are correlated with Pearson’s r and drawn as a React scatter. The chart is not Chart.js. Recharts is in the UI kit and is not this screen.
- **Scam shield.** A pasted message, image, or video is scored against a labeled corpus and a model verdict. Phishing and scam should alert. Ordinary mail should not.
- **Symbiotic loop.** LangGraph agents (`reason_graph`, `learn_graph`) call a local tool registry at `/mcp/tools`. Those tools wrap RAG, the host model, the simulator, Shield, and analytics. `learn_graph` does not start a training job by itself.
- **Per-user isolation.** Every store is keyed by `user_id`. The JWT carries `subscription_tier`. Passwords are PBKDF2-HMAC-SHA256, 200000 iterations, stored as `salt$hash`.

## Architecture

![Encefalus architecture: clients, API edge, Docker Compose services, on-device GGUF, and the Mac host model](docs/architecture/encefalus-architecture.png)

The picture has five regions.

**Clients.** The browser talks only to the web app. The iPhone runs `llama.rn`. On Device and Free never call port 8003. Digital Brain does: `POST /api/chat`.

**Edge.** The web app is TanStack Start / React. Compose publishes it at [http://localhost:3080](http://localhost:3080); the container listens on 3000. The API Router on port **8000** is the only client entry. It checks the JWT, rate-limits premium routes, and forwards work. It does not embed or generate.

**Docker Compose.** These are the application services:

| Service | Port | Role |
|---------|------|------|
| API Router | 8000 | Auth, routing, Kafka producer, on-device pack download |
| ETL | 8001 | Load a file, ask the model for triples, write JSONL |
| RAG | 8002 | Chunk, embed, search. Top-k defaults to 8 |
| Agents | 8006 | Premium `reason_graph` and the local `/mcp/tools` registry |
| Simulator | 8007 | What-if scenarios |
| Analytics | 8008 | Daily metrics and Pearson pairs |
| Shield | 8009 | Scam and phishing scan |
| Chroma | 8005 → 8000 | Vector index |
| MongoDB | 27017 | Users, documents (GridFS), metrics, scans, simulations |
| Kafka | 9092 | `file.uploaded` and premium `session.turn.completed` |
| Web | 3080 → 3000 | The browser UI |

**On-device storage.** The phone holds a GGUF Q4_K_M file: the base pack, or the LoRA pack exported for that user. ExecuTorch, Core ML, and the Apple Neural Engine do not run this model.

**Mac host, outside Compose.** There is no LLM image.

| Process | Port | What it serves |
|---------|------|----------------|
| Qwen3.5-4B | 8003 | Base weights. `qwen_local` is PyTorch on Metal (Mac) or CUDA. `ollama` is the local Ollama server (Linux and Windows). `POST /chat` does not stream. |
| Fine-tune | 8004 | PEFT LoRA over the same base model. Manual trigger. Writes the adapter and the phone pack under `data/`. |

Compose reaches both through `host.docker.internal`. `QWEN_MOCK=true` skips the weights entirely. That is the CI default. `QWEN_ADAPTER_PATH` is empty, so port 8003 stays the base model even after a user has an adapter on disk.

A fuller account of the running system is [docs/architecture/current-runtime.md](docs/architecture/current-runtime.md). C4 drawings live under [openspec/changes/objective-1-0-architecture-repo/output/diagrams/](openspec/changes/objective-1-0-architecture-repo/output/diagrams/).

## Repository layout

```text
llm-brain/
├─ apps/
│  ├─ web/                 # TanStack Start / React
│  └─ mobile/              # React Native · llama.rn
├─ services/
│  ├─ api-router/          # Gateway :8000
│  ├─ etl/                 # Distillation :8001
│  ├─ rag/                 # Retrieval :8002
│  ├─ llm/                 # Host model :8003 (not a Compose service)
│  ├─ finetune/            # LoRA :8004 (host process; Compose does not publish the port)
│  ├─ agents/              # Graphs and tools :8006
│  ├─ simulator/           # What-if :8007
│  ├─ analytics/           # Correlations :8008
│  └─ shield/              # Scam scan :8009
├─ docs/
│  ├─ architecture/        # Runtime, stack, security, this diagram
│  ├─ local-execution.md
│  └─ running-llm-local.md
├─ openspec/               # Proposals, specs, and tasks per objective
├─ thesis/evidence/        # Measured numbers for the thesis
├─ docker-compose.yml
└─ .env.example-mac / .env.example-linux
```

`data/` is gitignored. It holds weights, Chroma contents, triples, adapters, and training logs.

## Tech stack

| Layer | Choice |
|-------|--------|
| Language | Python 3.13, TypeScript |
| HTTP | FastAPI, uvicorn |
| Web | TanStack Start, React |
| Phone | React Native 0.81, `llama.rn` (llama.cpp on Metal) |
| Agents | LangGraph, local tool registry |
| Documents | MongoDB 7, GridFS |
| Vectors | Chroma, 2048-d Qwen3-VL-Embedding-2B |
| Model | Qwen3.5-4B base, plus optional PEFT LoRA |
| Bus | Kafka |
| Auth | JWT HS256, PBKDF2-HMAC-SHA256 |
| Packaging | Docker Compose, GitHub Actions |

## Requirements

| Tool | Notes |
|------|--------|
| Docker Desktop or Docker Engine | Compose v2 |
| Python | 3.13 (CI). A local 3.13 venv is what the services expect |
| Git, curl | |
| Disk | About 10 GB for the bfloat16 checkpoint, about 3 GB for images. Ollama’s Q4 pull is about 4 GB and replaces the checkpoint on Linux and Windows |
| Mac GPU path | Apple Silicon. `qwen_local` needs Metal. CPU is refused |
| Linux / Windows | [Ollama](https://ollama.com) and `ollama pull qwen3.5:4b` |
| iPhone app | Xcode, CocoaPods, a device or simulator, Node.js |

Ports that must be free: `8000`–`8009`, `3080`, `9092`, `27017`. Ollama also uses `11434` when that backend is selected.

## Run the project

Full narrative, including what to edit if a port is taken: [docs/local-execution.md](docs/local-execution.md). The model process alone: [docs/running-llm-local.md](docs/running-llm-local.md).

### 1. Clone and install Python dependencies

There is no root `requirements.txt`. Install each service, then the Mac GPU stack if you will load the checkpoint in-process.

```bash
git clone https://github.com/da-ros/llm-brain.git
cd llm-brain
python3 -m venv .venv
source .venv/bin/activate
for f in services/*/requirements.txt; do pip install -r "$f"; done
pip install -r services/llm/requirements-gpu.txt   # Mac, qwen_local only
```

### 2. Environment

```bash
cp .env.example-mac .env      # Apple Silicon
# cp .env.example-linux .env  # Linux or Windows, via Ollama
```

The Mac preset sets `LLM_BACKEND=qwen_local`, `QWEN_DEVICE=mps`, and `QWEN_MOCK=false`. The Linux preset sets `LLM_BACKEND=ollama` and `OLLAMA_MODEL=qwen3.5:4b`.

`QWEN_MOCK=true` overrides the backend. With no `.env`, the model process stays on the mock and never loads weights.

Compose reads a few `${...}` values from this file (`JWT_SECRET_KEY`, `FERNET_KEY`, `EMBEDDING_MOCK`, `LORA_MOCK`, timeouts). Service URLs inside Compose are fixed in `docker-compose.yml`.

### 3. Weights

Mac, in-process:

```bash
pip install -U huggingface_hub
HF_HOME=data/huggingface hf download Qwen/Qwen3.5-4B
```

The first real request also downloads the checkpoint into `data/huggingface` (gitignored). Doing it first avoids the 600 s inference timeout. If the model card requires a license, accept it on Hugging Face and run `hf auth login` once.

Linux or Windows:

```bash
ollama pull qwen3.5:4b
```

Leave `ollama serve` running. `OLLAMA_THINK=false` (the default) skips the long thinking trace and is the right setting for chat and triple extraction.

### 4. Start the model on the host

Containers call `http://host.docker.internal:8003`, so this process has to be up first.

```bash
source .venv/bin/activate
cd services/llm
uvicorn main:app --host 0.0.0.0 --port 8003
```

```bash
curl http://localhost:8003/health
```

`provider` is `qwen-local`, `ollama`, or `mock`. A mock health check means `QWEN_MOCK` is still true.

### 5. Start Compose

From the repo root, in another terminal:

```bash
docker compose up --build
```

This builds the application images and starts MongoDB, Kafka, Chroma, the web app, and the services in the table above. It does **not** start port 8003.

Open [http://localhost:3080](http://localhost:3080).

### 6. Smoke test

```bash
curl http://localhost:8003/health   # host model
curl http://localhost:8000/health   # API Router
curl http://localhost:8002/health   # RAG
```

Create an account with `POST /api/auth/signup`, then `POST /api/auth/signin`. The token goes on later calls as `Authorization: Bearer …`. Endpoint shapes are in [docs/testing/local-endpoints.md](docs/testing/local-endpoints.md).

### 7. Fine-tune on the host (optional)

The router calls `http://host.docker.internal:8004`. Compose defines a fine-tune image and does not publish that port, so training from the app needs a host process:

```bash
source .venv/bin/activate
cd services/finetune
uvicorn main:app --host 0.0.0.0 --port 8004
```

`POST /train` is manual. `LORA_MOCK=true` writes a stub adapter and does not load the base checkpoint. A real job needs the same Qwen weights as port 8003, PEFT, and Metal or CUDA. Do not run it while port 8003 is holding those weights unless the machine has the memory for both.

### 8. iPhone (optional)

```bash
cd apps/mobile
npm install
npm start          # Metro on port 8088
npm run ios        # separate terminal
```

Set `API_BASE_URL` in `apps/mobile/src/config.ts` to the LAN address of the machine running the API Router, port 8000. The phone downloads its GGUF through that router. On-device chat then runs locally. Digital Brain chat uses the API.

## Request paths

**Upload.** `POST /api/upload` checks the JWT, the MIME type, and the size limit, stores the bytes in GridFS, and publishes `file.uploaded`. The API returns 202. ETL loads the file, calls `POST /extract` on port 8003, and writes `data/triples/{user_id}/{correlation_id}.jsonl`. The router then calls RAG `POST /ingest`. RAG chunks (about 1000 characters, 200 overlap), embeds, and upserts Chroma plus a Mongo catalog row.

**Free web chat.** The router calls port 8003 with no retrieved context and does not publish a Kafka turn.

**Premium web chat.** The router calls the agents service. `reason_graph` retrieves context (top 8, then the rest of a matched note when the chunk is one row of a larger passage) and calls port 8003 with that context.

**Shield, analytics, simulator.** Each is its own premium route. Each may call port 8003. Their inputs are not the chat transcript: a message to scan, a metrics file, or a what-if question.

**On-device chat.** `llama.rn` generates on the phone. The host model is not involved.

## Security

Passwords never leave the API Router as plaintext. The stored form is `salt$hash` from PBKDF2-HMAC-SHA256. The JWT is HS256 and carries the subscription tier. Queries and vectors are scoped by `user_id`.

Fernet encrypts RAG chunk text and stores a ciphertext copy of each vector in metadata. Search itself uses the raw floats in the HNSW index.

CI on branches other than `main` runs ruff, pytest, and Snyk. Pytest sets `EMBEDDING_MOCK=true` and mocks the database and the model. A green suite means the functions behave. It does not mean a real retrieval or a real generation was measured.

`.env` is gitignored. Do not commit it, the `data/` tree, or a GGUF.

## Tests and CI

```bash
source .venv/bin/activate
# from a service directory, for example:
cd services/rag && pytest
```

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on branches other than `main`. [`.github/workflows/docker.yml`](.github/workflows/docker.yml) runs on `main` and builds nine images: api-router, etl, rag, finetune, agents, simulator, shield, analytics, and web. There is no LLM image.

## Thesis evidence

Measured numbers for chapters 3.1, 3.3, and 3.4 live only in [`thesis/evidence/`](thesis/evidence/). The acceptance matrix, the run files, and the figure list are there. If a number is not in that directory, it was not a result of this round. `kind: mock` rows are tests, not measurements.

How the system runs, when a design note disagrees with the code, is [docs/architecture/current-runtime.md](docs/architecture/current-runtime.md).

## OpenSpec

Design history is an OpenSpec change per objective: proposal, specs, design, tasks.

```bash
npx openspec list
npx openspec show objective-9-alpha-validation
npx openspec validate --all
```

In Cursor, `/opsx-propose`, `/opsx-apply`, and `/opsx-archive` drive the same files.

## Contributing

Commits follow [Conventional Commits](https://www.conventionalcommits.org/). See [CONTRIBUTING.md](CONTRIBUTING.md).

See demo and full case study: [pedrorodas.com/projects](https://www.pedrorodas.com/#projects)
