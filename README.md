# Bisharah Estephan

**Technology partner, consultant & solutions architect**

I'm Bisharah Estephan, a solutions architect, software engineer and technology partner working worldwide in English and Arabic. I design, build and run AI systems, SaaS platforms, mobile apps and cloud infrastructure, and I run my own studio, [Estephan](https://estephansoftware.com).

I design systems, write them, run them in production and fix them when they break.

## Systems I've built and run

<picture><source media="(max-width: 1199px)" srcset="./assets/map-phone.svg"><img alt="Map of seven systems by layer. Channels: WhatsApp, Telegram, Messenger, Instagram, email and web. Agents: 1 agents in production, 2 agent orchestration. Platform: 3 multi-tenant SaaS. Models: 4 LLM inference, 5 judge distillation, 6 speech and video. Across every layer: 7 security." src="./assets/map-wide.svg"></picture>

### Agents

**1 · Agents in production.** Tool-calling sales and support agents, MCP servers, browser agents, and regression suites in English and several Arabic dialects.

**2 · Agent orchestration.** A scheduler for many coding agents at once: Swift apps for macOS and Apple Watch, a CLI, an MCP server and a PyCharm plugin.

### Platform

**3 · Multi-tenant SaaS.** FastAPI services on Kubernetes with PostgreSQL row-level security, usage metering, RAG, and one inbox across WhatsApp, Telegram, Messenger, Instagram, email and web.

<picture><source media="(max-width: 1199px) and (prefers-reduced-motion: reduce)" srcset="./assets/saas-phone-still.svg"><source media="(max-width: 1199px)" srcset="./assets/saas-phone.svg"><source media="(prefers-reduced-motion: reduce)" srcset="./assets/saas-wide-still.svg"><img alt="Drawing of the SaaS platform. Six channels arrive in one inbox, are handled by FastAPI services on Kubernetes with RAG and usage metering, and are stored in PostgreSQL, where row-level security separates the tenants." src="./assets/saas-wide.svg"></picture>

<details>
<summary><b>Tools: Backend</b></summary>
<br>

FastAPI · Flask · Node.js · Express · Laravel · CodeIgniter · SQLAlchemy · Alembic · Prisma

</details>

<details>
<summary><b>Tools: Frontend and mobile</b></summary>
<br>

React · Next.js · Vue · Angular · Inertia · Tailwind · three.js · GSAP · Vite · React Native · Expo · Flutter · PWA

</details>

<details>
<summary><b>Tools: Data</b></summary>
<br>

PostgreSQL · pgvector · MySQL · MongoDB · Redis · Elasticsearch · SQLite · MinIO/S3 · Streamlit · Plotly · Power BI

</details>

<details>
<summary><b>Tools: Cloud and DevOps</b></summary>
<br>

Kubernetes · Helm · Docker · Terraform · AWS (EKS, RDS, S3) · GCP · Azure Pipelines · DigitalOcean · Cloudflare Zero Trust · GitHub Actions · Jenkins · nginx · Caddy · Prometheus · Grafana · Loki · Tailscale · Vercel · Heroku · Railway · Plesk

</details>

<details>
<summary><b>Tools: Platforms</b></summary>
<br>

WordPress · WooCommerce · LearnDash · Moodle · Medusa · Electron · SharePoint · Power Apps · Power Automate

</details>

### Models

**4 · LLM inference.** Moved production workloads from hosted APIs to self-hosted vLLM: FP8 weights, KV-cache quantisation and offload, prefix caching, and a fair-queue gateway across tenants. Capacity set by measured concurrency, not guesswork.

<picture><source media="(max-width: 1199px) and (prefers-reduced-motion: reduce)" srcset="./assets/inference-phone-still.svg"><source media="(max-width: 1199px)" srcset="./assets/inference-phone.svg"><source media="(prefers-reduced-motion: reduce)" srcset="./assets/inference-wide-still.svg"><img alt="Drawing of the inference setup. Tenants send requests to a fair-queue gateway, which feeds self-hosted vLLM running FP8 weights, prefix caching, and a quantised and offloaded KV cache." src="./assets/inference-wide.svg"></picture>

**5 · Judge distillation.** Turned an LLM judge, checked against human ratings, into a small Bradley–Terry reward model. LoRA training on my own RTX 5090.

**6 · Speech and video.** Built a 12-step dubbing pipeline: transcription, translation, speech synthesis and lip sync.

<details>
<summary><b>Tools: AI and ML</b></summary>
<br>

vLLM · Ollama · Hugging Face Transformers · PyTorch · scikit-learn · LoRA · MLX · Whisper · LangChain · LlamaIndex · Vertex AI · AWS Bedrock · OpenAI · Anthropic · OpenRouter · Weights & Biases · MCP · RAG · Open WebUI · RunPod

</details>

### Across every layer

**7 · Security.** Tenant-isolation and access-control reviews, hardening, and incident response on compromised web systems.

<details>
<summary><b>Tools: Automation, media and testing</b></summary>
<br>

Scrapy · Selenium · Playwright · Vitest · pytest · Remotion · ffmpeg

</details>

## Languages

- **Production:** Python · TypeScript · JavaScript · PHP · SQL · Bash · HTML/CSS/Sass
- **Also built with:** Swift · Go
- **Working knowledge:** Dart · Kotlin · Java
- **Led teams in:** C#/.NET

## Open code

- **[pathcreators](https://github.com/estephanbe/pathcreators):** runs a FaithTech build night end to end: Kubernetes, AI gateway, Python, Go and TypeScript. Public source, noncommercial licence.
- **[train-a-model-in-1-hour](https://github.com/estephanbe/train-a-model-in-1-hour):** a readability classifier for English text, trained and validated within an hour, with its evaluation and limits written up. Python, scikit-learn and DeBERTa.

**Studio:** [estephansoftware.com](https://estephansoftware.com)
