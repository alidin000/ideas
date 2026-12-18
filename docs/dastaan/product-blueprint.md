# Dastaan

**Kyrgyz-first AI-powered interactive learning platform**

> Learn the world through your own culture.
>
> Өз маданиятың аркылуу дүйнөнү тааны.

| Document | Details |
| --- | --- |
| Version | 0.3 - consolidated concept and engineering blueprint |
| Status | Pre-MVP; research and proof-of-concept stage |
| Initial market | Kyrgyzstan and the Kyrgyz-speaking community |
| Product type | Consumer education, self-directed learning |
| Platforms | Responsive web, installable PWA; native Android and iOS later |
| Languages | Kyrgyz first (`ky`), Russian (`ru`), English (`en`) |
| Working name | Dastaan (provisional; trademark and domain availability unverified) |

This document is the consolidated starting point for the project. It describes the product, its cultural identity, business hypotheses, engineering architecture, content strategy, feasibility and first implementation milestones. It is intended to be readable by both a developer and an AI coding assistant. It is not a claim that the product is already built or the market has been validated.

## Table of contents

- [1. Product vision and problem](#1-product-vision-and-problem)
- [2. Audience and product scope](#2-audience-and-product-scope)
- [3. Product experience](#3-product-experience)
- [4. Kyrgyz cultural content strategy](#4-kyrgyz-cultural-content-strategy)
- [5. Learning and interactivity model](#5-learning-and-interactivity-model)
- [6. Business model and differentiation](#6-business-model-and-differentiation)
- [7. System architecture](#7-system-architecture)
- [8. AI generation and quality pipeline](#8-ai-generation-and-quality-pipeline)
- [9. Content schema and data model](#9-content-schema-and-data-model)
- [10. Technology stack and repository](#10-technology-stack-and-repository)
- [11. Cost, feasibility and constraints](#11-cost-feasibility-and-constraints)
- [12. Research and validation](#12-research-and-validation)
- [13. MVP and development roadmap](#13-mvp-and-development-roadmap)
- [14. Risks and safeguards](#14-risks-and-safeguards)
- [15. Implementation handoff](#15-implementation-handoff)
- [16. Research links](#16-research-links)

## 1. Product vision and problem

### Why this should exist

Information is abundant. Learners can access books, films, YouTube, documentation and general-purpose AI assistants, yet still struggle with:

- Knowing where to start and which prerequisites they need.
- Choosing reliable, relevant resources from overwhelming amounts of content.
- Understanding how deeply to study a concept without going down unnecessary rabbit holes.
- Maintaining motivation and turning information into practical understanding.
- Learning technical or academic subjects naturally in Kyrgyz.
- Connecting abstract concepts to meaningful experiences from their own lives.

Dastaan should solve these problems with structured, personalized learning journeys and interactive experiences. AI is central to the product: it plans, explains, generates, tutors and adapts. The application turns the AI output into a persistent, playable learning environment rather than a wall of chat messages.

### Product thesis

**Use Kyrgyz culture as a way to teach the world's knowledge, not merely as another subject to study.**

A physics lesson about inertia can start with a horse stopping on a mountain pasture. A mathematics lesson can begin with a traditional felt carpet. A SQL lesson can take place inside a fictional Bishkek bazaar. Literature can become an interactive investigation into characters, themes and interpretations.

The platform should feel like a combination of:

| Inspiration | What to learn from it |
| --- | --- |
| Learnara | Topic-to-lesson generation, interactive visualizations, personalized curricula and AI tutoring |
| Netflix | Compelling discovery, episodes, collections, storytelling and resuming an experience |
| Brilliant | Active learning, manipulable explanations and polished educational interactions |
| Roadmap.sh | Clear skill progression and prerequisites, particularly for career learning |
| NotebookLM | Source-grounded learning from personal documents and references |
| Interactive fiction and games | Agency, decisions, consequences, exploration and narrative |

These are product references, **not dependencies or planned integrations**. No access to Learnara's proprietary implementation or Netflix's catalog is assumed. The intention is to build an original product.

## 2. Audience and product scope

### Initial audience

The proposed first audience is Kyrgyz-speaking university students, independent learners and young professionals, especially people interested in STEM, technology, culture and career development. Starting with adults is a practical recommendation, not a permanent limitation or a validated market segment.

Eventually the platform could support school-age students, the Kyrgyz diaspora and learners of all backgrounds. The underlying engine should support school mathematics, physics, chemistry, biology, languages, literature, history, programming, economics and professional skills without being tied to one academic subject.

### Language and cultural identity

- Kyrgyz is the default language and the primary editorial voice, not an afterthought or automatic translation of English.
- Russian and English should be supported through localization architecture from the beginning. Interface language and lesson language can be selected independently.
- Retain useful international terminology alongside Kyrgyz equivalents, especially for technical and career subjects.
- Include both traditional heritage and contemporary Kyrgyz life: cities, university, family, technology, popular culture, humor, regional differences and rural experiences.
- Design for slower connections, modest Android devices and small screens. Desktop should remain excellent for deep study, reading and coding.

### Explicitly out of scope initially

Corporate compliance training, teacher administration, school management, grade registers, social networking, multiplayer games, native mobile apps at launch, full AI-generated films and broad institutional integrations are not part of the MVP. The earlier discussion of employee training was an illustration of engaging storytelling, not the intended customer segment.

## 3. Product experience

### Two entry points

| Entry point | User experience |
| --- | --- |
| Discover | Browse culturally relevant original series, episodes, topics and recommendations; continue a previous lesson. |
| Learn anything | Search a question, concept, cultural reference or career goal; receive an explanation, relevant existing lessons or a personalized learning path. |

The search experience should work both ways: searching for inertia finds a horse-riding lesson; searching for a horse or a traditional game finds related physics and cultural lessons. Search may also cover authorized film clips, poems, proverbs, manuscripts and other source materials as the library grows.

### A typical personalized journey

1. A learner describes a goal, for example: "I want to learn Python from zero" or "Explain Newton's laws through horse riding."
2. The system asks only necessary questions about prior knowledge, study time, preferred language and desired outcome. A short diagnostic is available when useful.
3. The learning engine identifies prerequisites and sets the appropriate depth for the goal. It generates an editable roadmap with milestones and estimated effort.
4. The learner begins an episode immediately. Each episode has an objective, a story or motivating question, an explanation, an interaction and a knowledge check.
5. The AI tutor answers follow-up questions using the current lesson and learner's progress. It can provide hints or alternative examples without automatically revealing answers.
6. The system records demonstrated understanding, recommends revision or a prerequisite when needed and presents the next appropriate episode.
7. The learner can resume the same journey on another device.

Learning paths are stored in the application, not only in the conversation history. The user can adjust the plan, skip familiar material and ask why a particular topic is recommended.

### Streaming-style content structure

| Concept | Meaning |
| --- | --- |
| Series | A complete course or learning journey |
| Season | A group of related competencies |
| Episode | A short, self-contained interactive lesson |
| Scene | A story moment, explanation, experiment or exercise |
| Collection | Curated set of episodes across subjects |
| Continue learning | Resume the saved episode and scene |
| Recommendation | A useful next learning action, not merely the most popular content |

Initial screens: discovery homepage, search, topic/goal onboarding, learning roadmap, episode player, AI tutor, saved library and progress profile. Include a small private content studio for the maintainer to review and publish episodes.

## 4. Kyrgyz cultural content strategy

### The central editorial principle

The cultural setting should teach the concept. It should not be a decorative picture next to an unrelated quiz. An interactive game about riding a horse should help the learner reason about motion, not merely make them answer a random algebra question before playing.

### Content universe

| Cultural context | Educational applications | Interaction idea |
| --- | --- | --- |
| Horse riding and ат чабыш | Inertia, velocity, acceleration, kinetic energy | Predict what happens when a moving horse stops; adjust speed and mass |
| Көк бөрү | Momentum, forces, turning and teamwork | Explore a simplified motion and momentum model |
| Ордо | Collisions, angles, trajectories | Predict virtual projectile paths |
| Тогуз коргоол | Arithmetic, algorithms, strategic reasoning | Explore a validated board-game scenario |
| Боз үй (yurt) | Geometry, heat transfer, materials and engineering | Assemble a yurt; compare simplified insulation models |
| Шырдак (felt carpet) | Reflection, rotation, symmetry and geometry | Build an ornament using geometric transformations |
| Ак калпак | Spatial geometry and materials | Explore shape and design in an original illustration |
| Комуз | Waves, frequency, vibration and harmonics | Manipulate virtual string length and frequency |
| Максым | Fermentation, microbiology and chemistry | Explore a conceptual fermentation timeline |
| Боорсок | Proportions, heat transfer and chemistry | Scale a recipe and study physical changes |
| Жайлоо and mountains | Ecology, agriculture, atmospheric pressure and geology | Explore altitude and ecosystem scenarios |
| Issyk-Kul | Geography, ecology and water chemistry | Investigate an interactive map and water model |
| Dordoi Bazaar | Arithmetic, accounting, economics and databases | Manage a fictional shop or query a sample database |
| Той (celebration) | Budgeting, probability and planning | Allocate a fictional event budget |
| Манас epic | Literature, poetry, narrative and cultural memory | Compare themes, characters and source passages |
| Kyrgyz poetry and proverbs | Vocabulary, metaphor, logic and critical thinking | Annotate text and compare interpretations |
| Апенди stories and riddles | Reasoning, assumptions and creative problem-solving | Choose solutions and explain the reasoning |
| Kyrgyz cinema and contemporary humor | Language, media literacy, psychology and society | Explore licensed excerpts or original fictional scenes |
| Modern Bishkek and Kyrgyz daily life | Programming, urban systems, financial literacy | Solve a realistic local problem through a story |

### First original collection

**Кыргыз дүйнөсүндөгү илим - Science through the Kyrgyz world**

| Episode | Learning objective | Primary interaction |
| --- | --- | --- |
| Ат үстүндөгү физика | Inertia and Newton's laws | Motion simulator and prediction |
| Боз үйдүн сыры | Heat transfer and geometry | Insulation or geometry playground |
| Комуздун үнү | Sound and vibration | Virtual string simulator |
| Шырдактын математикасы | Symmetry and transformations | Pattern-building puzzle |
| Максымдын сыры | Fermentation and microorganisms | Interactive process timeline |
| Базардагы эсеп | Arithmetic and economics | Market transaction simulation |

These six episodes are a proposed first catalog, not content that has already been produced. For the proof of concept, only the horse-riding episode needs to exist.

### Literature, films, manuscripts and memes

Dastaan should ultimately be able to explain and explore literature, poems, traditional stories, authorized movie clips and historical manuscripts. Users should be able to investigate language, characters, historical context and different interpretations, rather than receiving a single AI summary. Original narrative adaptations must be clearly separated from source text and historical fact.

Start with original characters, original illustrations, appropriately licensed material and rights-cleared cultural references. Public availability is not permission to republish, adapt or commercially exploit a book, film, translation, photograph, meme or recording. Even traditional works may have protected modern editions and performances. Do not scrape or redistribute copyrighted movies or music. If a rights-cleared clip is used later, the experience can pause at a meaningful moment, ask a question, explore a decision or connect the scene to a learning objective.

Create original humorous examples rather than assuming viral memes are free to reuse. Involve native speakers and cultural reviewers so that local humor, vocabulary and traditions feel authentic without stereotyping.

## 5. Learning and interactivity model

### Episode pattern

A strong episode should follow a learning loop:

**Hook -> prediction -> interaction -> explanation -> feedback -> transfer -> next step**

For example, the first horse-riding lesson introduces a fictional rider whose horse stops. Ask what happens to the rider's motion; demonstrate inertia; allow the learner to vary velocity and mass; explain Newton's first law; then test the same concept in a different context, such as a passenger on a bus. The final question tests understanding beyond the memorized cultural example.

A later scene can explore kinetic energy with `E = 0.5 * m * v^2` and circular motion with `a = v^2 / r`. Calculations should be implemented and unit-tested by the software, not improvised by the model on every interaction. These are conceptual simulations, not riding or engineering safety guidance.

### Reusable interactive component library

The model must select components and supply parameters; the application owns the component implementations, execution and validation.

| Component | MVP priority | Reusable for |
| --- | --- | --- |
| Story scene / dialogue | P0 | Literature, history, science, career learning |
| Branching choice | P0 | Interactive fiction and decision-making |
| Explanation and mathematical text | P0 | Any academic subject |
| Multiple-choice / prediction | P0 | Assessment and active recall |
| Motion / kinetic energy simulator | P0 | Horse, car, train and mechanics |
| Geometry / symmetry playground | P1 | Yurt, carpet, architecture and mathematics |
| Wave / string simulator | P1 | Komuz, acoustics and physics |
| Interactive text annotation | P1 | Poetry, proverbs and manuscripts |
| Timeline and process visualization | P1 | History, chemistry and biology |
| Market / budget simulator | P1 | Economics, financial literacy and arithmetic |
| Interactive map, code and SQL playgrounds | P2 | Geography, technology and career learning |
| Authorized interactive film / audio scenes | P2 | Cinema, language and literature |

P0 means required for the first proof of concept, P1 for expansion toward MVP, P2 for later development. These priorities may change after testing.

### Cinematic without expensive video

Use illustrations, reusable backgrounds and character portraits, 2D motion, transitions, subtitles, optional narration and original or licensed ambient sound. A visual-novel style can be compelling without generating full video. Playback and simulations run on the learner's device. Voice narration and rich animated media can be added after assessing quality, accessibility, bandwidth and cost.

Provide a readable text alternative, keyboard-accessible controls, reduced-motion support and clear feedback. Educational value should not depend on audio, visual effects or having a high-end phone.

## 6. Business model and differentiation

### Business Model Canvas

| Area | Hypothesis |
| --- | --- |
| Customer segments | Kyrgyz-speaking adult learners, university students and young professionals; wider audiences later |
| Value proposition | Clear learning paths, interactive understanding, entertaining stories and culturally relevant Kyrgyz explanations |
| Channels | Mobile web, university communities, Telegram, Instagram, short-form video and referrals |
| Relationships | Personalized tutor, curated recommendations, saved progress and feedback |
| Revenue | Freemium subscription, limited generation credits and potentially premium collections |
| Key activities | Develop the engine, curate cultural sources, create and review lessons, evaluate AI quality |
| Key resources | Reusable interactive components, learning engine, Kyrgyz cultural and terminology library, rights-cleared assets |
| Partners | Educators, linguists, authors, local creators, libraries, filmmakers and cultural institutions, when useful |
| Costs | AI inference, hosting, storage, content review, rights, support and acquisition |

### Monetization experiment

Keep selected original lessons and basic progress free. Allow a limited amount of personalized AI generation and tutoring. Premium could unlock more learning paths, higher generation limits, the full library and offline packs. A possible test price is **199 KGS/month**, with a broader hypothesis of 149-299 KGS. No payment system is needed for the initial prototype.

Example: 5,000 active learners x 5% paid conversion x 199 KGS = 49,750 KGS monthly gross subscription revenue. This is illustrative arithmetic, not a forecast or profit estimate. The economics must account for the AI consumption of free users, taxes, payment fees, content production and support.

### Competition and differentiation

There are already close international and local products. Learnara and Learnr offer AI-generated learning experiences; Brilliant offers interactive lessons; Söz focuses on Kyrgyz language and cultural learning; Ilim Lab and BilimAi offer interactive science and educational activities. Their exact feature sets, current availability and Kyrgyz quality should be verified firsthand. See the [research links](#16-research-links).

Dastaan's proposed distinction is the combination of personalized, general-purpose learning with authentic Kyrgyz cultural explanations, an interactive narrative-first player and a structured, reviewed cultural knowledge library. It is not enough to translate another application or place a Kyrgyz-themed image beside generic AI output. Whether this differentiation is strong enough is an open research question.

## 7. System architecture

### Architectural principles

- Begin with a modular monolith, not microservices. Logical modules can later become separate services if load or team structure requires it.
- Separate content creation from playback. Generate and review public episodes once; reuse them without per-interaction AI calls.
- Separate academic concepts, cultural context and presentation. A single scientific model can be reused across multiple original stories.
- AI output is untrusted structured data. It must not be executed as arbitrary JavaScript, HTML or game code.
- Keep an AI-provider abstraction, versioned prompts and versioned content schemas. Avoid a hard dependency on one model.
- Prioritize mobile performance, low-bandwidth delivery, predictable cost and safe handling of user uploads.

### Logical architecture

```mermaid
flowchart TD
    W[Responsive web and mobile PWA] --> API[Application API]
    API --> LE[Learning engine]
    API --> CAT[Catalog and search]
    API --> T[AI tutor]
    API --> J[Generation jobs]
    LE --> DB[(Application database)]
    CAT --> DB
    J --> R[Academic and cultural retrieval]
    R --> KB[(Reviewed sources and cultural library)]
    R --> AI[Model gateway]
    T --> AI
    AI --> V[Schema validation and quality checks]
    V --> DB
    V --> REVIEW[Review and publication studio]
    REVIEW --> DB
    API --> MEDIA[(Rights-cleared media storage)]
    W --> PLAYER[Local interactive episode player]
    PLAYER --> CACHE[Offline cache]
    PLAYER --> API
```

This diagram represents a proposed design, not independently deployed services. Retrieval and background processing may initially be lightweight synchronous or persisted job workflows. The browser performs most simulations and renders approved content; the server authenticates, stores progress, manages publication and calls AI providers.

### Module responsibilities

| Module | Responsibility |
| --- | --- |
| Identity | Accounts, sessions and language preferences |
| Learning engine | Concepts, prerequisites, learning paths, mastery and next-step rules |
| Catalog and search | Series, seasons, episodes, topic and culture search |
| Interactive renderer | Typed scene components, navigation, narrative state and local simulations |
| Generation orchestrator | Prompt assembly, provider calls, schema validation and retries |
| Cultural knowledge engine | Retrieve reviewed cultural references and concept mappings |
| Tutor | Lesson-aware explanations, hints, feedback and usage limits |
| Assessments | Deterministic scoring where possible; reviewed rubrics and AI-assisted feedback where appropriate |
| Media | Original or licensed assets, metadata and access restrictions |
| Studio | Draft, review, version, publish and withdraw episodes |
| Usage management | Token accounting, rate limits, per-user quotas and spending caps |

## 8. AI generation and quality pipeline

### AI roles

Use one or more affordable models through specialized prompts and workflows rather than eight autonomous agents. Roles include curriculum planner, educational writer, cultural storyteller, translator, tutor, assessment generator and reviewer. Provider choice should follow actual Kyrgyz-language, factual accuracy, structured-output and cost benchmarks.

### Generation workflow

1. Normalize the learner's request, language, proficiency, objectives and available time.
2. Resolve a concept and prerequisites; identify an appropriate depth and a cultural analogy if it genuinely helps.
3. Retrieve reviewed academic sources, cultural references, terminology and allowed assets. Start with a small curated registry and simple tagged/full-text search; add vector retrieval only when justified.
4. Generate a typed episode or learning path using a JSON schema. The model selects from registered components and available asset IDs only.
5. Validate types, parameter ranges, required sources, answer keys, scene references, reachable endings, content limits and language fields. Reject unknown components.
6. Check factual claims, math, citations, cultural accuracy and pedagogical quality. Automated checks reduce risk but do not guarantee correctness.
7. Store a versioned draft. Public catalog content requires human review before publishing; private generated lessons may be labeled as unreviewed after automated checks.
8. Render the content locally. Record learner outcomes and use them to recommend the next action or revise the roadmap.

Cache public, reusable material by concept, cultural context, level, language and schema version. Never expose private lessons, uploaded documents or personal information through a shared cache. Use context truncation, bounded output, model routing, rate limits and app-side spending controls.

### Cultural knowledge registry

Store cultural entities with verified descriptions, region or variant where relevant, related academic concepts, approved terminology, source references, rights information and compatible interactive components. Example mappings: komuz -> frequency and vibration -> string simulator; shyrdak -> reflection and rotation -> geometry playground.

The registry is a differentiated product asset, not a requirement to train a language model. AI must not invent quotations, film scenes, manuscript excerpts or cultural practices when a relevant source cannot be established.

## 9. Content schema and data model

### Example episode document

This example is intentionally an unpublished draft. It illustrates the contract between AI generation and the player. A production schema must define every scene type, language field, scoring rule, source and validation constraint.

```json
{
  "schemaVersion": 1,
  "id": "physics-horse-001",
  "title": "Ат үстүндөгү физика",
  "language": "ky",
  "subject": "physics",
  "level": "beginner",
  "estimatedMinutes": 10,
  "conceptIds": ["inertia", "kinetic-energy"],
  "learningObjectives": [
    "Explain why motion tends to persist without a net external force.",
    "Predict how mass and speed affect kinetic energy."
  ],
  "culturalContext": {
    "entityIds": ["kyrgyz-horse-riding", "jailoo"],
    "narrativeType": "original-fiction"
  },
  "scenes": [
    {
      "id": "intro",
      "type": "story",
      "text": "Атка минип, жайлоодо баратасың. Ат күтүүсүздөн токтойт."
    },
    {
      "id": "prediction",
      "type": "multiple-choice",
      "question": "Эмне үчүн денең алдыга умтулат?",
      "options": ["Тартылуу күчү күчөйөт.", "Денең кыймылын сактоого умтулат.", "Ат сени алдыга түртөт."],
      "correctIndex": 1,
      "explanation": "Бул инерция деп аталат."
    },
    {
      "id": "experiment",
      "type": "simulation",
      "component": "kinetic-energy-v1",
      "parameters": { "massKg": 450, "speedMps": 8 }
    }
  ],
  "sourceIds": [],
  "reviewStatus": "draft"
}
```

The simulation contract is deliberately declarative. The trusted component calculates kinetic energy using local code. A full production episode would add an explicit explanation of Newton's first law, a transfer assessment, verified sources, complete localized objectives and review records. The Kyrgyz sample requires native-speaker review.

### Proposed entities

| Domain | Entities |
| --- | --- |
| Identity | `users`, `learner_profiles` |
| Curriculum | `subjects`, `concepts`, `concept_dependencies`, `learning_paths`, `learning_path_items` |
| Content | `series`, `seasons`, `episodes`, `episode_versions`, `scenes` |
| Culture and sources | `cultural_entities`, `concept_culture_links`, `sources`, `terminology`, `content_rights` |
| Media | `media_assets`, `episode_assets` |
| Learning state | `learner_progress`, `assessment_attempts`, `concept_mastery` |
| AI | `generation_jobs`, `ai_usage`, `prompt_versions` |
| Commerce (later) | `subscriptions`, `entitlements` |

Use a small normalized core initially, with validated JSON for versioned episode payloads. A stable concept identifier should survive revisions of a particular episode. Track mastery using assessment evidence, not merely watching time or number of clicks. A simple rule-based mastery score and spaced review are sufficient initially; more advanced adaptive algorithms can follow after collecting useful data.

### Initial API surface (illustrative)

| Endpoint | Purpose |
| --- | --- |
| `GET /api/catalog` | Browse published series and episodes |
| `GET /api/search?q=...` | Search topics and cultural references |
| `GET /api/episodes/:id` | Retrieve a permitted episode version |
| `POST /api/generation/jobs` | Request generation with validated input and quota checks |
| `GET /api/generation/jobs/:id` | Retrieve generation state/result for its owner |
| `POST /api/learning-paths` | Create or request a personalized roadmap |
| `POST /api/progress` | Persist an authenticated learner's progress |
| `POST /api/assessments` | Record an attempt and score |
| `POST /api/tutor` | Ask a lesson-aware question within usage limits |
| `POST /api/studio/episodes/:id/publish` | Reviewer-authorized publication |

Only catalog, episode retrieval and optionally generation are needed in the earliest proof of concept. API design, authentication and background job infrastructure should evolve when actually needed.

## 10. Technology stack and repository

### Recommended starting stack

| Layer | Proposed technology |
| --- | --- |
| Web | React, TypeScript, Vite |
| Styling | Tailwind CSS, accessible UI components |
| Animation | CSS, Motion, SVG / Canvas |
| Interactive games | Native React/SVG first; Phaser for more complex 2D games |
| Math | KaTeX, deterministic TypeScript calculations |
| Narrative | Typed JSON state machine; consider Ink if branching grows complex |
| Validation | Zod and shared TypeScript schemas |
| Internationalization | i18next; locale codes `ky`, `ru`, `en` |
| Backend | Hono, initially a small modular API |
| Data | SQLite locally; Cloudflare D1 for a small deployed pilot |
| Media | Local assets in prototype; R2 or equivalent object storage later |
| Hosting | Static/free-tier deployment and Workers or equivalent |
| AI | Provider-independent server-side adapter for a low-cost model |
| Offline | Service worker, IndexedDB and explicit downloaded lesson packs |
| Tests | Vitest and Playwright |
| Mobile | Installable PWA first; evaluate Capacitor or Expo later |

These are implementation recommendations, not hard contractual requirements. For the POC, do not add a library or infrastructure service unless it directly supports the first lesson. Browser-based SVG components will not automatically port to native React Native; keep content schemas and learning logic separate from rendering.

### Suggested repository organization

```text
dastaan/
  README.md
  docs/
    product-blueprint.md
    architecture.md
    research.md
  apps/
    web/
    api/                 # Add when server-backed features are needed
  packages/
    content-schema/
    interactive-components/
    story-engine/
    learning-engine/
    ai-orchestrator/     # Server-side only
    localization/
  content/
    episodes/
    cultural-registry/
    terminology/
    sources/
  tests/
  .env.example
  .gitignore
```

This is a destination structure, not a requirement to scaffold every empty package on day one. A single Vite project with `src/components`, `src/episodes` and `src/schema` is a valid starting point. Add shared packages when boundaries become useful. Keep API keys in server-side environment variables and never commit real credentials, private user data or unlicensed media.

## 11. Cost, feasibility and constraints

### Technical feasibility

A single experienced developer can build the proposed small proof of concept and a constrained MVP using existing web technologies and AI APIs. Full universal subject coverage, highly polished cinematic experiences, native apps and reliable adaptive teaching are substantially larger undertakings. The hardest part is not hosting or basic AI integration; it is consistent, educationally correct, engaging Kyrgyz-native content.

The prior planning estimate was about 40-60 development hours for a convincing prototype and 180-290 hours for a small MVP. These are rough scope estimates, not commitments. At 12 hours/week, the MVP estimate corresponds to approximately 15-25 weeks. Learning unfamiliar tools, native-speaker review, media creation and market research can materially increase effort.

| Workstream | Rough MVP hours |
| --- | ---: |
| Setup and UI foundation | 15-25 |
| Content schema and learning engine | 20-30 |
| Story player | 20-30 |
| Interactive components | 30-45 |
| AI integration and validation | 25-40 |
| Cultural knowledge library | 15-25 |
| Initial educational content | 20-35 |
| Search, accounts and progress | 20-35 |
| Mobile support, testing and deployment | 15-25 |
| Total | 180-290 |

### Low-cost implementation strategy

- No GPUs, model training, dedicated servers, paid assets, movie licensing or production video generation for the initial prototype.
- Run calculations, animations, simulations and most assessments locally.
- Build the first episode as static, reviewed JSON before integrating AI. Generate public content once and reuse it.
- Use free local development tools and free-tier deployment where available. Check current provider quotas, billing requirements, data policies and actual availability before committing.
- Add backend generation quotas and explicit spending caps before exposing the service publicly. Disable further generation when a limit is reached.

### Illustrative AI costs

The following uses **hypothetical rates** of USD 0.30/million input tokens and USD 2.50/million output tokens, consistent with the earlier cost example. These are modeling assumptions, not a verified current quote or a commitment to a specific provider. Include billable reasoning tokens if relevant.

| Operation | Assumption | Illustrative cost |
| --- | --- | ---: |
| New episode | 4,000 input + 4,000 billable output tokens | $0.01120 |
| Tutor request | 1,000 input + 500 billable output tokens | $0.00155 |
| Replay or local simulation | No model call | $0 AI cost |

For 100 monthly active learners, each generating three lessons and sending 15 tutor requests:

- Generation: 100 x 3 x $0.01120 = $3.36.
- Tutoring: 100 x 15 x $0.00155 = $2.325.
- Assumed infrastructure allowance: $5.00.
- Illustrative baseline total: approximately $10.69/month.

A working pilot budget hypothesis is **$15-30/month** with a hard cap, subject to measured usage. At 1,000 users with identical activity, text inference alone would be about $56.85/month. Real costs may be higher due to Kyrgyz tokenization, longer documents, generation retries, verification calls, search, image/audio generation, storage, licensing, support and taxes. Free plans are not guaranteed production infrastructure. Do not make financial commitments until actual model performance and unit economics have been measured.

## 12. Research and validation

The educational inspiration is learning **through** living heritage, as distinct from simply learning about heritage. UNESCO's educational materials provide a useful starting point. They are not proof that this specific AI product improves learning or has a viable business model.

| Research question | Proposed method |
| --- | --- |
| What do learners actually need? | Interview Kyrgyz-speaking adult learners about recent learning attempts, resources and frustrations |
| Is the cultural approach distinctive? | Test competing products firsthand, using the same learning goal and language |
| Does it improve learning? | Compare matched textbook, generic interactive and Kyrgyz narrative-based lessons |
| Which AI model should we use? | Run 30-50 representative Kyrgyz, Russian and English generation tasks against low-cost providers |
| Is the language natural? | Native-speaker ratings for terminology, grammar, cultural nuance and clarity |
| Are source materials reusable? | Maintain a rights register; verify the specific work, edition and intended use |
| Would people return or pay? | Small beta, retention tracking, interviews and later pricing experiments |

### Pilot experiment

Recruit approximately 20-30 consenting adult learners as an exploratory pilot. Compare three versions of the same lesson: standard explanation, generic interactive lesson and culturally grounded interactive lesson. Keep learning objectives and difficulty comparable. Counterbalance or randomize where practical and avoid asking the same learner to complete identical content repeatedly without accounting for practice effects.

Measure initial knowledge, completion, understanding, ability to transfer the concept to a different scenario, short-term enjoyment, delayed retention after about a week and voluntary return. Collect qualitative feedback and the actual cost per successful generation. A small pilot can identify problems and promising signals; it cannot establish broad causal conclusions or commercial viability.

### Suggested product metrics

Activation (first lesson started/completed), assessment improvement, return usage, next-lesson selection, generation acceptance rate, Kyrgyz-language reviewer ratings, factual error rate, mobile load time and actual AI cost per active user. Define launch thresholds after establishing baseline data rather than treating arbitrary numerical targets as facts.

## 13. MVP and development roadmap

### Stage 0 - proof of concept

Build **Ат үстүндөгү физика - Physics on horseback** as one beautiful, accessible, mobile-responsive lesson. Use original artwork or simple vector shapes, locally stored JSON, a story, a prediction question, a deterministic simulator and a transfer assessment. Initially no account, database, payments or paid AI API is required. Add one bounded AI generation or tutor workflow only after the static experience works.

Acceptance criteria:

- [ ] A learner can open the lesson on desktop and a modest mobile viewport.
- [ ] The experience starts in Kyrgyz and is understandable to a native-speaker reviewer.
- [ ] The learner predicts, interacts, receives feedback and completes a transfer question.
- [ ] Motion/energy calculations pass deterministic unit tests.
- [ ] The same renderer can load another valid episode JSON without new UI code.
- [ ] Invalid scene types or parameters are rejected safely.
- [ ] The episode can be resumed locally; audio and animation are not required to understand it.
- [ ] Facts, fictional narrative and source references are distinguished.
- [ ] A small set of real learners can test the experience without installing a native app.

### Stage 1 - small public MVP

Add a discovery catalog, topic/culture search, six reviewed original episodes, basic learning paths, progress, localization, an authenticated backend where necessary, a single AI provider, typed generation, a simple context-aware tutor and usage limits. Include a private reviewer workflow and installable PWA. Release a limited pilot, not an unlimited general-purpose generation service.

### Stage 2 - richer learning platform

Expand interactive components, improve curriculum planning, implement source-based learning from user-provided documents, add reviewed multilingual content, more robust assessment and revision, original characters and optional narration. Use measured learner feedback to improve recommendations and quality.

### Stage 3 - growth, if justified

Experiment with subscriptions, more series, rights-cleared literature and film experiences, creator partnerships, broader subject coverage and native mobile distribution. Consider school-age learning only after child-safety, privacy and educational validation requirements have been addressed. Do not assume institutional partnerships or international expansion are prerequisites for a useful product.

## 14. Risks and safeguards

| Risk | Mitigation |
| --- | --- |
| Incorrect AI explanations | Reviewed sources, deterministic math, validation, feedback and correction workflow |
| Unnatural Kyrgyz or cultural inaccuracies | Native-speaker and subject-matter review; terminology and cultural registry |
| Fabricated quotes or history | Explicit attribution and clear separation of fact, interpretation and fiction |
| Copyright and licensing | Track permitted use, source provenance and expiry; original assets first |
| Prompt injection or malicious uploads | Treat source text as untrusted, constrain model tools, validate files and outputs, isolate private content |
| Unsafe generated executable code | Only render registered, schema-validated components; no arbitrary model-generated code execution |
| Unexpected AI charges | App-side limits, rate limits, per-user quotas, bounded context and monitoring |
| Weak mobile performance | Small media assets, lazy loading, offline packs and real-device testing |
| Privacy and minors | Minimal data collection, adult-first pilot, authorization, deletion controls and applicable privacy review before supporting children |
| Low retention or shallow learning | Transfer questions, review intervals, user interviews and delayed retention tests |
| Scope creep | Ship one complete learning loop before adding more infrastructure or formats |
| Existing competitors | Test products directly and validate local differentiation before investing heavily |

## 15. Implementation handoff

### Instructions for the next coding assistant

Use this blueprint as product context. Do not implement the complete long-term platform in one pass. Inspect the repository first; if it is empty, begin with a minimal TypeScript/React/Vite web application. If a stack already exists, preserve it unless there is a concrete reason to change.

First deliver a working, tested horse-riding lesson. Use a typed episode schema, reusable story and quiz components, an accessible interactive motion/kinetic-energy component, and Kyrgyz-first text with a clear localization mechanism. Verify unit conversions and mathematical results. Use original or self-created assets only. Provide a clear local run command and a README. Keep all external AI calls mocked until the core player works. No secrets, paid infrastructure, unnecessary services or proprietary code should be added.

Then implement a narrow model adapter that turns a learning request into validated episode JSON. Add a mock provider for tests, server-side API key handling, bounded generation, error handling and an explicit fallback to the reviewed example. The first AI integration is successful when it produces a second valid episode that the existing player can render without frontend changes.

### Decisions to preserve

- The product is for learning, not corporate training or school administration.
- Kyrgyz cultural context is central to the educational method.
- AI is a central planning, generation and tutoring capability, while playback is deterministic and cheap.
- Original and rights-cleared stories, humor and media take precedence over unauthorized existing movie clips.
- Web and mobile access matter; start with one responsive PWA.
- Universal long-term architecture, narrow initial implementation.
- Prioritize actual understanding and enjoyment over the number of generated courses.

### Open decisions

Final brand, pricing, precise initial audience, AI provider, commercial content licenses, Kyrgyz terminology, media style, authentication provider and hosting plan remain open. The proposed architecture is intentionally reversible. Actual competitor testing, user research, model evaluations and content-rights reviews remain outstanding.

## 16. Research links

These are starting points discussed during ideation, not a newly verified bibliography or evidence that all materials are commercially reusable. Re-check the current pages, exact licenses, feature claims and availability before implementation or publication.

| Resource | Link and intended use |
| --- | --- |
| Learnara | [Google Play listing](https://play.google.com/store/apps/details?id=com.learnara.ai) - AI interactive lesson benchmark; verify current app availability |
| Brilliant | [brilliant.org](https://brilliant.org/) - interactive learning UX |
| Roadmap.sh | [roadmap.sh](https://roadmap.sh/) - learning paths |
| OpenMAIC | [GitHub](https://github.com/THU-MAIC/OpenMAIC) - investigate generative classrooms and interactive architecture; verify license at chosen commit |
| Söz | [getsoz.com](https://getsoz.com/) - Kyrgyz language/culture product reference |
| Ilim Lab | [ilimlab.ai](https://www.ilimlab.ai/) - local interactive STEM reference |
| BilimAi | [bilimai.kg](https://bilimai.kg/en) - Kyrgyz educational materials and games |
| UNESCO Kyrgyz heritage | [Country inventory](https://ich.unesco.org/en/state/kyrgyzstan-KG) - cultural practices and heritage context |
| UNESCO Manas epic | [Manas, Semetey, Seytek](https://ich.unesco.org/en/RL/kyrgyz-epic-trilogy-manas-semetey-seytek-00876) - cultural context |
| UNESCO living heritage education | [Living heritage and education](https://ich.unesco.org/en/education) - pedagogical inspiration |
| Kyrgyz literature archives | [Literatura.kg](https://literatura.kg/), [Bizdin.kg](https://bizdin.kg/), [Naryn library](https://narynlib.kg/) - candidate sources; rights must be checked |
| Manas-UdS corpus | [Kyrgyz corpus](https://fedora.clarin-d.uni-saarland.de/kyrgyz/) - language research; investigate noncommercial restrictions |
| KyrgyzLLM-Bench | [Research preprint](https://arxiv.org/abs/2607.17173) - candidate starting point for model evaluation; verify paper and methodology |
| Ink | [GitHub](https://github.com/inkle/ink) - branching narrative engine |
| H5P | [Branching scenarios](https://h5p.org/branching-scenario) - interactive learning design |
| Cloudflare | [Developer documentation](https://developers.cloudflare.com/) - current Workers, D1 and R2 quotas and limits |

---

**The goal is not to create another AI chatbot or a translated international course catalog. The goal is to create a learning experience that feels native to Kyrgyzstan and makes unfamiliar knowledge understandable through familiar stories, culture, humor and everyday life.**

Start small: one memorable episode. Prove that learners understand, enjoy and return. Then expand the engine.