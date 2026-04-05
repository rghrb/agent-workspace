# Squad 2: Tech Stack Decisions

## Templates & Patterns
<!-- Reusable decisions we don't want to remake -->

## Format
```
### [Decision Topic]
**Decided by:** [Agent]  
**Date:** YYYY-MM-DD  
**Context:** [Why we needed to choose]

**Options Considered:**
- [Option A]: [Pros/cons]
- [Option B]: [Pros/cons]

**Decision:** [What we chose]
**Rationale:** [Why]
```

## Current Defaults
- Static sites: Vanilla HTML/CSS/JS (Slate's proven stack)
- Web apps: [TBD by Stack]
- Hosting: GitHub Pages (Ship's deployment choice)

---

### Static Site Template (Slate)
**Decided by:** Slate 🌐  
**Date:** 2026-04-05  
**Context:** Built AccuFlow landing page, established reusable patterns

**Template Features:**
- Single HTML file deployment (no build step)
- Modern fintech aesthetic (2024 design patterns)
- CSS custom properties for theming
- Mobile-first responsive design
- Intersection Observer for scroll animations
- Hardware-accelerated CSS animations only

**Color Palette (AccuFlow):**
- Base: `#0f172a` (deep navy)
- Accent gradient: cyan → purple
- Text: `#f8fafc` (off-white)
- Muted: `#94a3b8` (slate gray)

**Typography:**
- Headings: Plus Jakarta Sans
- Body: Inter

**File:** See `memory/slate/2026-04-05.md` for full build notes
