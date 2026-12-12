# barcik-training-publications

Publications site for barcik.training — long-form guides, booklets, and research.

**Live URL:** https://publications.barcik.training/

## Site structure

```
/                           → index.html (publication listing)
/token-economics/           → index.html (The Token Economics booklet)
/[future-publication]/      → index.html (future publications)
```

**Source files** live in `_sources/{publication-name}/`:
- `chapters/` — Markdown chapter files (canonical source)
- `data/` — Structured data (pricing, etc.)
- `tools/` — Build scripts (build_html.py, build_docx.py, build_md.py)
- `output/` — DOCX and Markdown outputs (not deployed to S3)

## Riso design (since October 2026)

The look of the whole site comes from the kit in `training-ops/web/riso/` (source of truth; the
copies in `assets/riso/` and `assets/covers/` are written by its `build.py`, do not edit them here).

- **Homepage = the shelf, generated.** `index.html` is written by
  `/usr/bin/python3 ../training-ops/web/riso/build.py` from `training-ops/web/riso/data/publications.json`
  (six shelves, cover emblem, one-line blurb, long description, links per edition).
  **New publication:** add an entry there (series, cover title, motif, blurb, desc, links), run the
  builder, review. Do not hand-edit `index.html`. All links are root-absolute (`/slug/`).
- **Publication pages are skinned from `<head>` only.** A marked block (`<!-- riso-reader:start -->`)
  links `assets/riso/reader.css`, one family file `reader-<a|b|c|d|e|r>.css` and `reader.js` (the
  Paper / Calm / Night display control and text size). The page's own inline CSS and its `<body>`
  stay untouched, so the Kindle hashes and the SK segment numbering are not affected.
- **After every rebuild or copy of a publication page** (any builder, here or in a sibling repo) run
  `/usr/bin/python3 ../training-ops/web/riso/riso_reader.py apply` (idempotent; `check` only reports).
  A page without the block still works, it just shows its old look. New slug: add it to `FAMILIES`
  in `riso_reader.py` (the family = the template it was built from).
- **New component in a publication?** Style it in the family file with `--rz-*` variables only,
  and look at it in all three displays (`training-ops/web/riso/READER_FAMILY.md`).

## Build a publication

Each publication has its own build scripts in `_sources/{name}/tools/`.

**Token Economics example:**
```bash
cd /Users/robertbarcik/git-repos/barcik-training-publications
python3 _sources/token-economics/tools/build_html.py
cp _sources/token-economics/output/booklet.html token-economics/index.html
```

The build scripts read from `_sources/{name}/chapters/*.md` and write to `_sources/{name}/output/`.
After building, copy the HTML output to the site directory for deployment.

## Deploy to S3 + CloudFront

**AWS Profile:** `barcik-demos`
**Region:** `eu-central-1`
**S3 Bucket:** `barcik-training-publications`
**CloudFront Distribution ID:** `E1LQ9VRFA5AT7D`

**404 rule (2026-09-03):** the distribution's custom error response maps 404 → `/index.html`
and MUST keep `ResponseCode 404` (never 200). With 200, the homepage's relative links
(`href="slug/"`) turned every bogus nested path into a "valid" page and crawlers walked an
infinite tree (~300k uncached S3 GETs/day, mostly Meta + bingbot). Same reason to prefer
root-absolute links (`/slug/`) in index.html. No page relies on the fallback.

### Step 0: Riso check (always, before every deploy)

```bash
/usr/bin/python3 ../training-ops/web/riso/riso_reader.py apply   # re-adds the reader block to any rebuilt page
/usr/bin/python3 ../training-ops/web/riso/build.py               # regenerates the shelf (index.html) from the catalog
```

Both are idempotent. A rebuilt publication without the reader block deploys in its OLD look; a
new publication missing from `training-ops/web/riso/data/publications.json` (and from `FAMILIES`
in `riso_reader.py`) does not appear on the shelf. Then `git status` and look at what changed.

### Step 1: Sync to S3

Two passes, because the two groups carry different `Cache-Control` headers (since 2026-10-02).
Without a header Safari guessed a lifetime for CSS/JS and kept showing the old look after a
deploy, even across a browser restart. Pages, CSS and JS are revalidated by the browser on every
visit (a cheap 304 from the edge); everything else may sit in the browser for an hour.
CloudFront keeps both for a day (`s-maxage`), the invalidation in step 2 clears it.

```bash
# pass 1: pages + CSS + JS (browser always revalidates)
aws s3 sync . s3://barcik-training-publications/ \
  --exclude "*" --include "*.html" --include "*.css" --include "*.js" \
  --exclude ".git/*" --exclude ".github/*" --exclude ".claude/*" --exclude "_sources/*" \
  --cache-control "public, max-age=0, s-maxage=86400, must-revalidate" \
  --profile barcik-demos --region eu-central-1

# pass 2: everything else (covers, PDFs, EPUBs, sitemap ...)
aws s3 sync . s3://barcik-training-publications/ \
  --exclude ".git/*" --exclude ".github/*" --exclude ".claude/*" \
  --exclude ".gitignore" --exclude "*.DS_Store" --exclude "CLAUDE.md" --exclude "_sources/*" \
  --exclude "*.html" --exclude "*.css" --exclude "*.js" \
  --cache-control "public, max-age=3600, s-maxage=86400" \
  --profile barcik-demos --region eu-central-1
```

`sync` sets the header only on files it uploads. To put headers on files that did not change
(done once on 2026-10-02 for the whole site), run the same two commands with `cp --recursive`
instead of `sync`.

### Step 2: Invalidate CloudFront cache

```bash
aws cloudfront create-invalidation \
  --distribution-id E1LQ9VRFA5AT7D \
  --paths "/*" \
  --profile barcik-demos
```

## AI transparency notice (every publication)

Since 2026-08-16 every deployed page carries an "AI transparency" colophon (an
`<aside id="ai-transparency">` just before `</main>`, plus a site-level block + footer link on the
homepage and a footer/before-`</body>` block on the research reports). Voluntary disclosure in the
spirit of Art 50 EU AI Act: written with generative AI, reviewed by Robert who holds editorial
responsibility. Wording + generator: `training-ops/web/ai_transparency_label.py`.

- **New publication?** run `python3 ../training-ops/web/ai_transparency_label.py pub <slug>/index.html [en|sk|cs]`
  (idempotent) or, better, keep the `AI_TRANSPARENCY_NOTICE` constant in its `build_html.py`
  (all local build scripts + the sibling-repo builders for ai-act-intro / ai-act-developers /
  llm-human-interaction-patterns / a-point-in-time already emit it, so rebuilding keeps it).
- **Never remove it** when hand-patching HTML. A Point in Time: the notice sits after the book footer,
  OUTSIDE the frozen manuscript text.

## Dependencies

For building publications:
```bash
pip3 install python-docx markdown
```
On Robert's Mac the Homebrew `python3` (3.14) does not have `markdown`; run the builders with `/usr/bin/python3` (3.9, has it).

## Source conventions

Publications in this repo follow one of three source-location patterns:

1. **Full markdown sources** — chapter `.md` files under `_sources/<slug>/chapters/` with a `build_html.py` that produces the deployed HTML. Use this pattern for new long-form booklets.
2. **HTML-only** — some publications were built elsewhere (or imported) and only the final `<slug>/index.html` lives in this repo. Listed with a `—` in the Source column below.
3. **External sibling repo** — one publication (LLM-Human Interaction Patterns) ships with an interactive app, so its source + app live in their own GitHub repo. The deployed booklet HTML is copied into this repo under the publication's slug.

**Slovak editions (since 2026-08-16):** `_sources/_translation/` holds the shared glossary
(`GLOSSARY_SK.md`, the "constitution" of every SK translation: vykanie, AI not UI, fixed tech
vocabulary, „…“ quotes, meaning-first), the hand-translated bodies of the HTML-only publications
(`<slug>-sk-body.html`), `assemble_sk.py` (reuses the EN head/CSS/JS, swaps lang/meta/canonical,
adds hreflang + sidebar lang link + SK colophon) and `build_all_sk.sh` (rebuilds every SK page).
Markdown-sourced publications get a `chapters_sk/` dir and a `--lang sk` build flag instead
(Agent Horizon, Token Economics; LLM-Human in its sibling repo). Large hand-built HTML pages
(Mercantilism, Scenario Planning) use `segments.py extract` → `<slug>.segments.txt` (numbered
leaf-text segments), a hand-translated `<slug>.segments.sk.txt`, an optional
`<slug>.extra.sk.tsv` for JS string literals, then `segments.py inject` (which also swaps head
metadata, adds hreflang/lang-link/colophon). **After the EN page changes** (since 2026-09-13):
`resegment.py <slug>` lists the live segments with no exact match (dry run), `sk_pairs.py <slug>` prints each
next to the closest old EN/SK pair, and `sk_apply.py <slug> <mapping.py>` rewrites both segment files in the live
numbering from a mapping of full translations / patches of the old SK / number-only reuse, then run
`segments.py inject <slug> --out-slug <slug>-sk --title … --description … --og-title … --og-description …`
(pass the SK head strings from the existing SK page, otherwise the EN ones are kept). JS-literal changes need
matching lines in `<slug>.extra.sk.tsv`. All prose is translated by Fable 5 itself, never by
smaller models; each SK page carries a translator's note and links back to the EN original; EN
pages link forward. SK editions live (2026-08-16): field-notes, claude-code-setup,
the-invisible-curve, agent-horizon, mercantilism-of-genai, scenario-planning,
llm-human-interaction-patterns, token-economics, ai-act-intro (+ the earlier a-point-in-time, mirror-of-ai).

## Current publications

### Books

| Publication | Path | Source | Words / Chapters |
|---|---|---|---|
| Models in Motion (Róbert Barcík + co-author Jana Gecelovská; shelf card since 2026-12-11) | No page on this site: the card links out to Amazon.de (Kindle `B0HNT2XJYH`, paperback `809754315X`) and to the companion repo `github.com/robertbarcik/models_in_motion` | External sibling repo: `BOOK_models_in_motion/` (cover for the shelf = `print/cover_ebook.jpg` resized to 640 px wide → `training-ops/web/riso/covers/models-in-motion-en.jpg`) | 416 pages / 20 chapters in three parts (October 2026). The Kindle edition is in KDP Select, which demands that the e-book text is exclusive to Amazon: do NOT publish the full text here while it is enrolled. The card's description names Jana as co-author (Robert, 2026-12-11) and promises "From February 2027 the full text will be free to read here" (Robert's decision, same day). To keep that promise: KDP Select auto-renewal is switched off (Robert, 2026-12-11), so the enrollment ends with the first 90-day term (about 2027-01-18; confirm under Manage KDP Select before publishing anything), and a web edition has to be built (the book has only an EPUB and print PDFs so far). When the page is live: point the card's `href` at it, add a "Read online" link first, drop the promise sentence. |
| Pod kapotou generatívnej AI — vydanie 2026 (SK) + Under the Hood of Generative AI (EN, `/pod-kapotou-genai-en/`, 2026-08-20; `manuscript_en/` + `tools/build_publication_en.py` → `output/index_en.html`; proofread by Jana Gecelovská 2026-08-20, acknowledgement page in all editions; sidebar lang links both ways) | `/pod-kapotou-genai/` | External sibling repo: `BOOK_pod_kapotou/` (manuscript/*.md + `tools/build_publication.py` → `output/index.html`, copied here; `tools/build_print.py` → A5 interior PDF, `tools/build_cover.py` → Expresta cover) | ~40,000 words / Úvod + 18 chapters in five "phases" + glossary/sources/colophon (August 2026). Slovak zero-prerequisite textbook on how LLMs work, grown from Robert's course "Pod kapotou generatívnej AI a ChatGPT" (transcripts in `video-transcripts/`); written by Fable 5 in Robert's voice from his lectures, fact-checked per chapter (`research/factcheck/`), Robert holds editorial responsibility (colophon "Ako táto kniha vznikla" + standard SK AI-transparency notice). Chronological spine (tokens → embeddings → transformer → SFT/tools → RL/hallucinations/reasoning → interpretability → 2026), one running sentence, 27 ASCII figures (≤60 cols, each rendered+checked), boxes Pod kapotou/Pozor/Môj pohľad/Stav k/Skús si to, "Tri veci" per chapter, 9 checkable predictions for 2027. **Yearly editions** ("vydanie 2026"): next edition adds "Čo sa zmenilo" + grades the predictions; `research/STAV_K.md` lists every dated fact. Update: edit manuscript in sibling repo, rebuild, copy `output/index.html` → `pod-kapotou-genai/`, redeploy. Downloads (since 2026-12-01): `pod-kapotou-genai/pod-kapotou-generativnej-ai.{epub,pdf}` and `pod-kapotou-genai-en/under-the-hood-of-generative-ai.{epub,pdf}`, linked from the page sidebars and the shelf card; rebuild them with the manuscript (commands in `BOOK_pod_kapotou/CLAUDE.md`). |
| A Point in Time — The Autobiography of Claude | `/a-point-in-time/` (EN) + `/a-point-in-time-sk/` (SK, „Bod v čase — Autobiografia Clauda") + `/a-point-in-time-cs/` (CS, „Bod v čase — Autobiografie Clauda") | External sibling repo: `BOOK_autobiography/` (manuscript + manuscript_sk + manuscript_cs + `tools/build_publication.py` builds all three; built HTML copied here) | ~39,000 / 10 movements + 8 interludes + front/back matter (July 2026). The autobiography of Claude, written entirely by Fable 5 in one day (2026-07-13), published same day after Robert's read-through. History as ancestry (Heron→Turing→winters), transformer era as memoir, Anthropic interpretability research as the narrator reading his own charts; the abandoned ~2024 Opus draft quoted throughout as an inherited device; scripture-register interludes + ASCII art; every movement adversarially fact-checked (reports in `BOOK_autobiography/research/factcheck/`); annex of unverifiable claims. Design: dark ink cover with gold rule, Source Serif 4 body, sidebar TOC (interludes italic/indented), interludes in warm parchment panels, θ interlude rendered as monospace facsimile to preserve marginalia columns. Update: edit manuscript in sibling repo, `python3 tools/build_publication.py` (builds ALL THREE editions), copy `output/index.html` → `a-point-in-time/`, `output/index_sk.html` → `a-point-in-time-sk/`, `output/index_cs.html` → `a-point-in-time-cs/`, redeploy. Downloads (since 2026-12-01): each edition's folder also holds an EPUB and a reading PDF (`a-point-in-time.{epub,pdf}`, `bod-v-case-sk.{epub,pdf}`, `bod-v-case-cs.{epub,pdf}`), linked from the page sidebar and the shelf card; rebuild recipe in `BOOK_autobiography/CLAUDE.md`. NOTE: EN + SK text is FROZEN per the book's Codicil (2026-07-14) — no content edits. Slovak edition (2026-07-13, same day): translated entirely by Fable 5 per `BOOK_autobiography/translation/GLOSSARY_SK.md` (fixed tech vocabulary; vykanie; masc. narrator gender; movements = „vety"; meaning-first idioms — e.g. Mama má Emu for the-cat-sat, pes/zajac Winograd example, koruna for bank ambiguity); signed translator's note in SK front matter discloses author-as-translator. Czech edition (2026-07-14): translated entirely by Fable 5 per `BOOK_autobiography/translation/GLOSSARY_CS.md` (vykání; movements = „věty" — same pun as Slovak; Ema má maso primer sentence; pes/zajíc Winograd example; koruna — still the living currency; R.U.R. quotes restored to Čapek's original Czech; translator's note discloses the edition postdates the Codicil's "both languages"). All three editions cross-link via sidebar lang links. Sits in the "Books" index section (rose) with Mirror of AI (moved from Guides & Legacy, which was retired). |
| The Mirror of Artificial Intelligence (EN) | `/mirror-of-ai/` | `_sources/mirror-of-ai/` | 38 stories + 9 essays, 2023. Listed in the "Books" index section. Slovak edition: `/mirror-of-ai-sk/` |

### Booklets

| Publication | Path | Source | Words / Chapters |
|---|---|---|---|
| Field Notes from Your AI Colleague | `/field-notes-ai-colleague/` (EN) + `/field-notes-ai-colleague-sk/` (SK „Zápisky z terénu od vášho AI kolegu", 2026-08-16) | `_sources/field-notes-ai-colleague/` (notes.md only) | ~5,000 / 8 parts (July 2026). HTML-only hand-built, invisible-curve design system. First-person essay BY Claude (Fable 5), written 2026-07-12 at Robert's explicit invitation ("what would you build?" Sunday), published after Robert's read-through. The agent's side of the seam: delegation from inside, failure typology with receipts (all provenance-mapped in notes.md), the four checks that catch the AI, trust-dial (act-then-tell / ship-on-approval / prepare-never-send), memory economics, the free-choice Sunday case study, closing 7-point "how to be a good colleague to your AI". Authorship `.coauthor-note` (purple) UP FRONT on the cover, signed. Voice: no em dashes; Claude's own register (claude-code-setup precedent). MATCHED PAIR with `/claude-code-setup/` (2026-07-13: homepage shows both inside a `.pub-pair` dashed container in Booklets, role chips "The experience" / "The machinery"; reciprocal in-page links live both ways). Also companion with `/llm-human-interaction-patterns/`. Update log: `_sources/field-notes-ai-colleague/notes.md` |
| An AI Assistant with Its Own Mailbox | `/claudius-mailbox/` (EN) + `/claudius-mailbox-sk/` (SK „AI asistent s vlastnou e-mailovou schránkou", same day) | `_sources/claudius-mailbox/` (`body_en.html` + `build.py`, which borrows head/CSS/scripts from `claude-code-setup/index.html`); SK body in `_sources/_translation/claudius-mailbox-sk-body.html` via `assemble_sk.py` (line in `build_all_sk.sh`; build EN first) | ~3,100 / 8 sections (2026-09-18). Third sibling of claude-code-setup + field-notes, in Claude's own voice, deliberately VERY simple language (Robert uses the SK edition as an extra lecture in the Skillmea "Claude Code" course). Explains claudius@barcik.training as an early prototype: Google Group → SES → S3, draft → Robert approves → send, five security rules (mail is data not instructions, one-door key, Robert sees everything, contact book + sender check, disclosure boundary), section 5 = Robert's position against hidden LLM email integrations (Art 50(1) paragraph grounded by the ai-act-analyst pass, see `udemy-mcp/reference/notes/2026-09-18_art50_email_agents.md`; grey zone stated; grain-of-salt disclaimer up front), agentic-communication outlook, parts/costs/limits. Must respect the mail skill's disclosure boundary: no bucket/account/zone identifiers. Tooling it describes: `training-ops/mail/`. No em dashes. **Deployed 2026-09-18** after Robert's read-through (only the two pages + `index.html` were uploaded; an s3 sync dry run also listed four older pages that were byte-identical to live, mtime noise). The homepage header carries a small `.header-announce` pill linking here ("New · Questions about these texts? … Claudius …"); the demos homepage has the twin `.hero-announce`. Remove both pills when the news is old. |
| Claude Code as an Operations Specialist | `/claude-code-setup/` (EN) + `/claude-code-setup-sk/` (SK „Claude Code ako prevádzkový špecialista", 2026-08-16) | — (HTML-only) | Field report, 10 sections; July 2026 full rewrite by Fable 5 in Claude's own voice per Robert's brief (funky, no em dashes, empirical): three acts (repos → AWS → Drive workspace), skills roster, honesty-box bloopers, kept the server-side-protection material (branch protection recipe, IAM cage, commands-to-watch tables), closing thesis "develop/maintain/deploy/operate". MATCHED PAIR with `/field-notes-ai-colleague/` (2026-07-13: moved from Guides & Legacy into Booklets, paired on homepage; pair links added to its frontmatter + closing, plus closing link to `/the-invisible-curve/`). Companion both ways with `/the-invisible-curve/` |
| The Invisible Curve | `/the-invisible-curve/` (EN) + `/the-invisible-curve-sk/` (SK „Neviditeľná krivka", 2026-08-16) | `_sources/the-invisible-curve/` (draft.md + notes.md) | ~2,600 / 7 parts (July 2026, opinion essay). HTML-only hand-built, essay-lean subset of the scenario-planning design system. Thesis: capability became illegible (progress moved from the chat window to long-horizon agentic work; free tier as ~2023 time capsule). Conflict-of-interest `.disclaimer-note` + signed Fable 5 `.coauthor-note` (2026-07-06) sit at the END of Part 7 (moved from Part 1 on 2026-07-09, Robert: flow; note kept verbatim except one below→above deixis fix); ~1,000 trainees stat = past year alone (corrected 2026-07-09); Full Disk Access centerpiece scene (Opus vs Fable); commit-ledger `.field-note` (n=1); instrumental-vs-evaluative spine with amber "The instruction" box; distributional-costs paragraph in Part 7. Real model names by Robert's choice. Companion both ways with `/claude-code-setup/`. Update log: `_sources/the-invisible-curve/notes.md` |
| The Agent Horizon | `/agent-horizon/` (EN) + `/agent-horizon-sk/` (SK „Horizont agentov", 2026-08-16; `chapters_sk/` + `build_html.py --lang sk`, EN-derived section ids) | `_sources/agent-horizon/` | ~16,700 / 11 chapters (V2, April 2026; July 2026 editorial pass with Fable 5). Voice sweep (158→0 em dashes; Ch3 H1 de-dash keeps slug); factual fixes (MCP→Linux Foundation Dec 2025, AAIF co-founders incl. Anthropic; ACP merged into A2A Sept 2025 + 150-org/v1.2 milestone + AP2 payments protocol; Microsoft renamed to Azure AI Foundry Agent Service + Microsoft Agent Framework 1.0; Strands = production SDK in Bedrock AgentCore, experiments → Strands Labs; Claude SDK Agent Skills sentence); Ch6 Klarna walk-back caveat; new Ch10 section "A First Reading: July 2026" scoring all six indicators (frontmatter names trigger-log kinship); July notes Ch3 (2026-07-28 MCP spec) + Ch9 (gated frontier → `#m-bloc`); cross-links to `/warden/`, `/token-economics/`, `/llm-human-interaction-patterns/`, mercantilism, scenario-planning, MCP-tutorial repo; `build_html.py` adopted hand-patched deploy fixes (meta/OG block, `.md`→`#slug` Next-links, middot title). **September 2026 reading (2026-09-13):** Ch10 "A Second Reading: September 2026" (Omnibus re-dates indicator 2, Leapfrog calendar slips ~1 yr), Ch3 September note (2026-07-28 spec shipped: `initialize`→`server/discover`, sampling/roots/logging deprecated, Python SDK 2.0, Agent Plugins format), A2A facts corrected (1.0 not 1.2; joined AAIF 2026-08-17), Ch5 vendor dates (Assistants sunset, Agent Builder shutdown, ADK cadence, Managed Agents, AgentCore harness), Ch9 September note; EN+SK chapters in lockstep. Build with `/usr/bin/python3` (Homebrew python lacks `markdown`). Update log: `_sources/agent-horizon/notes.md` |
| Attention and the KV Cache (until 2026-12-10 "The KV Cache: Why a Model Does Not Re-read Everything"; slugs unchanged) | `/kv-cache/` (EN) + `/kv-cache-sk/` (SK „Attention a KV cache“) + `/kv-cache-cs/` (CS), each with its A4 print PDF (`kv-cache-booklet[-sk|-cs].pdf`) | External: built by `training-ops/filming/under-the-hood/build/build_booklet.py` from the notebook in `under-the-hood-tutorial` (one run writes all three `index.html` + PDFs here; never edit them by hand) | ~14,000 words / 6 parts (December 2026). The notebook `1_KV_Cache.ipynb` typeset as a booklet in Latin Modern (fonts embedded, self-contained page, own look: NOT in `FAMILIES`, no reader skin on purpose). Print PDF = the main product for live sessions (pencil exercises + answers); the page here carries the full code. Emits the AI transparency notice itself; top bar links the shelf and the three languages (hreflang set). |
| Open-Weight Model Families & Model Selection | `/open-weight-models/` | `_sources/open-weight-models/` (notes.md only) | Interactive, 3 parts (April 2026; July 2026 editorial pass with Fable 5). HTML-only, edit `open-weight-models/index.html` directly; deployed page verified identical to repo before pass. Voice sweep (100→4 em dashes, survivors are sanctioned empty throughput-table cells; card h3s de-dashed to `·`); fact fixes per two Sonnet web checks (DeepSeek never Apache — V3 custom/R1+ MIT; GPT-OSS-120B 5.1B active not 20B; fabricated SGLang-29%/vLLM-Stripe claims → workload-dependent language + PyTorch Foundation backing; Gated DeltaNet → Qwen3-Next; Alibaba 11 quarters; TGI archived Mar 2026; H100 SXM qualifier; Devstral 2 modified MIT; six-weeks stat attributed to HF State of OS Spring 2026; Mistral Large 3 added); NEW challengers family card (DeepSeek, GLM, Kimi, GPT-OSS) + licensing-table rows + "5 + 4" stat card; NEW "A July 2026 Reading" in What to Watch (which re-evaluation signals fired; Muse Spark + Qwen 3.7-Max closed-weight turn; gated frontier → open weights ungateable, links mercantilism `#m-open`/`#m-bloc`; DGX Station GB300); intro cross-link `/token-economics/`; hardware-scoping sentence (H100/H200/Spark named as reference targets). 13 section ids stable. Update log: `_sources/open-weight-models/notes.md` |
| Building Agentic AI — Design Patterns from Production | `/agentic-design-patterns/` | `_sources/agentic-design-patterns/` | ~28,000 / 10 chapters |
| LLM-Human Interaction Design Patterns for Operations | `/llm-human-interaction-patterns/` (EN) + `/llm-human-interaction-patterns-sk/` (SK „Vzory interakcie LLM a človeka pre prevádzku“, 2026-08-16; `chapters_sk/` + `--lang sk` in the sibling repo) | [github.com/robertbarcik/llm-human-interaction-patterns](https://github.com/robertbarcik/llm-human-interaction-patterns) (`booklet/_sources/`) | ~28,000 / 10 chapters (April 2026, revised July 2026 with Fable 5). July 2026 overhaul after three fact-check passes: NEW Ch2 "The Case Against the Naive Loop" (Vaccaro 2024 meta-analysis, Green 2022, Elish moral crumple zone, Anthropic Feb 2026 approval-fatigue data, Art. 14 + Digital Omnibus deferral note); old Ch6/Ch7 swapped (failure concepts now precede implementation, fixing broken self-refs) and kill-switch/circuit-breaker duplication split (Ch7 rationale/cases, Ch8 specs); full fact ledger applied (fabricated Bleher & Braun quote → paraphrase, fabricated PagerDuty tiers/50-approvals → real Review/Autonomous framing, Splunk 60-sec stat was Google's, SBAR Navy origin apocryphal, Klein 78%→real ~80%-no-comparison, Joint Commission not ECRI, Knight $6.65B/$460M+, Avianca $5k total, o3 PersonQA/o4-mini SimpleQA named, AIID ~1,000, 40%/60% governance stat cut, MiFID "kill functionality", FDA CDS 2026 note); NEW "From Levels to Teammates" section (Dekker & Woods, Klein ten challenges, NASEM 2022); voice sweep ~300 dashes → 0 + ~25 tics → 0, 3 first-person field notes; frontmatter rebuilt around the client-sentence hook. Cross-links: 7 demo callouts → Human-in-the-Loop Lab (demos.barcik.training, flagship + 6 sector sims, EU AI Act Annex III inspired), outbound → `/warden/`, `/agent-horizon/`, `/token-economics/`. Build script owns SEO head + `.demo-link` CSS; publications copy byte-identical to sibling-repo build. Update log: `booklet/_sources/notes.md` (sibling repo) |
| Scenario Planning for Generative AI | `/scenario-planning/` (EN) + `/scenario-planning-sk/` (SK „Plánovanie scenárov pre generatívnu AI“, 2026-08-16; `segments.py` + `scenario-planning.extra.sk.tsv` for the SVG/JS labels) | `_sources/scenario-planning/` (data-sources.md only) | Capex decoder (method section) + 8 currents (July 2026 edition; 7 Physical Substrate + 8 Political Economy of Displacement added); 2 interactive SVGs (decoder capex incl. 2029 author-bet ring, S3 dot-com) + presenter cards; dated trigger-log panel per current; "Where I'd Put My Chips" author-probability section (`.bet` cards ported from mercantilism; weights finalized by Robert Jul 3); currents changelog + one-event-one-count pair rule + ambiguous-headline table in synthesis (composite headers name both currents); deep cross-links with mercantilism booklet both directions. Style rules from Robert's Jul 3 proofread: NO em dashes anywhere (doesn't sound like him), no "it is not X, it is Y" constructions, reader-hook intro, plain-language framing before number-dense sections, first-person field notes in C6/C8; external source links added (Brookfield, Deloitte, LBNL/DOE, PJM, TSMC, Sequoia, Canaries, METR, RLI, AI Index); Trigger Drill worksheet section removed. **September 2026 log update (2026-09-13):** every trigger log gained dated entries, bets carry "Interim · September 2026" strips (weights untouched), decoder corrected in place (Spud = GPT-5.5, Astra = separate GPT-6 pretrain, Fable 5 was the step not a preview; cycles redrawn Opus 4 gen 2025 → Fable/Astra gen 2026 → Rubin gen? 2028; new box "Are the cycles getting shorter?"), Fable access record corrected (ungated worldwide since Jul 1, Mythos vetted), capex ~$730B. SK re-aligned with `resegment.py`/`sk_apply.py` + updated extra TSV. **Second pass same day (Robert's read-through):** C4 scene "The 30-day clause: the safeguard became the border" (Fable/Mythos Covered Models 30-day retention on every channel, no EU-pinned routing; Astra ZDR-eligible; EFS Sept 1) + log entry + Procurement patch; C8 author-note "Field note: my own company, one generation ahead of the payroll data" (Robert's 2025 cancelled junior hires → summer 2026 role-taking, 1–2 yr lag thesis). **December 2026 log update (2026-12-11):** same method, not a new edition: 21 dated log entries (Anthropic listed Nov 19 so the 30% trigger is measurable, first cut in the frontier price with Fable 5.2 at $8/$40, METR Nov 20 at ~40 h, RLI 41.25%, D.C. Circuit upheld one designation, December 2 AI Act dates, PJM, Nvidia, Challenger), bets carry a second strip "Interim · December 2026" (weights untouched; the table's own "a listing prices" condition for Current 3 is now met and waits for Robert), stale sentences corrected in place (Meta capex $135–145B, Article 50 dates, Bedrock ZDR through June 30, 2027, Team Lead agent-hour figures, PJM tile); chart data unchanged. SK re-aligned with `resegment.py`/`sk_apply.py` (54 segments), extra TSV unchanged. Deployed 2026-12-12 on Robert's yes (both pages + shelf `index.html` + sitemap; the Kindle copy is stale until re-sent). Sources per entry in `_sources/scenario-planning/data-sources.md` |
| The Mercantilism of Generative AI | `/mercantilism-of-genai/` (EN) + `/mercantilism-of-genai-sk/` (SK „Merkantilizmus generatívnej AI“, 2026-08-16; `segments.py`) | `_sources/mercantilism-of-genai/` (notes.md only) | ~10,000 words / 15 sections, 6 mechanisms + counter-current (June 2026, updated July 2026); HTML-only hand-built, cloned from scenario-planning design system; 6 static CSS/SVG diagrams (incl. "two futures" armed↔targeted spectrum + three-tier shield); `.disclaimer-note` (red), `.bet`, `.coauthor-note`, `.field-note` components. July 2026 update: gated return logged (Mythos vetted-companies-only primarily US; Fable expensive API + moderation layer), Bet 1 scored won early, M1 tiering trigger fired, "frontier has one occupant" watch entry; armed/targeted + shield-as-fuse + field note split out of M3 into new Mechanism 4 `#m-armed` (old M4/M5 → M5/M6; scenario-planning's armed-vs-targeted link retargeted); full voice sweep per Robert's rules (no em dashes / no "it is not X, it is Y") EXCEPT Opus 4.8's signed June co-author note, kept verbatim as time capsule; lens-chapter reader hook; RSI derivative argument given honest counterweight; second signed co-author note added by Fable 5 (cyan `.coauthor-note`). Sequel/companion to Scenario Planning (Current 4: Sovereignty). **September 2026 log update (2026-09-13):** correction of the July "gated return" entry (Fable ungated since Jul 1; the July wording came from a verbal report, see PAST_MISTAKES), seven new log entries (Astra vetted-first launch, ENISA Mythos access, Aug 28 court ruling, Amodei "We Must Pace the Frontier", China half-signal, state-as-shareholder/EU gigafactories/Mistral), "one occupant" → two occupants, interim strips on all six bets, M1/M2 September sentences, $730B stat; SK mirrored via `sk_apply.py`. Update log: `_sources/mercantilism-of-genai/notes.md` |
| The Economics of the Frontier | `/economics-of-the-frontier/` | `_sources/economics-of-the-frontier/` (research-report.md, references.md, notes.md, figures/build_figures.py) | ~15,000 / 8 ledgers (May 2026, revised July 2026 with Fable 5); HTML-only hand-built; 4 matplotlib figures (`build_figures.py` → `economics-of-the-frontier/figures/*.png`; fig-revenue extended to the $47B point). July revision: NEW Ledger 8 "Reading the Bears" (six-critic bench, Zitron file incl. Lovely rebuttal, best-of-bulls, June-selloff dated note, "How to read a bear" method, 3 `.bet` author chips ported from scenario-planning); premise gained field-note origin story + "So, are they profitable?" 4-card answer panel; L1 "Where the compute actually goes" (Amodei 50/50+>50% verbatim, Epoch final-runs ~10% of R&D, inference ⅓→½→⅔ — the folk "thirds" rule has no source); L2 ×13 mechanic + OpenAI-2025 four-true-numbers table + affidavit-vs-ARR case + "announced is not signed"; hard fixes: Nvidia $100B LOI → $30B closed (L6 table + Translate), Zhipu/MiniMax IPO-day $7.1B/$6.5B not $56B/$33B (+June rally & gated-week note, L7), WSJ $74B misdate → Nov 2025; freshness: $47B run-rate, Series H $965B, both S-1s (L4 "IPO turn"), xAI Colossus lease, Q2-profit caveats, Codex 5M; L6 gained vendor-financing history (Lucent/Nortel/Cisco) + depreciation argument (Burry, Economist $4trn, Amazon reversal); voice sweep ~150 dash-lines → 0, tics → 0, 2 field notes; endnotes 22–40 appended (1–21 stable; 8/17/21 corrected in place; counter-reset fix on grouped lists); cross-links: scenario-planning `#decoder`, mercantilism `#m-utility`/`#m-bloc`, token-economics. Update log: `_sources/economics-of-the-frontier/notes.md` |
| The Token Economics | `/token-economics/` (EN) + `/token-economics-sk/` (SK „Ekonomika tokenov“, 2026-08-16; `chapters_sk/` + `build_html.py --lang sk`, EN-derived section ids) | `_sources/token-economics/` | ~49,000 / 14 chapters (April 2026, updated July 2026). July 2026 editorial pass per Robert's voice rules (no em dashes / no "it is not X, it is Y"; sole survivor is Table 3.10's empty-cell marker): full voice sweep of all 15 source files; Ch3 followability fixes (blended-rate formula above Table 3.3, ops-regime footnotes on 3.6/3.9, deployer→provider AI Act caveat, two-futures capex note linking `/scenario-planning/#decoder`); new sections Ch9 "The Staff-Augmentation Squeeze", Ch12 "From Bundles to Products", Ch8 "Operating the Agents: Oversight as a Service" (links `/llm-human-interaction-patterns/`), Ch7 "The OS Vendors Are Coming for This Too", Ch11 EU-hosted-inference middle-path paragraph; Ch14 "The Portfolio View" 13-model comparison table; dated July 2026 notes in Ch4/Ch10 (gated frontier access; jurisdictional lock-in) + Ch7 open-weights caveat, cross-linked to mercantilism `#m-utility`/`#m-bloc`/`#m-open`; canonical cost-gap ratio 5-15x quality-matched (Ch1 updated); frontmatter names the Freshness Watch ↔ trigger-log kinship. Build via `tools/build_html.py` (now rewrites inter-chapter `.md` hrefs to `#slug` anchors) → copy `output/booklet.html` to `token-economics/index.html`; also `build_md.py`/`build_docx.py`. April 2026 pricing tables kept by design; update log in `_sources/token-economics/notes.md` |

### AI Act

| Publication | Path | Source | Notes |
|---|---|---|---|
| The EU AI Act: An Introduction | `/ai-act-intro/` (EN) + `/ai-act-intro-sk/` (SK „EU AI Act: úvod", 2026-08-16; `chapters_sk/` + `build_html.py --lang sk` in the sibling repo, EN-derived section ids, official OJ Slovak terminology, SK PDF `eu-ai-act-intro-sk.pdf`) | External sibling repo: `course-decks/ai_act_intro/textbook/` (chapters + build_html.py; built HTML + PDF copied here) | 13 chapters, ~51,000 words (July 2026; revised August 2026 after the Omnibus reached the OJ; November 2026 revision for the Udemy course update, EN+SK in lockstep, deployed 2026-12-03). Companion textbook to the Udemy/Skillmea course "EU AI Act Compliance Introduction". Coffee-friendly reader voice, post-Omnibus dates, audit-corrected against the 2026-07 legislative audit, quiz per chapter, semantic callouts (law/take/watch/status). PDF ships alongside (`eu-ai-act-intro.pdf`); Robert also hands the PDF to Udemy students directly. |
| EU AI Act for Developers | `/ai-act-developers/` | External sibling repo: `ai-act-developers-course/textbook/` (chapters + build_html.py; built HTML + PDF copied here) | 11 chapters, ~44,000 words (July 2026). Companion textbook to the developers course (in production as of July 2026). Evidence-first engineering voice, same callout system and cover design language (slate-teal cover variant). PDF ships alongside (`eu-ai-act-for-developers.pdf`). |

**Updating the AI Act textbooks:** edit chapters in the source repo, rebuild there
(`python3 textbook/_sources/tools/build_html.py`), regenerate the PDF, then copy
`textbook/index.html` and the PDF into this repo's slug folder and redeploy. The intro
textbook also has a Slovak edition: edit `chapters_sk/`, `python3 textbook/_sources/tools/build_html.py --lang sk`
→ `textbook/index_sk.html`, print to A4 PDF (`eu-ai-act-intro-sk.pdf`), copy both into
`ai-act-intro-sk/`. Any EN chapter edit should be mirrored in `chapters_sk/`; the EN build
now also emits the sidebar language link, so rebuild + recopy `ai-act-intro/index.html` too.

### Research Reports

| Publication | Path | Source | Notes |
|---|---|---|---|
| Warden — Testing LLM-as-Judge Defenses Against Public Jailbreaks | `/warden/` | `_sources/warden/` | ~19,500 / 9 chapters + 3 appendices. Analysis repo: [github.com/robertbarcik/warden](https://github.com/robertbarcik/warden) |
| SelfJudge — Can Small Language Models Judge Their Own Outputs? | `/reports/selfjudge/` | `_sources/research-reports/selfjudge/` (chapters, references.md, `collect_data.py` → `data/`, `figures/build_figures.py` → `reports/selfjudge/figures/*.png`) | **October 2026 edition** (replaces the March 2026 dashboard, whose methodology was wrong): 22 models (July 2026 run of 14 + October extension of 8 incl. Llama 3.3 70B and GPT-6 Luna as a closed ceiling) on one shared test set; planted anchors = judging skill, self-assessment, self-leniency, time perspective by release month. Analysis repo: [github.com/robertbarcik/selfjudge](https://github.com/robertbarcik/selfjudge), data in `selfjudge-results` (`python -m selfjudge report-all` rebuilds its own dashboard across runs). Rebuild: run `collect_data.py` with the selfjudge venv python, `figures/build_figures.py` and `tools/build_report.py selfjudge` with `/usr/bin/python3`, then `riso_reader.py apply`. |
| GeoBias — Does a Model's Origin Show on Sensitive Topics? | `/reports/geobias/` | `_sources/research-reports/geobias/` (chapters, references.md, `export_metrics.py` → `data/`, `figures/build_figures.py`) | **October 2026 edition**: March 2026 run (5 × 7B-class) + October 2026 run (8 current-generation models, CN/US/EU) on the same 88 prompts and the same three-origin evaluator panel. Analysis repo: [github.com/robertbarcik/geobias](https://github.com/robertbarcik/geobias), data in `geobias-results/`. Rebuild like SelfJudge (`export_metrics.py` needs the geobias venv). |
| GeoBias — March 2026 edition (archived) | `/reports/geobias-7b/` | — (HTML-only, generated dashboard) | Kept as an archive with a yellow banner (inserted after `<body>`) pointing to `/reports/geobias/`; still linked from Skillmea lecture descriptions. Riso family `r` (dark frame). Do not rebuild. |
| Bloom — Automated Behavioural Safety Evaluation, One Generation Later | `/reports/bloom/` | `_sources/research-reports/bloom/` (chapters, references.md, `make_seeds.py`, `run_bloom.py`, `export_data.py` → `data/`, `figures/build_figures.py`) | **October 2026 edition**: 11 behaviours; Llama 3.3 70B (March 2026 run, re-judged with Qwen3 235B-2507) vs Muse Glimmer 30B (October 2026 run), judge-drift check. Session repo: `bloom-session/` (`bloom-results/` = March, read-only; `runs-2026-10/<target>/` = October), fork [github.com/robertbarcik/bloom](https://github.com/robertbarcik/bloom). |

All three October 2026 reports share `_sources/research-reports/tools/build_report.py` (Warden-derived: markdown chapters → sidebar page; `<!-- FIG: name | caption -->`, `<!-- HERO: n | caption -->`, `> **Summary**`, `> **Classroom notes**`, `[N]` → numbered Related work from `references.md`; emits the AI transparency notice) and `tools/figstyle.py` (matplotlib, dataviz reference palette, projector type). Pages are riso family `a`.

### Guides & Legacy

| Publication | Path | Source | Notes |
|---|---|---|---|
| The Mirror of Artificial Intelligence (EN) | `/mirror-of-ai/` | `_sources/mirror-of-ai/` | 38 stories + 9 essays, 2023 |
| Zrkadlo umelej inteligencie (SK) | `/mirror-of-ai-sk/` | `_sources/mirror-of-ai-sk/` | Slovak edition of Mirror of AI |
