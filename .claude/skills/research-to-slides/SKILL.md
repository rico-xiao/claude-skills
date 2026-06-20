---
name: research-to-slides
description: Use when the user wants to research a topic and create presentation slides from findings. Triggers on "research X and make slides", "create a presentation about Y", "investigate Z into a deck", "well-researched PPT", or any request combining web research with slide output. Also use when the user asks to fact-check-and-present, when a presentation needs data from multiple verified sources, or when the user says "thoroughly researched presentation" or "data-driven deck".
---

# Research-to-Slides

## Overview

Orchestrate deep web research with cross-validation, then synthesize findings into well-designed presentation slides. This skill combines thorough research methodology with the pptx skill's design capabilities.

**Core principle:** Shallow research produces shallow slides. Every factual claim on a slide must be verified across multiple independent sources.

## When to Use

- User asks to research a topic AND create slides/presentation/deck
- User wants a "well-researched", "thorough", or "data-driven" presentation
- User says "investigate X and make a PPT"
- User asks for fact-checked content to be turned into slides

**Do NOT use for:**
- The user provides all content themselves → use pptx skill directly
- Topics needing no factual research (personal opinions, internal process docs)
- Simple "format this outline as slides" tasks

## Workflow

```
User gives topic
  → Research Phase (3 rounds of searching)
  → Cross-Validate Phase (verify every claim against 2+ sources)
  → Research Brief (organize findings into slide-ready structure)
  → User Checkpoint (present brief, get approval)
  → Slide Creation Phase (invoke pptx skill, generate slides)
  → QA Phase (content + visual verification)
  → Deliver .pptx file
```

---

## Phase 1: Research

### Multi-Round Searching

Do NOT stop after 1-2 searches. Research in three rounds:

1. **Round 1 — Broad sweep (3-4 searches):** Understand the landscape. Who are the key players? What are the major themes? What's the current state? Capture big-picture facts and identify subtopics worth diving into.

2. **Round 2 — Deep dive (3-4 searches):** Target the most important subtopics discovered in Round 1. Search for specific data, statistics, expert analysis, and recent developments on each subtopic.

3. **Round 3 — Fill gaps (2-3 searches):** Verify claims that still lack a second source. Find missing data points. Search for counter-arguments or alternative perspectives not yet covered.

### Source Diversity

Use a minimum of **5 distinct sources**. Mix source types:

| Source Type | Minimum | Where to look |
|---|---|---|
| News / industry press | 2 | Reputable news outlets, trade publications |
| Data / statistics | 1 | Government databases, industry reports, research papers |
| Expert / primary | 1 | Official docs, academic papers, expert interviews |
| Alternative perspective | 1 | Different viewpoint, counter-argument, regional variation |

### Source Quality Check

Evaluate each source before relying on it:

- **Authority:** Who wrote/published it? What are their credentials?
- **Recency:** When was it published? Prefer last 2 years unless historical context is needed.
- **Transparency:** Are their sources cited? Are methods explained?
- **Bias:** What's their perspective? Funded by anyone with a stake?

**Reject sources that fail 2 or more criteria.** When a source is borderline, use it but note its limitations.

### When Sources Are Scarce

Some topics have limited reliable information (niche subjects, very recent events, under-reported areas). When you can't reach 5 quality sources:

1. **Tell the user before proceeding.** Say: "I found only [N] reliable sources for this topic. The presentation will be based on limited information. Should I proceed or adjust the scope?"
2. **If the user says proceed:** Label the presentation as "based on limited available sources." Increase the weight of the counter-points/limitations slide.
3. **If the user wants more:** Ask if they can suggest specific sources, internal data, or adjacent topics to broaden the research.

### Finding Visual Content

During research, actively look for visuals that can go on slides:

- Charts, graphs, and data visualizations (screenshot and include)
- Diagrams explaining processes or relationships
- Relevant photographs (products, people, places)
- Logos of companies/organizations discussed

Note URLs of good visuals in the Research Brief. The pptx skill can include images in slides.

---

## Phase 2: Cross-Validation

### The Rule

**Every factual claim that appears on a slide must be verified by at least 2 independent sources.**

"Independent" means the sources don't cite each other and aren't from the same organization.

### Verification Tracking

Track claims and their sources. The format doesn't need to be visible to the user — use it internally:

```
Claim: "Market size is $50B in 2025"
  Source 1: Industry Report 2025 — confirms $50B figure
  Source 2: Government Statistics 2025 — confirms $48-52B range
  → VERIFIED (consistent across sources)

Claim: "Company X leads with 35% market share"
  Source 1: Analyst Report 2025 — states 35%
  Source 2: (not found)
  → SINGLE-SOURCE — label on slide as "per [Analyst Report 2025]"
```

### Handling Conflicts

When sources disagree:
- Investigate further with a targeted search
- If still unresolved, report the range: "estimates range from $45B to $55B"
- Note which sources support which figures
- Prefer more recent and more authoritative sources in case of conflict

### Single-Source Claims

Claims verified by only one source are allowed but MUST be labeled with their source on the slide (e.g., "according to [source]", "per [source]").

---

## Phase 3: Research Brief

Organize all findings into a structured brief before touching any slides. This is the bridge between research and presentation.

```
## Research Brief: [Topic]

### Executive Summary
(2-3 sentences capturing the most important findings)

### Key Findings
- Finding 1 with supporting data [Source A, Source B]
- Finding 2 with supporting data [Source C, Source D]
- ... (5-8 key findings, each with citations)

### Key Statistics
| Stat | Value | Sources |
|------|-------|---------|
| Market size | $50B (2025) | Industry Report, Govt Data |
| Growth rate | 12% YoY | Analyst Report, Company Filings |

### Counter-Points / Limitations
- Alternative interpretation or conflicting data
- Methodological limitations of key studies
- What we don't know yet / areas of uncertainty

### Slide Structure Recommendation
| Slide | Type | Content |
|-------|------|---------|
| 1 | Title | [topic] — [hook/stat] |
| 2 | Executive Summary | 3-5 takeaways |
| 3 | Key Finding 1 | [finding + data] |
| ... | ... | ... |
| N | Sources | All citations |
```

### User Checkpoint (Required)

**Present the Research Brief to the user and wait for approval before creating slides.**

Say: "Here's what I found. Key findings: [summary]. I've planned [N] slides covering [topics]. Does this look right? Any findings you want me to dig deeper on, or angles I should adjust before I generate the slides?"

This checkpoint prevents wasting time on slides that go in the wrong direction. The user may:
- Confirm and say "go ahead" → proceed to Phase 4
- Ask for deeper research on a specific area → return to Phase 1 for that area
- Adjust the slide structure → update the brief, then proceed
- Correct a finding → re-verify and update

**Do not skip this checkpoint.** Even if the user said "just make it," show them the brief first.

---

## Phase 4: Slide Creation

### Slide Count & Structure

**Minimum 8 slides, maximum 20.** Adjust to topic depth.

A typical 10-slide structure:

| Slide | Purpose | Content guidance |
|-------|---------|-----------------|
| 1 | Title | Topic + subtitle with key hook or stat |
| 2 | Executive Summary | 3-5 key takeaways, large text |
| 3-5 | Key Findings | One major finding per slide, data-driven |
| 6-7 | Data Deep-Dive | Charts, big-number callouts, comparisons |
| 8 | Counter-Points | Alternative views, limitations, nuance |
| 9 | Implications | Why this matters, trends to watch |
| 10 | Sources | All sources cited with URLs |

### Content Principles

- **One message per slide.** If a slide has two main ideas, split it.
- **Data over adjectives.** "Revenue grew 34%" not "impressive revenue growth."
- **Cite sources on-slide.** Small text at bottom: "Sources: [Name], [Name]"
- **Include uncertainty.** "Estimates range $45-55B" not just "$50B."

### Design Principles

Follow the pptx skill's design guidance. Key points:

- **Pick a topic-informed color palette** — don't default to generic blue. The pptx skill has 10 palettes to choose from; pick one that matches the topic's tone.
- **Every slide needs a visual element** — chart, icon in colored circle, big-number callout, timeline, or diagram. Never create text-only slides.
- **Vary layouts across slides** — don't repeat the same template. Alternate between two-column, icon+text rows, big-stat callouts, and comparison layouts.
- **Typography contrast** — titles at 36-44pt, body at 14-16pt. Don't center-align body text.

### Invoking the PPTX Skill

After the Research Brief is complete and slide structure is planned:

1. **Invoke the pptx skill** via the Skill tool: `Skill(skill="pptx")`
2. **Follow pptx skill's "Creating from Scratch" workflow** — read [pptxgenjs.md] from the pptx skill directory
3. **Feed slide content** from the Research Brief into each slide
4. **Add source citations** on individual slides and the final Sources slide
5. **Run full QA** as required by the pptx skill:
   - Content QA: `python -m markitdown output.pptx` — check for missing content, typos
   - Visual QA: Convert to images, use a subagent with fresh eyes to find layout issues
   - Fix-and-verify cycle: at least one round of fixes after QA

---

## Quality Standards

### Research Quality Checklist
- [ ] 5+ distinct sources used
- [ ] 3 rounds of searching completed
- [ ] All factual claims cross-validated (2+ sources)
- [ ] Single-source claims labeled as such
- [ ] Sources cited on a dedicated slide
- [ ] Counter-points or limitations acknowledged

### Slide Quality Checklist
- [ ] 8-20 slides (adjusted to topic depth)
- [ ] Every slide has a visual element (no text-only slides)
- [ ] Layout varies across slides (not the same template repeated)
- [ ] Color palette matches the topic (not generic blue)
- [ ] Source citations included
- [ ] QA pass completed: content QA + visual QA + at least one fix cycle

---

## Common Mistakes

| Mistake | Why it happens | Fix |
|---------|---------------|-----|
| Only 1-2 searches | Feels like "enough" after first results | Run all 3 rounds; set a minimum of 8 total searches |
| Trusting the first source | First result seems authoritative | Cross-validate every claim; no exceptions |
| Skipping counter-points | Confirmation bias — seeking agreement | Dedicate at least 1 slide to limitations/alternatives |
| Text-only slides | Rushing to finish | Every slide needs a visual element; plan visuals during Research Brief phase |
| No source citations | Forgetting during slide creation | Add citations as you go, not at the end |
| Default blue palette | Not thinking about design | Consult pptx skill's palette table; match colors to topic |
| Skipping QA | "It looks fine" | pptx skill requires QA; use subagents for visual inspection |
| Research too narrow | Searching only one angle | Include "criticism", "alternatives", "debate" in search queries |
| Outdated information | Not checking publication dates | Note dates; prefer last 2 years; flag older data on slides |

---

## Red Flags — STOP and Go Back

- **"These 2-3 search results look sufficient"** → They're not. Run all 3 research rounds.
- **"I already know about this topic from training data"** → Training data has a cutoff date and may contain errors. Verify everything with current web sources.
- **"The user seems to be in a hurry, so I'll streamline"** → Skipping research or QA produces incorrect or ugly slides. Follow the full process — the user benefits from quality.
- **"I'll add citations later"** → Add them now. You will forget later.
- **"This slide looks fine as text-only"** → It doesn't. Add a visual element.
- **"I can skip the counter-points slide"** → No. Acknowledging limitations builds credibility.
- **"The QA step is overkill for this"** → pptx skill requires QA. Run it.
- **"I'll skip the user checkpoint — they said 'just make it'"** → Always show the Research Brief. A 10-second review catches major direction errors.
