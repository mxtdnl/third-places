# Third Places

Interactive teaching tools for Ray Oldenburg's third-place theory. Static HTML files with inline JavaScript — no build step, no dependencies.

## Files

- `index.html` — Landing page with links to every activity
- `third-place-decoder.html` — Characteristic-matching quiz (Activity 1)
- `third-place-lab.html` — Multi-phase classroom lab (Activity 2): case analysis, stress tests, synthesis
- `third-place-builder.html` — Resource-management simulation (Activity 3): build a third place over eight seasons under money, attention and ownership constraints. Design notes in `spec.md`
- `third-place-portrait.html` — Visual portrait of a completed third place (Activity 4)
- `third-place-recall.html` — Recall reconstruction exercise for the eight characteristics (Activity 5)
- `evidence-compass.html` — Evidence evaluation across disciplinary lenses (Activity 6)
- `theory-of-change.html` — Interactive slide deck on Theory of Change methodology (Activity 7)
- `week4-world-cafe.html` — Week 4 World Café deck (Activity 12): projection deck introducing the World Café method and running it over the four decline claims, with a print-only sheet of four A6 index-card blanks. Built to `SLIDES.md`
- `week5-field-trip-planner.html` — Week 5 field visit (Activity 8, EXPLAIN): one file with three entry points. Instructor console (route allocation with 4-character join codes, route map with straight-line distances, briefing crib, debrief guide); Observer on each student's phone (join, role from group size + letter, map of their route, field log of ratings and notes at one to three sites, a Spotted tab for other possible third places passed on the walk, huddle via pasted share codes, share-out grid); Homework per student in three steps (compare: settle the group's merged site-by-characteristic ratings; explain: for three characteristics, why the sites are the way they are, the evidence, what would have to be different, and which decline claim it could help explain; outputs: A4 report and one A6 card per explanation). Routes, sites (with map coordinates), roles and copy live in `CONFIG`; the map is inline SVG over an embedded OpenStreetMap image (edges in `CONFIG.mapImage`), with no tiles or network calls; join-code and share-code formats are documented in the file header
- `week6a-criteria-forge.html` — Week 6a criteria forge (Activity 9): adjudicate between two competing explanations before any criteria are taught, then dissect the committed justification sentence by sentence to reveal which of the four formal criteria were implicitly used
- `week6b-adjudication-bench.html` — Adjudication Bench (Activity 10, week 6b): groups adjudicate between two competing explanations for a decline claim using four criteria, with predictions locked before evidence. Export JSON schema is documented in the file header for the week 7 tool
- `week6-claim-wall-sort.html` — Claim Wall Sort (Activity 13, week 6): a click-and-drag virtual copy of the physical claim wall. Groups, each on their own device, tidy the 39 S1 cards (embedded verbatim from `claim-wall/analysis/S1.json`, with no analyser output), add new cards from the week 5 field visit, and link similar explanations with red string; the instructor merges the groups' exports into one class wall (majority cell per card, ties to the original cell, DISPUTED markers, union of new cards, de-duplicated connections with group counts). A merged wall keeps every group's raw placements, so it can be merged again with a late group's file. Design departure: the board itself is a CSS-only corkboard with paper cards in the real card-stock colours (`CONFIG.cardColours`), tape cell lines and red string, the way `mondi.html` has its own design system; everything around the board follows this file. Export JSON format is documented in the file header
- `week7-bodo-decline.html` — Why Bodø? (Activity 14, week 7): follow-up to the Claim Wall Sort, run as a game called "Travels, bends or breaks". Groups (1) shortlist four causes from one claim row of the class wall (imported from the sort's export, or the embedded S1 cards), each in their own words; (2) play five rounds, each dealing one sourced Bodø fact card from `CONFIG.facts` (seeded per group), judging every cause still standing as travels, bends, breaks or no bearing, with a reason; two Breaks knock a cause out; (3) each student picks a surviving cause and a fact, completes "Third places in Bodø may be [claim] because [cause]. This matters in Bodø because [fact].", runs the London swap test and locks it; (4) prints an A4 report and one A6 card per student. A class reveal tab loads every group's export (toughest facts, survivors by claim, all sentences). Fact sources are listed in the file header. Export JSON format (schemaVersion 2) is documented in the file header
- `week9-toc-workbench.html` — Bodø Theory of Change (Activity 15, weeks 9–13): one workbench per group, built in five stages (all built except screen 14, the instructor's class view, which shows "Arrives in week 14" with its reading). Fourteen screens (`CONFIG.screens`). Week 9: setup (group, members, roles keyed `{role: memberName}` with suggested weekly rotation, optional week 7 export import whose locked sentences become draft problem statements); client's intended impact (claim cards with required slide numbers, ordered into a chain, each link marked evidence given or not, stated ambition, "whose community?"); problem and long-term outcome (decline claim, where and for whom, positive opposite with activity-verb and negative-word lint, definitions, accountability ceiling); stakeholders ([GAF] p. 8's questions; "can we ask?: No" adds a find-out-first item). Week 10: backwards map (outcomes edited as structured lists with level, pathway, lens and characteristic tags and "leads to"; clusters with one arrow; a word-counted rationale on every arrow; loops refused; activity-verb and "and" lint; soft cap; live inline SVG diagram laid out by `layoutMap()` with the accountability ceiling and keyboard-focusable boxes and arrows, printable on A4 or A3 landscape); assumptions and evidence (every belief goes through the sorter, "Is this already true in Bodø today?", to the assumption register, a new precondition or find out first; evidence log rated on week 6b's four criteria with the Bodø verdict; Reverse Import, one entry per member or marked absent; completeness pass per arrow). Week 11 (simplified so it runs in 90 minutes with no reading assumed) starts from the arrows: screens 7–9 are locked only while the map has no arrows or has a loop (`lockChecks()`); unfinished week 10 items (`designChecks()`) show on screen 7 as a warning. Week 11: ideas from the arrows (an explainer of what an arrow is, drawn from the group's own arrow 1; the arrows shared out among members in turn; each idea written for one arrow in two halves, "If the club …" and "… this arrow would happen because …", stored in `interventions` and drawn as I1, I2 … markers on their arrows; at least three); test the ideas (two or three ideas, each asked [TC] p. 9's three questions in plain words, "Why would it work here?", "Could the club really do it?", "How would the club know it is working?", each answered in words with a verdict of strong, thin or fails; the characteristic it could put at risk; what would make it stronger); our intervention (at least one tested idea in, a reason for each one dropped, a name and the sentence "The club should create [what] [where], for [whom], open [when], run by [whom].", stored in `design` for week 13's recommendation), printed as the intervention A6 card. Week 12 (simplified in the same way: the group details its plan, with no outside review) never locks: screens 10 and 11 each open on their own, unfinished week 11 work (`planLockChecks()`) shows as a warning, each screen starts with empty rows ready to type in (`ensurePlanRows()`), week 12 roles are optional, short answers pass (one real word for when, who, what it needs and the parts of a sign), "by when" takes 12, 12 months or 2 years (`monthsOf()`), and the plan cards print whatever has been filled in. Import JSON also accepts the one-page file from `week12-plan-workbench.html` and brings its week 12 work in (`mergePlanFile()`). Week 12: the plan in detail (the week 11 intervention restated; at least three activities, each with what happens, when, who makes it happen and what it needs, optionally tied to an idea in the intervention, stored in `activities`; at least two things that could go wrong, each with what the club would do, stored in `risks`); will it work? (two or three "it will work if" items, started from the assumption register, which marks that assumption `riskiest`, or written from scratch, each with how the club could check it before opening, stored in `workIf`; two or three signs it is working, each on a box of the map with [TC] p. 8's four targets, read back as "By [N] months after opening, [how many] [of whom] will [do what].", how the club would count it and whether today's number is known, stored in `indicators`). Each check and each unknown number is kept on find out first (`syncPlanFof()`). Printed as plan A6 cards, one per "it will work if" item and one per sign. Week 13 (simplified before it was built: says it to the client, with one new piece of writing) never locks: screens 12 and 13 each open on their own. Screen 12: the recommendation sentence (`CONFIG.rec.sentence`, the shape in `toc_buildplan.md` §1), whose ten gaps fill themselves in from the workbench the first time the screen opens (`ensureRecRows()`, with a button to fill gaps left empty later), each editable and passing on short answers, with a "may be" warning on "because" and an optional week 7 fact; then the one-page client diagram ([GAF] p. 32): every box shows until the group unticks one (`diagrams.clientOutcomeIds`, `chosen`), arrows join up across a hidden box (`clientMapState()`), and `clientFit()` warns (never blocks) if it would print below 9 pt on A4. Screen 13: the plain-English executive summary ([TC] p. 9, at least 150 words, a warning above 300), drafted by a named member and ticked as agreed by the group, with a plain-language check (`CONFIG.jargon`, a warning); the Bodø test (one to three client values with an optional slide, and the week 7 swap test); the recommendation pack in `CONFIG.packSections` order (`buildPackHtml()`, `buildPackText()`), built from the workbench, with the appendix on a new page; and the week 13 close. Prints the recommendation A6 card, the client diagram (A4 landscape) and the pack. Core: gates that list only what is still to do, with a count, word-counted fields, side panel (reading, roles, self-check, find out first, glossary), weekly self-check that closes the week, revision log for edits to closed weeks, report/Copy as text/A6 printers driven by `OUTPUT_SECTIONS` and `CARD_TYPES`. The client brief is never stored in it. Export JSON (schemaVersion 1, full weeks 9–13 state shape) and `migrate()` are documented in the file header
- `week9-toc-deck.html` — Week 9 deck, "Where Are We Going?" (Activity 16): projection deck opening the Theory of Change phase (weeks 9–13) and then staying on screen as the session spine. Sequence to week 15, the three readings ([TC], [GAF], [A7]), the terms crosswalk, a three-item reading check with page-quoted feedback, the long-term outcome chain (problem statement → positive opposite → shared definitions → accountability ceiling, [TC] pp. 3–4), "whose community?", [GAF] p. 8's stakeholder questions and the five group roles. Four "In the workbench" slides give each block's minutes, its screen number in `week9-toc-workbench.html` (taken from `toc_buildplan.md` §7.1), its tasks and lead roles, with an optional block countdown (start, pause and reset in the chrome; `T` toggles). Reading checks, crosswalk, roles, stakeholder questions and blocks live in `CONFIG`. Contains no client brief content. Built to `SLIDES.md`
- `week10-toc-deck.html` — Week 10 deck, "What Must Be True?" (Activity 17): projection deck for the backwards-mapping session, then the session spine. Week band, a three-item reading check with page-quoted feedback, the three-node backwards-mapping chain, the four objects (precondition, assumption, rationale, risk), [TC] p. 6 on assumptions against [GAF] p. 23's broader use, the sorter ("Is this already true in Bodø today?") and a sorting exercise (two [TC] p. 6 items, two `PLACEHOLDER:` items for instructor review), outcome wording, the week 6b criteria and rating scale with the Bodø verdicts, and the Reverse Import. Four "In the workbench" slides (screens 5 and 6 of `week9-toc-workbench.html`) with the same block countdown as the week 9 deck. Sorter routes, verdicts, activity verbs and roles are copied from the workbench and criteria from `week6b-adjudication-bench.html`; `test.html` checks they stay in step. Contains no client brief content. Built to `SLIDES.md`
- `week11-toc-deck.html` — Week 11 deck, "What Should the Club Build?" (Activity 18): projection deck for the interventions session, then the session spine. Plain English with no reading assumed: today's three steps, what an arrow is (read from the bottom up: the lower box is needed for the upper box), where an intervention goes ([TC] p. 7: on the arrow), an idea in two halves, the three questions (plausible, doable, testable) with a worked example built from [TC] pp. 7–8's literacy classes, and one intervention in one sentence. Four "In the workbench" slides (screens 7–9 of `week9-toc-workbench.html`) with the same block countdown as the week 9 and 10 decks. Screen names, roles, the three questions, verdicts and the intervention sentence are copied from the workbench; `test.html` checks they stay in step. Contains no client brief content. Built to `SLIDES.md`
- `week12-toc-deck.html` — Week 12 deck, "The Plan in Detail" (Activity 19): projection deck for the plan session, then the session spine. Plain English with no reading assumed: today's three steps, what an activity is ([TC] p. 7's literacy classes broken into its activities), four questions for every activity, what could go wrong and what the club would do, "it will work if" with a check before opening, the four targets ([TC] p. 8, with its classroom example) and the sign sentence. Four "In the workbench" slides (screens 10–11 of `week9-toc-workbench.html`) with the same block countdown as the week 9–11 decks. Activity fields, risk prompts, the sign sentence, screen names and roles are copied from the workbench; `test.html` checks they stay in step. Contains no client brief content. Built to `SLIDES.md`
- `week12-plan-workbench.html` — The Plan in Detail, one-page version (Activity 15, week 12): week 12 of the workbench (screens 10–11) as a single page for groups without their workbench file. No upload is needed, nothing is locked and there are no word limits; rows start empty and ready to type in (3 activities, 2 risks, 2 "it will work if", 2 signs, each sign filled in as an inline sentence). Loading a workbench export is optional (fills the group, intervention, long-term outcome, assumptions as one-tap choices and map boxes as suggestions). Find out first builds itself from the checks and unknown numbers. Prints the plan (A4) and A6 cards; own export format (`week12-plan`) documented in the file header, which the full workbench's Import JSON accepts
- `week13-recommendation-workbench.html` — The Recommendation, one-page version (Activity 15, week 13): week 13 as a single page for every group. No upload is needed, nothing is locked and there are no word limits; groups work from their week 9, 11 and 12 A6 cards. Four steps: the recommendation sentence (`CONFIG.sentence`, the same ten gaps as the workbench, each hinting which card it comes from, with a "may be" warning on "because"); the picture for the client (the ultimate goal above the ceiling, the long-term outcome, and one or two routes of up to three boxes, drawn live in HTML); the plain-English executive summary ([TC] p. 9: drafted by a named member, ticked as agreed, a word count aiming for 150–300 and the workbench's plain-language check, all as advice); the Bodø test (client values with an optional slide, and the week 7 swap test). Loading a file is optional: a workbench export fills the sentence, the ultimate goal, the first two pathways of the map and any week 13 work; a `week12-plan` file fills the intervention, outcome, "it will work if" and signs. Prints the recommendation (A4, one page) and its A6 card; own export format (`week13-recommendation`) documented in the file header, which the full workbench's Import JSON accepts (`mergeRecFile()`)
- `mondi.html` — Quattro Mondi (Activity 11): a single-player market-structure simulation. One pizza firm, identical costs, run simultaneously in perfect competition, monopolistic competition, oligopoly and monopoly over eight rounds. Seeded and deterministic, with a ghost leaderboard, a verification code and an in-browser test suite at `?test=1`. Design notes, calibration traces and the theory map in `mondi.md`; Node test harness in `tests/run.mjs`
- `mondi.md` — Deployment, instructor notes, traced baselines, theory map and the calibration record for Quattro Mondi
- `tests/run.mjs` — Node test harness for `mondi.html` (built-ins only): `node tests/run.mjs`, or `--full` for the 1000-seed calibration checks
- `SLIDES.md` — Blueprint for building a projection deck: the 16:9 stage model, type scale, slide archetypes, interaction patterns, contrast rules and the verification harnesses. Read before building or editing a deck; `theory-of-change.html` is the reference implementation
- `toc_buildplan.md` — Build plan (draft, awaiting approval) for weeks 9–13: building a Theory of Change towards the client recommendation that FK Bodø/Glimt create a community third place in its new stadium. Designed around the core reading, `ToCBasics.pdf` (Taplin & Clark 2012) and `ToCgov.pdf` (Government Analysis Function toolkit), with page-referenced design principles, weekly pre-reading, run sheets, the planned `week9-toc-workbench.html` and five weekly decks, the recommendation pack and acceptance criteria. The client brief is confidential and is never committed or embedded in a tool or deck: students read it on the VLE and enter what they use, with slide numbers
- `toc_build_prompts.md` — One build prompt per session for the weeks 9–13 workbench (five stages, T1–T5) and decks (D9–D13), with standing instructions that apply to every prompt
- `third-place-content.md` — Source content and curriculum notes
- `spec.md` — Mechanics, tuning values and design assumptions for the builder
- `test.html` — Test suite (328 tests) covering data integrity, pure functions, HTML generators, and encoding

When adding a new activity HTML file, also add a card for it in `index.html` (inside the `.activity-grid` div) and list it in this Files section.

## Testing

`mondi.html` has its own suite, which does not run through `test.html`: run `node tests/run.mjs` after changing it, or open `mondi.html?test=1`. Note that Quattro Mondi follows the Bauhaus design system documented in `mondi.md`, not the warm third-places palette described below.

After any change, open `test.html` in a browser (serve via any local HTTP server — the tests use XHR to load the other HTML files). All tests must pass.

To run headless:

```sh
node -e "const h=require('http'),f=require('fs'),p=require('path');h.createServer((q,r)=>{try{r.end(f.readFileSync(p.join('.',q.url==='/'?'/test.html':q.url)))}catch{r.writeHead(404);r.end()}}).listen(8080)" &
npx playwright test --headed  # or open http://localhost:8080/test.html
```

## Conventions

- All HTML files must declare `<meta charset="utf-8">` before any content
- JavaScript strings use straight quotes (`'` or `"`), never Unicode smart/curly quotes
- No external dependencies — everything is inline
- Every HTML file carries the house favicon as an inline `<link rel="icon" type="image/png" href="data:image/png;base64,...">` directly after `<title>`, preceded by a credit comment (no URL in the comment: `mondi.html` tests forbid absolute URLs). Copy it from `index.html` into new files. The icon requires attribution, which is shown in the `index.html` footer: "Home icons created by Good Ware - Flaticon"

## Visual Style

A warm, hard-edged, playful Bauhaus visual language across all activities — closer to a Kandinsky painting or a Herbert Bayer poster than a corporate UI. Pages should feel alive with colour and geometric energy: floating shapes, bold accent blocks, diagonal tension. The eight-characteristic palette is the primary expressive tool; neutral surfaces exist to let those colours sing. Colors are defined as CSS custom properties on `:root`. Follow these values exactly when modifying or adding UI.

### Design Principles

1. **Color is architecture.** The eight characteristic colors are the primary visual vocabulary. Use them generously — to identify sections, mark boundaries, signal relationships, create visual weight, and to simply make the page feel vibrant. A page should feel colour-rich and visually interesting from a distance, not muted with occasional accents.
2. **Geometry is decoration.** Abstract geometric shapes — rectangles, circles, triangles, diagonal bars — are the ornamental system. They appear as background elements, section markers and compositional devices. No figurative illustration, no icons, no gradients. The shapes themselves, in accent colours, are the visual interest.
3. **Playful asymmetry.** Compositions are deliberately off-centre, weighted and a little unexpected. Overlapping shapes, off-grid positioning, elements that bleed past their containers. The feel is a curated art poster, not a spreadsheet.
4. **Contrast creates hierarchy.** Bold colour-on-neutral and neutral-on-colour pairings. A `--char-N` background with white or `--text` foreground is always preferred over a muted tint when emphasis is needed.
5. **Confident density.** Every element earns its space, but the page should never feel sparse or clinical. Coloured shapes fill negative space. When in doubt, add a geometric accent rather than leaving a blank area.

### Themes

Two fixed themes — no `prefers-color-scheme` toggle:

- **Light** (Decoder, Builder, Portrait, Recall, Compass, Index): warm cream bg (`#F2DFBE`), dark brown text (`#2A1F18`)
- **Dark** (Lab): near-black bg (`#1A1510`), cream text (`#F2DFBE`) — an inversion of light

### Color Palette (CSS custom properties)

**Surface & text (light theme):**

| Variable | Hex | Usage |
|---|---|---|
| `--bg` | `#F2DFBE` | Page background |
| `--bg-card` | `#FFFAF2` | Card / panel background |
| `--bg-deep` | `#E8D2A8` | Inset tracks, deeper surfaces |
| `--text` | `#2A1F18` | Headings, primary text |
| `--text-muted` | `#6A5A48` | Secondary / supporting text |
| `--border` | `#D8C8A8` | Borders, dividers |

**Surface & text (dark theme — Lab):**

| Variable | Hex | Usage |
|---|---|---|
| `--bg` | `#1A1510` | Page background |
| `--bg-card` | `#2E241C` | Card background |
| `--bg-surface` | `#241C14` | Mid-tone surface, bar tracks |
| `--bg-elevated` | `#382E24` | Elevated panels |
| `--text` | `#F2DFBE` | Primary text |
| `--text-muted` | `#A89878` | Secondary text |
| `--text-dim` | `#6A5A48` | Tertiary / disabled text |
| `--border` | `#3A3228` | Borders |

**Eight characteristic colors (identical across all themes):**

| Variable | Hex | Characteristic |
|---|---|---|
| `--char-1` | `#5C3A96` | Neutral Ground (purple) |
| `--char-2` | `#B52838` | The Leveler (red) |
| `--char-3` | `#C85218` | Conversation is the Main Activity (burnt orange) |
| `--char-4` | `#D4A020` | Accessibility and Accommodation (gold) |
| `--char-5` | `#7A5828` | The Regulars (brown) |
| `--char-6` | `#B83068` | A Low Profile (magenta) |
| `--char-7` | `#CC6830` | The Mood is Playful (orange) |
| `--char-8` | `#7E58A8` | A Home Away from Home (lighter purple) |

**Feedback colors:**

| Token | Light (Decoder/Builder) | Dark (Lab) |
|---|---|---|
| correct / present | `#2A7A42` / bg `#E6F4EA` | `#2A8A4A` / bg `rgba(42,138,74,0.15)` |
| incorrect / absent | `#B82828` / bg `#FDEEEE` | `#C83838` / bg `rgba(200,56,56,0.12)` |
| ambiguous | `#B98A10` / bg `#FFF3D6` | `#D4A020` / bg `rgba(212,160,32,0.12)` |

In the dark theme, feedback backgrounds use RGBA for transparency over dark surfaces; in the light theme they use solid hex.

### Accent Color Usage

The eight `--char-N` colours are the system's primary expressive tool. Use them generously and structurally:

- **Section identity.** Each major section or phase of an activity should carry a characteristic colour as its accent — via a thick left border, a coloured top rule, or a coloured eyebrow label. When sections correspond to characteristics, use that characteristic's colour. Otherwise, cycle through the palette so adjacent sections contrast.
- **Card left accents.** Every card that belongs to a group (an activity, a characteristic, a phase) gets a `border-left: 6px solid var(--char-N)` in its group's colour, with the eyebrow label set to the same `color: var(--char-N)`.
- **Coloured rule lines.** Use `<hr>` or `::before`/`::after` pseudo-elements as thick (`3px`–`6px`) horizontal rules in accent colours to separate page regions. These act as Bauhaus colour bars — compositional elements, not mere dividers.
- **Solid-colour headers and banners.** For high-emphasis moments (phase introductions, score summaries, completion states), use a full-bleed or full-width block with a `--char-N` background and white text. The colour field itself is the visual event.
- **Active/selected states.** When a card, tab or option becomes active, its border or background should shift to an accent colour — never just darken or lighten a neutral.
- **Data visualisation.** Bar fills, dots, swatches and chart segments always use the characteristic colour for the data they represent. Never substitute a generic colour when a `--char-N` mapping exists.
- **Colour pairing.** Avoid placing two adjacent accent elements in the same hue. When cycling, prefer sequences that maximise contrast: purple → gold → red → orange, not purple → lighter purple → brown.
- **Tinted backgrounds (light theme).** For secondary emphasis, use an accent colour at `0.08`–`0.12` opacity over `--bg-card`: e.g. `rgba(92,58,150,0.08)` for a purple-tinted panel. Use freely for expanded states, highlight panels, phase containers, or any area that benefits from a colour identity.
- **Tinted backgrounds (dark theme).** Same principle at `0.10`–`0.15` opacity over `--bg-card`.
- **Do not tint neutrals.** `--bg`, `--bg-card`, `--bg-deep` stay exactly as specified. Accent colours appear on top of neutrals, never mixed into them.
- **Err toward more colour.** When choosing between a neutral treatment and a coloured one, choose the coloured one. The page should never feel monochrome or safe. If squinting at the page and it reads as "beige with text", it needs more accent colour.

### Typography

- **Font stack:** `system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif`
- **Base size:** `16px` (Decoder, Builder), `20px` (Lab)
- **Line-height:** `1.5`–`1.6` body, `1.05`–`1.25` headings
- **h1:** `clamp(1.8rem, 4vw, 3rem)` to `clamp(2.2rem, 6vw, 4rem)`, weight `800`
- **h2:** `clamp(1.5rem, 3vw, 2.1rem)`, weight `800`
- **Body:** `0.95rem`–`1.05rem`
- **Labels / eyebrows:** `0.68rem`–`0.85rem`, weight `600`–`700`, `letter-spacing: 0.08em`–`0.2em`, `text-transform: uppercase`
- **Uppercase is used pervasively:** buttons, headings, labels, tags, tabs, table headers — this is part of the Bauhaus character. When adding new UI, default to uppercase for any non-body text element.
- **Coloured type.** Eyebrow labels and section subtitles may use `color: var(--char-N)` to tie them to their section's accent. Headings stay `--text` unless they sit on a coloured background (then white).

### Layout

- **Reset:** `* { box-sizing: border-box; }` — Lab and Builder also zero margin/padding
- **Max-widths:** `640px`–`720px` for content columns, `960px`–`1180px` for full app containers
- **Centering:** `margin: 0 auto`
- **Page padding:** `2rem` (Decoder, Lab), `16px` inline (Builder)
- **Grids:** `repeat(auto-fill, minmax(230px–300px, 1fr))` for card grids; named two-column layouts for dashboards
- **Compositional asymmetry.** When laying out a header area or hero block, prefer an offset arrangement — e.g. a coloured accent block or thick rule on one side, with text aligned to the other. Full-centre compositions are reserved for narrow single-column flows.
- **Every page has a visual "poster" quality.** The combination of bold type, accent colours and decorative geometry should make each page feel like a designed composition, not a form. Headers especially should feel like they belong on a gallery wall.

### Geometry

The design is deliberately angular — zero border-radius on cards, buttons and panels. This is non-negotiable for the Bauhaus identity. Exceptions:

| Element | Radius |
|---|---|
| Legend swatches | `3px` |
| Progress dots, decorative circles | `50%` |
| Everything else | `0` |

Rectangles, circles and triangles are the three Bauhaus primitives. Use thick borders (`2px`–`6px`) and solid colour fills to create geometric presence. Thin `1px` borders read as incidental; default to `2px` minimum.

### Decorative Geometry

Abstract geometric shapes in accent colours are a core part of the visual identity — not optional flourishes. Every page should include them. They are placed via CSS `::before`/`::after` pseudo-elements or empty `<div>`s with `position: absolute` and `pointer-events: none`, sitting behind or beside content.

**Shape vocabulary:**

- **Rectangles and squares.** Solid `--char-N` fills. Vary scale from small accent blocks (`40px`–`80px`) to large background fields (`200px`+). Use `transform: rotate(N deg)` for diagonal energy — `12deg`–`45deg` rotations are the sweet spot.
- **Circles.** `border-radius: 50%`. Solid fills or thick-bordered rings (`4px`–`8px border, transparent fill`). Place as floating accents near headers, in page corners, or overlapping section boundaries.
- **Triangles.** CSS border trick (`border-left: Npx solid transparent; border-right: Npx solid transparent; border-bottom: Npx solid var(--char-N)`) or `clip-path: polygon(50% 0%, 0% 100%, 100% 100%)`. Use sparingly as directional markers or compositional punctuation.
- **Diagonal bars.** Full-width or partial-width rectangles rotated `2deg`–`8deg`. These break the grid and add visual tension.

**Placement rules:**

- **Page headers.** Place 2–3 abstract shapes behind or beside the h1 area. A large low-opacity circle, a small solid square, a rotated rectangle — layered at different scales. These set the visual tone for the whole page.
- **Section transitions.** Between major sections, use a coloured geometric element (a rotated bar, an overlapping circle) in addition to or instead of a plain horizontal rule.
- **Empty space.** When a layout has significant negative space (beside a narrow content column, below a short section), place a decorative shape there. The page should feel composed, not vacant.
- **Card grids.** A large background shape (rotated rectangle or circle) partially visible behind a card grid anchors the composition.

**Opacity and layering:**

- Background shapes use `opacity: 0.06`–`0.12` in the light theme, `0.08`–`0.15` in the dark theme — present but not competing with content.
- Foreground accent shapes (small blocks beside headings, marker pips) use full opacity.
- Layering: shapes sit in a `position: relative` parent, with `z-index: 0` on shapes and `z-index: 1` on content. Content always reads clearly over shapes.
- Use `overflow: hidden` on the containing section so rotated shapes clip cleanly at the edges rather than causing horizontal scroll.

**Colour selection for shapes:**

- Tie shapes to the section's accent colour when one exists.
- For page-level background shapes, pick 2–3 colours from the palette that contrast with each other (e.g. purple + gold, red + burnt orange). Never use the same colour for adjacent shapes.
- In the dark theme, shapes can go slightly higher opacity since they sit on a dark ground.

**Examples (CSS patterns):**

A header with floating shapes:
```css
.page-header { position: relative; overflow: hidden; }
.page-header::before {
  content: ''; position: absolute; width: 180px; height: 180px;
  background: var(--char-1); border-radius: 50%; opacity: 0.08;
  top: -40px; right: -30px; z-index: 0;
}
.page-header::after {
  content: ''; position: absolute; width: 60px; height: 60px;
  background: var(--char-4); opacity: 0.10;
  bottom: 10px; right: 80px; transform: rotate(25deg); z-index: 0;
}
```

A diagonal accent bar between sections:
```css
.section-break { position: relative; height: 40px; overflow: hidden; }
.section-break::before {
  content: ''; position: absolute; width: 120%; height: 6px;
  background: var(--char-2); top: 50%; left: -10%;
  transform: rotate(-2deg);
}
```

### Shadows

Shadows are warm-tinted, not neutral gray. Used sparingly — the design relies on colour and border for depth, not shadow.

- **Card hover:** `0 4px 12px rgba(42,31,24,0.1)` to `rgba(42,31,24,0.12)`
- **Sticky tray (Builder):** `0 -6px 18px rgba(42,31,24,0.08)`
- **Default state:** no shadow — cards rely on border and accent colour alone

### Components

- **Buttons:** `var(--char-1)` (purple) bg, white text, weight `700`, uppercase, `letter-spacing: 0.12em`–`0.15em`. Hover: `var(--char-2)` (red) bg, `translateY(-2px)`. Active: `translateY(0)`. Disabled: `opacity: 0.4`, `cursor: not-allowed`. Ghost variant (Builder): transparent bg, `2px solid var(--text)`. Secondary actions may use other `--char-N` backgrounds (e.g. `--char-3` for a "next phase" button) — always with white text.
- **Cards:** `var(--bg-card)` bg, `2px solid var(--border)`, no radius. Left accent: `border-left: 6px solid var(--char-N)` — always use a characteristic colour, not `--border`, when the card has a group identity. Interactive hover: `translateY(-2px)` + shadow + border-color shifts to the card's accent colour. States: `.correct` (green border/bg), `.incorrect` (red), `.current` (accent-colour border, deeper bg), `.pending` (purple), `.disabled` (`opacity: 0.35`).
- **Section dividers.** Horizontal rules between major sections use `border-top: 4px solid var(--char-N)` — coloured, not neutral. Alternate colours between consecutive dividers.
- **Tabs (Builder):** `display: flex; gap: 4px; border-bottom: 2px solid var(--border)`. Active: `border-bottom: 3px solid var(--char-N)` in the tab's accent colour, with the label in the same colour. Badge inside tab: `var(--char-1)` bg, white text.
- **Bar charts:** label–track–value grid row. Track: `var(--bg-deep)` or `var(--bg-surface)`, no radius. Fill: colored with characteristic hex. Animation: `transition: width 0.6s`–`0.7s` (CSS) or JS-staggered `setTimeout` at `40ms`–`80ms` per bar.
- **Progress dots (Decoder):** `28px` square, `2px solid var(--border)`, filled with characteristic color on completion.
- **Chips (Builder):** `0.68rem`, weight `700`, `padding: 2px 7px`, `1.5px solid` border. Color-coded: `.up` (green), `.down` (red), `.warn` (brown, dashed).
- **Feedback boxes:** `border-left: 5px solid` (green for correct, amber for hint), matching light background, `padding: 1.25rem 1.5rem`.
- **Colour-block banners.** For phase transitions, completion screens or score reveals: a full-width rectangle with `var(--char-N)` background, `padding: 1.5rem 2rem`, white text, uppercase heading. These are the Bauhaus "poster moments" — bold, flat, geometric.
- **Accent pips and markers.** Small coloured squares (`8px`–`12px`, no radius) used inline to mark list items, legend entries or step indicators. Always solid `--char-N` fill.

### Animations

- **Screen transitions:** `opacity 0.4s ease` (Decoder), `opacity 0.15s ease` (Lab)
- **Question transitions (Decoder):** slide-left exit (`translateX(-16px)`), slide-right enter (`translateX(16px)`), `0.25s ease`, timed with `setTimeout(280)`
- **Card/button hover:** `translateY(-2px)`, `0.15s ease`
- **Feedback reveals:** `opacity 0` + `translateY(8px)` to visible, `0.3s ease`
- **Bar fills:** width from 0, staggered by index or via CSS transition
- **Causal chain steps (Lab):** `max-height` + `opacity` + `transform`, `0.4s ease`, revealed sequentially by click
- **Colour transitions.** When an element's accent colour changes (e.g. on selection or phase change), transition `border-color`, `background-color` or `color` over `0.2s ease`. Colour shifts should feel snappy, not sluggish.

### Responsive

- **Decoder `@media (max-width: 600px)`:** grids collapse to single column, evolving exercise goes vertical
- **Lab `@media (max-width: 800px)`:** investigate layout to single column, bar labels narrow, summary cards shrink
- **Builder `@media (max-width: 860px)`:** board to single column, result grids stack; `(max-width: 520px)`: dash-bars to single column
- Coloured rule lines and accent borders remain at full width on small screens — they anchor the layout when grid structure collapses.

### Print

`@media print`: hide interactive controls (buttons, navigation), force white background, remove shadows. Use `print-color-adjust: exact` on colored elements (bar fills, dots, status tags, lessons, accent borders, colour-block banners) to preserve color.

### Naming Conventions

- Hyphenated compound names: `bar-row`, `bar-fill`, `char-grid`, `char-tile`
- Component prefixes: `ev-` (evolving), `char-` (characteristic), `bar-` (bar chart), `pred-` (prediction), `tl-` (timeline), `vote-comp-` (vote comparison)
- State classes: `.active`, `.visible`, `.filled`, `.current`, `.selected`, `.correct`, `.incorrect`, `.disabled`, `.exiting`, `.entering`, `.expanded`, `.used`, `.pending`, `.blocked`
- Layout suffixes: `-grid`, `-layout`, `-wrap`, `-panel`, `-section`
- Visual marker suffixes: `-dot`, `-pip`, `-swatch`, `-chip`, `-badge`
- Utility classes: `.quiet` (muted), `.alert` (error), `.neg` (red), `.pos` (green), `.lede` (intro paragraph), `.eyebrow` (small uppercase label)
- Data attributes for JS: `data-action`, `data-val`, `data-ci`, `data-status`, `data-bar`, `data-target`, `data-lever`, `data-opt`, `data-scenario`

### Build Instructions
You are building classroom tools for an undergraduate course, "Social Phenomena Challenge" (BSc Psychology, Economics and Politics). The course examines the decline of "third places" (Oldenburg) and works with a client: a professional football club in Bodø, Northern Norway, that wants a community third place in its new stadium. The course runs four verbs in strict order: describe, explain, adjudicate, intervene. Weeks 4–5 are EXPLAIN, weeks 6–7 are ADJUDICATE. Tools for weeks 4–7 (explain, adjudicate) must not prompt for interventions; tools for weeks 9–14 may. .

Analytical spine used in every tool:
- "Decline" is four separable claims: SUPPLY (fewer third places exist), USE (people use them less), QUALITY (those that remain function less well as third places), OUTCOME (social consequences such as belonging and trust have worsened).
- Three disciplinary lenses: PSYCHOLOGICAL, POLITICAL, ECONOMIC.
- Oldenburg's eight characteristics: neutral ground; leveller; conversation is the main activity; accessibility and accommodation; the regulars; low profile; playful mood; home away from home.

Technical conventions (non-negotiable):
1. Each tool is ONE self-contained .html file. Inline CSS and JS. No build step, no frameworks, no CDN dependencies, no network calls. It must work opened from the file system and from GitHub Pages.
2. Before writing code, inspect the existing week 2 and week 3 HTML tools in this repository and match their visual language (typography, colour tokens, spacing, component patterns, header/footer). If you cannot find them, stop and ask me for the path.
3. All editable content lives in a single `const CONFIG = {...}` object at the top of the script, heavily commented, so a non-developer can edit text. Any content you invent as a placeholder must be prefixed with the string "PLACEHOLDER:" and listed in a final report to me. Never invent study findings, statistics, citations, or facts about real places.
4. State persistence: autosave to localStorage under a key namespaced per tool and version, wrapped in try/catch, with a visible "Reset" button and a confirm step. Also provide "Export JSON" and "Import JSON" so groups can move work between devices.
5. Outputs: every tool has a print stylesheet (@media print) producing clean A4 output, plus a "Copy as text" button. Where specified, also print A6-proportioned cards (four per A4 page with cut lines) for a physical corkboard claim wall.
6. Group work: tools are used by groups of 3–5 on one device. Capture group name and member names once at the start.
7. Responsive to 360px width. Touch targets at least 44px. Keyboard navigable, visible focus states, labels on all inputs, WCAG AA contrast, respects prefers-reduced-motion.
8. Required free-text fields enforce a minimum length (default 25 words, configurable) with a live word count. No field may be bypassed with a single character.
9. No scoring that implies a single correct answer unless specified. These tools structure reasoning; they do not grade it.
10. UK English spelling throughout.

Process: first reply with a build plan (component list, state shape, screen flow) and any questions. Wait for my approval. Then build. Then self-test against the acceptance criteria and report results, including a list of every PLACEHOLDER string.
