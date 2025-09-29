# 🌱 AI Health & Wellness Advisory Crew

Welcome to the AI Health & Wellness Advisory Crew — a multi-agent coaching platform that blends human-informed heuristics with adaptive AI guidance. This repository houses the full stack powering an end-to-end 12-week coaching journey featuring onboarding, nutrition, training, habits, mindset, safety gates, reporting, and device integrations.

## ✨ What the App Does
- Guides users through PAR-Q screening, medical clearance, and personalized onboarding.
- Generates 12-week training, nutrition, habit, and mindset plans with weekly adjustments.
- Syncs with wearables (Fitbit, Oura, Garmin) to ingest biometrics for smarter recommendations.
- Provides daily dashboards, workout players, meal planners, grocery exports, and check-in wizards.
- Surfaces audit logs, observability signals, and cost guardrails for responsible operations.

## 💚 Why It Matters
- **Personalized coaching at scale:** Tailors macros, workouts, and habits to each individual’s goals, schedule, and readiness.
- **Safety-first guidance:** Contraindication filters, PAR-Q gating, and weekly fatigue checks reduce risk of unsafe prescriptions.
- **Continuous adaptation:** Weekly progress reviews rebalance calories, training volume, and habit focus based on real-world data.
- **Holistic support:** Combines fitness, nutrition, mindset, and lifestyle coaching into a cohesive experience.

## 🌍 Where It Can Be Applied
- Digital health startups delivering remote coaching programs.
- Corporate wellness initiatives seeking personalized employee journeys.
- Boutique fitness studios and gyms enhancing hybrid coach/bot services.
- Rehabilitation and performance centers needing structured follow-ups (non-clinical).
- Universities or sports teams orchestrating athlete monitoring and training plans.

## 🧠 CrewAI Framework Chosen (and Why)
We orchestrate our intelligent workflows with the **CrewAI** framework.

**Why CrewAI over alternatives like LangChain or AutoGen?**

- ✅ **Mission-focused agent crews:** CrewAI natively models multi-agent teams (e.g., Safety Screener, Nutritionist, Trainer) with coordinated goals, matching our product’s interdisciplinary approach.
- ✅ **Structured task routing:** Built-in finite state machines keep complex sequences (onboarding, weekly review) reliable, whereas LangChain requires more manual state handling.
- ✅ **Tooling interoperability:** CrewAI’s adapters simplify calls into our deterministic planners (`Calc.tdee`, `Macros.plan`, `Meals.generate`, `Workouts.generate`, `Adjustments.evaluate`, etc.), reducing glue code compared to AutoGen’s custom tool wrappers.
- ✅ **Config hygiene & observability:** CrewAI’s emphasis on configuration-as-code and run logging meshes with our need for auditing and safety tracking.
- ⚖️ **Trade-offs:** LangChain excels at rapid prototyping chains and has a larger ecosystem; AutoGen shines for chat-style collaboration. We evaluated both, but CrewAI’s crew abstraction and deterministic-orchestrator alignment made it the best fit for long-lived coaching workflows.

### 🧾 Comparison Matrix — CrewAI vs. Alternatives

<table>
  <thead>
    <tr>
      <th style="background:#e8f4ff;text-align:left;">Criteria</th>
      <th style="background:#e8f4ff;text-align:center;">CrewAI 🚀</th>
      <th style="background:#e8f4ff;text-align:center;">LangGraph 🕸️</th>
      <th style="background:#e8f4ff;text-align:center;">AutoGen 🤝</th>
      <th style="background:#e8f4ff;text-align:center;">LangChain 🧱</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background:#f8fbff;">
      <td><strong>⭐ Overall Fit (1–5)</strong></td>
      <td style="text-align:center;"><strong>5.0</strong></td>
      <td style="text-align:center;">3.5</td>
      <td style="text-align:center;">3.0</td>
      <td style="text-align:center;">3.0</td>
    </tr>
    <tr>
      <td><strong>Multi-Agent Coordination</strong></td>
      <td style="text-align:center;">🟩 Native crews w/ shared mission goals</td>
      <td style="text-align:center;">🟨 Graph nodes; roles hand-crafted</td>
      <td style="text-align:center;">🟨 Chat pairs; scaling adds friction</td>
      <td style="text-align:center;">🟨 Agent layer optional; less prescriptive</td>
    </tr>
    <tr style="background:#f8fbff;">
      <td><strong>Deterministic Flow Control</strong></td>
      <td style="text-align:center;">🟩 FSM checkpoints & guardrails</td>
      <td style="text-align:center;">🟨 Needs custom state guards</td>
      <td style="text-align:center;">🟧 Dialogue driven; hard to lock</td>
      <td style="text-align:center;">🟧 Custom callbacks required</td>
    </tr>
    <tr>
      <td><strong>Tooling & Planner Hooks</strong></td>
      <td style="text-align:center;">🟩 Typed adapters, retries, metrics</td>
      <td style="text-align:center;">🟨 Manual wiring per node</td>
      <td style="text-align:center;">🟧 Extra glue for structured IO</td>
      <td style="text-align:center;">🟨 Large ecosystem, more glue for crews</td>
    </tr>
    <tr style="background:#f8fbff;">
      <td><strong>Observability & Audits</strong></td>
      <td style="text-align:center;">🟩 Config-as-code, run ledger</td>
      <td style="text-align:center;">🟨 Visual graphs, fewer audit hooks</td>
      <td style="text-align:center;">🟧 Conversation logs only</td>
      <td style="text-align:center;">🟩 Rich telemetry via plugins</td>
    </tr>
    <tr>
      <td><strong>Ecosystem & Community</strong></td>
      <td style="text-align:center;">🟨 Focused, fast-growing niche</td>
      <td style="text-align:center;">🟨 Emerging (LangChain spin-out)</td>
      <td style="text-align:center;">🟩 Microsoft Research-backed</td>
      <td style="text-align:center;">🟩 Largest community & tutorials</td>
    </tr>
    <tr style="background:#f8fbff;">
      <td><strong>Fit for Coaching Ops</strong></td>
      <td style="text-align:center;">🟩 Built for mission-aligned crews</td>
      <td style="text-align:center;">🟨 Strong for pipelines, less for teams</td>
      <td style="text-align:center;">🟧 Excels at co-authoring flows</td>
      <td style="text-align:center;">🟨 Great for prototyping, needs layering</td>
    </tr>
  </tbody>
</table>

> TL;DR: CrewAI keeps complex coaching crews aligned and auditable without sacrificing tool integration, giving us the most reliable operational runway.

## 🏗️ High-Level Architecture
- **Frontend (Next.js 14 + shadcn/Tailwind):** Daily dashboards, nutrition planners, workout player, schedule optimizer.
- **API Gateway (NestJS):** Auth, intake, programs, nutrition, training, habits, check-ins, devices, exports.
- **Orchestrator (FastAPI + CrewAI):** Runs multi-agent FSMs for onboarding and weekly review, invoking deterministic planners.
- **Workers (Python/Celery):** Engines for TDEE/macros, meal planning, workout periodization, mindset practices, progress analysis, device normalization, grocery compilation, reporting.
- **Infra:** Postgres + Timescale + pgvector, Redis/NATS, object storage, observability stack (OTel, Grafana, Sentry).

## 🚀 Getting Started (Quick Peek)
1. Clone the repo and copy `env.example` to `.env` with your credentials.
2. Launch the stack via `docker-compose.dev.yml` (Postgres, Timescale, Redis, NATS, MinIO).
3. Install dependencies per app (`apps/frontend`, `apps/gateway`, `apps/orchestrator`, `apps/workers`).
4. Run migrations and seed baseline data.
5. Start the orchestrator to enable CrewAI agent workflows and enjoy the adaptive coaching experience!

> 📬 Questions or ideas? Open an issue or start a discussion — we’d love to hear from you.


