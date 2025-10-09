# 🌱 AI Health & Wellness Advisory Crew
***with CrewAI***


**🌐 See the Live Application at:**
[https://ai-health-wellness-coach.vercel.app/](https://ai-health-wellness-coach.vercel.app/)

Welcome to the AI Health & Wellness Advisory Crew — a multi-agent coaching platform that blends human-informed heuristics with adaptive AI guidance. This repository houses the full stack powering an end-to-end personalized coaching journey featuring onboarding, nutrition, training, habits, mindset, safety gates, reporting, and device integrations.

## ✨ What the App Does
- Guides users through PAR-Q screening, safety clearance, and comprehensive onboarding with persistent data storage.
- Generates fully customizable programs (4, 8, 12, 16 weeks, or custom 1-52 weeks) with AI-powered training, nutrition, habit, and mindset plans.
- Provides global access control requiring API key + completed onboarding for all protected pages (Program, Nutrition, Training, Mindset, Analytics, Schedule, Habits, Check-ins, Reports, Devices).
- Features mobile-first responsive design with optimized touch targets, scrollable tabs, and dark mode by default.
- Syncs with wearables (Fitbit, Oura, Garmin) to ingest biometrics for smarter recommendations.
- Delivers daily dashboards, interactive workout players, AI-powered meal planners with swap functionality, grocery exports, and weekly check-in wizards.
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

**🌐 See the Live Application at:**
[https://ai-health-wellness-coach.vercel.app/](https://ai-health-wellness-coach.vercel.app/)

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


## 📱 Current Status & UX Highlights (2025-10)

### 🔐 Security & Access Control
- **Global access gating**: All protected pages (Program, Nutrition, Training, Mindset, Analytics, Schedule, Feedback, Habits, Check-ins, Reports, Devices) now require both API key + completed onboarding **from anywhere in the app**—not just from the homepage. This includes direct URL access, browser navigation, and deep links.
- **Page-level protection**: `ProtectedRoute` component wraps all pages, checking prerequisites on mount and showing loading states during verification.
- **API key modal**: In-app modal (session-scoped) accepts OpenAI or Anthropic API keys with model selection. Keys are stored client-side and sent per request via headers (`x-llm-provider`, `x-openai-key`/`x-anthropic-key`, `x-llm-model`).
- **Onboarding + Messages**: These pages require only API key (no onboarding completion), allowing users to set up their accounts.

### 🎯 Program & Personalization
- **Flexible program durations**: Users can select 4, 8, 12, or 16-week programs, or create custom durations (1-52 weeks). No longer limited to 12 weeks.
- **Onboarding persistence**: Form data auto-saves and pre-fills on return visits. Height, weight, personal info, and PAR-Q responses persist in `localStorage`. Completed users see Summary tab first with "Edit details" option.
- **AI program summary accuracy**: Orchestrator honors per-request LLM keys for both OpenAI and Anthropic, ensuring detailed, personalized program summaries instead of generic fallbacks.

### 📱 Mobile-First UX
- **Comprehensive mobile optimization**: All pages feature responsive touch targets (44px minimum), scrollable tab lists, compact spacing, and optimized action button layouts.
- **Dark mode by default**: Application loads in dark mode for all new users with instant theme application (no flash of light mode).
- **Mobile navigation**: Bottom tab bar (Train/Eat/Plan/Stats/Chat), hamburger menu, and desktop nav all enforce unified gating. Rendered via portal to prevent z-index conflicts.
- **Safe areas**: Main content includes bottom padding (pb-20 on mobile) to prevent overlap with fixed bottom navigation.
- **Hero responsive**: Background image hidden in mobile light mode for clarity; preserved in dark mode.
- **Scrollable tabs**: All tab navigation is horizontally scrollable on small screens with abbreviated labels where needed.

### 🎨 Design & Polish
- **Favicon configured**: Proper favicon.ico setup eliminates console errors and displays correctly across devices.
- **Creator attribution**: Footer displays "Created by Derril Filemon" with responsive layout (stacked on mobile, inline on desktop).
- **Hydration fixes**: Eliminated React hydration errors with blocking theme script in `<head>`.
- **Touch-optimized forms**: 16px minimum font size on inputs prevents iOS auto-zoom.

## ⚙️ Configuration Notes

Frontend (`apps/frontend`)
- `NEXT_PUBLIC_API_URL`: Base URL for the Gateway (defaults to `http://localhost:3001/api/v1` if not provided).
- `NEXT_PUBLIC_ORCH_URL`: Optional Orchestrator URL for select AI endpoints (falls back to API URL or `http://localhost:8080/api/v1`).
- `NEXT_PUBLIC_DEBUG`: Enable detailed request logging in the browser console (default `true` for dev).
- `NEXT_PUBLIC_DEV_TOKEN`: Optional; when set and no `auth_token` exists, the app seeds it in `localStorage` for quicker demos.

LLM headers (sent automatically by the app)
- `x-llm-provider`: `openai` or `anthropic`.
- `x-openai-key` / `x-anthropic-key`: API key for the selected provider.
- `x-llm-model`: Preferred model (e.g., `gpt-4.1-mini`, `claude-haiku-3`).

Backend
- Orchestrator accepts either OpenAI or Anthropic keys on program summarize and other endpoints and uses OpenAI SDK internally by default. It avoids generic fallbacks when a valid key is provided.

## 🧪 Mobile QA Checklist (quick)

- ✅ Navigation works from top bar, bottom bar, hamburger menu with unified API key + onboarding gating.
- ✅ All tabs are horizontally scrollable and abbreviated on small screens (no overflow).
- ✅ Content never sits under the fixed bottom bar (safe-area padding applied).
- ✅ Hero area is legible on mobile light mode (no background image) and looks great in dark mode.
- ✅ Touch targets meet 44px minimum (iOS/Android standard).
- ✅ Forms prevent auto-zoom on iOS (16px font size).
- ✅ Dark mode loads instantly without flash.
- ✅ Protected pages block unauthorized access via URL/navigation.

## 🗺️ Available Pages & Features

### Core User Journey
- **`/`** (Homepage) - Hero, feature cards, quick links (public access)
- **`/onboarding`** - PAR-Q safety screening, personal info, health profile (requires API key)
- **`/program`** - Program generator with 4/8/12/16-week or custom (1-52 weeks) duration selection, AI summary, meal plan preview (requires API key + onboarding)

### Coaching Areas (All require API key + onboarding)
- **`/training`** - Weekly workout schedules, exercise library, workout player with sets/reps tracking, history, AI-generated workout splits
- **`/nutrition`** - Macro tracker, AI meal planner with smart swaps, food search, nutrition history, grocery list export
- **`/habits`** - Habit tracking with streaks, completion rates, difficulty settings, reminders
- **`/mindset`** - Mindfulness practices, journaling, mental wellness tracking
- **`/check-ins`** - Weekly progress check-ins, adjustment recommendations, stats overview
- **`/schedule`** - Calendar-based activity planning, schedule optimization, time slot management
- **`/analytics`** - Progress charts, trends analysis, PR tracking, export tools (PNG/CSV/JSON)
- **`/reports`** - Weekly summaries, AI coach narrative, export options, historical data

### Support & Settings (Require API key + onboarding)
- **`/messages`** - AI chat interface, nudges, accountability messaging (requires API key only)
- **`/feedback`** - User feedback submission, feature voting
- **`/settings/devices`** - Wearable device connections (Fitbit, Oura, Garmin)
- **`/observability`** - Admin-only metrics, guardrails, system health (role-based)

## 🎨 Key Components

- **`ProtectedRoute`** - Global page-level access control with loading states
- **`ApiKeyProvider`** - Client-side API key management with session modal
- **`useNavigationGate`** - Unified navigation gating hook across all nav methods
- **`PageHeader`** - Responsive header with mobile-optimized action buttons
- **`ThemeToggle`** - Light/dark/system theme switcher with instant application
- **`MobileNav`** - Fixed bottom navigation bar (Train/Eat/Plan/Stats/Chat)
- **`MobileMenu`** - Hamburger menu with portal rendering and gated links
- **`ProgramGenerator`** - Customizable duration selector (4-52 weeks) with AI integration
- **`WorkoutPlayer`** - Interactive set/rep tracking with rest timers
- **`SwapModal`** - AI-powered meal/exercise substitution with macro matching
- **`CheckinWizard`** - Weekly progress capture with adjustment preview
- **`ProgressCharts`** - Lazy-loaded Recharts visualizations for analytics

