# Bisharah Estephan

**Technology partner, consultant & solutions architect**

I'm Bisharah Estephan (بشارة اسطفان), a solutions architect and software engineer. I design, build and run AI and LLM systems, multi-tenant SaaS platforms, mobile apps and secure cloud infrastructure. I work worldwide as a technology partner, in English and Arabic, and I run my own software and AI studio, [Estephan](https://estephansoftware.com).

I design systems, write them, run them in production and fix them when they break.

[What I can help with](#what-i-can-help-with) · [Common questions](#common-questions) · [Contact](#contact)

## AI, SaaS and cloud systems I've built and run

<picture><source media="(max-width: 1199px)" srcset="./assets/map-phone.svg"><img alt="Map of seven systems by layer. Channels: WhatsApp, Telegram, Messenger, Instagram, email and web. Agents: 1 agents in production, 2 agent orchestration. Platform: 3 multi-tenant SaaS. Models: 4 LLM inference, 5 judge distillation, 6 speech and video. Across every layer: 7 security." src="./assets/map-wide.svg"></picture>

### AI agents

**1 · Agents in production.** Tool-calling sales and support agents, MCP servers, browser agents, and regression suites in English and several Arabic dialects. Customers ask in their own words, and the agent can act on a request as well as answer it.

**2 · Agent orchestration.** A scheduler for many coding agents at once: Swift apps for macOS and Apple Watch, a CLI, an MCP server and a PyCharm plugin. One person can run several projects at once and see which agent is waiting for them.

### SaaS platform

**3 · Multi-tenant SaaS.** FastAPI services on Kubernetes with PostgreSQL row-level security, usage metering, RAG, and one inbox across WhatsApp, Telegram, Messenger, Instagram, email and web. Each customer's data stays separate inside one shared platform, and the team answers every channel from one place.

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

### AI models: inference, training and speech

**4 · LLM inference.** Moved production workloads from hosted APIs to self-hosted vLLM: FP8 weights, KV-cache quantisation and offload, prefix caching, and a fair-queue gateway across tenants. Capacity set by measured concurrency, not guesswork. The models run on infrastructure the organisation controls, with a known limit on how many requests they can serve at once.

<picture><source media="(max-width: 1199px) and (prefers-reduced-motion: reduce)" srcset="./assets/inference-phone-still.svg"><source media="(max-width: 1199px)" srcset="./assets/inference-phone.svg"><source media="(prefers-reduced-motion: reduce)" srcset="./assets/inference-wide-still.svg"><img alt="Drawing of the inference setup. Tenants send requests to a fair-queue gateway, which feeds self-hosted vLLM running FP8 weights, prefix caching, and a quantised and offloaded KV cache." src="./assets/inference-wide.svg"></picture>

**5 · Judge distillation.** Turned an LLM judge, checked against human ratings, into a small Bradley–Terry reward model. LoRA training on my own RTX 5090. Quality scoring that needed a large model can then run on a small one.

**6 · Speech and video.** Built a 12-step dubbing pipeline: transcription, translation, speech synthesis and lip sync. One recording can be heard in another language, with the lips matched to the new voice.

<details>
<summary><b>Tools: AI and ML</b></summary>
<br>

vLLM · Ollama · Hugging Face Transformers · PyTorch · scikit-learn · LoRA · MLX · Whisper · LangChain · LlamaIndex · Vertex AI · AWS Bedrock · OpenAI · Anthropic · OpenRouter · Weights & Biases · MCP · RAG · Open WebUI · RunPod

</details>

### Security across every layer

**7 · Security.** Tenant-isolation and access-control reviews, hardening, and incident response on compromised web systems. I check that one customer can't reach another's data, and I clean up systems that have been attacked.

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

## What I can help with

- **Planning:** solution architecture, feasibility studies and business plans, before anything is built.
- **Building:** AI agents and assistants, SaaS platforms, mobile apps, websites, online shops and learning platforms.
- **Running AI on your own servers:** moving from hosted APIs to self-hosted models, with capacity measured first.
- **Cloud and security:** running systems on Kubernetes, hardening them, and cleaning up after an attack.
- **Getting unstuck:** taking over a stalled project or a system someone else built.
- **Data and people:** dashboards leaders can act on, automation of repeated work, training and hackathons.

## Common questions

### Do you advise, or do you build?

Both. I plan the system, write the code myself, and lead the team when the work needs more hands. I've spent more than a decade working in and with institutions, so I work on the business case as well as the technology.

### Can you move our AI from a hosted API to our own servers?

Yes. I've moved production LLM workloads from hosted APIs to self-hosted vLLM, behind a gateway that shares capacity fairly between tenants. I set capacity by measuring how many requests the hardware handles at once.

### How do you keep each customer's data separate in a multi-tenant SaaS platform?

With PostgreSQL row-level security: the database itself checks which customer each row belongs to, so separation doesn't depend on the application code alone. I also review tenant isolation and access control across the whole system.

### Can AI agents answer customers in Arabic dialects?

Yes. I've built sales and support agents that work in English and several Arabic dialects, with regression suites that test their answers in those dialects, not only in formal Arabic.

### Can you take over a system someone else built?

Yes, including one that has stalled or been attacked. I review the code, the access and the infrastructure first, then fix, secure and extend it.

## Contact

Tell me about the problem; you don't need a specification. Write in English or Arabic, from anywhere.

- **Studio:** [estephansoftware.com](https://estephansoftware.com), or its [contact page](https://estephansoftware.com/contact/)
- **LinkedIn:** [Bisharah Estephan](https://www.linkedin.com/in/bisharah-estephan-5a835a89/)
