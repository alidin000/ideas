# Dastaan — School Learning Research & Idea Bank

> **Өз маданиятың аркылуу дүйнөнү тааны.**  
> Discover the world through your own culture.

| Field | Status |
| --- | --- |
| Version | 0.4.1 — research addendum; additional video reference |
| Research date | 19 December 2026 |
| Companion document | `DASTAAN_PRODUCT_BLUEPRINT.md` (v0.3) |
| Stage | Discovery; no product-market fit or learning outcomes established |
| Market | Kyrgyzstan first |
| Primary learners | School students, grades 1–11; prepare for grade 12 during the education reform |
| Product identity | Kyrgyz culture and history as subjects AND as a lens for learning the wider school curriculum |
| Languages | Kyrgyz first (`ky`), Russian (`ru`), English (`en`) |
| Delivery | Browser-first, mobile-friendly, low-bandwidth and eventually native mobile |

**Read this first if working from the earlier blueprint.** This addendum supersedes v0.3's adult/university-first audience, career-first MVP and adult-only launch assumptions. Keep the reusable technical architecture, structured AI output, source library and local interactive rendering principles from v0.3. Reassess monetization, data collection, AI interaction, content design and testing for children. This is an idea bank and research record, not a finalized build specification. The founder has requested research before deciding which ideas to implement. No links below confer permission to copy, scrape, embed, train on or commercially distribute the referenced material.

## 1. Product direction

Dastaan should be a playful, curriculum-aware learning platform for Kyrgyz schoolchildren. It should combine the generative interactive learning of Learnara, the playable textbook and laboratory approach of Lesson2Play, visual game mechanics inspired by GamifyTL, and the attractive discovery and episodic structure of a streaming service.

Its distinctive proposition is not just translating textbook content or decorating quizzes with national imagery. The learner should encounter genuine Kyrgyz cultural practices, historical evidence, literature and everyday situations, then use mathematical, scientific or historical reasoning to explore them. Kyrgyz history and cultural knowledge must also be first-class learning domains, not merely a background for STEM.

Examples: learn geometry by designing a felt ornament; learn inertia from a virtual horse-riding scene; explore the Silk Roads through trade choices; compare historical claims using a manuscript; understand poetic imagery using an authorized text; use an original joke to introduce an everyday scientific misconception.

### Confirmed direction from the founder

- Prioritize school learners rather than university or professional learners.
- Aim to support the entire school curriculum, initially grades 1–11.
- Kyrgyz culture and history are the central identity of the product; most content should feel authentically Kyrgyz.
- Make lessons interactive and game-like rather than primarily chat, video or passive reading.
- Research references before locking product decisions.
- Preserve the earlier low-cost, solo-developer approach and web/mobile vision.
- Corporate training, university-first career learning and school-management software are not the current focus.

### Proposed, not yet decided

- An initial pilot around grades 7–8, since several foundational STEM and history topics lend themselves to short games. This is not a change to the long-term audience.
- An original-content library with AI-generated, curriculum-bounded variants.
- Home learning plus optional teacher-led group activities, without requiring each child to own a phone.
- A small public, guest-accessible catalog; paid features, family accounts or school plans only after validation.
- A Kyrgyz-native editorial process, not English-first automatic translation.

## 2. Founder-supplied inspiration: research findings

### 2.1 Lesson2Play

**Sources:** [home](https://lesson2play.com/), [games](https://lesson2play.com/games), [Playbooks](https://lesson2play.com/playbooks/), [builder](https://lesson2play.com/builder), [gamification workshop](https://lesson2play.com/diy/elearning-gamification-mastery).

The platform's public pages describe a free games catalog, question-to-game builder, interactive textbooks and commissioned content. Its catalog includes science laboratories, engineering sandboxes, reading and mathematics games, and history adventures including a Silk Road game. Playbooks advertises 30 books and 210 chapters across mathematics, physics, chemistry, biology, finance and economics for roughly ages 11–16. Family and classroom passes are advertised at USD 99 and USD 199 annually, respectively; these are reference prices, not suggested Kyrgyz prices.

A strong pattern is a predictable chapter cycle: provoke curiosity, introduce the concept, demonstrate worked problems, let learners explore, practice, run an experiment, assess and review. For Dastaan, the opening problem can come from a Kyrgyz setting and the experiment should teach the concept rather than simply follow a quiz. Narration, student links without individual accounts, parent/teacher answer keys and resumable content are valuable accessibility and classroom patterns to examine. The builder reuses game types with teacher-authored questions; we should investigate a comparable modular architecture but implement our own content and code. Its commercial workshop also provides a lead for investigating AI-assisted game production; purchase is unnecessary during initial research.

**Research tasks:** compare three free games across age groups; evaluate input latency and mobile controls, real learning versus reward loop, session duration, feedback, accessibility and offline behavior. Inspect chapter one of a relevant Playbook with a permitted account. No hands-on testing was performed for this addendum.

### 2.2 GamifyTL

**Sources:** [home](https://gamifytl.com/), [about](https://gamifytl.com/about), [Jigsaw Mission](https://gamifytl.com/tools/jigsaw-mission), [separate official product demo](https://www.youtube.com/watch?v=w_hx2PUoodk).

GamifyTL describes a host-led environment for quizzes, polls, classroom games, exams and resource sharing via QR codes or room codes. Jigsaw Mission unlocks parts of an image when questions are answered correctly. Its own demo also describes a visual target-hunting activity. Useful patterns include a teacher display, a simple joining flow, fast feedback and image-based tasks. A jigsaw could be adapted to a culturally meaningful artifact or pattern; the actual puzzle should reinforce the learning objective. Avoid ranking children by response speed as the primary learning mechanism. Live sessions, leaderboards and proctoring are not required for the first version.

### 2.3 Founder-supplied YouTube videos

**Reference A:** https://www.youtube.com/watch?v=y1is37jNkZk

**Status: unresolved.** Direct retrieval and exact-ID search did not return a title or transcript. Do not infer the contents or confuse it with the separate GamifyTL demo above. Preserve the reference and review manually later. Record the video title, channel, date, interaction examples, relevant timestamps, rights and product implications when accessible.

**Reference B:** https://www.youtube.com/watch?v=mOYQDaJs7rs

**Status: unresolved (added 19 December 2026).** Direct URL, short URL, metadata endpoint and exact-ID search did not return verifiable video information. Title, channel, transcript and content are unknown. Retain as founder-supplied inspiration only; do not attribute any particular mechanic or product to this video until reviewed. During manual review, record timestamps, interaction mechanics, age suitability, learning objectives, accessibility, mobile performance and any reusable ideas for Kyrgyz culture/history and grades 1–11. Check rights before reusing media or code.

### 2.4 Learnara and streaming-style discovery

**Sources:** [Learnara](https://learnara.ai/), [generation UI](https://learnara.ai/generate.html), [Google Play](https://play.google.com/store/apps/details?id=com.learnara.ai), [terms](https://learnara.ai/terms.html).

Learnara advertises interactive visual explanations, hands-on controls, quizzes, lessons tailored to topics and levels and AI-generated learning paths. Its published terms explain that generated lessons may be reused across learners. This is evidence for a public catalog plus on-demand generation model, not access to its implementation. Use source-independent code and original assets. For children, put approved content ahead of arbitrary model output.

Netflix is a design reference only: discover by interest, browse series, resume an episode, see related experiences. Do not integrate or reproduce its streaming catalog or proprietary design. Avoid autoplay, infinite scroll and manipulative recommendations for children.

## 3. Kyrgyz school market and curriculum

### 3.1 Market baseline

The [government school education department](https://egov.kg/en/ministry/education/2385) reports 1,536,633 students for the 2025–26 school year, 2,394 general education organizations (2,170 public/municipal and 224 private) and 93,696 teachers. These are national totals, not Dastaan's addressable paying audience or a forecast. Initial demand, access to suitable devices and willingness to pay must be measured locally.

### 3.2 Important curriculum change

Kyrgyzstan is implementing the Altyn Kazyk reform, moving toward a 12-year school system. The government approved a new state standard on 14 March 2025 (Resolution No. 131). UNICEF's [teacher guide](https://www.unicef.org/kyrgyzstan/reports/new-state-educational-standards-kyrgyzstan-guide-teachers) describes curriculum and textbook modernization. [Kabar's 27 July 2026 report](https://en.kabar.kg/news/kyrgyzstan-approves-new-curricula-for-transition-to-12-year-education/) confirms approval of concurrent 11-year and transition curricula for 2026–27. [Kyrgyz Academy of Education (KAO) September 2026 forum update](https://kao.kg/2026/09/04/%D0%BC%D0%B5%D1%82%D0%BE%D0%B4%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9-%D0%B4%D0%B5%D1%81%D0%B0%D0%BD%D1%82-%D0%BC%D0%B8%D0%BD%D0%B8%D1%81%D1%82%D0%B5%D1%80%D1%81%D1%82%D0%B2%D0%B0/) describes updated teaching materials for the new model.

**Implication:** a grade number alone does not determine the correct syllabus during the transition. Store curriculum track (11-year or 12-year), school year, instruction language, subject, grade and official version. Validate topic coverage against the selected track; don't claim ministry certification. Support grade 12 in the data model now even if the first catalog only covers grades 1–11. The exact curriculum assignment of each cohort is a follow-up research task.

### 3.3 Curriculum source register

| Source | What to investigate | Status |
| --- | --- | --- |
| [KAO legacy subject standards](https://kao.kg/предметные-стандарты/) | Standards across grades 1–11, including Kyrgyz-language and Russian-language instruction | Indexed; individual documents not ingested |
| [KAO Kyrgyz-medium programs](https://kao.kg/окутуу-кыргыз-тилинде-жүргүзүлүүчү-м/) | Existing school subject programs | Indexed; verify version |
| [KAO 1–6 programs](https://kao.kg/1-6-класстары-үчүн-уп-кырг/) | Updated primary curriculum | Indexed; verify cohort |
| [KAO 7–12 standards](https://kao.kg/7-12-класстары-үчүн-пс-кырг/) | Secondary standards for Kyrgyz-medium schools | Indexed; verify cohort |
| [UNICEF education standards guide](https://www.unicef.org/kyrgyzstan/reports/new-state-educational-standards-kyrgyzstan-guide-teachers) | Reform overview and educational principles | Landing page reviewed |
| [Kitep](https://kitep.edu.kg/) | Electronic school textbook editions | Listed by government; site contents not retrieved |
| [Sanarip Kampa](https://stem.edu.gov.kg/) | Grade/subject/topic-tagged resources, exercises and simulations | Listed by government; direct access failed |
| [iBilim](https://ibilim.edu.gov.kg/) and [Taalim-Forum description](https://taalimforum.kg/en/education-quality-access-en/ibilim) | Seven primary subjects; bilingual multimedia and an offline pilot | Public description reviewed |
| [Bilim Bulagy](https://bb.edu.gov.kg/) | Supplemental multimedia learning for grades 5–9 | Public description reviewed |

Government confirmation of digital resource names: [official consular information, 2026](https://egov.kg/en/subordinate/embassy-hungary/news/52254).

**Rights warning:** [KAO notice dated 27 August 2025](https://kao.kg/2025/08/27/категорически-запрещается-применять/) states restrictions on commercial use of its regulatory documents and staff-developed materials. Treat these as reference leads, not a licensed content feed. Determine what legally constitutes using factual curriculum requirements versus reproducing protected documents or materials. Obtain written authorization or qualified legal advice before commercial ingestion or redistribution. Do not bulk download textbooks or include them in a public GitHub repository.

### 3.4 Age-appropriate product design (proposed)

| Learners | Experience | Illustrative session length |
| --- | --- | --- |
| Grades 1–4 | Simple spoken/read-aloud stories, counting, picture matching, large controls, parent or teacher assistance | 5–8 minutes |
| Grades 5–6 | Map exploration, puzzles, measurement, local stories, progressively independent work | 8–12 minutes |
| Grades 7–9 | Experiments, historical investigations, multi-step problems and longer narrative missions | 10–15 minutes |
| Grades 10–11/12 | Formal models, source analysis, advanced experiments, argumentation and exam revision | 15–25 minutes |

These are UX hypotheses, not official grade bands or clinical screen-time recommendations. Design for a shared family device or classroom projector, not constant smartphone ownership. Do not enforce daily screen time, penalize missed days or imply that more time in the app is better.

## 4. Local competitor and partner landscape

| Platform | Publicly described overlap | Product question for Dastaan |
| --- | --- | --- |
| [BilimAi popular games](https://bilimai.kg/en/popular-games) | National 3D games, math battles, drawing activities, whole-class games | Can the cultural activity itself explain a concept rather than gate progress behind an unrelated answer? |
| [BilimAi Kok Boru 3D](https://bilimai.kg/en/games/kok-boru-3d) | A playable horse game with math duels | Compare mechanics and local appeal; no need to recreate the same game |
| [Ilim Lab](https://www.ilimlab.ai/en) | Multilingual STEM experiments and virtual laboratories | Benchmark science accuracy, usability and localization |
| [Ilim Lab nutrition simulation](https://www.ilimlab.ai/en/simulations/nutrition-energy-balance) | Uses Kyrgyz and other familiar foods in an interactive scientific experiment | Direct evidence that cultural context as a science teaching tool already exists locally |
| [Söz](https://getsoz.com/en/) | Kyrgyz language paths, interactive stories, songs and cultural context | Study culturally native design and short-form language practice |
| [iBilim](https://taalimforum.kg/en/education-quality-access-en/ibilim) | Nationally aligned primary multimedia in Kyrgyz and Russian, including offline pilot | Identify gaps and potential interoperability/partnerships |
| [Bilim Bulagy](https://bb.edu.gov.kg/) | Supplemental resources covering STEM and humanities for grades 5–9 | Study subject coverage and avoid unnecessary duplication |
| [Sanarip Kampa](https://stem.edu.gov.kg/) | Government-listed digital content, interactive tasks and labs | Check actual functionality, rights and coverage manually |
| [Learnara](https://learnara.ai/) | Generative visual learning | Benchmark personalized interactive content |
| [Lesson2Play](https://lesson2play.com/) | Interactive textbooks and games | Benchmark game production efficiency |
| [GamifyTL](https://gamifytl.com/) | Live quiz and puzzle formats | Benchmark optional shared sessions |

Competitors are evidence that real users may value this category, not proof of market demand for Dastaan. Do not assert that nobody uses cultural teaching contexts. The opportunity to test is a cohesive Kyrgyz-native, curriculum-versioned, narrative and interactive learning library, particularly strong in history and literature, paired with constrained AI personalization.

## 5. Cultural and historical content research

### 5.1 Evidence sources

UNESCO's [Kyrgyzstan intangible cultural heritage inventory](https://ich.unesco.org/en/state/kyrgyzstan-KG) lists 17 elements in its current view, spanning felt craftsmanship, yurts, maksym, epic storytelling, games, traditional garments and shared Central Asian traditions. Use it as a starting reference, not a definitive list of Kyrgyz culture. The [Digital journey to intangible cultural heritage of Kyrgyzstan](https://ich.unesco.org/en/assistances/digital-journey-to-intangible-cultural-heritage-of-kyrgyzstan-02007?cote_new=02007) is also relevant to inclusive heritage representation and potential collaboration.

UNESCO's resource-kit examples give unusually direct precedents: a [grade-4 Kyrgyz traditional games lesson](https://ich.unesco.org/en/documents/kyrgyz-traditional-games-62234?resourceID=62234) integrates physical and social learning; a [grade-9 traditional plants and soap-making lesson](https://ich.unesco.org/en/documents/traditional-knowledge-related-to-plants-and-soap-making-62182?resourceID=62182) connects science and culture. For a children's web product, translate potentially hazardous real-world experiments into safe virtual ones rather than giving unsupervised instructions.

| Source | Educational opportunity | Rights / verification |
| --- | --- | --- |
| [Manas documentary heritage](https://www.unesco.org/en/articles/manas-epic-manuscripts-are-included-memory-world) | Manuscript evidence, oral-to-written tradition, literary analysis | Some pictured items have explicit CC BY 3.0 IGO labels; check each asset separately |
| [Manas, Semetey and Seytek](https://ich.unesco.org/en/RL/kyrgyz-epic-trilogy-manas-semetey-seytek-00876) | Story structure and oral literature | Specific performance/edition rights; distinguish epic and documented history |
| [Silk Roads corridor](https://whc.unesco.org/en/list/1442) | Trade, geography, historical exchange, maps | Description identifies CC BY-SA IGO 3.0; media rights may differ |
| [Kyrgyz Silk Roads sites](https://whc.unesco.org/en/tentativelists/5518/) | Burana, Ak-Beshim and Nevaket research leads | Verify dates and current status with authoritative sources |
| [Sulaiman-Too](https://whc.unesco.org/en/list/1230) | Cultural geography, archaeology, petroglyph investigation | Sensitive sacred context; avoid turning worship into a reward mechanic |
| [State Archive virtual exhibitions](https://archive.kg/deyatelnost/virtualnye-vystavki.html) | Historical documents, literary and cultural biographies, state formation | Request item-level reproduction permissions |
| [State film/photo/sound archive](https://www.archive.kg/gosudarstvennye-arkhivy/tsentralnyj-gosudarstvennyj-arkhiv-kinofotofonodokumentov-kyrgyzskoj-respubliki-tsga-kffd-kr/istoriya-tsentralnyj-gosudarstvennyj-arkhiv-kinofotofonodokumentov-kyrgyzskoj-respubliki-tsga-kffd-kr.html) | Historic film, newsreel, oral and visual sources | Archive access does not grant commercial licenses |
| [KRSU documentary exhibition](https://www.krsu.kg/en/universitet/novosti/v-krsu-otkrylas-virtualnaya-istoriko-dokumentalnaya-vystavka-u-istokov-velikogo-budushhego/) | Research on 1924 and state development | Check individual documents and historical interpretations |
| [Kyrgyzfilm](https://kirgizfilm.ru/) | Potential film partnership, local cinema | Verify current contacts and rights holders |
| [University of Illinois Kyrgyz bibliography](https://www.library.illinois.edu/slavic/slavicresearchguides/nationalbib/kyrgyzintro/) | Bibliographic leads for published works and historical scholarship | Research references; not a licensed library of texts |
| [Bizdin.kg](https://bizdin.kg/) | Books, dictionaries and literary references | Candidate from library resource lists; per-work rights unknown |

### 5.2 Idea bank: culture/history as curriculum content and context

All rows are proposed episodes, not verified curriculum assignments. Each needs source validation, an age-appropriate learning objective and a check of cultural authenticity. Grade ranges are rough design suggestions.

| # | Episode / setting | Learning objective | Interaction | Suggested grades |
| --- | --- | --- | --- | --- |
| 1 | Ат үстүндөгү физика | Inertia, force, motion | Predict what happens in an animated horse/rider model, then compare with a bus | 7–9 |
| 2 | Ат чабыш | Speed, distance, time | Compare journey graphs and calculate average speed | 5–8 |
| 3 | Көк бөрү | Turning acceleration, momentum | Explore safe abstract trajectory and force variables in a virtual field | 7–11 |
| 4 | Боз үй | Circles, perimeter, area | Fit floor sections and compare areas | 4–7 |
| 5 | Боз үйдүн жылуулугу | Insulation and heat transfer | Compare idealized thermal models, explain energy loss | 7–9 |
| 6 | Түндүк | Geometric symmetry, structural design | Assemble a diagram of the roof crown and identify patterns | 5–8 |
| 7 | Шырдак | Reflections and rotations | Construct and reflect a pattern; identify invariants | 3–7 |
| 8 | Ак калпак | Shapes and measurement | Fit virtual fabric pieces with a simple net | 4–7 |
| 9 | Комуз | Vibrations and pitch | Change a virtual string's effective length and observe frequency | 7–10 |
| 10 | Тогуз коргоол | Counting, planning, strategy | Learn simplified counting puzzles before the full rules | 3–9 |
| 11 | Ордо | Angles and motion | Predict the result of a virtual collision | 6–9 |
| 12 | Ак терек, көк терек | Teamwork and rules | Cooperative choices and reflection, no risky physical imitation | 1–4 |
| 13 | Максым | Fermentation and microorganisms | Arrange a virtual process; compare controlled conditions | 7–10 |
| 14 | Боорсок | Fractions, proportions | Scale a recipe and divide portions in a digital kitchen | 2–6 |
| 15 | Нооруз | Seasonal cycles and cultural narratives | Match seasons, discuss stories, compare traditions | 2–7 |
| 16 | Жайлоо | Ecology and resource stewardship | Explore a virtual ecosystem, balance competing land uses | 5–9 |
| 17 | Ысык-Көл | Geography, watersheds, ecosystems | Trace water routes; test a simplified water-cycle model | 4–9 |
| 18 | Тоолор | Elevation, weather, pressure | Use a virtual elevation map and compare observations | 6–10 |
| 19 | Суу жана энергия | Hydropower and energy conversion | Adjust water flow in a simplified energy simulator | 7–11 |
| 20 | Дордой базары | Arithmetic and budgeting | Shop within a fictional budget, compare unit prices | 2–7 |
| 21 | A modern Bishkek neighborhood | Scale, routes, data literacy | Plan a journey with an original map | 4–9 |
| 22 | Жибек жолу | Historical exchange and geography | Choose routes, inspect evidence and trade resources | 5–10 |
| 23 | Бурана / Баласагын | Archaeology and medieval cities | Reconstruct an artifact image and examine evidence | 5–10 |
| 24 | Сулайман-Тоо | Cultural geography and source interpretation | Explore a respectful virtual field trip | 4–10 |
| 25 | Манас дүйнөсү | Epic structure and oral tradition | Sequence episodes; compare retellings and evidence | 5–11 |
| 26 | Манас manuscripts | Primary versus secondary sources | Compare rights-cleared manuscript facsimile and transcription | 8–11 |
| 27 | Апенди stories | Logic, assumptions, humor | Predict a twist in an original adaptation and explain reasoning | 3–9 |
| 28 | Макал-лакаптар | Figurative language | Match proverbs to new situations and discuss nuance | 3–8 |
| 29 | Айтыш | Rhetoric, improvisation and language | Compose and compare short original verses; no impersonation | 5–11 |
| 30 | Kyrgyz poetry | Metaphor, rhythm, interpretation | Explore an authorized poem and support an interpretation with evidence | 6–11 |
| 31 | Kyrgyz cinema | Media literacy, narrative and historical context | Analyze licensed short clips or original scenes; distinguish film from historical evidence | 8–11 |
| 32 | Kyrgyz memes | Scientific misconceptions and digital literacy | Evaluate original, age-appropriate jokes and correct the misconception | 5–11 |
| 33 | Historical documents from 1924 onward | Chronology and source criticism | Compare a timeline with documentary evidence, using neutral framing | 8–11 |
| 34 | Contemporary Kyrgyzstan | Civic and economic reasoning | Read age-appropriate public data and compare explanations | 8–11 |
| 35 | Family celebration planning | Arithmetic and organization | Budget fictional quantities and solve resource puzzles | 3–7 |
| 36 | Our shared heritage | Cultural diversity and respectful comparison | Explore community-contributed stories with explicit permissions | 4–11 |

History should not become a game of winning real conflicts. Treat traumatic events, repression, displacement, deaths and contested historical topics with dignity; use evidence exploration and reflection rather than points or simulated victim roles. Include regional and minority perspectives, urban and rural life, and contemporary creativity. Avoid presenting cultural identity as fixed, exclusive or superior to others.

## 6. Learning and game design research

A [2024 school-focused review of digital game-based learning](https://eric.ed.gov/?id=EJ1414745) reports a medium overall learning benefit (Hedges' g = 0.54), with variation across outcomes. A [2025 K–12 motivation meta-analysis](https://onlinelibrary.wiley.com/doi/10.1002/pits.70056) reports positive motivation effects but high heterogeneity. A [2024 systematic review](https://link.springer.com/article/10.1007/s11423-023-10337-7) also cautions that gains in motivation need not translate to strong gains in competency. These findings support experimentation, not a claim that Dastaan improves learning. Measure actual understanding and transfer.

### 6.1 Proposed lesson loop

1. **Окуя / Hook:** A short, culturally grounded situation or question.
2. **Божомол / Predict:** Learner makes an initial prediction, without penalty.
3. **Изилдөө / Explore:** Manipulates variables, investigates a map, examines evidence or makes a meaningful choice.
4. **Түшүнүү / Explain:** Reveal why it works, with correct terminology and an optional deeper explanation.
5. **Машыгуу / Practice:** A new problem, with hints and feedback.
6. **Колдонуу / Transfer:** Apply the concept to a different setting; do not rely on memorizing a culturally specific answer.
7. **Жыйынтык / Review:** Short reflection, assessment and recommended next lesson.

These Kyrgyz labels are draft terminology and should be reviewed by educators and native speakers.

### 6.2 Game mechanics backlog

| Mechanic | Purpose | Example | Build priority |
| --- | --- | --- | --- |
| Prediction with reveal | Confront a misconception | Horse stops; what happens to rider motion? | P0 |
| Sliders/drag controls | Explore cause and effect | Change virtual mass and speed | P0 |
| Pattern construction | Spatial reasoning | Reflect a shyrdak design | P0 |
| Branching dialogue | Perspective and reasoning | Original Silk Road merchant story | P1 |
| Timeline ordering | Chronology | Arrange verified events | P1 |
| Evidence board | Source literacy | Match a claim to a document | P1 |
| Map exploration | Geographic relationships | Trace trade routes | P1 |
| Image puzzle | Visual recognition | Reconstruct an artifact with authorized image | P1 |
| Budget sandbox | Arithmetic and decision-making | Bazaar purchase decisions | P1 |
| Virtual instrument | Sound and waves | Compare string pitch | P1 |
| Interactive literature reader | Close reading | Annotate authorized poem | P1 |
| Matching and sorting | Vocabulary/classification | Organize shapes or concepts | P0 |
| Collaborative classroom mode | Shared activity | One projector, class discusses choices | P2 |
| AI tutor dialogue | Individual hints | Explain why prediction was wrong | P2, after safety checks |
| Authorized interactive film | Media literacy | Pause and analyze a scene | P3, after licensing |

Do not make point accumulation, streaks, timer pressure, loot boxes or leaderboards the core learning loop. Progress should represent demonstrated understanding; offer optional challenges, no punishment for rest and no manipulative engagement mechanics. Every episode needs a transfer question that works without the cultural skin.

## 7. AI, content and engineering changes for a school product

The core system remains the v0.3 learning engine, story engine, approved components, AI orchestration and content library. The revised product adds curriculum retrieval and versioning, grade-specific editorial rules, a child-safety gate and a publishing workflow. For an inexpensive pilot, the game engine runs locally in the browser. Generate narrative and explanations offline or on an administrator's request, validate them, then publish reusable content. AI is still essential for scaling the library and personalization, but children should not initially interact with an unrestricted prompt-to-content or roleplay service.

### 7.1 Conceptual record (illustrative, not a migration)

```json
{
  "episodeId": "physics-horse-inertia-001",
  "language": "ky",
  "gradeBand": [7, 9],
  "curriculumMappings": [
    {
      "track": "12-year",
      "schoolYear": "2026-27",
      "grade": 7,
      "subject": "physics",
      "standardVersion": null,
      "objectiveId": null,
      "mappingStatus": "pending_teacher_verification"
    }
  ],
  "culturalReferences": ["horse-riding", "jailoo"],
  "learningObjectives": ["Explain inertia", "Apply the concept to another situation"],
  "narrativeType": "original_fiction",
  "sceneTypes": ["story", "prediction", "motion-simulation", "explanation", "transfer-question"],
  "sourceIds": [],
  "rightsStatus": "pending",
  "ageSafetyStatus": "pending",
  "scientificReviewStatus": "pending",
  "kyrgyzLanguageReviewStatus": "pending",
  "publishStatus": "draft"
}
```

A public episode cannot be published until required sources, content rights, objective mapping and reviews are satisfied. Keep source facts separate from invented dialogue, visual reconstruction and interpretation. Use deterministic code for simulations and scoring; never execute arbitrary AI-generated JavaScript. For mathematical models, document assumptions, units and limitations. Add a fallback lesson when an AI request fails or exceeds budget.

### 7.2 Data to collect before building a large library

| Record | Fields to capture |
| --- | --- |
| Curriculum objective | Source URL, version, track, grade, language, subject, objective, reviewer, rights |
| Cultural concept | Kyrgyz name and variants, description, region/community, historical context, sources, sensitive elements |
| Historical claim | Date range, location, source type, provenance, confidence, conflicting interpretations |
| Cultural asset | Creator, rights holder, license, permitted uses, attribution, expiration, file hash |
| Game component | Learning affordance, age range, inputs, scoring rule, keyboard/touch support, tests |
| Episode | Objectives, prerequisites, components, sources, language, estimates, reviews, version |
| AI evaluation item | Prompt, expected facts/terms, expected schema, native-speaker rating, cost, error category |
| Competitor observation | Date, product/page, feature, age/grade coverage, price, verified vs advertised, device test |

Use a manually curated spreadsheet or JSON/CSV before developing a search index or vector database. Do not collect children's personal records as part of this research data acquisition.

## 8. Child-centered safety, accessibility and affordability

The revised audience changes the privacy model fundamentally. [UNICEF's Guidance on AI and children, v3.0](https://www.unicef.org/innocenti/reports/policy-guidance-ai-children) identifies safety, privacy, fairness, transparency and children's well-being as core requirements. Before collecting identifiable pupil information, obtain local legal advice on the current Kyrgyz Digital Code and other applicable requirements, provider age restrictions, school/guardian roles, cross-border transfers, retention and deletion. This addendum does not determine a lawful basis or legal consent age.

- Prefer guest play and local progress storage for the first prototype. No names, birth dates, school rosters, precise locations, camera feeds or private messages required.
- No advertising profiling, public student profiles, contact between strangers or competitive public leaderboards by default. No collection of student photos, homework files or voice for live AI until safeguards are established.
- For any later AI tutor, use curriculum-scoped questions, age-appropriate answers, provider terms review, moderation, clear AI labeling and human escalation paths. Do not position a fictional character as a child's dependent or exclusive friend.
- Offer keyboard controls, readable typography, captions, audio off switches, reduced motion, non-color-only feedback and text alternatives. No requirement to own a personal phone.
- Use small, compressed 2D assets, offline downloadable episodes and no mandatory video streaming. [iBilim's offline pilot](https://taalimforum.kg/en/education-quality-access-en/ibilim) is a useful local precedent. [UNICEF's 2024 equipment program](https://www.unicef.org/kyrgyzstan/press-releases/computers-for-schools) and [2025 rural connectivity monitoring](https://isoc.kg/news/rural-school-internet-connectivity-monitoring-results-april-2025/) demonstrate why school device and network realities should be tested. Connectivity does not imply personal device access.

### Cost approach

Use the v0.3 TypeScript-first modular design, React/PWA, SVG or Canvas, a small component registry and inexpensive managed hosting. Build original assets and deterministic interaction before adding rich AI media. Track effective cost per approved episode including failed generations, translation, review and media. Avoid full video generation and custom model training in the prototype. Existing simulations can be inspiration or licensed components, not automatically free dependencies: the [current PhET licensing page](https://phet.colorado.edu/en/licensing) identifies noncommercial licensing for regular HTML simulations and separate commercial licensing. Check every dependency and asset at the exact version used.

## 9. Research plan and proof-of-concept options

Do not interpret these options as a decision to implement all of them. First collect evidence from 3–5 teachers in different schools and a small set of parents. Only run learner tests with appropriate approval, safeguarding and consent; avoid collecting names or sensitive data. Ask what subjects children struggle with, what they already use, what feels authentically Kyrgyz and how they access devices. Include different regions and instruction languages where practical.

### Three proof-of-concept candidates

| Candidate | Why | Evaluation task |
| --- | --- | --- |
| Horse-riding physics | Demonstrates concept-driven cultural interactivity; computationally inexpensive | Predict inertia and apply it to a new vehicle example |
| Shyrdak geometry | Visual, hands-on, usable across a broad age range | Create a pattern and identify symmetry in an unrelated shape |
| Silk Road historical investigation | Makes history itself a core product pillar, not only a STEM analogy | Explain why settlements and trade routes matter using evidence |

Suggested pilot: choose one age group, build two or three episodes and compare a conventional explanation, a generic interactive lesson and a culturally grounded interactive version. Use equivalent learning objectives and comparable difficulty. Measure immediate understanding, transfer to new examples, voluntary return, usability and delayed recall. Treat a small pilot as qualitative evidence, not proof of efficacy. Compare what children enjoy against what actually helps them learn. Involve teachers in mapping objectives and reviewing Kyrgyz language.

### Research backlog

| Priority | Task | Desired output |
| --- | --- | --- |
| P0 | Manually review both supplied YouTube references | Verified titles, transcripts/notes, timestamps and ideas |
| P0 | Test Lesson2Play, GamifyTL, Learnara, BilimAi and Ilim Lab | Feature notes and learning experience comparisons |
| P0 | Determine current curriculum track/version for one pilot grade | Teacher-verified topic list and objectives |
| P0 | Identify rights-cleared cultural sources for 3 pilot lessons | Asset and source ledger with permissions |
| P0 | Benchmark Kyrgyz explanations from affordable AI models | Reviewed examples, error taxonomy and accepted-episode cost |
| P0 | Interview teachers and parents about content and devices | Anonymized notes and ranked pain points |
| P0 | Review child data protection and AI provider eligibility | Privacy-by-design requirements before student accounts |
| P1 | Build three original prototype episodes | Measurable learning and accessibility test |
| P1 | Investigate archives, filmmakers and authors | Potential partnership list, permission requirements |
| P1 | Verify regional/cultural diversity and terminology | Educator and cultural advisor review |
| P1 | Evaluate offline and shared-display modes | Low-bandwidth performance tests |
| P2 | Investigate financial sustainability | Family/school/sponsor models; no pricing assumption finalized |
| P2 | Expand curriculum inventory | Versioned backlog for all grades and subjects |

## 10. Decision log and unresolved questions

| Decision / hypothesis | Status |
| --- | --- |
| Kyrgyz-first school audience | Founder-directed update |
| Kyrgyz culture and history as core product identity | Founder-directed update |
| Broad curriculum coverage across school grades | Founder-directed ambition; not a launch-size commitment |
| Lesson2Play, GamifyTL and supplied videos as research inputs | Founder-directed |
| Native apps later; low-cost PWA first | Prior proposed architecture, still to confirm |
| Grades 7–8 as first pilot | Proposed only |
| No unrestricted child-facing AI in prototype | Proposed safety-first design |
| Freemium and pricing | Unvalidated; earlier adult pricing superseded as launch assumption |
| Film and manuscript rights | Not acquired |
| Exact curriculum alignment | Not verified at lesson level |
| Competitor feature gaps | Public descriptions reviewed; hands-on testing pending |
| Founder-provided YouTube videos | Both contents not retrieved |
| Name/domain/trademark | Not cleared |

**Handoff for the next AI coding assistant:** read this addendum together with v0.3. Keep research, assumptions and decisions separate. Do not begin a broad platform implementation until a small school-focused pilot has been selected. Do not ingest an entire corpus, textbook library, film archive or children's data without explicit authorization. Do not treat prior adult audience, subscription pricing or delivery estimates as current requirements. Start with original, source-checked, culturally relevant learning experiences and reusable components. The central goal is learning through Kyrgyz culture, not maximizing screen time or converting every lesson into a quiz.

---

Research limitations: this is a desk-research snapshot of public web pages and published abstracts. It is not a systematic market survey, legal review, full curriculum extraction, product usability test or a licensed dataset. Dynamic catalog sizes and prices may change. Neither supplied YouTube video could be inspected. All proposed episode titles, grade mappings, business decisions and game mechanics remain subject to educator and founder review.