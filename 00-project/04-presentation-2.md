
---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- @slide Title -->

<!-- 5xl -->
# Nutritional Receipt Scanner and Recipe Generator

Author: Ángela Costa Trigo  
Neptun: IE2DPE  
Supervisor: Sári Dávid

<!-- @note -->
> Second presentation: specification summary, initial technical proposal, and the implementation plan for semester 2.

---

<!-- @slide Specification summary -->

## Specification summary

<!-- @set-align left -->
<!-- @set-width 100% -->
<!-- @set-scale 85% -->

- **One actor:** the application user. No admin, sharing, or multi-user access
- **8 use cases, 18 functional requirements** with acceptance criteria
- Main flow: receipt photo → OCR + LLM suggestions → user validates → saved receipt → recipe recommendations → macronutrient breakdown
- Recipes always start from a saved, validated receipt. Optional add-ons: manual pantry and basic staples, never alone
- Saved recipes: only the ones the user chooses to save
- Bottom menu: upload, receipts, pantry, saved recipes

<!-- @callout question -->
<!-- sm -->
> Key rule: OCR and the LLM only suggest. The user is the final validator, and nutrition is calculated with deterministic rules, never by the AI.

---

<!-- @slide Main user journeys and requirements -->

## Main user journeys and requirements

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px"}}}%%
flowchart LR
  H["Main menu<br/>(bottom bar)"] --> U["Upload<br/>receipt"]
  H --> L["Saved<br/>receipts"]
  H --> PA["Pantry and<br/>staples"]
  H --> S["Saved<br/>recipes"]
  U --> R["Review and<br/>save"]
  R --> L
  L --> C["Get<br/>recipes"]
  C --> M["Macronutrient<br/>breakdown"]
  M -->|choose to save| S
  S -->|open a recipe| M
  PA -.->|optional add-ons| C
```

<!-- @set-align left -->
<!-- @set-scale 85% -->
<!-- @columns 2 4 -->

**Journeys:**

<!-- sm -->
- J1: Upload, review, and save a receipt
- J2: Open a saved receipt and get recipes
- J3: View the macronutrient breakdown
- J4: Pantry, staples, and saved recipes

<!-- @col-break -->

**Priorities:**

<!-- sm -->
- **Must:** the core flow (FR1-FR10, FR12)
- **Should:** pantry, staples, saved recipes (FR11, FR13-FR18)
- Every Must requirement has acceptance criteria

<!-- @columns -->

---

<!-- @slide Initial technical proposal -->

## Initial technical proposal

<!-- @set-align left -->
<!-- @set-width 100% -->

**Proposed solution**

- Client-server architecture with a REST API
- One mobile and web app from a single codebase
- Modular monolith backend: extraction, recipes, nutrition, storage
- The LLM is used only inside extraction; everything else is deterministic

<!-- @note -->
> The architecture follows the division of responsibilities from the specification: AI suggests, the user validates, and deterministic code calculates.

---

<!-- @slide Architecture sketch -->

### Architecture sketch

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px"}}}%%
flowchart TD
  UI["Client app<br/>Ionic + React + CapacitorJS"] --> API["REST API<br/>FastAPI + Pydantic<br/>modular monolith"]
  API --> EX["Extraction<br/>OpenCV + PaddleOCR"]
  API --> RC["Recipes<br/>dataset + RapidFuzz"]
  API --> NU["Nutrition<br/>USDA + Pint"]
  API --> DB[("SQLite<br/>SQLAlchemy")]
  LLM["LLM API<br/>structured output"] -.-> EX
```

<!-- @note -->
> The client talks only to the REST API. Receipts, pantry, staples, and saved recipes are stored in SQLite. Only extraction calls an external service.

---

<!-- @slide Technology choices: application -->

### Technology choices: application

<!-- @set-align left -->
<!-- @set-scale 82% -->
<!-- @columns 2 4 -->

**Frontend: Ionic + React + TypeScript + CapacitorJS**

<!-- sm -->
- One codebase covers mobile and web, as the spec requires
- Alternatives: Flutter/Dart, native apps (two codebases)

**Backend: Python + FastAPI + Pydantic**

<!-- sm -->
- Same ecosystem as the OCR, data, and AI libraries
- Pydantic validates the LLM structured output
- Alternative: Node.js (Python OCR and AI libraries, integrated separately)

<!-- @col-break -->

**Database: SQLite + SQLAlchemy + Alembic**

<!-- sm -->
- Zero setup, file-based, enough for a single-user MVP
- Alembic migrations keep a later move to PostgreSQL open
- Alternative: PostgreSQL (more than the MVP needs)

**Testing and deployment**

<!-- sm -->
- pytest, Vitest, Playwright
- Docker Compose for backend and web; Capacitor builds the mobile app

<!-- @columns -->

<!-- @note -->
> Sources: Ionic (https://ionicframework.com/), Capacitor (https://capacitorjs.com/), FastAPI (https://fastapi.tiangolo.com/), SQLite (https://sqlite.org/).

---

<!-- @slide Technology choices: data and AI -->

### Technology choices: data and AI

<!-- @set-align left -->
<!-- @set-scale 84% -->
<!-- @columns 2 4 -->

**Receipt extraction: OpenCV + PaddleOCR**

<!-- sm -->
- Free and local; accuracy on receipts to validate in the M2 prototype
- Alternatives: Tesseract, cloud OCR (cost and privacy)

**LLM API with structured outputs**

<!-- sm -->
- Only interprets abbreviations and uncertain fields
- Returns JSON validated with Pydantic
- Never calculates nutrition

<!-- @col-break -->

**Recipes: local dataset + RapidFuzz + rule-based ranking**

<!-- sm -->
- Deterministic matching, works offline, no API limits
- Alternatives: recipe API (quota, licensing), LLM recipes (not deterministic)

**Nutrition: USDA FoodData Central + Pint**

<!-- sm -->
- Fixed rules: same inputs give the same result
- Pint converts compatible units; unconvertible ones stay marked

<!-- @columns -->

<!-- @note -->
> Sources: PaddleOCR (https://github.com/PaddlePaddle/PaddleOCR); Tesseract (https://github.com/tesseract-ocr/tesseract); RapidFuzz (https://github.com/rapidfuzz/RapidFuzz); Pint (https://pint.readthedocs.io/); USDA FoodData Central (https://fdc.nal.usda.gov/). OCR accuracy on real receipts is an assumption to validate in milestone M2, not a measured result. USDA data is imported and cached locally, so only the LLM extraction step calls an external API at runtime.

---

<!-- @slide Feasibility assumptions -->

### Feasibility assumptions

<!-- @set-align left -->
<!-- @set-width 100% -->

- Phone photos of receipts are readable after preprocessing
- A free or low-cost LLM API tier is enough: extraction only, short structured answers
- A public recipe dataset plus USDA data covers common ingredients for the MVP
- One developer and one semester; we assume no budget, so free tiers and open-source tools

<!-- @note -->
> These assumptions are checked early in semester 2 through the extraction prototype, before the rest of the build.

---

<!-- @slide Technical risks -->

### Technical risks and mitigations

<!-- @set-align left -->
<!-- @set-scale 90% -->
<!-- @columns 2 4 -->

**Risks:**

<!-- sm -->
- Abbreviated receipt names map to wrong ingredients
- Receipt units do not match recipe units
- No viable recipe for a receipt's ingredients
- LLM latency or cost grows

<!-- @col-break -->

**Mitigations:**

<!-- sm -->
- User validation step; prototype with real receipts first
- Pint conversion; unconvertible units stay for correction
- Viability rules; pantry and staples widen the pool
- Extraction only; short output; cached results

<!-- @columns -->

---

<!-- @slide Semester-2 implementation plan -->

## Semester-2 implementation plan

<!-- @set-align left -->
<!-- @set-width 100% -->

<!-- sm -->
1. **M1 - Scaffold:** repository structure, Docker Compose, app shell with navigation
2. **M2 - Extraction prototype:** OpenCV + PaddleOCR + LLM on real sample receipts; measure accuracy
3. **M3 - Receipt flow:** review and confirm UI, persistence of receipts (UC1-UC3)
4. **M4 - Recipes and nutrition:** matching and ranking, USDA + Pint calculation (UC4-UC5)
5. **M5 - Add-ons:** pantry, staples, saved recipes (UC6-UC8)
6. **M6 - Hardening:** pytest, Vitest, Playwright, fixes, demo data, thesis documentation

<!-- @note -->
> The extraction prototype comes first because it decides the main accuracy risk. Each milestone ends with a working, tested increment.

---

<!-- @slide Open risks and next steps -->

## Open risks and next steps

<!-- @set-align left -->
<!-- @set-width 100% -->

- Prototype extraction first: it decides the main accuracy risk
- Define what makes a recipe viable and the default staples list with the supervisor
- Open decision: saved recipes keep their stored macros or recalculate on opening
- Pantry and staples scope still to confirm with the supervisor
- Open: user profiles and login are not decided; the MVP assumes one local user
- A manual pantry can get outdated: the user can leave it off per request
