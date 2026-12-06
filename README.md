<div align="center">

<img src="./docs/banner.svg" alt="DeckGen — AI Presentation Studio" width="100%" />

<br />

<p>
  <img src="https://img.shields.io/badge/TanStack_Start-1.170+-e8a06e?style=for-the-badge&logo=react&logoColor=0d1017&labelColor=161923" alt="TanStack Start" />
  <img src="https://img.shields.io/badge/React-19-38bdf8?style=for-the-badge&logo=react&logoColor=0d1017&labelColor=161923" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-6-60a5fa?style=for-the-badge&logo=typescript&logoColor=0d1017&labelColor=161923" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8_+_Nitro-a78bfa?style=for-the-badge&logo=vite&logoColor=0d1017&labelColor=161923" alt="Vite 8 + Nitro" />
  <img src="https://img.shields.io/badge/Prisma_7-PostgreSQL-34d399?style=for-the-badge&logo=prisma&logoColor=0d1017&labelColor=161923" alt="Prisma 7 PostgreSQL" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-f59e0b?style=for-the-badge&logo=tailwindcss&logoColor=0d1017&labelColor=161923" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Better_Auth-OAuth_+_Email-f472b6?style=for-the-badge&logoColor=0d1017&labelColor=161923" alt="Better Auth" />
  <img src="https://img.shields.io/badge/Deploy-Vercel_Ready-f8fafc?style=for-the-badge&logo=vercel&logoColor=0d1017&labelColor=161923" alt="Vercel Ready" />
</p>

<p>
  <a href="#-overview--workflow">Workflow</a> &nbsp;·&nbsp;
  <a href="#-complete-feature-set">Features</a> &nbsp;·&nbsp;
  <a href="#-complete-tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#-architecture--database">Architecture</a> &nbsp;·&nbsp;
  <a href="#-project-structure">Structure</a> &nbsp;·&nbsp;
  <a href="#-quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#-deploy-to-vercel">Deploy on Vercel</a>
</p>

</div>

<img src="./docs/divider.svg" alt="" width="100%" />

## ✨ Overview & Workflow

**DeckGen** is a full-stack AI presentation studio built with **TanStack Start, React 19, Prisma 7, Better Auth, and Nitro**. Paste raw notes, an outline, or a single idea—DeckGen crafts a cohesive multi-slide narrative, pairs every slide with unique **topic-matched photography**, aligns text and visuals in an editorial **2-column split canvas**, lets you refine slides live via an **integrated AI Chat Copilot**, present in **1-by-1 Slideshow mode**, and export directly to editable **PowerPoint (`.pptx`)** or **Print-to-PDF**.

<div align="center">
  <img src="./docs/workflow.svg" alt="DeckGen 4-step workflow" width="100%" />
</div>

<img src="./docs/divider.svg" alt="" width="100%" />

## 🎯 Complete Feature Set

### 🤖 AI Deck Generation & Alignment
- **Customizable Deck Controls:** Configure **3–20 slides**, **4 Visual Styles** (`Minimal`, `Professional`, `Creative`, `Bold`), **4 Tones** (`Formal`, `Casual`, `Persuasive`, `Informative`), and **4 Layouts** (`Balanced`, `Visual`, `Bullet Points`, `Text Heavy`).
- **Multi-Provider AI Pipeline with Fallback:** Calls **OpenRouter** (`openrouter/free` + Llama 3.3 70B / Mistral fallbacks) and automatically falls back to **Google Gemini** (`gemini-3.8-flash`, `gemini-2.5-flash-lite`) via the Vercel AI SDK (`@ai-sdk/google`) if a provider is unavailable.
- **Strict Topic Fidelity:** Preserves user facts, metrics, and structure; auto-refines deck titles; coerces bullet formats via **Zod**; tracks status (`DRAFT`, `GENERATING`, `COMPLETED`, `FAILED`) with a one-click **Retry Generation** recovery banner.

### 📸 Topic-Matched Photography Engine
- **Zero Random or Watermarked Images:** For each slide, the AI generates a concrete 2–4 word photographic search phrase tied to both the overall deck topic and the individual slide's message.
- **Wikimedia Commons + Wikipedia Resolver (`src/lib/slide-images.ts`):** Queries high-resolution landscape (`image/jpeg` / `image/webp`) photography, filters out logos, icons, maps, charts, and diagrams, and deduplicates URLs across the deck so every slide has a distinct, relevant visual.
- **Interactive Topic Visual Search Picker:** Inside the slide editor, type any keyword and pick from 6 live topic-matched photographs—or paste a custom URL / remove the visual altogether.

### 🎨 Editorial Studio Workspace & Integrated AI Chat Copilot
- **Aligned 2-Column Split Slide Canvas:** Slide 1 renders a bold editorial cover; content slides alternate image-right and image-left (`grid-cols-12`) with crisp rounded full-clarity image frames—zero text overlapping dimmed images.
- **Integrated AI Chat Copilot (`AI Chat` Tab):** Chat naturally with your deck right beside the live canvas. Supports 3 live server actions:
  1. `update_slide` — Rewrites the active slide's headline, bullets, speaker notes, and/or swaps in a fresher topic-matched photo.
  2. `add_slide` — Creates and appends a new topic-aligned slide with a matched photograph.
  3. `reply_only` — Answers questions or gives presentation feedback without modifying slides.
- **Full Inline Slide Management:** Edit headlines, bullet points, speaker notes, and visuals directly; add new slides, delete slides, reorder slides up/down, or update deck settings & regenerate the full deck.

### 🎬 Deterministic Present Mode & 1-by-1 Auto-Slideshow
- **Strict 1-Slide Navigation:** Pure React-controlled presenter engine (with `event.repeat` guard) ensures `←` / `→` keys and Prev/Next buttons always move **strictly 1 slide** at a time.
- **Dedicated `Slideshow` Button:** One click from the Studio topbar opens fullscreen presentation mode in active auto-play, advancing **one slide at a time** with selectable **`3s` / `5s` / `8s`** intervals, **Play / Pause / Replay**, fullscreen toggle, and a toggleable **Notes** overlay.

### 🧩 9 Categorized & Customizable Sample Templates
- **Built-In Templates across 4 Categories:**
  - **Tech & AI:** *AI Product Launch*, *System Architecture Review*, *Cybersecurity Briefing*
  - **Business:** *Startup Investor Pitch*, *Quarterly Business Review*, *Enterprise Sales Proposal*
  - **Marketing:** *Go-To-Market Strategy*, *UX Redesign Case Study*
  - **Education:** *Generative AI Lecture*
- **Custom Template Controls:** Filter by category, remove (`×`) any default template, restore defaults anytime, or click **Save as template** to persist your own reusable prompts in `localStorage`.

### 📤 Export & Deck Library
- **Editable PowerPoint (`.pptx`) Export (`pptxgenjs`):** Generates 16:9 decks mirroring the Studio's aligned 2-column split layout, safely embeds remote photos as base64 data URLs with timeout protection, and includes toggles for **Speaker Notes** and **Background Visuals**.
- **Landscape Print-to-PDF Export:** Opens a print-styled 16:9 slide document ready for saving as PDF.
- **Deck Dashboard & Management:** Date-grouped library (*Today*, *Yesterday*, *Last 7 days*, *Last 30 days*, *Older*), real-time search & sorting, Grid/List toggle, status pills, **Duplicate**, **Share / Copy Link**, direct **`.pptx` Export**, and **Delete** with confirmation dialog.

### 🔐 Authentication & Theme System
- **Better Auth:** Email & Password registration/sign-in plus optional **GitHub** and **Google** OAuth, protected server functions (`authFnMiddleware`), route guards (`beforeLoad`), and automatic Vercel preview/production `trustedOrigins`.
- **Obsidian Dark & Warm Light Themes:** Tailwind CSS v4 `oklch` palette with warm peach-amber (`#e8a06e`) accents, glassmorphic surfaces, and instant theme toggle in both Navbar and Presentation Studio.

<img src="./docs/divider.svg" alt="" width="100%" />

## 🧱 Complete Tech Stack

Every library, runtime, and tool integrated into DeckGen:

| Layer | Technologies & Packages |
| :--- | :--- |
| **Full-Stack Framework** | [TanStack Start](https://tanstack.com/start) (`@tanstack/react-start`), [TanStack Router](https://tanstack.com/router) (`@tanstack/react-router`), [TanStack Query](https://tanstack.com/query) (`@tanstack/react-query`, `@tanstack/react-router-ssr-query`) |
| **UI Runtime & Language** | **React 19** (`react`, `react-dom`), **TypeScript 6** (`typescript`), **Vite 8** (`vite`, `@vitejs/plugin-react`) |
| **Server & Deployment Runtime** | **Nitro** (`nitro/vite`), **Vercel** (`vercel.json` with `tanstack-start` preset & Fluid Compute) |
| **Styling & Design System** | **Tailwind CSS v4** (`tailwindcss`, `@tailwindcss/vite`, `@tailwindcss/typography`, `tw-animate-css`), custom `oklch` design tokens, glassmorphism & elevation utilities (`src/styles.css`, `src/styles/3d-effects.css`) |
| **Component Primitives & Icons** | **Base UI** (`@base-ui/react`), **shadcn UI** (`shadcn`, `@shadcn/react`, `class-variance-authority`, `clsx`, `tailwind-merge`), **Lucide React** (`lucide-react`), **Tabler Icons** (`@tabler/icons-react`), **Sonner** (`sonner`), **cmdk**, **Embla Carousel**, **Recharts**, **React Day Picker**, **React Resizable Panels**, **Input OTP** |
| **Typography** | **Inter**, **Geist Mono** (`@fontsource-variable/geist-mono`), **Instrument Sans** (`@fontsource-variable/instrument-sans`) |
| **AI & Schema Validation** | **OpenRouter Chat Completions API** (`openrouter/free` + free fallback models), **Vercel AI SDK** (`ai`), **Google Generative AI** (`@ai-sdk/google` — Gemini fallback), **Zod** (`zod`) |
| **Topic Photography & Avatars** | **Wikimedia Commons MediaWiki API**, **Wikipedia PageImages API**, **DiceBear 9.x** (`glass` deterministic deck thumbnails) |
| **Database & ORM** | **PostgreSQL** (**Neon** serverless cloud Postgres), **Prisma ORM 7** (`prisma`, `@prisma/client`, `@prisma/adapter-pg`), **`pg`** driver |
| **Authentication** | **Better Auth** (`better-auth`, `better-auth/react`, `better-auth/adapters/prisma`, `better-auth/tanstack-start`) — Email/Password + GitHub & Google OAuth |
| **Background Jobs** | **Inngest** (`inngest`, `inngest/edge` at `/api/inngest`) with automatic direct server / Vercel Fluid Compute fallback |
| **Export & Date Utilities** | **PptxGenJS** (`pptxgenjs` for editable `.pptx` generation), Browser Print-to-PDF engine, **date-fns** (`date-fns`) |
| **Developer Experience & Testing** | **Vitest** (`vitest`, `jsdom`, `@testing-library/react`, `@testing-library/dom`), **ESLint 9** (`eslint`, `@tanstack/eslint-config`), **Prettier**, **TanStack Devtools** (`@tanstack/devtools-vite`, `@tanstack/react-devtools`, `@tanstack/react-query-devtools`, `@tanstack/react-router-devtools`), **TanStack Router CLI** (`@tanstack/router-cli`, `@tanstack/router-plugin`) |

<img src="./docs/divider.svg" alt="" width="100%" />

## 🏗️ Architecture & Database

<div align="center">
  <img src="./docs/architecture.svg" alt="DeckGen Full-Stack System Architecture" width="100%" />
</div>

<br />

<details>
<summary><b>🗄️ Database Schema & Server Functions Reference (click to expand)</b></summary>

<br />

### Prisma Models (`prisma/schema.prisma`)
- **`User`** — Account profile, email, image, relations to `Session`, `Account`, and `Presentation`.
- **`Session` / `Account` / `Verification`** — Managed by Better Auth for cookie sessions, password hashes, and OAuth provider tokens.
- **`Presentation`** — `id`, `userId`, `title`, `prompt`, `slideCount`, `style`, `tone`, `layout`, `status` (`DRAFT` | `GENERATING` | `COMPLETED` | `FAILED`), timestamps, and ordered `slides`.
- **`Slide`** — `id`, `presentationId`, `order`, `title`, `content`, `notes`, `imageUrl`, `imagePrompt`, timestamps.

### Application Routes
| Route | Type | Purpose |
| :--- | :---: | :--- |
| `/` | Protected | Studio Home: AI deck composer, 9 categorized templates, saved presentations library |
| `/presentations/$presentationId` | Protected | Presentation Studio: split canvas, inline editor, topic photo picker, AI Chat, Present & Slideshow, Export |
| `/login` | Public | Email/Password Sign In & Create Account + GitHub & Google OAuth |
| `/about` | Public | Product overview & workflow showcase |
| `/contact` | Public | Interactive contact page |
| `/api/auth/$` | API | Better Auth catch-all handler (email, sessions, OAuth callbacks) |
| `/api/inngest` | API | Inngest edge function endpoint (`generate-presentation`) |

### Typed TanStack Start Server Functions
- **Queries (`presentation-query.ts`):** `listPresentations`, `getPresentationWithSlides`
- **Deck Mutations (`presntation-mutation.ts`, `duplicate-presentation.ts`):** `createPresentation`, `updatePresentation`, `deletePresentation`, `regeneratePresentation`, `duplicatePresentation`
- **Slide, Media & AI Chat Mutations:** `updateSlide`, `addSlide`, `deleteSlide`, `moveSlide`, `searchSlideImages`, `chatRefinePresentation`

</details>

<img src="./docs/divider.svg" alt="" width="100%" />

## 📁 Project Structure

```text
deckgen/
├── docs/                                # Animated theme-matched README SVGs
│   ├── banner.svg
│   ├── workflow.svg
│   ├── architecture.svg
│   └── divider.svg
├── prisma/
│   ├── schema.prisma                    # PostgreSQL schema (User, Presentation, Slide, Auth)
│   └── migrations/                      # Versioned SQL migrations
├── public/                              # Static icons & brand mark (deckgen.png)
├── src/
│   ├── components/
│   │   ├── Navbar.tsx                   # Glass navbar (auto-hidden in Studio editor)
│   │   ├── auth/login-form.tsx          # Email/Password + GitHub/Google OAuth form
│   │   └── ui/                          # Base UI + shadcn primitives
│   ├── features/presentation/
│   │   ├── actions/                     # Server mutations (CRUD, slides, AI chat, duplicate)
│   │   ├── api/                         # Server queries (list & detail with slides)
│   │   ├── components/
│   │   │   ├── slide-preview.tsx        # Editorial 2-column split slide renderer
│   │   │   ├── slide-card.tsx           # Aligned sidebar thumbnail preview
│   │   │   ├── deck-chat-panel.tsx      # Integrated AI Slide Copilot chat UI
│   │   │   ├── slideshow-modal.tsx      # 1-by-1 Present & Auto-Slideshow modal
│   │   │   ├── export-options-dialog.tsx# PPTX & Print-to-PDF export modal
│   │   │   ├── presentation-card.tsx    # Grid/List deck cards with status badges
│   │   │   ├── presentation-list-section.tsx
│   │   │   ├── presentation-actions-menu.tsx
│   │   │   └── generation-status.tsx
│   │   ├── constant/                    # 9 categorized templates & style/tone/layout options
│   │   ├── hooks/                       # TanStack Query hooks & fullscreen helper
│   │   ├── lib/export-pptx.ts           # PptxGenJS + Print-to-PDF exporter
│   │   └── types/                       # Zod input schemas & TypeScript models
│   ├── integrations/
│   │   ├── inngest/                     # Inngest client + AI slide generation pipeline
│   │   └── tanstack-query/              # QueryClient root provider
│   ├── lib/
│   │   ├── auth.ts / auth-client.ts     # Better Auth server & client setup
│   │   ├── slide-images.ts              # Wikimedia Commons & Wikipedia topic photo search
│   │   └── utils.ts
│   ├── middleware/auth.ts               # Request & server-function auth middleware
│   ├── routes/                          # TanStack file-based routes & API endpoints
│   ├── styles/3d-effects.css            # Refined elevation & tactile button utilities
│   ├── styles.css                       # Tailwind v4 + oklch dark/light theme tokens
│   └── db.ts                            # Prisma 7 + pg adapter singleton
├── .env.example                         # Environment variable template
├── .npmrc                               # Vercel-safe peer dependency config
├── vercel.json                          # TanStack Start framework detection for Vercel
├── vite.config.ts                       # Vite 8 + TanStack Start + Nitro + Tailwind v4
└── package.json
```

<img src="./docs/divider.svg" alt="" width="100%" />

## 🚀 Quick Start

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd deckgen
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

<details>
<summary><b>📋 Environment Variables Reference (click to expand)</b></summary>

<br />

| Variable | Required | Description |
| :--- | :---: | :--- |
| `DATABASE_URL` | **Yes** | PostgreSQL connection string (e.g. Neon pooled URL) |
| `BETTER_AUTH_SECRET` | **Yes** | Strong 32+ character random secret for signing auth sessions |
| `BETTER_AUTH_URL` | **Yes** | App base URL (`http://localhost:3000` locally, `https://your-app.vercel.app` on Vercel) |
| `OPENROUTER_API_KEY` | **Yes\*** | API key from [openrouter.ai](https://openrouter.ai/) (*or provide `GOOGLE_GENERATIVE_AI_API_KEY`*) |
| `OPENROUTER_DEFAULT_MODEL` | No | Defaults to `openrouter/free` |
| `GOOGLE_GENERATIVE_AI_API_KEY` | No | Optional Gemini fallback key from Google AI Studio |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | No | Enables "Continue with GitHub" OAuth |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | No | Enables "Continue with Google" OAuth |
| `INNGEST_EVENT_KEY` / `INNGEST_SIGNING_KEY` | No | Optional Inngest Cloud background queue (omit to run directly on Vercel Fluid Compute) |

</details>

### 3. Generate Prisma Client, Apply Migrations & Run

```bash
npx prisma generate
npx prisma migrate deploy
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server on port `3000` |
| `npm run build` | Generate Prisma 7 client & build production Nitro + TanStack Start bundle |
| `npm run preview` | Preview the production build locally |
| `npm run generate-routes` | Regenerate TanStack Router route tree (`src/routeTree.gen.ts`) |
| `npm run test` | Run Vitest test suite |
| `npm run lint` / `npm run format` | Lint with ESLint 9 / format with Prettier |

<img src="./docs/divider.svg" alt="" width="100%" />

## ☁️ Deploy to Vercel

DeckGen is pre-configured for **Vercel** with **Nitro (`nitro/vite`)**, `vercel.json`, `.npmrc`, automatic `prisma generate && vite build`, dynamic Better Auth `trustedOrigins`, and serverless-safe AI generation:

1. Push your repository to **GitHub**.
2. Open **[vercel.com/new](https://vercel.com/new)** and import your repo.
3. Confirm the framework preset is detected as **TanStack Start** (via `vercel.json`).
4. Add your Environment Variables (`DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `OPENROUTER_API_KEY`, plus optional Gemini/OAuth keys).
5. Click **Deploy**!
6. *(If using OAuth)* Add your production callback URLs in GitHub / Google developer consoles:
   - `https://<your-domain>/api/auth/callback/github`
   - `https://<your-domain>/api/auth/callback/google`

<img src="./docs/divider.svg" alt="" width="100%" />

## ⌨️ Keyboard Shortcuts

| Context | Shortcut | Action |
| :--- | :---: | :--- |
| **Studio Composer** | `Ctrl` / `⌘` + `Enter` | Generate presentation |
| **Studio & Present** | `←` / `→` | Move strictly 1 slide back / forward |
| **Present / Slideshow** | `Space` or `P` | Start / Pause automatic 1-by-1 slideshow |
| **Present / Slideshow** | `F` | Toggle fullscreen |
| **Present / Slideshow** | `Home` / `End` | Jump to first / last slide |
| **Present / Slideshow** | `Esc` | Exit presenter view |

<br />

<div align="center">
  <img src="./docs/divider.svg" alt="" width="100%" />
  <br />
  <sub>Crafted with <b>DeckGen Studio</b> · Obsidian Dark &amp; Peach-Amber Edition</sub>
</div>
