# SPEC.md: NestPilot AI — Household Operations & Mental Load Engine

## 1. Objective & Product Vision
NestPilot AI is an ambient, AI-driven household operations manager designed to completely offload the mental tracking of domestic life (meals, schedules, appointments, extracurriculars, and chores). Instead of requiring a user to manually input data into a shared calendar or spreadsheet, NestPilot ingests chaotic, real-world inputs (emails, texts, photos of paper flyers, voice notes) and structures them into a proactive, family-wide execution layer.

### Technical Stack
- **Frontend:** Next.js (App Router), Tailwind CSS, optimized for mobile-first PWA (Progressive Web App) deployment.
- **Backend:** Node.js, Fastify/Express.
- **Database:** Supabase (PostgreSQL) for relational family data, recurring tasks, and schedules.
- **AI Engine:** Multi-modal processing (Claude 3.5 / Sonnet 4.5 for deep multi-document synchronization; GPT-4o for rapid multi-modal vision processing of flyers and receipts).
- **Integrations:** Twilio API (for SMS-based rapid input/output), Microsoft Graph & Google Calendar APIs (for real-time family calendar syncing).

---

## 2. Core Functional Requirements

### Module A: The Universal Chaotic Input Gate (The "Brain Dump")
- **Supported Inputs:**
  - **Vision:** User snaps a picture of a crumpled school sports flyer or a physical pharmacy prescription label.
  - **Forwarding:** User forwards an email thread from a teacher, coach, or doctor.
  - **Voice:** A short audio clip: "Leo has dental cleanings on Tuesday at 4 PM, and we need to pick up his soccer jersey before Friday."
- **Processing:** The system uses vision/text LLMs to extract events, deadlines, item requirements, and tasks, mapping them to structural JSON.

### Module B: The Central Family Ledger & Logistics Matrix
- **Schedules:** Consolidates multiple calendars (Work, School, Sports leagues) into a single source of truth.
- **The Dependency Engine:** Automatically links events to required preparation tasks. 
  - *Example:* If a "Soccer Tournament" is detected on Saturday, the system automatically spins up hidden mental tasks: "Wash uniform by Friday night," "Buy half-time orange slices by Friday."
- **The Pharmacy & Admin Tracker:** Tracks recurring dates (e.g., medication refills, dog vaccinations) and prompts action *before* the supply runs out.

### Module C: The Proactive "Daily Briefing" & Micro-Decision Engine
- **The Evening Briefing:** Sends a structured SMS or elegant push notification every evening at 8:00 PM summarizing the next day using a strict three-part layout:
  1. **Logistics (Who needs to be where, when):** "Leo: Soccer practice 5 PM (Field B). Sarah: Dentist 9 AM."
  2. **The Dinner Plan:** "Tacos (Ingredients are in the fridge). Need to defrost chicken for tomorrow."
  3. **The Micro-Decision (Yes/No prompts):** "Leo's field trip permission slip is due Friday. Should I authorize the $15 payment? Reply YES to approve."

### Module D: The Dynamic Meal & Household Resource Planner
- **Inventory/Meal Match:** Tracks a loose inventory of core household staples.
- **Intelligent Planning:** Suggests weekly dinners based on historical family preferences and, crucially, **the evening's schedule constraints** (e.g., if practice ends at 6:30 PM, suggest a 20-minute meal or slow-cooker recipe, not a complex 1-hour bake).

---

## 3. Step-by-Step Implementation Map

### Step 1: Database Schema Design
Initialize PostgreSQL with the following core tables:
- `households`: Group entity linking family members, timezones, and global preferences.
- `family_members`: Profiles detailing dietary restrictions, schools, and specific sports/extracurricular tags.
- `logistic_events`: Calendar data enriched with metadata (location, required gear, drop-off/pick-up drivers).
- `household_tasks`: Action items categorized by domain (Meals, Medical, School, Maintenance) with automated dependency mapping.

### Step 2: Multi-Modal Ingestion Pipeline (`/api/ingest`)
- Build an endpoint capable of receiving multipart form data (images, audio files, text).
- Construct prompt systems for the multi-modal LLM to output a standardized JSON object containing: `eventType`, `individualInvolved`, `dateTime`, `requiredActions`, and `associatedItemsToBuy`.

### Step 3: Calendar Sync & Push Notification Routine
- Create cron workers that run every hour to sync external Google/Outlook calendars.
- Build the automated notification trigger that compiles the `household_tasks` and `logistic_events` into the friendly, human-sounding "Evening Briefing" layout.

### Step 4: Mobile-First PWA UI
- Build a hyper-clean, minimal mobile interface.
- Core screen contains just three views: 
  1. **Today’s Timeline** (visual track of the family's day).
  2. **The Dinner Card** (with quick-swap alternatives).
  3. **The Global Capture Button** (Tap to talk / Take a photo).
