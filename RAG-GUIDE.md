# RAG Project Guide

A distilled, retroactive guide for starting **any** RAG project. It answers, at each fork,
*what applies, when, and under what conditions* — not every technique exists in every project.

## How to use this guide

- **Organized by project phase (maturity), not by technique catalog.** Read top-to-bottom for a
  new project; jump to a phase when you're there.
- **Every phase follows the same shape:** *Technologies* (what & why) · *Patterns & practices*
  (with failure modes where they bite) · *Decision points* (where the path forks).
- **Decision points** carry up to three fields, and only where they earn it:
  - *Maturity* — when in the project's life this earns its place.
  - *Applicability condition* — **static** filter, known up front: what must be true of your
    corpus / queries / requirements for this to make sense at all. This prunes whole branches.
  - *Trigger signal* — **dynamic** symptom, observed at runtime, that says *now it's time*.
  Unconditional practices carry no schema — there the question is *how*, not *if*. Don't force
  the template.
- **Validated knowledge is the core; theory enters only as a decision a future project would face.**
  What was built and measured carries its numbers. A technique that was only studied enters as a
  decision point with its condition and signal, marked *(not exercised here)*, so a reader knows
  which claims were tested and which were reasoned. It converges; it is not a technique catalog — a
  read idea that changes no decision stays out.

---

## Phase 0 — Frame the problem before writing code

Answer three questions first. They are the applicability conditions you'll reference at every
downstream fork, so write them down.

1. **Corpus** — size, stability, structure. *Bounded and stable* → in-context (CAG) is viable.
   *Large, growing, or needing per-query subset selection* → retrieval (RAG).
2. **Queries** — lookup vs. synthesis vs. multi-hop; single-shot vs. conversational.
3. **Traceability** — does every answer need a verifiable source? If yes, this shapes your
   **output contract from day one** (Phase 2). Retrofitting source-tracking after the fact is
   expensive.

> *Example (ECSS normative corpus):* large, hierarchical, cross-referenced, with mandatory
> clause-level traceability → a retrieval project, not CAG. But it can still be **bootstrapped**
> with CAG over a bounded slice (Phase 3).

---

## Phase 1 — Service skeleton & foundations

### Technologies

- **Web framework — FastAPI (ASGI/async).** LLM calls are long (2–30 s) and I/O-bound. An async
  framework serves many concurrent calls per worker while each awaits the model; a
  sync/threaded framework blocks one worker per in-flight call and exhausts its pool under load.
- **Config — Pydantic `BaseSettings`.** Loads environment variables *and* type-validates them at
  startup.
- **Dependencies — a lockfile-based manager** (e.g. `uv`). Reproducible installs.

### Patterns & practices

- **Layered separation.** Transport (`routers`) / business logic (`services`) / data contracts
  (`schemas`) / reference data (`context`). **Thin routers**: receive, delegate, return — no
  prompt building, no SDK calls. Logic lives in services.
- **Isolate the provider behind a single frontier function (a "seam").** Even before you build a
  full provider abstraction, funneling every SDK call through one function keeps business logic
  provider-agnostic and gives the eventual abstraction a clean insertion point. Don't scatter
  `client.create(...)` across the codebase. *(The seam is the insertion point for the
  multi-provider abstraction in Phase 4 — you fill its body, you don't move it.)*
- **Async correctness — a failure mode, not a preference.** Wrapping a *blocking* SDK call in
  `async def` does **not** make it non-blocking; it freezes the event loop for the entire call
  and forfeits the only reason you chose an async framework. Use the SDK's **native async
  client** (`AsyncAnthropic`, `AsyncOpenAI`, …), or offload to a thread (`asyncio.to_thread`)
  when no async client exists. With an aggregation library (Phase 4), this goes further than
  loop-blocking: the **sync and async code paths can carry different fallback logic** (verified
  in LiteLLM's Router source — `router.acompletion()` and `router.completion()` do not behave
  identically). Async isn't only about concurrency there; the sync path is a different code path.
  *(Tutorial/course snippets frequently get this wrong — they call a sync client, or iterate a
  sync stream, inside `async def`. Don't copy them.)*
- **Fail-fast config.** Required secrets have **no default** → the app refuses to start if they're
  missing, instead of surfacing the failure on a user's first request. Keep secrets out of code:
  `.env` (git-ignored), with `.env.example` documenting the required keys. *(Contrast with
  optional/degradable dependencies — Phase 4: not everything should fail-fast.)*

### Decision points

- **Provider / model choice** — deferred cheaply behind the seam. When you do pick:
  - *Practice:* **verify model currency at decision time.** Model lineups and the "cheapest
    current tier" move fast; the obvious default from any written material may already be legacy.
    Confirm the model ID, price, and status before wiring it.
  - *Re-check currency at every phase change — the model is a first-order lever.* Measured: swapping
    a small model for its next-generation successor (same tier) moved conditional citation recall
    0.72 → 0.91, cut cost per answer ~5× and took invalid structured outputs from ~10% to 0 — more
    than any technique of the same session. Before engineering around a model's limitation (parser
    tolerance, retries), check whether a newer model removes it, and measure the swap with the same
    harness and preregistered rule as any other change (Phase 3.5, *Measuring generation*).
  - *Read the capability table, not the model name.* The abstraction layer may route the same request
    differently per model (native constrained decoding vs. emulation through a forced tool) — that
    route, not your code, decides structured-output reliability. Pricing can jump above a prompt-size
    threshold (Phase 4, *Input-token budget*). Reasoning models spend part of the output-token budget
    thinking: a 2,000-token cap truncated answers that needed ~3,500.

---

## Phase 2 — Output contract first

Define the **response schema before building retrieval**. Lock what an answer looks like — its
fields, and above all how it carries its sources.

> **Governing principle for a traceability system — the citable/context frontier.** Everything that
> reaches the model splits into two epistemic classes: **material the answer is grounded in and may
> cite** (the corpus — authority), and **everything else around the question** (history, user
> attachments, profile knobs, distilled "facts" — context *about* the question, never citable as
> source). A parallel frontier separates **generating** an answer from **verifying** it. These two
> frontiers are the same rule seen twice, and they generate a recurring design test: *almost
> anything the generic playbook solves by letting the LLM infer, adapt, remember, summarize, or
> self-validate, a traceability system must instead solve with an **explicit parameter**, a
> **deterministic invariant**, or a **separation of responsibilities**.* The reason is singular: the
> product cannot let the LLM introduce **unverified text that affects fidelity**. Downstream nodes
> that look unrelated — "history is a cache gate not a slot," "summary is contraindicated," "a knob,
> not extraction," "tier adapts output not citations," "emitting ≠ verifying," and the indexing-phase
> trio "the embed-text is not the cite-text," "the internal index key is not the citation coordinate,"
> "no chunk mixes authority grades" — are all instances of this one frontier. When a new feature blurs
> it (letting generated/echoed/summarized text sit where cited material sits), that blur *is* the bug,
> however well-formatted the output.
>
> **Refinement — citable material has two authority grades, not one.** "Cite verbatim, never
> paraphrase" is too strong as a blanket rule; the grade of the *source* decides both whether the
> citation is **identity** or **provenance**, and how much literal fidelity the source demands.
> **Normative** material (a requirement in a standard): the citation *is* the substance's identity;
> transcribe literally (paraphrasing a norm alters it); it can be the whole answer. **Informative**
> material (a recommendation in a handbook): the citation is the *provenance* of guidance; synthesis
> is allowed (a summarized recommendation is still the recommendation); **it too can be the whole
> answer** — an informative source is autonomous, not always subordinate to a norm. Two consequences
> that are easy to get wrong: (1) synthesis relaxes the fidelity of the *content*, **never of the
> coordinate** — a summarized recommendation needs its "source §Y" as exact as a transcribed
> requirement needs its clause ID, because it sustains an answer on its own; (2) the authority grade
> is a property of the **section**, not the document — an *informative* annex can sit inside a
> normative standard, and a *normative* annex inside a handbook, so resolve grade per section, and
> trust what the document **declares** about a section over what you **infer** from its type.
> Corollary for the refusal contract: **out-of-material becomes conjunctive** — "not covered"
> requires the absence of *both* a requirement and a recommendation, since an informative-only answer
> is valid, not out of scope.

### Patterns & practices

- **If traceability is required (Phase 0), put a citations structure in the schema from v0** —
  even when there's nothing yet to verify against. Every later component (retrieval, generation)
  then targets a fixed output shape; retrofitting a source-tracking contract after those exist is
  costly.
- **Grounding instruction in the system prompt.** Answer *only* from the provided material; if the
  answer isn't there, say so explicitly — do not fabricate. Cheap to add, and in practice it
  behaves correctly from the first plainly-stated version.
- **Citation anchors: prefer stable structural identifiers over layout-derived coordinates.** A
  clause/section ID is semantic and edition-independent; a page number is a render artifact (e.g.
  DOCX has no intrinsic pages — pagination is computed at layout time, so "page" may simply not
  exist in your source). If your source format doesn't carry the coordinate your contract
  promises, treat that as a signal the coordinate is the *wrong anchor*, not that you must
  reconstruct it. Make positional coordinates **optional**; make structural ones the backbone.
  *(For a normative corpus, "ECSS-E-ST-40C §5.2.4.8" is more verifiable to a reviewer than any
  page number.)*
  - *Resolve the anchor from the source's canonical representation, don't recompute it.* The
    structural coordinate may not live in the extractable text at all: in DOCX, section numbering is
    **auto-generated by Word from `numbering.xml`** (`w:numPr`/`ilvl`), so copying a heading yields
    `"In case 1:"` without its `8.6.2` — the number exists only when the list is rendered. A parser
    that **counts** headings to reconstruct the number (its only option without resolving the list)
    desynchronizes and **fabricates identity** — and that failure is mostly *silent*: a counter that
    emits a plausible-but-wrong `E.3.1` where the document shows `E.2.1` trips no invariant. Resolve
    the number from the source's own numbering definition instead; it yields the coordinate the
    reader sees when they open the file — **faithful by construction, verifiable against the render**.
    The general node: *derive citable identity from the source's canonical representation, not from a
    computation of your own that you can't check against it.* And the discipline that makes it safe:
    **any ambiguous path returns "no number," never a guessed one — not-numbered beats mis-numbered**,
    the same rule as declining to invent a page number or a UID that isn't there. (Hierarchy level
    likewise comes from the resolved number, not the paragraph *style* — the style only says "this is
    a heading.")
- **Emitting citations ≠ verifying them.** *Emitting* = transporting the coordinates of the
  material you fed the model (a v0 schema concern). *Verifying* = proving the answer actually used
  what it cites and didn't hallucinate a reference (a later generation-quality concern). The
  schema field's mere presence does not mean verification is done — mark this explicitly so a
  later phase doesn't assume it's solved. *Once retrieval is wired, verification splits into three
  levels* — membership, literalness, support — the first two and part of the third (misattribution,
  modal edits) are deterministic (Phase 3.5, *Wiring retrieval into generation*).

### Decision points

- **Citation granularity** — document / section / clause / page.
  - *Applicability condition:* driven by what your corpus structure **and source format** actually
    support, and by how precise a citation your users need to verify a claim. Don't promise a
    granularity your data can't back.
  - *Page, exercised as display-only metadata:* when the source format has no pages (Word) but an
    official PDF exists, a clause's page can be **verified**, not estimated: it is the single page,
    after the table of contents, where the clause heading (number + title) appears. Show it only then.
    A blind sample read on the page images: titled clauses 30/30 correct. Untitled requirements were
    10/10 wrong: a repeated-header filter dropped their numbered lines, so the only match left was a
    row of an annex table. A text check ("the number is on that page") would have passed all 10;
    looking at the crop caught it. Coverage with headings: 26,150 of 28,666 citable clauses.
  - *Link to the issuer's page for the cited revision, not to the file:* it is stable, shows the
    licence terms, and keeps working when the issuer replaces the file. Add it after verification,
    outside the prompt and the output schema, so the accepted evaluation and stored answers stay
    valid.

- **Structured output — force the model to return a typed shape, or accept free text?**
  *(implemented — the LLM as a typed function, not a text box)*
  - *Maturity:* the **shape** (a Pydantic/JSON-Schema model) belongs in v0 alongside the citation
    structure; **enforcing** it on the model is due when anything downstream parses **or verifies**
    the output — in a traceability system, verification is that consumer.
  - *Applicability condition:* the product consumes the output as data, **or** you find yourself
    writing detectors over the model's prose (sentence segmentation to find unsourced claims, a regex
    for citation markers, prefix matching to classify refusals). Each detector is a heuristic over free
    text; a schema turns it into a validated field. Measured: three prose heuristics retired at once,
    and "sentence without a source" went from a measured 21% to impossible by schema (`refs` required
    per statement). *Precondition:* the response is not streamed (Phase 4, streaming).
  - *Shape that worked for a citing RAG:* sections → statements `{text, refs[], quote?}`, a
    `not_found[]` list, a declared `status`. **The model declares; the code validates and composes.**
    The served status is normalized by deterministic rules (a declared refusal carrying sourced
    statements is served as `partial` — measured "refusals that cite" 4/42 → 0); markers and
    product-voice sentences are composed in code; the stored history is the composition without
    markers. Anything decidable in code is not asked of the model.
  - *Mechanism — the route matters more than the API:* native structured output (constrained
    decoding) vs. emulation through a forced tool. Same schema, measured: ~10% invalid outputs on the
    forced-tool route (one query failing twice in a row), 0 on the native one. Which route you get may
    be decided by the abstraction library's per-model capability table (Phase 4). Ship the schema
    **fully expanded** (no `$ref`): one library emitted an unresolvable `$ref` on the tool route and
    the model improvised keys (26 invalid in the first real pass — a trivial probe hadn't shown it).
    Keep constraints the providers don't share (e.g. minimum items) as validators on the parsed
    object. Retry once on an invalid schema; a second failure is a typed 502; a truncated JSON is a
    typed truncation error, never retried blindly. If you stack a validation library on top of an
    aggregation Router, beware two retry layers.
  - *Cost:* on the same model, output tokens ×2.5 and latency ×1.8 vs. prose (JSON overhead). Paid
    knowingly.
  - *Structural caveat — form is not truth:* a schema guarantees shape, not correctness — a ref can
    point at the wrong source and a quote can be edited. Structured output cleans up *emission*;
    verification stays a separate layer (Phase 3.5, *Citation validation*).

---

## Phase 2.5 — Turn the raw corpus into a citable artifact (the data layer)

The least "RAG-like" phase and the most under-taught: acquiring, parsing, and validating the corpus
**before** any vectorization. It is intrinsically ad-hoc (every corpus is different, which is why
courses skim it), but for a traceability system it is where the citation contract is either earned or
silently broken. Applicability: any project whose answers are grounded in a fixed corpus; the heavier
the fidelity requirement, the more this phase earns.

> **The governing failure mode of this whole phase: correctness degraded in silence.** A clean,
> homogeneous, public corpus suffers the classic data failures (silent version mixing, rotten
> sources, invisible gaps) *as much as* a messy one — and **more dangerously**, because the absence of
> visible dirt removes the suspicion that would trigger a look. Nearly every node below is one
> instance of this.

### The root node — absence is not observable from what's present

*Counting what you have never tells you what's missing.* A verifier globbing `*.docx` sees 14 files
and reports OK — without mentioning the 12 `.doc` it never looked at. A reference graph built over 14
documents doesn't notice 12 are absent. Tables dropped by the parser leave no trace they existed.

*The general node (agnostic):* **a system that only inspects what it holds cannot know its own
absences.** Detecting what's missing requires an **external declaration of what should be there** —
iterate the *manifest of the declared*, not the *directory of the present*. Silent absences are the
dominant failure mode of data pipelines, and they are invisible-by-construction to any check that
doesn't reconcile against a declared list. Everything else in this phase is this node applied to a
different stage.

*The same node one level down — absence inside a document that is present.* A document manifest
reconciles **documents**; it is blind to content lost **inside** a document that parsed "fine". At
scale (171 DOCX), every inline object fell through a text extractor that only read plain runs:
1,467 native equations, 2,575 embedded OLE objects, 2,827 images, 2,472 text boxes, **all dropped,
none counted**. Paragraph-level coverage counted those paragraphs as "extracted". Two instruments close
it, and you need both:
  - **Object-level accounting.** Every source object lands in exactly one bucket: `kept`, `dropped`
    with a named reason, or `unclassified`. The target is `unclassified = 0`. This is the manifest idea
    applied to objects.
  - **An independent second rendering as the oracle.** Where the publisher ships the same text twice
    (here, a PDF for all 202 documents), compare the citable text against it with word shingles in
    both directions, after normalization. It found 130k words of gaps in 3.1M (4.2%), and **65% of
    them were explained by no object anyone was counting** (numeric tables, bibliographies,
    reordered cells). The accounting finds what you thought to count; the oracle finds the rest.
    Calibrate its thresholds on a handful of known-good documents **before** running it on the
    population.

  *The consequence that makes this a root node:* the accepted end-to-end evaluation (recall 0.87)
  passed while a live document served 180 equations as nothing, because no golden query depended on an
  equation. **A quality gate only protects what it measures; coverage of the source is a separate
  measurement, not a consequence of answer quality.** *It applies to the coverage gate too:* a floor
  on aggregate coverage (≥ 80 % of the PDF in the chunks) passed a derating standard at 88 %, while
  its 11 derating tables are images with no value in the text. The loss concentrates where engineers
  ask. *And a verified quote proves literalness against your own text, not against the source:* a
  parser that ignored Word's non-breaking hyphen (10,970 occurrences in 160 of 171 documents) turned
  "-60 °C" into "60 °C" and "Table 6-1" into "Table 61", and the citation still came out `verified`.
  Census inline **element types**, not only objects. *Census the whole population before you fix the
  parser's design.* The parser was designed on 26 of 202 documents. A zero-cost diagnostic pass over
  all 202 (no embedding) is what showed which of its decisions were sample-shaped.

### Patterns & practices

- **Verify the artifact, not the process that claims to have produced it.** The meta-node of the
  data layer, in five guises: don't trust a server's `Content-Type` → check the file's **magic
  bytes** (a 200 can be an HTML login page); don't trust a converter's **exit 0** → check the output
  file exists and is valid (LibreOffice returns 0 producing nothing — `soffice.com` vs `soffice.exe`
  on Windows); don't trust a **counter** → resolve against the source's own numbering (Phase 2); don't
  trust *"the two implementations agree"* → check against an **external truth** (render, human ground
  truth). *When you delegate to a process whose success report you don't control — a server, an
  external tool, another implementation, an LLM — verify the produced artifact against an independent
  truth, not the return code or the self-report.* This is the node "form is not truth" generalized to
  the whole pipeline.
  - *Corollary — no LLM in ingestion (for a traceability corpus).* An LLM flattening the source into
    structured clauses would transcribe normative text — and can silently change "shall"→"should",
    hallucinate a clause, or "fix" a significant typo, with **no way to detect when it did** (the
    output is plausible). It moves fabrication to the **foundation** (the corpus, not one answer),
    where it is permanent and undetectable. The rule that places the LLM correctly: *it may touch what
    is verified afterward (generation with a citation auditable against the corpus) or what is not a
    source of truth (offline diagnostics a human reviews) — it may not **be** the process that creates
    the source of truth.* Ingestion creates the source of truth → deterministic territory.

- **Revision marks are content, not formatting — decide each one, don't inherit the library's
  default.** Excluding deleted runs (`w:delText`) is the obvious part. Two less obvious leaks were
  measured:
  - **Moved text (`w:moveFrom`)** was served at its origin *and* its destination. In a CORE standard
    that duplicated the "Expected output" of 21 requirements.
  - **Editorial strikethrough** is not tracked deletion. In an adoption notice the struck text *is*
    the content, because it states what is removed from the adopted standard. Dropping it loses that,
    and keeping it plain presents deleted text as current.

  The honest representation is an explicit marker (`[deleted: …]`): the words stay, and the reader
  and the model see their status. *General node:* when the source encodes meaning in formatting, the
  extractor must turn that meaning into text or into a marker. Neither silent outcome, dropping it or
  flattening it, is correct.

- **Inline objects: transcribe what is structured, mark what is not, never drop silently.** Native
  equations are XML: converting them to LaTeX is cheap and checkable (12 sampled against the PDF; the
  one divergence was the *source*, not the converter). Binary equation objects and figures can't become
  citable text. They get a marker in the chunk (`[Figure: <caption> (<id>)]`), and the asset is
  stored with its clause and caption, so the citation knows what the clause contains and a UI can show
  it later. *Rejected:* describing figures with a vision model, because it is cost without verbatim,
  citable text (*not exercised here*).

- **Coverage is reconciliation against a declared manifest — two artifacts with opposite life
  cycles.** Keep the **declarative manifest** (what *should* be in the corpus: canonical document
  identity *with revision*, tier, type, default authority, `corpus_version` — hand-editable,
  committed, the versioned source of identity) separate from the **generated processing report**
  (what *resulted*: coverage by relevance, identity coverage, table counts by mechanism, graph state
  — regenerated each run, "do-not-edit" header, committed for its **trajectory**, à la lockfile:
  a coverage drop visible in `git log`). Mixing them yields the file nobody knows whether to edit or
  regenerate. The manifest is what turns "count the files" into "reconcile against the declared," and
  it's what lets a missing document be classified **by relevance** — a missing CORE is a failure, a
  permanently-PDF-only ADJACENT is a warning. *(Related: don't declare as a failure what has no
  actionable fix — an alarm that can't be silenced trains everyone to ignore it, and the ones that
  matter with it.)*

- **A version identifier names what it actually distinguishes.** `corpus_version` derived as
  `{date}.{digest over sorted doc-ids}` detects changes in the **declared set** (adding/revising a
  document) but **not** in content (if the publisher reissues under the same ID, it can't tell).
  Naming it "version of the declared set," not "version of the corpus," is the honesty that stops you
  from trusting it beyond what it measures — the "constants without false authority" rule applied to
  an identifier. Any derived artifact (parsed JSON, embeddings, stored answers) should be tie-able to
  the `corpus_version` it was built from.
  - *Corollary — a human label is not an invalidation key; fingerprint the real inputs.* Because
    `corpus_version` names the declared *set*, it does not move when the *processing* changes under a
    fixed set: three later parser changes altered the output while `corpus_version` stayed
    `{same}`, and derived chunks from before and after carried the same label while being different.
    The label is for humans (citation, manifest); **staleness detection is a separate mechanism** — a
    **content fingerprint** stored on each derived artifact, a digest over *what the stage actually
    consumed* (for chunks: the processed content; for embeddings: the embed-texts **plus model and
    params**, since the same text under another model is another vector). A derived artifact is stale
    ⇔ the fingerprint of its current input ≠ the one it recorded. **The fingerprint chains**: each
    stage digests its own input, and since one stage's input is the previous stage's output, a change
    anywhere upstream propagates as a changed input downstream — no manual "bump the version" (that is
    *true by discipline*, the thing this replaces with *true by construction*). And the check is
    honest about ignorance: a three-state `is_stale()` returns **`None`** when it can't know (no
    artifact, or no fingerprint recorded) — a "don't know" must not disguise itself as "it's fine."

- **Immutable-source / derived-staging directory split.** `raw/` (exactly what the server gave,
  immutable, one writer) → `parse_ready/` (a single homogeneous input dir for the parser — native
  `.docx` copied in, legacy `.doc` converted in) → `processed/` (parser output). The parser reads
  **one** directory, never `raw/`. This closes filename-collision and original-vs-derived mixups **by
  construction** (a glob can't confuse them if they live in different dirs), and makes `parse_ready/`
  and `processed/` derivable-and-disposable (rebuild from `raw/`; don't commit).

- **Table extraction routes by type; the test of "flatten-able" is the failure of the flattening,
  not a judgment of the shape.** A merged cell can encode three different things (column-spanning
  header, row-grouping, parent-child nesting); a mechanism that treats them as one will get one right.
  Don't *judge* whether a table is linearizable — **attempt to unfold it and see if a consistent grid
  results**; if resolving the merges leaves ragged rows, there's no faithful linear order → mark it
  **not-extractable** and give the coordinate. That produces a **third result, neither citation nor
  refusal**: "clause X defines this via a structure not reproduced here; see the document" — honest by
  construction (it exists + exact coordinate + not transcribed), where a faithful-looking flattening
  would lie about what the structure says. *(And "discard noise" must name its unit — a junk column
  inside a useful table doesn't make the table junk; drop the column, keep the table.)*

- **Construction-time guarantee over runbook check.** Prefer a structure where the bad case can't
  exist to an invariant someone must remember to check. A label heading modeled as **not-a-Section**
  (so "sections" means "citable clauses," no filter to remember downstream); a table with **no
  identifier of its own** (impossible to cite as if it were a clause); a generated report that
  **overwrites itself** on regeneration (editing it isn't "discouraged," it's undone); verification
  by **conservation** — but conserved *against the source*, not against your own output: a sum of
  tables-per-mechanism checked against the parser's own table list can never fail (it was shipped
  that way and was green for sessions); it only rules out silent discard when the total comes from the
  raw document (its non-nested `w:tbl`), which the parser cannot shape.
  *A precondition someone will skip isn't a precondition, it's a bug with good manners* — enforce it,
  don't document it. *(All-or-nothing belongs here too: a derived artifact consumed as complete is
  replaced only if every declared item produced output — 25 of 26 isn't "almost right," it's a
  smaller corpus occupying a complete one's slot, a silent failure the log dresses up.)*
  - *Corollary — one accessor, or "iterate the declared" (the root node) re-decays into N directory
    scans.* The root node holds by construction only if every consumer reads the declared set through
    **one accessor**; left to each module it re-grows as separate `glob(processed/*.json)` calls with
    divergent ad-hoc exclusion lists — observed as six modules drifting apart, one crashing on a
    derived artifact it mistook for a source document and a coverage report reading **107%**. That one
    accessor also owns **canonical order**: a fingerprint over a *set* must digest it sorted (as
    `corpus_version` already does), or a semantically-null reorder of the hand-edited manifest changes
    the digest and forces a needless re-embed — make order the accessor's property and every downstream
    fingerprint inherits it, instead of each digest site having to remember to sort (one didn't, and
    passed only because the manifest's declaration order *happened* to match sorted). And "sorted" is
    not yet enough: the accessor sorts by *key*, so a digest that sorts by filename (`{key}.json`) is a
    *different* canonicalization, and the two diverge exactly when one key is a prefix of another —
    inert until a corpus has that shape, then a content-neutral addition moves the fingerprint. The
    invariant is *one ordering function* used at the accessor and every digest site, not merely "both
    sorted." The single scan
    that stays legitimate is the **inverse** question — "what is present that the manifest does *not*
    declare?" — which cannot come from the manifest; give it one central registry of derived artifacts,
    never the per-module blacklists that were the bug.

- **A latent defect masked by an accidental precondition activates when the precondition changes.**
  Numbering errors in handbook sections were harmless *only because* another decision (citations hang
  off requirements; handbooks have none) kept them from surfacing — they activate the day chunking
  uses the section as the unit (to reach the handbooks at all), and then contaminate everything built
  on top, retroactively. So repair the latent defect **before** the precondition flips, even while
  it's inert. *(Smaller instance: a `rename`→`replace` bug that slept because the code only ever wrote
  to absent destinations, woken by a re-download feature. When you add a capability that exercises a
  previously-dead path, suspect the APIs whose correctness relied on that path staying dead.)*

### Validating a data-derived extractor — measure before you build on it

- **Precision and recall are not equally grave; the domain sets the weight.** For a reference
  extractor feeding a graph/metadata layer: a false positive is noise a later stage can catch (don't
  assume a reranker will — Phase 3.5 measured one that couldn't separate hard negatives); a false
  negative is *a connection the system doesn't know exists*. In a traceability system the **omission
  (recall) is the expensive failure**, so recall governs the decision to build on the extractor at
  all — a graph over 48%-recall references is debt shaped like a feature. Measure it; don't assume it.

- **Ground truth must be more reliable than what it measures — not its peer.** *"Two implementations
  agree" is not correctness* — they can agree **in the error** if they share hypotheses (a parser and
  a numbering resolver both saying `E.1.1`; an extractor and an LLM both missing the same reference
  because both skim tables). The dangerous false positive is not the disagreement (noisy,
  investigated) but the **agreement-in-error** (silent, filed as success). So: an LLM may **assist**
  ground-truth labeling (propose, the human verifies) but may not **be** the ground truth. And for
  recall specifically, "review the disagreements" **inherits the combined recall of both fallibles**
  and is blind to the case where both miss — the human must be able to **add** what no machine
  proposed, not just filter candidates. *(Corollary: a measurement instrument is software and can
  carry the bug — validate it against external truth before believing its aggregate, and suspect the
  instrument first when the result is large and uniform.)*

### Decision points

- **PDF-only sources: text-layer extraction vs OCR.** *(exercised: 31 of 202 documents had no Word
  source)* Measure before choosing: of 9,123 pages, **2** lacked a text layer, and every document
  carried numbered clause titles in it. OCR would have bought nothing but cost and error. The working
  design is a **second adapter into the same parsed representation**, so chunking, verification and
  the graph never learn the format. Structure comes from the PDF outline when it is numbered, and from
  numbered titles with a larger font when it isn't. Tables become text blocks with their fidelity
  marked, with no cell reconstruction. Result: 96–100% shingle coverage, and 0 of 10 sampled clauses
  with a wrong boundary. *Signal OCR is needed:* a material fraction of pages with no text layer, or a
  text layer whose word order is scrambled. One handbook had the second problem in places, and lost
  33 clause headings to it.

- **Freeze vs. live corpus code.** Freezing the ingestion pipeline is legitimate as a **deferral with
  an exit condition** ("frozen until the project reaches the data-handling phase"), not a permanent
  state. When the condition is met, unfreeze deliberately and update every doc that asserted the
  freeze — a freeze without a written exit condition becomes cargo-culted "don't touch."

- **Graph vs. chunk-metadata for cross-references.** *(resolved here: no graph store)* Don't reach for
  graph infrastructure because references *exist* — reach for it because the product needs to
  *reason over* references (multi-hop paths, centrality), not merely *follow* them. *Applicability:*
  decide only once chunking and extractor validation exist — deciding earlier pre-empts the fork.
  *Signal it's the wrong tool:* the graph object is built but production only ever consumes the flat
  adjacency.
  - *Resolved: no graph object on the request path.* With every measured answer path one hop long
    (40 of 40 annotated paths), what production needs is **edge detection at query time over the
    injected text** plus lookups, feeding one accumulator (Phase 3.5, *Reference graph*). A graph
    object (`nx.DiGraph`) stays an offline analysis tool; a graph database would be pure overhead.
    What chunk time must provide is a **ref-ready chunk**: its own unit id and structural position,
    agnostic to how retrieval consumes them.
  - *Third fork the original framing missed:* "graph, metadata, or **bake cross-reference awareness
    into the embedding**" (Contextual-Retrieval-style: the embed-text names what it references).
    *(not exercised here)* It doesn't let you walk references, but dissolves part of the need.

---

## Phase 2.7 — From citable artifact to retrieval index (chunking & embedding)

The data pipeline's continuation of Phase 2.5: the parsed, citable artifact becomes the vector index
retrieval will query (parse → **chunk → embed** → index). It shares the data layer's governing
failure mode (correctness degraded in silence) with a sharper twist proven here: **content can be
complete and still wrong** — the parts all present, the *relation between them* lost. Placed next to
the data layer because it is that pipeline's continuation and inherits its method; in *time* you
bootstrap the answer loop with CAG (Phase 3) over a bounded slice first and build this full index
only when the slice stops being enough.

### Patterns & practices

- **Dispatch chunking by content anchor, not by document type.** The anchor (an atomic unit like a
  requirement vs. a prose section) is **mixed within one document** — a normative standard holds both
  requirements and section prose; some documents hold only sections. Run each chunker over every
  document and let it emit its own anchor; routing by document *type* drops whatever anchor that type
  "isn't." Authority travels with the **content** (an atomic unit inside an informative annex is
  informative), never deduced from the document type.
- **The chunk carries embed-text and cite-text as separate fields** *(instance of the Phase-2
  frontier)*. `embed_text` = a static contextual header + the verbatim source (enriched so it's
  retrievable in isolation); `cite_text` = the verbatim source **only**, clean. If citation extraction
  ever reads `embed_text`, the synthetic header gets "cited" — the blur *is* the bug.
- **The contextual header is static and deterministic — not LLM-generated.** Built from parent
  fields you already hold. It wins on cost *and* on **reproducibility** (same input → same embed-text →
  same vector), which an LLM contextualizer forfeits by injecting non-determinism into the index.
  Identifiers (clause/standard IDs, version) stay **out of the vector** (embeddings are blind to them)
  and live in filterable metadata.
- **Don't flatten structure at chunk time either.** The parser preserved nesting/indentation because
  a flattened hierarchical list *asserts something different* (six sibling states vs. two with
  sub-states); the chunker must not re-flatten it when composing `embed_text`/`cite_text`. Fixing
  faithfulness upstream and re-breaking it here is the same defect, one layer down.
- **A qualifier bound to a unit travels with that unit, not as a sibling.** A paragraph that qualifies
  an atomic unit (its aim, its expected output) belongs *in that unit's chunk*, under its coordinate —
  treated as free-standing section prose it decouples from what it qualifies and fuses with its
  neighbours. (The binding is a structural association the parser owns; that it's citable is a
  contract decision.)

### Decision points

- **Model choice — take a standard model; don't run a tournament unless measurement demands it.**
  *Verify currency at decision time* (Phase 1). Keep it behind the seam + fingerprint so it stays
  reversible; a full model benchmark before retrieval even exists is over-engineering. What you *do*
  run is the domain probe below — which verifies the model isn't blind to your critical distinction,
  a different thing from picking the best model.
- **Embedding determinism ≠ chunking determinism — don't test the wrong one.** Chunk generation is
  deterministic (test by equality). The embedding API may return small numerical variation between
  calls, so its guarantee is **input-identity** (the fingerprint), not output-equality; a
  vector-equality test across runs is a green-passing test that will fail someday for reasons unrelated
  to the code. Two stages of one pipeline with two classes of guarantee — say which is which out loud,
  so no one assumes the strong one where only the weak holds.
  - *Refinement (measured when adding a chunk field later) — each stage's fingerprint digests its own
    **input**, and a stage with two consumers needs two keys.* Scope the invalidation key to what the
    consumer consumes (the parsed documents for the chunker; the embed-text for the embedder), not to
    the chunk's whole output record. Then adding a non-embedded **identity** field to the chunk moves
    *neither* fingerprint — the vectors stay valid, no re-embed — and "must I re-embed?" stays owned by
    the embedder's own key. A key over the whole record would fire a **spurious re-embed on an
    identity-only edit** — the same identity-vs-content conflation `embed≠cite` warns against, one level
    up.
  - *Refinement (exercised when the corpus became updatable) — cache vectors by the content they embed,
    and accept an update only if it equals a rebuild.* Key the vector cache by
    `hash(embed_text) + model + dimensions`, never by chunk id (ids carry positional suffixes that a
    revision shifts). Enforce **one text, one vector**: two chunks with the same embed-text found with
    API vectors that differed by 6e-5 broke a tolerance-0 comparison until the cache became the single
    source of vectors. The load must **reconcile by presence** per document (insert, update, *delete*);
    an upsert alone never removes what a revision dropped. Acceptance test: apply a real revision
    incrementally and compare with the served full build. Measured with ECSS-Q-ST-80C Rev.1 → Rev.2:
    only that document touched (399 inserted, 105 updated, 339 deleted, 29 equal), **0 embedding
    requests** (the cache already held both revisions), and a database equal to the full build with
    tolerance 0. What remained expensive was time: re-parsing all 202 documents took 54 min, which is
    acceptable at ECSS's publication rate. Check every input exists **before** the long stage: a missing
    PDF text was found 46 min in.
- **Reference-target addressing — resolve to native granularity by ID-component prefix.** A
  reference's target granularity is set by the *reference* (a clause, a whole section, a table), not
  chosen by you; make the citation ID **prefix-addressable by component** so "all of §5.2" is a
  component-prefix match — never a string prefix (`"5.20"` is not under `"5.2"`). This yields cheap
  parent-child addressing with no physical parent index.
- **Measure the representation before building retrieval on it — the domain probe.** Before indexing,
  embed a handful of **real** domain pairs (built from the corpus, not hand-written), including a
  **trap pair**: two texts whose entire distinction is a bare identifier. Read the *structure* (does
  the trap pair sit below the should-be-similar pairs?), not the absolute number. Catching a collapse
  here reads it correctly — as a property of the source text the dense representation can't capture;
  the identical finding surfacing later in a retrieval evaluation reads as "retrieval is broken" and
  burns weeks tuning k, reranking, and prompts. **Measuring a layer's property before the next layer
  is built separates "the model can't" from "my upper layer is misconfigured."**
- **Dense-only vs. hybrid retrieval — hybrid is a *measured requirement*, not a default, when the
  corpus's critical distinction lives in exact-match identifiers.** *(forward pointer — the hybrid
  mechanism is a later retrieval phase; only the **measurement** graduates now.)* Dense embeddings
  compress *meaning* and discard exact lexical identity; a corpus whose discriminating tokens are
  identifiers or rare jargon (criticality B vs. C, clause/standard IDs) has its distinction exactly
  where dense is blind and lexical search (BM25) is strong — the two are complementary, not ranked.
  - *Applicability condition (static):* the discriminator between confusable clauses is **lexical-exact,
    not semantic**. (A corpus whose distinctions are semantic is served by dense alone.)
  - *Trigger signal (dynamic):* the trap pair's dense similarity does **not** fall below the
    should-be-similar pairs (measured on a real ECSS pair: 0.98 — *above* them, two tokens differing in
    42).
  - *Honest limit (now closed — graduated in Phase 3.5):* the probe measured the **representation**
    collapsing the distinction; that **retrieval** then fails was **confirmed query-side in Phase 3.5**,
    where the hybrid mechanism was built and measured. The forward-looking half held — because the
    corpus condition was known at index time, the dense index design left room for the lexical channel,
    so adding it was a slot-fill, not a redesign. *What the probe could not predict, and Phase 3.5
    measured:* the fix works via lexical **repetition density** (not the shared identifier tokens), and
    it **helps identifiers/tables while hurting generic queries**. The apparent lever — fusion
    weighting — turned out to be a symptom of a broken lexical channel; and identifiers that name a
    whole *document* need routing, not hybrid. See Phase 3.5.
- **Count tokens with the real tokenizer before the window becomes load-bearing.** A ~4 chars/token
  estimate is fine to start, but measured against a real tokenizer it **over**-estimates prose
  (~0.82×) and **under**-estimates tables (up to ×2.3). Under it, 287 chunks exceeded a 512-token
  window — 272 of them tables that were never split — and 204 exceeded even the *estimated* window
  without being flagged. The cost surfaces downstream (silent truncation in any fixed-window model,
  e.g. a reranker). Since changing the counter moves every cut and forces re-chunk + re-embed, batch
  it with the next corpus rebuild rather than patching it alone. *Exercised (202 documents):* with
  the real tokenizer counting the **embedded** text (header included), and tables cut **between rows**
  with no overlap (each row keeps its per-cell labels, so it reads alone), chunks over 512 went from
  3,655 to **14** — all requirements and glossary terms, which are never split — for +0.8 % tokens.
  The vocabulary file ships in the repo with its hash checked, so builds and tests stay offline.

*(Techniques excluded by prior nodes, restated at their point of use: chunking that rewrites the
source — propositional/LLM decomposition, cluster chunking that loses the source location — is out
for **normative** material by the traceability and authority-grade rules of Phase 2; it may be
admissible for **informative** material, on cost/benefit. The embedding seam is the Phase-1 seam
applied to a second provider surface: the frontier of **one request**, with batching left to the
caller as a rate-limit policy; the derived vector artifact is stamped per the fingerprint corollary
in Phase 2.5.)*

---

## Phase 3 — Bounded-context vertical slice (CAG) before retrieval

Get an **end-to-end answer loop** working with reference knowledge injected directly into the
prompt (CAG) **before** adding any retrieval machinery.

**Why:** it validates the entire vertical — schema, grounding, citation contract, provider seam —
against real model behavior with the fewest moving parts. No vector store, no embeddings, no data
pipeline to debug in parallel.

### Patterns & practices

- **Keep injected reference data behind the same seam retrieval will later replace.** The service
  must not know whether reference data came from a static file or a semantic search — it just
  receives *formatted context*. This makes the CAG→RAG transition a **substitution, not a
  rewrite**.
- **Order the prompt to serve two goals at once.** Put everything **static** first (role,
  grounding instruction, citation instruction, output format, reference material) in the system
  prompt; put the only **variable** part (the user's query) last. This maximizes positional
  attention on the query *and* creates a stable static prefix that a future prompt-cache boundary
  can sit behind — without reordering anything later.
- **Expose the context as its own component, even when it lives inside the system prompt.** If a
  cache key or a future retrieval step will need "the context" as a distinct thing, split the
  prompt builder so *static instructions* and *context block* are separately addressable now
  (same final string, separable parts). This is what makes the cache key in Phase 4 — and the
  retrieval swap in the RAG phase — a slot-fill rather than a refactor.
- **Move the static instructions to a file artifact, not a string constant in code.** The prompt
  is a software artifact: living in `app/prompts/…/system.md` (loaded once at module level) makes a
  prompt-only change a **legible diff a non-coder can review in a PR**, editable without opening the
  service. This is separate from — and cheaper than — a template engine (see decision point). The
  *context* stays where the data lives (a static file in CAG, retrieval in RAG); only the
  *instructions* (the contract with the model) move to the artifact. The final composed string is
  unchanged, so it is a pure refactor.
- **Guard a prompt refactor with a characterization snapshot.** Capture the composed prompt as a
  golden snapshot *before* touching anything; after the move, assert byte-identical (the refactor
  changed origin, not content); after a deliberate content change, update the snapshot — its **diff
  in the PR *is* the review of the prompt change**. The snapshot then stays as regression. (This is
  how "the prompt is reviewable like code" becomes real rather than aspirational.)

### Decision points

- **Prompt structure: raw file vs. template engine (Jinja2/ERB/…).**
  - *Applicability condition:* a template engine earns its weight only once the prompt has
    **conditionals or variable interpolation inside the static block** (per-parameter branches,
    `{% include %}` of few-shot sets). While the prompt is a single static text with the only
    variable part (the context/query) composed in code, a file-read-to-string loader is enough — the
    engine is a dependency (and an injection/escaping surface) with no benefit yet.
  - *Trigger signal (sharpened):* not "there's multi-turn" and not "there's a tier" per se, but the
    first of either **partials reused across prompt variants** (`{% include %}` of a shared block
    into two-plus templates) **or a real conditional branch inside the static block**. Multi-turn
    history that is just prepended as messages does *not* branch the static prompt, so it does not
    trip this; a per-tier template that shares a `_context.j2` partial *does*. Re-evaluate at that
    point, not before — and when it trips, a hand-rolled `str.replace` loader stops being defensible
    (partial composition is exactly what the engine buys).
  - *Note — delimiters (XML tags vs Markdown):* Anthropic attends to XML tags, OpenAI to Markdown
    headers; both understand both. If the system prompt must stay **provider-agnostic** (Phase 4),
    the delimiter style is part of that contract — changing it forces re-validation across the wired
    providers, it is not a free cosmetic choice.

- **Start with CAG, or go straight to RAG?** *(marquee decision)*
  - *Maturity:* bootstrap / MVP.
  - *Applicability condition (static):* your reference knowledge **fits in the context window and
    is stable**. If the real corpus is large, growing, or requires selecting the relevant subset
    per query, CAG is not the *destination*.
  - *Trigger signal (dynamic) to leave CAG:* you need more reference material than fits; or you
    need to pick which references are relevant per query; or the corpus updates faster than you
    can re-edit static context.
  - *Note — CAG as a scaffold even when the project is unambiguously RAG:* when the real corpus
    already fails the applicability condition (large + traceability, e.g. ECSS), CAG over a
    **deliberately bounded slice** is still worth doing as an **architectural bridge**. It stands
    up the output contract and the full vertical slice cheaply. You're not "doing CAG to keep it"
    — you're using a bridge whose expiry condition you already know. Choose the slice to be
    representative (e.g. a self-contained requirement that itself contains a cross-reference), so
    the slice exercises the structure retrieval will later have to handle.

- **Enriching context at runtime from external sources — attachments, web search, business DB.**
  *(recorded as a fork; for a traceability corpus most branches are pruned, but the reasoning is the
  node)*
  - *The real axis is not "where the context comes from" but **who decides it enters and whether it's
    deterministic**.* **Pre-injection** (the system decides, before the call — an attachment fills the
    same `context` slot retrieval will) vs **tool-call** (the model decides, inside an agentic loop —
    web search, DB query). The second is an agent-phase change (function calling, M5), not a context
    source you swap in; don't smuggle it into a CAG phase. And determinism gates the cache: an
    attachment is deterministic given the file (fills the `context` slot cleanly); **web search is
    non-deterministic** (a cached answer built on yesterday's search, served today, is a phantom
    citation from cache via a new door); a **tool loop has no context *before* the call at all**, so
    the `guards → cache → LLM` order stops holding as-is. Any dynamic content must also sit **after**
    the static prefix, or it invalidates the provider prompt-cache on every request.
  - *Rule 1 — dynamic context is **input, not program**.* External content is delimited and never
    given to the model as instructions (classic injection). This is where the injection guardrail's
    applicability condition actually bites: **"untrusted content of arbitrary size enters the prompt,"
    not "there is user input."** A short, moderated question is one thing; an arbitrary attachment (or
    a client-owned history) is another category — and delimiting with a tag is necessary but *not*
    sufficient (the attacker closes your tag).
  - *Attachments — multimodal vs local extraction is **not** a free choice for a traceability system.*
    Two conditions close it: (a) **a fallback that can't accept the same input isn't a fallback** — a
    multimodal PDF path crosses the provider seam (verify the aggregation layer even passes document
    blocks rather than flattening them; don't assume), so if the primary takes the PDF natively and
    the backup can't, the rotation doesn't save you. (b) **No parse, no coordinates** — the multimodal
    model "saw" the file but you never parsed it, so you can't cite section/clause. Under mandatory
    traceability, **local extraction is forced**, and the extraction code is the first piece of the
    eventual chunking pipeline. (The generic "either is defensible" holds only for systems with
    neither a fallback nor a citation requirement.)
  - *Web search is **contraindicated** for a normative corpus* — a channel that pulls plausible
    outside text into a system whose premise is "answer *only* from the injected material" is a
    fabrication vector with a confident face (same shape as the semantic-cache contraindication). The
    only web that matters (is there a newer standard revision?) is *offline acquisition*, not runtime
    context.
  - *Business-DB context — the AI service never touches the operational DB directly* (schema coupling,
    over-broad credentials, duplicated business rules); it calls an authenticated HTTP endpoint that
    applies the business's own rules. Keep the distinction sharp: **the vector store is the AI
    service's knowledge base; the operational DB is the business's** — they speak by HTTP contract,
    never a shared DB. For a single-service product with no business backend, this branch is N/A by
    absent infrastructure.
  - *Governing discipline:* start with the minimum context, measure, add dynamic context only on
    evidence the system needs it — "more context can't hurt" is false (more tokens, more latency, more
    injection surface). And **budget/truncation of dynamic context is not neutral**: truncating a
    specification silences requirements (the same integrity failure as `finish_reason == "length"`),
    and *if it doesn't fit, that non-fit is the trigger signal for retrieval*, not a budget knob.

---

## Phase 3.5 — Retrieval: replace the CAG context slot with vector search

The CAG→RAG substitution the seam (Phase 1) was built for: the `context` slot stops being a static
slice and becomes the top-k of a semantic search over the Phase-2.7 index. Build it as a
**standalone, measurable retrieval layer first** — a `/search` that embeds a query and returns cited
chunks — and wire it into generation only afterwards (a standalone retriever keeps the data objective
from tangling with the generation one; the wiring has its own section below). The **starting index is
exact (sequential scan), not approximate** — see the marquee decision below.

### Patterns & practices

- **Add a vector store on two independent axes — and know which one is driving.** What forces a real
  store and what forces a *fancy index* are different questions. **The four properties** —
  persistence, concurrency, joins with relational data, transactions — decide whether you need a store
  at all (an in-process array dies with the process, diverges across replicas, can't join typed
  metadata, can't roll back a partial ingest). **Scale** decides whether you need an *ANN index* on
  top. They don't move together: a small corpus can still need the store (for the joins and the
  transaction), and a stored corpus can still run exact search while it's small. For a traceability
  corpus the decisive driver is the **join + coherence**, not scale.
  - *Store choice under traceability — single-system ACID beats a faster dedicated store when
    coherence is correctness, not just performance.* A dedicated vector DB (Qdrant/Weaviate) has
    superior pre-filtering, but it keeps vectors in one system and citation metadata in another, and
    **their coherence becomes your job**. For a corpus whose value *is* the vector↔citation binding, a
    drift between the two is a phantom citation by the back door — so the single-system atomic query
    (below) is worth more here than the dedicated store's speed. Generic guidance ranks the dedicated
    store higher because it optimizes throughput, not coherence-as-correctness — a different objective.
    *(This is why the store is Postgres+pgvector — vectors and citation metadata in one ACID system —
    rather than a dedicated vector DB beside a relational one.)*
- **Filter inside the top-k, in one atomic statement — not after it.** The typed filters (authority,
  document, chunk type) go in the `WHERE` of the *same* statement as the `ORDER BY <distance> LIMIT k`
  and the join to the document table. Filtering *after* a top-k is a measured failure mode: ask for 5,
  get 1, because the other 4 were filtered out post-hoc — and it gets **silently worse the more
  selective the filter**. This single atomic statement *is* the property that justified the
  single-system store; a vectors-here-metadata-there split cannot do it without coordinating two
  systems. *(In the exact regime the filter just narrows the rows the scan sees; the "a selective
  filter starves an ANN index of candidates" problem — and its `iterative_scan` remedy — is an ANN
  concern that doesn't arise until you add an index.)*
- **The retrieval result carries cite-text, never embed-text** *(instance of the Phase-2 frontier at
  the API boundary)*. The result exposes the verbatim citable text and the citation coordinates; the
  embedded contextual header stays out — and the discipline is to **not even `SELECT` the embed-text
  column**, so no downstream consumer can echo the synthetic header as source. Convention keeps it out
  of the contract; not selecting it keeps it out by construction.
- **Choose the distance operator to match the eventual index's metric — even before the index
  exists.** With no index the operator choice has no measurable effect (every operator is the same
  scan), so it costs nothing to fix now; but an ANN index built for one metric **silently falls back
  to a full scan** for a query written with a different operator — no error, a 100–1000× latency
  regression that surfaces months later in a system that "has an index." Pick the metric once (cosine,
  for text embeddings — and for **robustness**, since cosine doesn't depend on the vectors staying
  normalized where inner-product would), and write every query with its operator from day one.
- **Embed the query through the same seam that embedded the corpus, and guard the dimension at the
  source.** Same model/dims → same space *by construction*, not by discipline. Still assert the query
  vector's dimension before searching: a changed embedding model would put query and corpus in
  different spaces and the distances become **noise with the shape of a result** — five ranked,
  plausible, unrelated hits, with no downstream signal that anything is wrong. Guard where the fault
  is produced, not where it would (never) be noticed.

### Decision points

- **Exact (sequential scan) vs. approximate (ANN) index — the marquee retrieval decision.**
  - *Maturity:* **exact is the MVP** and the correct *starting* state, not a placeholder; ANN is a
    scaling node.
  - *Applicability condition (static):* a **total-recall requirement** (traceability: a neighbor
    dropped by approximation can be a requirement dropped) makes exact the default *while it's
    feasible*. Generic RAG treats 98% recall as ≈100%; a normative corpus does not. Exact is also the
    **ground-truth oracle** any future index is measured against, so you build it regardless.
  - *Trigger signal (dynamic):* the **measured p99 of the database read** crosses the interactive SLO
    (~100–200 ms) — read it off the DB time, **not** the end-to-end. (Measured here: 65/69 ms p50/p99
    in the DB at ~14k vectors, well under SLO; the ~200 ms of end-to-end on top is the query's
    embedding network call, which no index touches — reading the trigger off the e2e number would add
    a vector index to fix a *network* latency. Linear projection to a full ~60–100k corpus nears
    350–450 ms and would cross it — but a projection is not a measurement, and the rule is *measure*.)
  - *When you do leave exact, go to HNSW, not IVFFlat, for a **growing** corpus:* IVFFlat needs
    training and **degrades recall silently as inserts drift from the k-means partition it was built
    on** — exactly the silent recall-loss a traceability corpus can't tolerate; HNSW absorbs inserts
    incrementally. (Build-time `m`/`ef_construction` are informed 1536-dim community defaults, not a
    project decision; query-time `ef_search` is the one you'd tune — and only *after* hybrid and
    reranking exist, since they change the vector channel's recall budget.)
  - *What exact also buys, beyond recall:* it removes three families of operational complexity the ANN
    path carries — index memory sizing, index build parameters, index maintenance (reindex/vacuum) —
    each returning *deliberately* when scale forces the index, not before. And in the exact regime
    `EXPLAIN` showing a **`Seq Scan` is correct** — the acceptance criterion is inverted vs. the
    generic "you must see an index scan."

- **Distance is a ranking device, not a calibrated confidence score.** Measured twice: the
  out-of-domain archetype and the generic-in-domain archetype **overlap** in distance (no threshold
  separates "the corpus doesn't have this" from "it has it, generically"); the *worst*-behaving
  semantic archetype (the identifier trap) had the **lowest** distances of all; and hybrid improved
  that archetype while its **mean distance got worse**. Two consequences. (1) An "I don't know" gate
  **cannot** be a distance threshold — it lives in the generator's grounding/refusal instruction
  (Phase 5), not in a retrieval cutoff. (2) Fuse channels by **rank, not by score** (RRF, below):
  building fusion on the distance scale would rest on a number these measurements show doesn't support
  that reading. *(Reinforces the Phase-2 restraint: don't convert distance into a `1 − d` "similarity"
  and threshold on it.)*

- **Recall-in-k, ranking, and answer-quality are three different failures — measure which one you
  have.** A correct chunk can be *absent from* the top-k (recall), *present but mis-ranked* (ranking),
  or *present and well-ranked but not actually answering* (quality). They need different fixes, and a
  single query set can exhibit more than one: the identifier trap was **both** — for one clause the
  discriminating chunk was in the top-5 but out-ranked by chunks that merely enumerate the terms
  (ranking); for another, the discriminating table sat at rank 6, **outside** the top-5 (recall). Don't
  accept "the vector fails" as a diagnosis — name which failure, because the cheap diagnostic (exact
  regime, recall 1.0 verified against the brute-force oracle) is precisely what lets you tell them
  apart. *And a downstream caveat that resizes the problem:* if generation receives the top-k, a chunk
  mis-ranked but still **inside** k is available to the generator, so the ranking failure may be
  **absorbed** downstream — measure whether the mis-rank is load-bearing for the *generated answer*
  before investing in fixing retrieval ranking for its own sake.

- **Dense-only vs. hybrid retrieval — the Phase-2.7 forward pointer, built and measured here.** The
  index-time probe predicted this (trap pair dense-similar at 0.98); the retrieval phase confirmed the
  failure query-side and built the fix.
  - *Mechanism:* two channels — exact cosine (dense) and lexical `ts_rank` over a full-text index —
    each carrying the **same filters**, fused by **Reciprocal Rank Fusion**. RRF is rank-based: no
    score normalization between two incomparable scales, and (per the node above) it avoids building on
    the uncalibrated distance scale. Two statements + fusion in application code, not one
    full-outer-join SQL — the fusion becomes pure, unit-testable logic without giving up filtering in
    SQL. The lexical index is built over **cite-text, not embed-text** (embed≠cite, third instance:
    indexing the header would fabricate lexical matches from the section path).
  - *Measured result — a surprise that refuted the pre-registered hypothesis.* Hybrid recovered and
    re-ranked the identifier trap where dense alone failed. The predicted reason it *wouldn't* work
    (the distractors share the same tokens `b`/`c`/`criticality`) was wrong: the discriminating content
    lived in **tables**, which repeat those tokens far more than the short definitional distractors,
    and `ts_rank` weights by term frequency. So **lexical repetition density turned out to be a usable
    proxy for "this fragment breaks the topic down by category"** — a structural property the dense
    model missed that had a lexical correlate after all. *(General node: a lexical channel can't tell
    "explains the difference" from "mentions the terms," but it can tell density — and in a tabular
    corpus density proxies for breakdown.)*
  - *The other half of the measurement — hybrid also **hurts**.* On a generic query ("verification
    requirements") the lexical channel matched thousands of chunks, ordered them by density, and —
    because **unweighted RRF gives the lexical channel an equal vote always** — degraded the result.
    The tempting conclusion is "tune the fusion weights." **It was wrong, and that's the node:**
    *"weight the fusion" is usually a symptom, not a cause — fix each channel alone before weighting
    them.* Measured against a golden set, the degradation had two causes inside the lexical channel,
    neither in RRF:
    1. **Asymmetric tokenization.** The application split the query on non-alphanumerics *before*
       the database saw it, so `ECSS-E-ST-40C` reached Postgres as `ecss | e | st | 40c` — four
       common tokens (6–10% document frequency each, in OR) — while the indexed documents kept the
       compound (0.7% df). The discriminating term was never searched. Fix: let the **same parser
       that built the index** tokenize the query (same text-search config), keep the compound,
       drop its hyphen parts. *A tokenizer on one side only is a silent asymmetry: every query still
       returns results.*
    2. **`ts_rank` has no IDF.** It scores by term frequency and proximity inside each document, with
       no corpus statistics — so in a corpus whose documents share vocabulary ("requirements",
       "software"), long chunks that repeat common terms win (the rare discriminating term appeared in
       1 of the top-10 lexical hits). The "ts_rank vs BM25 difference is noise" claim common in
       tutorials holds for heterogeneous corpora, **not** for a normative one. Length normalization
       (`ts_rank(…, 1)`, ÷ 1+log length) or BM25 (a df table computed once per ingestion — no
       extension needed while the corpus is static) fixed it: generic precision recovered, hybrid
       went from 0.64 to 0.67–0.69 p@k, **tying** the dense channel (0.68) by trading strata.
    - *Graduated result:* with each channel working, **unweighted RRF was enough** — a weight tuned
      on a dozen queries would fit them, not the product. Hybrid's remaining value is per-stratum
      (named-standard, cross-standard), not global; it stays an option, dense stays default. The
      earlier "density proxies for breakdown" observation is real but archetype-specific: length
      normalization trades some of it away for generic precision, and that trade was net positive.
    - *What IDF does not fix:* **polysemy.** BM25 promoted an exact lexical match on "memory
      management" from a telemetry-services standard for a flight-software question — right term,
      wrong topic. Lexical precision has a floor that only semantics or routing raises.
    - *What hybrid does not fix:* a query that names the **document**. See the routing node below.
  - *Two failure modes worth keeping.* **OR, not AND, for the lexical query:** `plainto`/`websearch`
    tsquery ANDs terms by default, so a multi-term natural question matches ~nothing, the lexical
    channel returns zero rows, RRF degenerates to the pure vector ranking, and **hybrid silently behaves
    exactly like vector while appearing to run** — a smoke test would pass. (Also discard `and`/`or`/
    `not` appearing *inside* the user's phrase; there they are search words, not operators.) **And a
    second retrieval channel audits the first:** the lexical channel could not index 103 chunks whose
    citable text is a withdrawn-clause marker (`-`, `<<deleted>>`) — chunks the vector channel silently
    *can* return; adding the channel surfaced garbage the first held without complaint. *(An instance of
    "audit what appears to work," Cross-cutting.)* *And a sequel the day those chunks are actually
    filtered out: 103 was the count of the **wrong instrument**. It measured lexical blindness
    (`cite_tsv` empty); the criterion a filter enforces is "the verbatim **is** a withdrawn-clause
    marker," which catches **121**. The 18-chunk gap is not slop — those markers carry lexemes
    (`<<deleted, covered by 5.4.1.2>>`), so the lexical channel **can** retrieve them: the more
    dangerous ones the lexical-blindness count hid. The number you turn into a filter must come from
    the instrument that matches the filter's criterion, not a proxy for it (Cross-cutting: "diagnose
    before you repair").* *And a further sequel once the filter was built: even 121 was
    proxy-complete — the drop predicate missed 5 more markers (a space after `<<`, a `>>deleted>>`
    typo). The completeness guarantee is a separate **independent oracle** over the survivors, broader
    than the drop predicate — provable by construction (predicate off → it flags all 181 markers; on →
    zero survive) — never a count derived from the filter. Calibrating it is its own lesson: key on a
    **distinctive marker word** (deleted, moved, withdrawn), never on mere absence of content, or real
    terse clauses (`See 5.3.5.2`, `A-A-`) trip it.*

- **Identifier-as-content vs. identifier-as-container — route the second, don't search for it.**
  - *Mechanism:* a term in the query can name something the text **talks about** ("Stripe" in a
    budget) or the **document the text belongs to** ("what does ECSS-E-ST-40C require…"). The second
    kind is invisible to both channels: a document rarely names itself in its own clauses, so dense
    retrieval returned **0** clauses of the named standard, and hybrid returned **0** of it plus 3
    clauses *of other documents that cite it*. No fusion weight fixes that — the evidence isn't in the
    text. It's a **metadata filter**.
  - *Applicability condition (static):* the corpus is partitioned into units users refer to **by
    name** (standards, contracts, products, versions) and that name lives in metadata.
  - *Trigger signal (dynamic):* queries that name a unit get results that **mention** it rather than
    results **from** it. Check it directly: count, for named-unit queries, how many retrieved items
    belong to the unit vs. cite it.
  - *Maturity:* **routing ladder, cheapest rung first.** (0) The caller already knows → put the scope
    in the API contract. (1) **Deterministic detection** against the canonical identity table (all the
    forms the corpus uses to name a unit, normalized), returning a *list* (several named → search
    all). (2) An LLM classifier with a **closed enum** of units — only for what rules can't resolve.
    Rung 1 was the largest single gain of the retrieval phase: p@k 0.68 → 0.82 overall, named-unit
    queries 0.41 → 0.74, a follow-up that inherited the unit from history 0.25 → 1.00 — and **faster**
    (the filter scans fewer rows). Queries that name nothing must take the exact pre-routing path
    (pin it with a test); log what was detected and the post-filter cardinality.
  - *Filter vs. quota — measure the cost of the hard filter as its own stratum.* A hard filter cuts
    cross-references: a question naming one unit whose full answer needs another unit **it refers
    to** (measured: half the relevant items came from the referenced unit). In that stratum the filter
    costs precision (0.49 → 0.39) and its candidate recall collapses. A **quota** (most slots from the
    named unit, the rest open) recovers that stratum but loses more elsewhere (named-unit 0.74 → 0.46);
    it does not win on balance. The filter stays; the residual is a known, measured gap whose remedy
    lies in the *references*, not in loosening the filter.
  - *A related volume effect:* one unit held **35%** of all chunks and flooded the top-k even for a
    question naming another unit (6 of 9 retrieved clauses). Routing removes it for named queries;
    for unnamed ones, check the per-unit chunk share before blaming the embedding.

- **Reranker (cross-encoder) — two measurements, not one, decide it.**
  - *Applicability condition (static):* a latency budget that can absorb a model in the critical path
    **before the first token**. Read the reranker's cost as a fraction of **user-perceived latency**,
    not in absolute ms (measured on CPU: +1.5 s for 50 candidates ≈ one extra TTFT while streaming;
    +7 s for 400 ≈ four. Without streaming the reference became the whole answer and the same cost is
    +25% to ~2× — still not justified, since it bought no precision).
  - *Trigger signal — both halves required:* (1) **margin in the pool:** relevant items sit deeper
    than the top-k (measured: candidate recall 0.46 at 50 chunks → 0.70 at 400, at no retrieval-latency
    cost in the exact regime); **and** (2) **the model converts that margin into precision** — measured,
    not assumed. Here (1) held and (2) didn't: a small English MS-MARCO cross-encoder tied the dense
    baseline (0.70–0.71 vs 0.69 p@k) at every pool depth, trading strata. *Margin is necessary, not
    sufficient.* Rejected for production; reopening means a stronger model, GPU, or a hosted reranker
    run through the **same harness** (swapping the model is a constant).
  - *Feed it the context the embedding got.* Fed only the clean cite-text, the reranker was **worse
    than the vector** (−0.12 to −0.17 p@k), worst on follow-ups; a one-line header (unit · section ·
    title) recovered it (≈ +0.15). This is the embed≠cite frontier with a **third consumer**: anything
    that scores relevance (embedding, reranker) should see the context-enriched side; only the
    generator's quotable source must stay clean.
  - *Silent truncation:* 8% of (query, chunk) pairs exceeded the model's 512-token window and were
    scored on a prefix, without error. Count pairs over the window with the model's **real** tokenizer.
  - *Its score is not a threshold.* The anchor "a pairwise score finally makes per-chunk filtering
    possible" did not survive measurement: AUC relevant-vs-irrelevant 0.50–0.63 globally and **below
    0.5 within most queries** against hard negatives. Before fixing any threshold, measure separation
    within and across queries.
  - *Patterns if it ever ships:* load once (lifecycle singleton; the healthcheck waits), same type in
    and out (the stage toggles by config), keep the score in the trace, run inference off the event
    loop, and keep its heavy dependencies out of the service image until it's decided — an optional
    dependency group the contract suite runs without.

### Measuring retrieval — build the golden set before the first technique

Every retrieval decision above was taken against the same stick; before it existed, a five-query
read-by-eye had produced a confident and wrong diagnosis ("tune the fusion"). Build the stick first;
each later technique becomes a one-line experiment.

- **Small, fixed, stratified, versioned.** A fixed number of real-shaped queries (10–15), stratified
  by the failure each type exposes (names-a-unit, generic, paraphrase, comparative, cross-unit,
  multi-turn, names-a-unit-that-refers-to-another). **Report the table by stratum; the mean hides
  exactly the trade-offs you are deciding** (hybrid tied dense on the mean while swapping strata; the
  quota won one stratum and lost two). With 1–2 queries per stratum the table is indicative: decide
  on large, consistent differences only. Grow it by **versioned extension** (old queries and judgments
  frozen, new ones added where the table had holes), never by silent edits.
- **The unit of relevance is the citable unit, binary, with a written criterion.** Judge clauses, not
  chunks (chunk ids die at the next re-chunk; clauses don't), dedupe by clause before computing
  precision, and write the criterion in one sentence before annotating. *Exercised:* a full re-chunk
  of 202 documents (new tokenizer, table splitting, markers out) kept **1,203/1,203** judgment keys and
  **683/683** evidence quotes, so neither a remap nor a structural chunk id was needed. A parser fix
  that *restores* characters is different: 26 of 1,432 quotes stopped matching, and they are remapped
  **mechanically** (locate the span ignoring only the restored character, copy the new text), never
  re-judged. A product decision hides in
  it: "useful informative content counts; authority is metadata, not relevance" — then measure the
  authority slice (*normative recall*) from metadata instead of annotating it.
- **Retriever-independent annotation + an incremental mode.** Pooling (annotate only what your
  configurations return) can't see what all of them miss. Annotate relevants by searching the whole
  corpus, then judge — by the same protocol — whatever any later configuration brings into its top-k
  unjudged; a measurement with unjudged items in the top-k is **invalid** until they're judged (else
  the configuration that finds something new is penalized). The annotator misses things too: every
  incremental round found relevants the first pass hadn't (7–23%).
- **An LLM annotator is viable — with three conditions.** (1) **Isolated from the system it judges:**
  opened inside the repo, a coding agent loads the project instructions, which describe the retriever,
  its defaults and its known failures — independence is gone before it starts; run it in a workspace
  holding only the protocol, the document index and the clause export. (2) **Repeatable by protocol,
  not by model version:** a versioned protocol file (criterion, strata, output schema) + model and
  date recorded per judgment. (3) **Verbatim evidence checked by code:** every positive judgment
  carries a literal quote validated against the clause; a non-expert reviewer then only does reading
  work (does the quote exist and answer?) — the code does the existence check. Run on a subscription
  rather than an API, it cost nothing marginal.
- **Verifying judgments with an independent LLM session — hardening that took three protocol
  versions.** Same isolation as the annotator, plus: (1) the verifier returns **facts, never your
  categories** (was it in the context? where in the corpus? what points there?), and **code** maps
  facts to categories; (2) **phase order is enforced by the workflow** — the context file doesn't
  exist until a command reveals it after phase 1 is written, and phase 1's hash is stored outside the
  workspace; (3) a pointer counts only if it is **literal**, checked with the **same reference parser
  the product uses** — inferred destinations ("this names a template, which lives in annex E") made
  5 of 5 false positives; (4) **primary answers** (≤3, answering the gap *as phrased*) separate from
  related ones, and an explicit "does it exist as phrased?" field — a verifier that finds the general
  topic will mark a qualifier that doesn't exist ("flight-specific") as found. *Independence is of
  context, not of model:* keep a human anchor on disagreements plus 2–3 random cases. *And the
  classifier's own bias:* looking for pointers only toward where you already believe the answer is
  biases toward "no pointer" — the protocol requires reading every pointer.
- **Two recalls, capped, plus depth.** Precision@k (k = citable units actually delivered) is the robust
  column. Recall needs a **cap** (hits ÷ min(|relevant|, slots)) or it mixes inability with a
  structural ceiling; measure it at the delivered k **and** over the candidate pool, and sweep pool
  depth (50→400) to tell "deeper" from "absent" — that sweep is what decides a reranker.
- **Measure what reaches the model** — through the production context provider (history composition,
  grouping, dedupe), not a raw search endpoint — and refuse to run against a corpus whose fingerprint
  differs from the golden set's. Mark run-to-run instability: query embeddings are not bit-for-bit
  deterministic. It changes how a guard is written: two runs of the **same** state differed on one of 51
  queries (one clause at the edge of the budget), so "identical retrieval before and after" is
  unreachable. Write the guard as *no query changes beyond the variation observed between runs of one
  state*, and measure that variation first. *(Not exercised here: serving query embeddings from the
  vector cache would remove the noise.)*
- **Growing the corpus: re-measure the old queries, then extend the set, before paying generation.**
  Going from 26 to 202 documents (×5 chunks) with `top_k` fixed, the fear is dilution. Measured, the
  core queries did not move: **R@k 0.348 → 0.346** once the new pairs were judged. A first reading with
  pairs still unjudged said 0.339, so judge before concluding. Generation on the same queries:
  recall 0.87 → 0.87, precision 0.85 → 0.81. Exact search p95 went 122 → 252 ms, with no index needed.
  The set itself must follow the corpus: 22 new queries for the new domains (formula, table values,
  figure, explanatory). The incremental rounds over the new corpus found 13 relevant in 296 unjudged
  pairs (4 %): retriever noise, not missed coverage.
- **Updating one document: let the retrieval diff decide how much evaluation it owes.** A revision
  changes the corpus fingerprint and invalidates the accepted evaluation. Before paying generation,
  re-run retrieval only (cost ≈ 0) and count the queries whose delivered clauses change. Preregistered
  rule: if a third or fewer change, re-evaluate only those; above that, run a full evaluation. Measured
  on a real revision of a core standard (Q-ST-80C Rev.1 → Rev.2): **22 of 51** queries changed (22 of the
  29 core, 0 of the 22 others), so it is a full evaluation. The hidden cost is annotation: **144 of 186**
  judged clauses do not exist in the other revision because it renumbers. Judgments keyed by
  (document, clause) survive re-chunking but **not renumbering**, and there is no mechanical remap.
  A revision of a document outside the core touched no core query.
- **Cheap mechanism checks before costly techniques.** Four minute-scale checks — what the channel
  actually returns for a named-unit query, how the query is tokenized on its way to the database,
  whether the ranking has IDF, how chunks are distributed per document — rewrote the next brief
  entirely. Looking at the mechanism is cheaper than measuring a solution to the wrong problem.

### Wiring retrieval into generation

The step where the retriever replaces the static context. It looks like one line (`get_context` now
calls the retriever) and is in fact five decisions: where the call enters, what the unit of context
is, how the model cites, how a conversation reaches the retriever, and what you can verify about the
answer. Most of what was learned here was learned by **correcting** first choices against a UAT, so
the failure modes are named.

#### Patterns & practices

- **Inject a context provider into the preparation point — don't retrieve in the router.** The
  generation service receives a provider (a callable: query → evidence) and calls it **where the
  static context used to be read**, after input guardrails and session resolution. Retrieving in the
  router "to keep the LLM service ignorant of the database" looks cleaner and breaks the invariant
  *guardrails before any effect* (Phase 4): embedding a query and reading the database are effects, so
  a toxic question would trigger retrieval. The provider gives you both properties: the LLM service
  imports nothing from the data layer (enforce it with an import test **in a subprocess** — in the
  suite's process everything is already imported), and the order stays intact. The provider opens its
  own **short** database session per call rather than borrowing a request-scoped one whose lifetime
  against a streaming response is fragile. Return a small typed result (evidence + mode + per-stage
  latencies), not a bare list, so one retrieval log event can be emitted by whoever knows the grouping.
- **No context → fail closed, and verify the seam against the real stack.** A RAG answer without
  retrieval is an ungrounded answer, so an unreachable embedding service *or database* is a 503 /
  typed stream error, never a fallback to "answer anyway" (contrast moderation, which can fail open).
  The mocked test raises the exception you expected; the real driver raised another (`socket.gaierror`
  is an `OSError`, not a `SQLAlchemyError`) — uncaught, it is a 500 and a broken stream. Stop the
  database once and watch.
- **The unit of context is the citable unit, not the chunk.** Group retrieved chunks by their
  citation coordinate (document + clause) and order groups by their best rank. Five chunks of one
  clause take **one** slot, which removes the "clone results" failure without MMR and yields the
  citation granularity the product promises. Keep each chunk's authority grade inside the group — a
  clause can mix normative and informative items, and grouping must not erase that.
- **Recomposition: measure before you expand — and with its own metrics.** Grouping only what was
  retrieved leaves most groups partial (measured: 70% of retrieved clauses incomplete). Expanding
  every hit to its whole parent unit multiplies the context (median ×4, tail ×5 — long annexes).
  Expansion is an **augmentation** stage (after the last selection cut, before the context block): it
  changes *how much* of each delivered unit arrives, never *which* units — so a relevance golden set
  can't see it. Measure completeness (overall and normative), orphan rate and context tokens.
  - *Orphans first, free:* add a unit's normative parts only when it was delivered with **none** of
    them (a note without the requirement it qualifies). Measured: 6 orphans → 0 with 7 chunks across
    14 requests, context tokens unchanged → default.
  - *Bounded completion* (normative first, per-unit and per-request token caps): normative
    completeness 0.59 → 0.95 for **+36% context**; the caps bite on long annexes, as expected. Whether
    that extra context helps or dilutes the answer is a generation-quality question, not a retrieval
    one — decide it with the generation harness, **paired per query over the aggregate** (a 2-query
    stratum moved up to 0.47 between identical runs), not "wins in the normative stratum". *Measured:*
    it dilutes nothing (recall 0.90 → 0.91, precision 0.86 → 0.90, every literal verdict unchanged,
    cost ×1.12, latency flat) — a tie by the aggregate rule. What decided it was the stratum the golden
    set lacked: **explanatory "what is / what does X contain" questions**, where with orphans-only the
    answer cited 4 of a template's requirements and reported the rest "not found", and with bounded
    completion cited 9–11 with no absence block. Adopted as default by explicit exception, to confirm
    once that stratum exists. *(Lesson: a tie on the aggregate can hide a stratum you never sampled.)*
  - *The trace marks what expansion added* (retrieved vs. added): otherwise an audit can't tell what
    the search found from what was dragged along. Added chunks carry no distance — they were never
    ranked against the query.
  - *Completing a unit ≠ following its references* (the fork is a decision point below — *reference
    traversal*). 4 of 6 orphan notes said "see clause X" — about a
    **different** clause. Expansion brings the note's own requirement; what the reader wanted was the
    referenced clause. That is reference traversal, a separate mechanism with its own validation.
- **Context block: tagged sources with opaque per-request handles.** Each group is a `<source id="n">`
  with its citation coordinates as attributes and its items' verbatim cite-text inside. The model cites
  `[n]`; the server maps `n` back to the coordinate. **Opaque handles over natural IDs when the model
  knows the corpus from pre-training:** with natural IDs it can cite a real clause it was never given;
  with handles, citing what wasn't retrieved is impossible by construction. Escape the **attributes**,
  not the text — the text is what the model must be able to quote verbatim, and an escaped entity
  would end up inside the quote and fail validation for a reason that isn't the model's. Don't expose
  distance or ranks: the model can't use an uncalibrated number and order already carries rank.
- **Citations = what the model marks, not what was injected.** Extract `[n]` from the final text
  (`[1, 3]`, `[1][3]`), keep valid ones, dedupe in order of appearance. Out-of-range handles produce no
  citation and are logged. This is the **fan-out** fix (measured: 1 of 7 injected clauses cited), and
  it changes what "citations" and "evidence" mean: they now differ, so the UI has to show *cited* and
  *retrieved-but-not-cited* separately. *It also retires the "cut citations on refusal" bridge*
  (Phase 5): phantom citations came from attaching injected material; with marker-derived citations
  they can't occur, and the old rule only produced `[3]` in the text with no source underneath.
  *Later mechanism, same principle:* with structured output the model declares `refs` per statement
  instead of writing markers; citations are the union of validated refs — the regex retires, the
  closed fan-out stays.
- **Verbatim quotes give a deterministic support check — on a normative corpus.** Ask the model to
  quote the **minimal** literal span of a requirement next to its marker (`"…" [n]`); paraphrase
  inside a norm alters it anyway. Validate by substring against the cited group after normalizing
  **both** sides identically (Unicode NFKC, collapsed whitespace, re-joined line-break hyphens,
  unified quotes, stripped trailing punctuation). Run it in **observation mode** first — log, don't
  reject — and decide the failure policy with the measured rate. *Correction from a larger
  measurement:* zero false `not_found` in a 6-answer UAT did not hold over 42 answers — 5 of 16 were
  validator false negatives (single vs. double quotes, a space next to `/`, a space after a hyphen).
  Relax normalization only **monotonically** (accept more, never reject what was accepted) and prove
  it on every previously verified quote (262/262 stayed verified) — the function is shared with
  importers and past measurements. The rest were the model **editing inside the quotes** (elisions,
  punctuation, one inserted *shall*); none was fabrication, so rejecting on `not_found` would have
  rejected correct citations.
- **Quote or paraphrase, never both.** With a separate `quote` field the model fills it with the exact
  span and paraphrases the same content in `text`: 76 of 188 verified quotes never reached the reader,
  and once surfaced next to the statement the answer read as repetition. Prompt rule — if a statement
  only conveys what a requirement says, its text **is** the quoted span; own words only to synthesize,
  compare or combine — plus a deterministic net: if the statement adds no content words of its own,
  serve the quote alone (38 actions in 42 answers, 35 of them "the text already was the quote, without
  quotation marks").
- **In conversational RAG, the history must reach the retriever, not only the generator.** History
  designed for a CAG generator (resolve "it" against the prior turn) is correct there and broken in
  RAG: the question is *also* the retriever's query, and "And what does Q-ST-80C say about it?"
  retrieves nothing. First tool, no LLM: **the retrieval query = current question + the last N user
  questions**, never assistant answers (long, they drag the vector to a centroid), N≈2 so a chained
  ellipsis that was itself anaphoric still carries the topic. The provider receives a query string and
  stays unaware a conversation exists; moderation still sees only the current question.
- **The stored history is prompt — anything in it is an example the model will copy.** Rewriting
  `[n]` to natural citations in stored turns (so an old `[1]` can't point at a new source) taught the
  model a second citation format; it used it instead of `[n]` (1 in 6) and the answer lost all
  traceability. Store assistant turns **with citation markup stripped**: no stale handle, no format to
  imitate (6/6 valid markers after). What's lost — which clause backed which past claim — is
  re-supplied by the next turn's own retrieval.
- **Claims of absence may only be about what the system checked.** The model sees k chunks, never the
  corpus. "Not covered by the indexed standards" is false whenever retrieval missed — and it was
  measured saying a standard "is not indexed" when it was. Phrase it about **the search** ("I could not
  find this in…"), which is true by construction. Expect the prohibition to be obeyed in the letter
  only (the model moved to "the indexed standards do not contain…"); the structural fix is a typed
  output contract, not more prompt. *Implemented:* absence gets its own channel — a `not_found[]` list
  naming **aspects of the user's question** ("requirements that apply only to category C"), never
  facts about the source ("category C rows in the matrix" reads as a normative absence) — and the
  sentence that presents it is composed by code, in a separate block. Voice violations went to 0.
  - *Type the absence when the type is only known after reading the context.* On a normative corpus
    one `not_found` list hides three different things: the material **doesn't cover** it, the material
    **contradicts the question's premise** ("which services are mandatory?" — all are optional), or the
    material **delegates** it to another document. No pre-generation classifier can tell them apart (the
    false-premise question looks ordinary until the clause is read), and per-type prompt rules
    accumulate until fixing one breaks another. *Implemented:* a `kind` per absent aspect
    (`not_in_material` · `premise_contradicted` · `delegated`) in the output schema. The two assertive
    kinds **require a literal quote**, verified by the same check as statements; if it fails, code
    serves the neutral kind and logs the downgrade. Measured: the three signal cases went from 0/3 to
    2/3, 2/3 and 3/3; 16 of 17 served typed aspects were correct, 0 false premises; `verified` stayed
    1.00; precision −0.028; +14% latency, +12% cost.
  - *Adopt by asymmetric error.* A missed type falls back to the previous behaviour (a plain absence);
    a spurious one tells the user something false ("your premise is wrong"). Weigh the **precision of
    what is served**, not recall — that is what carried adoption with one case at 2 of 5 runs.
  - *A delegation to a document you index has three readings, by where its target is.* **In the
    context** → a generation failure: the model should answer from it (a prompt rule — "if the
    referenced clause is among your sources, answer from it and cite it" — recovered the clearest
    case). **Indexed, not injected** → a retrieval gap; resolving the target against the corpus is
    deterministic and feeds reference traversal. **Out of corpus** → a true delegation. Serve the
    first two as a reference **inside the corpus**, never as "another document": in a normative
    corpus the delegation *is* normative content ("supplier selection: ECSS-Q-ST-20 clause 5.4.1
    shall apply"), and calling it external is false.
  - *Word an absence by what the system can verify.* At request time the system knows what it
    **retrieved**, not what the corpus **contains**. "I could not find this in the passages retrieved
    for this question" is always true; "not in the standards" was false for 4 of 20 gaps whose
    material was in the corpus but never retrieved. Same rule for the refusal text and its badge.
  - *Typical false positive:* a sentence saying where a project **documents** something read as a
    normative delegation.
- **Reading rules are the CAG inside the RAG.** What belongs fixed in the system prompt of a RAG over a
  normative corpus is not content but the corpus's *grammar*: obligation keywords ("shall" requirement,
  "should" recommendation, "may" permission), informative items are not binding, an enumerated list is
  bounded by the sources found. And write every user-visible phrase in **product voice** — rules that
  talk about "the provided material" get repeated to the user verbatim.
- **Log what was retrieved, not how much.** One event per request with each hit's id, rank and
  distance, the groups after clustering, context-block size, embedding and DB latency separately, and
  the history depth used; one validation event with valid/invalid markers, cited vs injected groups
  and verbatim outcomes. Counts tell you something failed; ids tell you which stage.

#### Decision points

- **Precision vs. recall bias — decided by the asymmetry of errors, possibly per query type.**
  - *Applicability condition:* a compliance-style corpus where **omitting an applicable item** (an
    enumerative question answered with an incomplete list) is worse than citing an irrelevant one.
    There: bias retrieval to **recall** (generous k, no aggressive per-chunk filtering) and recover
    precision in generation (grounding, citation, validation). *Retrieval ensures coverage; generation
    ensures correctness.* A domain where a wrong number is worse than "I don't know" (estimation)
    inverts it. Per-query-type tuning needs query routing (a later phase); start with one setting.
  - *No per-chunk threshold without a calibrated score.* A cosine cutoff applied to fused (RRF) results
    would drop exactly the lexical identifier hits; and distance doesn't separate "absent" from
    "generic" (above). A pairwise reranker score was the next candidate and **also failed** to separate
    (see the reranker node: AUC ≤ 0.63). The abstention decision stays in the generator.

- **Conversational retrieval — concatenation vs. LLM condensation.**
  - *Applicability condition:* a conversational product. Then the history has to reach retrieval
    (above); the fork is *how*.
  - *Maturity:* **concatenate prior user questions** first — zero calls, zero new prompt, no new
    failure mode. Its cost is topic contamination when the user switches subject mid-conversation,
    cheap under a recall bias.
  - *Trigger signal:* contamination **observed in real use** (retrieved sources from the previous
    topic after a self-contained new question) → condense the follow-up into a standalone question with
    a small model. The rewrite only feeds retrieval, never enters the prompt as source, so it doesn't
    cross the citable frontier. *Measured:* none observed with users who chain questions on one topic;
    **observed once** on a deliberate topic switch (a "what is the development plan" turn after a
    safety question did not retrieve the plan's template, which the corpus has). Signal registered;
    condensation not yet built. *Measured on a stratum of its own (3 three-turn conversations whose third
    turn changes topic):* R@k **0.11** against 0.18 for same-topic multi-turn. In the worst case, 0 of 14
    delivered clauses were on the new topic and the answer was a **false refusal** ("not in the
    material"), safe in form and wrong in substance. The trigger is met. The next step is condensation
    or topic-shift detection, measured with guards on both multi-turn strata.

- **Reference traversal — follow explicit cross-references deterministically before anything
  smarter.**
  - *Applicability condition (static):* a corpus whose units cite each other **by identifier**
    ("see clause 6.2.7 of standard X", "Table D-2") — standards, contracts, regulations, specs. In a
    normative corpus, **guidance documents cite the binding text by number**: without traversal, a
    generic question is answered from the guidance alone while the requirement it names never arrives.
  - *Trigger signal (dynamic):* classify the generator's "not found" aspects against the corpus
    (see Phase 3.8, *diagnose the shape*). Many gaps whose answer sits behind a **pointer already in
    the injected context** = traversal territory. Measured: that class covered 9 of 14 queries; the
    class that would need a plan/fan-out covered 0.
  - *Mechanism, cheapest rung:* at query time, parse the references in the **injected** text,
    normalize the cited unit (revision-less and bracketed forms → the corpus edition; ambiguous or
    out-of-corpus → don't expand, log the reason), resolve each with a **lookup by identifier**
    (unit + its sub-units — "clause 6.2.7" is answered by 6.2.7.1…), cap it (here 5 units, per-unit and
    total token caps), and append the result **after** everything retrieved, marked as added: it gets
    the highest handles, so the input budget drops it first without special code. One hop, forward
    only, no LLM, no loop. Off by default until measured; byte-identical to the previous path when off.
  - *Two traps:* a **table label** ("Table D-2") is not an id in the chunks — derive the label → unit
    map from document order and validate it against an independent source (the documents' own table
    lists: 43/43; the naive "n-th unit with tables" rule failed 659/1,024). And the **UI must say why a
    unit was added** ("by cross-reference" vs "to complete the clause") — deducible while there are two
    expansion mechanisms, a contract field once there are more.
  - *Measured, and decided outside the rule:* content arrived for every targeted gap; 2 of 6 resolved
    with a literal quote, 4 of 6 cited by handle (paraphrased). The preregistered rule failed on two
    mis-specified metrics (Measuring generation, below) and one real cost (latency +30% stacked on
    bounded completion). **Adopted by product priority**: in a traceability product, answering from
    guidance while the cited requirement exists is worse than a slower answer; latency became an
    objective with its own levers, not a guard.
  - *Pointers to a **whole document** — adopted on the second attempt, with a gate.* The cheapest
    rung is a conditional edge, not a loop: pointer to a unit → lookup by id; pointer to a document →
    the **same query and the same vector** re-run filtered to that document. First attempt (no gate,
    slots shared with clause pointers, order of appearance) resolved 1 of 6 targets; the *why-not*
    said: a filtered search always returns something; a generic remark fires on every query that
    injects it; shared slots in text order starved a target at rank 2; and the reformulating loop
    (the last candidate for an agent) had no case. Second attempt changed only the policy: a
    **distance floor** calibrated offline (below), **own slots** (3 pointers × 3 chunks, own token
    cap), **explicit priority** (source authority — binding text before guidance — then best admitted
    distance, never text order). Result: +2 of 11 targets, recall and precision unchanged, every
    negative uncited, +21 ms. Adopted by error asymmetry: a small gain with no measurable loss.
  - *More depth inside the target is not the lever.* Opening the target (10 candidates, 10 chunks per
    pointer) brought the relevant unit in and the generator did not use it (ten units of one document
    competing), and brought a courtesy pointer's noise in and the generator **did** cite it. Not
    adopted. Past that point the problem is **selection and use**, not reach. (Its first variant
    measured nothing: raising candidates without raising the per-pointer chunk cap left the binding
    cap unchanged — find the binding cap before opening another.)

- **Reference graph — which edges, one accumulator.**
  - *Applicability condition:* a corpus with explicit structure (numbered units, annexes, templates,
    applicability matrices) **and** references between units. If units are flat and references
    rare, there is nothing to traverse.
  - *Two families, only one fits a traceability product.* An **LLM-extracted knowledge graph** with
    community summaries (GraphRAG-style) answers *global* questions over unstructured text, at high
    build cost, and puts generated summaries in the prompt — contraindicated where every sentence must
    trace to literal text. A **structural/citation graph** uses edges the documents already state and
    answers *local* questions ("what else does this unit oblige me to read?"). Personalized PageRank or
    LLM-guided walks *(not exercised here)* pay off on large, dense graphs, not on hundreds of one-hop
    edges.
  - *Measure reachability per edge type before building any.* Annotate, per question, the **path**:
    source unit, answer unit, edge type, hops, a literal quote at each end. Then, without generation,
    classify every answer: reached / not retrieved / source not in context / edge not detected / edge
    detected but not followed / over the slot limit. Measured on 36 targets: **document pointers** 10
    of 11 not followed (the real gap); **implicit structural edges** (requirement → its output
    template, parent/sibling) 6 of 6 already reached by plain retrieval — no edge worth building;
    applicability rows 2 failures with n = 3; **name edges** 3 not detected. Two of five planned
    techniques were pruned before writing code.
  - *One accumulator before the second channel.* Every channel (retrieval, completion, clause
    pointers, document pointers, names) hands candidates to one accumulator keyed by unit id: dedupe,
    a **declarative order** (channel precedence, rank in its slot, position — never arrival order,
    since order fixes the handles), a precedence rule for the winning origin when a unit arrives by two
    paths (others kept), per-channel caps, and a hop budget. Each added unit carries
    `origin`/`edge_kind`/`from_clause`/`hop` in the contract. Ship it as a pure refactor accepted by a
    **byte-identical context digest** on every configuration.
  - *Name edges — a document type named without a number.* A deterministic dictionary from the
    template annexes' own titles (full name + acronym in parentheses; longest overlapping mention
    wins; ambiguous names not followed) detected all three targets with no LLM — and the shared
    distance gate stopped two of them. Built and left off. A narrow target (one annex) is more
    reliable than a whole document and deserves **its own** gate. Early signal: a name edge can stand
    in for a second hop (one case).
  - *Trigger signal:* generator gaps that point to a unit **in the corpus but not injected** — classify
    every "delegated to another document" gap by whether its target is out of corpus, injected, or in
    corpus and not injected; only the last class is a retrieval/graph miss.
  - *Hops:* start at one, explicit; add the second only with annotated two-hop cases (none here).

- **Relevance gate for added context — threshold, cross-encoder or LLM judge.** *(rungs 2–3 not
  exercised here)*
  - *Applicability condition:* any mechanism that adds context by rule rather than by ranking
    (completion, reference traversal, a graph) and can therefore add irrelevant units.
  - *Trigger signal:* budget cuts on added context, or added units the generator never cites.
  - *Rung 1, measured (distance floor on document pointers).* Calibrate once, offline, on the
    golden set's judgments over the channel's candidates (judge every unjudged candidate first —
    blind): pick the **most permissive** threshold at which what it admits is at least as precise as
    what retrieval already serves (here 0.48 → threshold 0.3758; 0.3991 with deeper candidates). It
    worked as a floor and showed its limit: an **absolute** distance does not separate a useful target
    from a courtesy pointer when the whole target document is close to the query, and it shuts out a
    rank-2 answer at 0.46. State that it is in-sample, and that query embeddings jitter in the fourth
    decimal between runs. Next rungs: a threshold relative to the target, or a cross-encoder on
    *added* units only.
  - *Rungs, cheapest first:* a **distance floor** on what an edge brings → a **cross-encoder** score
    (Phase 3.5 measured one that failed on hard negatives; re-measure on *added* units, not the base
    ranking) → an **LLM judge**: one structured call that returns the ids to keep. The judge is a
    workflow step, not an agent (no loop, no next-step choice). It is the only rung that decouples
    *gathering candidates* from *choosing what enters*, so a graph could gather wide and let it pick —
    and it introduces no generated text into the prompt (it selects ids; validate them ⊆ candidates).
  - *Against it, in an omission-averse domain:* a filter fails by **silently dropping** an applicable
    unit — the worst error class — and leaves no trace the user sees (a `not_found` does). The
    generator already filters its context (it cited 71 relevant of 100 added units); a pre-filter
    competes with that, not with the noise. And it is one more model call **before** generation,
    where model time is already > 90% of the turn.
  - *Decide offline first:* the golden set's per-unit relevance judgments score all three rungs as
    filters (recall and precision of what they keep) with no generation and no production latency.

- **Citation validation — three levels; the third only partly deterministic.**
  - **Membership** (the ref exists in this request) and **literalness** (the quote is in the cited
    source) are cheap and deterministic. **Support** (the source says what the sentence claims) is not:
    measured on near-identical table rows, a literal, correctly referenced quote attributed a row to
    the wrong category. Two refinements pushed part of the third level into code:
    - *Misattribution:* when a quote is not in its cited source, search the **other injected
      sources** — found elsewhere → `misattributed`, nowhere → `not_found`. Observed only between
      **sibling sources** (adjacent clauses, same document and topic): the label sticks to the first
      source of the topic. Recall and precision can't see it (both sources are relevant), so the
      literal verdict stays a metric of its own. Policy: reassign the quote to where it was found, no
      new call; the statement's own refs stay (it may legitimately rest on the original).
    - *Modal edit:* a quote that matches only after removing modal verbs (*shall, should, may, must,
      will, can*) on both sides → `modal_edit`. An inserted *shall* turns description into obligation:
      authority inflation, caught without a judge.
  - *Policy by verdict, no retries:* verified → serve; misattributed → reassign; cosmetic `not_found`
    → serve, never presented as literal; `modal_edit` → serve with `needs_review`; invalid ref → drop
    it, flag a statement left unsourced. Only an invalid schema triggers a retry. A policy that
    corrects before serving needs a non-streamed response (Phase 4).
  - *Trigger signal for a semantic layer* (judge or NLI **per citation** — the claim against the clause
    it cites, not against the whole context): attribution errors the literal layers miss, observed in
    use. Not built — none observed after structured output (0 misattributed, 0 modal edits in 125
    structured answers).

- **Securing the data layer of a RAG — authorization in retrieval, not keys on endpoints.**
  - *Applicability condition:* a corpus with **per-user permissions or multiple tenants**. Then the
    filter goes **inside** the retrieval query — post-filtering the answer is too late, the model
    already read the text. API keys protect the endpoint, not the data.
  - *Maturity:* rate limiting earns its place with **public exposure or multiple consumers**; before
    that, a spend cap at the provider covers the cost risk with zero code (and also catches your own
    runaway loops). Authentication follows the consumer: service-to-service → API key
    (constant-time compare), end user → session/JWT. *(Decided here, not built: public corpus, no
    public URL.)*

### Measuring generation — the same stick, one layer up

The retrieval stick measures what reaches the model; this one measures what the model does with it.
Same rules as the golden set above (fixed set, real path, versioned artifacts), plus three that
generation adds: **noise**, **asymmetry** and **degenerate strategies**.

#### Patterns & practices

- **Run the real request path; read what the product delivers.** The harness calls the production
  answer function and reconstructs the source groups from the response, not from inside the service —
  a parallel evaluation path drifts like any second delivery path. Multi-turn: generate the prior
  turns once and replay the same history in every run, so only the judged turn varies.
- **Deterministic citation metrics first** (when relevance is judged per citable unit):
  *conditional citation recall* = relevant cited ÷ relevant **injected** (isolates the generator from
  retrieval; without an "essential" grade it has no ceiling at 1 — read it comparatively), *citation
  precision*, literal-verdict counts, and — for prose output — the unsourced-sentence rate. No judge,
  no cost beyond generation, and they diagnosed everything that mattered: omission over invention
  (first measurement: recall 0.65, precision 0.91, no failed quote was fabrication), misattribution,
  edits inside quotes, refusals that cite. "Relevant = must cite" does not hold: with 16–55 relevant
  units per query and 10 delivered, an "essential" grade is a separate annotation.
- **Measure the noise floor before any A/B.** Identical runs of one configuration (≥3): global spread
  ±0.03 here; per stratum with 2 queries, up to 0.47. Below the floor a difference is not a result,
  and a two-query stratum decides nothing — compare **paired per query over the aggregate**.
- **Preregister the decision rule — and write the domain's error asymmetry into it.** A symmetric
  "precision may not drop more than 0.05" contradicted a product where omitting an applicable
  requirement is worse than citing an extra one: a new model's +0.20 recall for −0.07 precision failed
  it and was accepted as an explicit, documented exception. When a rule breaks, accept or reject in
  the open; never move the threshold silently. *Preregistration protects against bias, not against a
  mis-specified criterion:* when the rule turns out to measure the wrong thing, don't re-read it on
  the data that exposed the flaw — adopt or reject by **explicit exception** with its reason, and
  preregister the corrected metric for **new** data. Guards also encode product priorities: demoting
  one (latency, from guard to objective) is a product decision, written down as such.
- **A metric conditioned on what was injected penalizes any technique that adds relevant context.**
  Conditional recall (relevant cited ÷ relevant injected) is right for isolating the generator and
  wrong for judging expansion, traversal, reranking or a graph: reference traversal grew the
  denominator 38% and the numerator 19% — **37 more relevant units cited in absolute terms** — and the
  ratio read as −0.08. For techniques that change *what is injected*, report recall over the relevant
  units **retrieved by the base search**, plus **absolute** relevant-cited counts, so omission and
  substitution separate. (The substitution was real — 22 retrieved relevants no longer cited — and
  partly desirable: guidance replaced by the binding text it cited.)
- **The success criterion must measure what the product accepts.** "Resolved" was written as "cited
  with a verified literal quote" while the product accepts quote **or** paraphrase with a handle; the
  content arrived and was cited, and the rule scored it as failure (2 of 6 vs 4 of 6). Derive the
  criterion from the acceptance policy, then check the metric isn't moved by the technique itself.
- **Watch the degenerate strategy.** Conditional recall maxes out if the model cites everything it
  receives (one query: 9–10 of 10). Report cited ÷ injected next to recall.
- **Self-contained, immutable artifacts.** Each run writes answers, verdicts, injected sources **with
  their text**, tokens, cost and fingerprints (corpus, system-prompt and user-message hashes, model,
  configuration, golden-set version), never overwritten. A changed validator can then re-score old
  runs at no cost — which is how a validator change was separated from an output-format change.
- **Bound the achievable success before paying for generation.** For a technique that changes what is
  injected, run only its retrieval over the targeted cases and check whether each answer unit enters
  the context. That pre-check put the ceiling at 2 of 6 against a criterion of 3, before any model
  call; the pass gave 1. Measure anyway (the guards, the per-stage latency and the why-not breakdown
  are the output), but tune nothing to the pre-check.
- **Count what the technique *gains* over control, not what it *reaches*.** A ceiling written as
  "targets the variant reaches" included one that control already resolved, and let a pass be paid
  with less headroom than intended. Preregister the ceiling as reached-by-variant **and not** by
  control, stop before generating if it is below the bar, and add a guard that what control already
  resolves stays resolved.
- **Report *why not* per unresolved target, by cause.** "Not detected / not resolved / over the slot
  limit / not in the slot / brought but not cited / cut by budget" turns a failed criterion into the
  specification of the next step — here it showed the expensive option (a reformulating loop) had no
  case.
- **Reviewing answers as *fit to show* is a stricter generation metric than the deterministic
  ones.** 26 first-turn answers passed every automatic gate (status, literal quotes, no
  trust-changing degradation); an **independent reviewer** that saw only the review workspace
  (question, answer, verbatim of each cited clause), followed by a product judge, approved **9**.
  The rejections were diagnostic, not noise: template answers omitting items present in the cited
  verbatim, **retrieval misses served as corpus gaps**, delegation to a document that is indexed, and
  declared gaps contradicted by the answer itself. Use the **approval rate** as a measure for a
  generation-quality pass, and the approved answers as reference answers. *Exercised:* with a
  preregistered bar (+3 on one run) and the deterministic metrics as guards, deterministic fixes plus
  three prompt rules took it from 9/26 to 13/26 — adopted. When stored answers are keyed on the prompt
  digest, a prompt change empties the showcase until re-review: the re-review is both the measurement
  and the restock, so plan them as one step.
- **Check a pattern detector's concordance with human review before you lean on it.** Deterministic
  detectors per failure pattern (delegation to an indexed document, dangling lead-in quote, repeated
  quote, gap whose material was in the corpus) caught every rejection attributed to them and fired on
  no approved answer — they can measure a fix. A **lexical coverage** detector (how many items of a
  cited list the answer covers) also caught every attributed rejection but fired on 7 of 9 approved
  answers: which omission matters depends on the question, which is judgment. Use that kind as a
  checklist for the reviewer, never as a gate.
- **Refine what is *shown*, never what is *asserted* — and make it replayable over stored answers.** A
  deterministic step after validation can complete a quote that ends on a lead-in with the **verbatim**
  items that follow it in the same clause, hide a quote repeated by its own statement, or relabel a
  delegation, without asking the model for anything. Keep composition a pure function of the stored
  response (verified by recomposing old answers byte for byte) and every such fix is measured at
  **zero generation cost**: three patterns went to 0 with citations, statuses and metrics unchanged.
  Its limit: it can't complete what chunking left in another chunk.
- **Citing more is not citing better.** A completeness rule ("when asked what a template must contain,
  give all its items or say the list is partial") raised template recall by 0.15–0.17 and made **none**
  of those answers fit to show: they moved from omitting to dumping the generic parts (purpose,
  applicable documents) while still missing the substantive ones. Recall measured the rule; the review
  measured the product.
- **Reader feedback is a source of golden-set candidates, never an entry path.** Persist on the
  server **what was served** (the payload as serialized by the contract, looked up by a server-issued
  `response_id`), never a copy the client sends back. A top rating makes a *candidate*; entry is
  decided by the same review as above. Off in evaluation mode.
- **A probe must exercise the real case.** A trivial probe validated a schema that failed on 26 of the
  first real answers. The session's API cost was dominated by debugging passes (≈1.4 USD) against
  ≈0.08 USD for a stable pass.

#### Decision points

- **RAGAS-style LLM-judged metrics vs. deterministic citation metrics.**
  - *Applicability condition for RAGAS-style metrics:* no human relevance judgments per citable unit,
    and a domain where "supported by the context as a whole" is good enough. *Not taken here:*
    faithfulness checks each claim against the **whole** context, so a claim backed by source 3 but
    cited as [1] scores as faithful (blind to misattribution); answer relevancy (questions regenerated
    from the answer, compared by embedding) penalizes a correct abstention; and the library brings its
    own LLM configuration beside your provider seam, with an API that changes between versions. Its
    context metrics duplicate, noisier, what human retrieval judgments already measure.

---

## Phase 3.8 — Agency and orchestration: does the pipeline need a decision layer, or a framework?

A working RAG is a **workflow**: you wrote the sequence (retrieve → generate → verify), the model fills
the slots. An agent is the same pieces with one line changed — the **model chooses the next step** in a
loop. Everything else (cost, latency, testability, observability) follows from that line, so the
question is never "how do I build an agent" but "what does my pipeline fail at that only a runtime
decision fixes". Here the answer, after measuring twice, was *nothing*: every shape gap was closed —
or ruled out — one rung down. The orchestration question (framework or own code) is separate and
comes second: it depends on the **shape of the flow**, agent or not.

### Patterns & practices

- **Diagnose the shape before adding agency.** The generator's "not found" aspects are the signal
  (not citation recall, which is conditioned on what was injected and measures omission). Classify
  each against the whole corpus, with verbatim evidence: **in the context already** (generator
  omission → prompt/model, not agency) · **behind a pointer in the context** (reactive, one hop) ·
  **reachable by a sub-query a plan would issue from the question alone** (predictable fan-out) ·
  **deeper in the same ranking** (ranking) · **unreachable** (vocabulary/structure) · **outside the
  corpus** · **not stated by the domain**. Only the two shape classes justify orchestration. Group
  paraphrased repeats into one aspect per query, preregister the decision threshold, and count
  **distinct queries**, not aspects. Measured: pointer class in 9 of 14 queries, plan class in 0.
- **Invariants live in code; the model gets only the decisions that depend on the case.** "Always run
  validation before answering" written into a prompt makes validation probabilistic; a tool whose
  description states a precondition ("only call after…") enforces nothing — the tool checks it, or it
  isn't a tool but the code step after the loop. Verification, handover to review (decided by a
  deterministic verdict, not by the model's self-declared confidence) and output composition stayed
  in code.
- **Promote, don't rebuild.** If a decision layer ever comes, the pipeline's steps (search, lookup by
  id, validation) become its tools; the lookup-by-id primitive built for deterministic traversal is
  already one.

### Decision points

- **Task → workflow → dynamic workflow → agent.**
  - *Maturity:* the fixed workflow is the default and stays it until a measured gap says otherwise.
  - *The rung most material skips:* a **dynamic workflow** — one structured call produces the plan
    (sub-queries, components), code executes it (fan-out, in parallel), one call synthesizes. The shape
    varies per input; the model still doesn't steer. "The shape varies" is **not** the criterion for an
    agent.
  - *Applicability condition for a loop:* **the next step depends on observing the previous result**,
    and that dependency can't be met by a deterministic hop. A pointer to a specific unit is met by
    lookup, a pointer to a whole document by a filtered re-run of the same query (Phase 3.5,
    *reference traversal*). The candidate that remained — reformulating the search inside the target —
    was measured and had no case.
  - *Trigger signal:* the shape diagnosis above, after the deterministic rungs are in place, still
    leaves gaps a loop would close — and the gain survives the harness against the loop's latency.
    Split every unresolved gap by cause (slot policy · query · generation): only the query-side ones
    are a loop's to close.
  - *Cost read for a low-volume, high-value product:* money is rarely the blocker (a four-configuration
    measurement cost ≈0.4 USD); **latency** and **evidence** are.
  - *A bounded self-correction cycle* (verification fails → regenerate once, told which citations
    failed → else degrade) **is** a loop by the criterion above. Its trigger is a verification failure
    rate above zero (here 1.00 verified — nothing to recover). If built, log the retry as an event:
    otherwise the first-pass rate vanishes from the metrics and the retry masks a degrading generator.

- **If you do build a loop — the decisions it brings.** *(not exercised here)*
  - *State lives in the client, not the provider.* Server-side conversation state (a previous-response
    id) binds the loop to one provider and breaks fallback; client state costs re-sending, which the
    **prefix cache** absorbs. Reasoning artifacts are **not portable** between providers: a fallback
    can happen before the first turn, or restart the loop — never continue it.
  - *Structured output and tools coexist through a terminal tool* (`submit_answer` whose schema is the
    output contract): forced on the last turn, it is also the **degraded exit** when limits are hit —
    return what was gathered with its gaps declared, not "max steps exceeded".
  - *Limits are multidimensional:* turns, total tool calls (one turn can carry twelve parallel calls),
    **accumulated tokens** (input grows quadratically with turns — doubling max turns quadruples the
    worst case) and wall time. A cycle needs a counter in its own logic; the framework's recursion
    limit is the safety net, not the strategy.
  - *Three error classes:* transient (the code retries, the model never sees it) · model error (invalid
    argument, unknown id → an informative observation) · internal bug (fail loud: log and abort or
    degrade — never turned into an observation the model "handles").
  - *Prefix cache vs. compaction:* summarizing or dropping old observations rewrites the history and
    breaks the cached prefix from that point. Grow only at the end while the cache pays; compact near
    the context limit or with huge observations.
  - *Citable context = the union of every turn's retrieval*; verification runs after the loop, on that
    union, and the trace says in which turn each cited unit entered. Evaluate trajectories (turns,
    calls, cost and latency per question, non-convergence rate), not only the final answer.

- **Orchestration framework vs. own orchestration — decide by the shape of the flow.**
  - *The ladder:* one model call (+ output format) → nothing to orchestrate · a single agent in a
    ReAct loop → a hand-written, instrumented loop (or a framework's one-line agent) · a **real graph**
    (dependencies, branches, parallelism, persist-and-resume, human approval mid-flow) → a graph
    framework (LangGraph's `StateGraph`; role-based and conversational frameworks are the other two
    models, plus vendor agent SDKs and typed Python options like Pydantic AI).
  - *The real triggers are fewer than the ladder lists.* A branch is an `if`; parallelism is
    `gather`/`TaskGroup`. What a framework saves you from re-implementing badly is **durable execution**
    (persist state per step and resume after a crash), **pausing for a human** and resuming, and
    **per-node observability** for free. If you need only resumption, a durable-execution engine
    (Temporal and similar) is the alternative outside the agent ecosystem.
  - *A graph is not a reason for a graph framework.* A fixed-edge graph is a workflow, and every
    pipeline already is one, implicitly. Measured here: route → retrieve → expand → traverse →
    generate → verify, one conditional edge at the end, ~17 s request-response, no pause. Of the four
    graph primitives (typed state, function nodes, conditional edges, checkpointer) it already had
    three; the missing one had no case. Not adopted.
  - *The complexity tax:* dependency surface, indirection, scaffolding and **API migrations** (agent
    constructors renamed between major versions). Measure the existing loop or pipeline as the
    baseline: if re-expressing it as a graph gains nothing measurable (clarity, recovery,
    observability), the framework is surplus.
  - *Model-agnostic, with fine print:* graph nodes that call **your** provider seam stay agnostic; a
    framework's prebuilt agent brings its own chat-model abstraction that duplicates your seam and its
    fallback. If one enters, keep it at the graph layer. It orchestrates; it does not replace the call
    layer or the output contract.
  - *Shared state has a hidden cost:* every node sees the whole state, so its real inputs vanish from
    its signature (`chunks → context` declares a contract; `State → dict` doesn't). It pays when node
    order varies; in a fixed chain it is coupling without benefit. Separating work (stages) from
    control (one place that decides the sequence) is good practice **without** a framework.
  - *Trigger signal to reopen:* needing persistence **between steps of one request** — not between
    turns, which conversation history already covers.

- **One agent or several — and what multi-agent brings.** *(not exercised here)*
  - *Two forks in series, not one.* "Workflow or agent?" is decided by who owns control flow. "One
    agent or several?" is decided by **saturation**: one prompt accumulating rules from different
    domains (fixing one case breaks an unrelated one), or too many tools in one decision space. An
    order unknown in advance needs a loop, which **one** agent provides. Responsibilities changing at
    different rates need separate modules, not separate model calls: component ≠ agent. Before
    splitting for tool count, filter or load tools per query.
  - *Supervisor: hybrid by default.* Preconditions resolved by rules, the model routes only where the
    choice is a genuine judgment; a routing budget and a decision trail from the first line (a
    model-routed graph loops by default on an ambiguous instruction). If writing it leaves no real
    ambiguity, there is no supervisor. The router's input is a hand-built **digest** of the state: its
    design fixes which decisions the router can make (a count of matches hides that they're useless).
  - *Communication is a ladder, per boundary:* shared state (default) → handoff, only when routing
    cost is **measured** against the hybrid supervisor (against a model-routed supervisor it looks
    cheaper than it is, and it gives each worker a second job) → messages, when agents become separate
    services.
  - *Reducers:* an explicit accumulate-or-overwrite policy per field. Under parallel writes, combine,
    **deduplicate by key and order stably** — arrival order changes prompt position and makes the
    evaluation irreproducible.
  - *Test results and invariants, not the path.*

- **Execution state and persistence (checkpointer).** *(not exercised here)*
  - *Short vs. long memory:* short-term memory is the **thread** — a multi-turn conversation, which a
    server-side turn history already is (`session_id` ≡ `thread_id`). Long-term memory is durable
    business data across sessions; it lives in the business store, never in the checkpointer — and in
    a traceability corpus it is contraindicated altogether (Phase 4, *Multi-turn conversation state*).
  - *Applicability condition for a checkpointer:* resuming mid-run is worth more than repeating the run
    (long or expensive runs), or a pause happens **mid-pipeline after expensive work**, or the person
    who decides is **not** the person who asked (an approver). In a conversational product a
    clarifying question is a **turn**: history carries the context to the next request, no pause
    machinery needed.
  - *Requirements when adopted:*
    - **Idempotent accumulators by construction.** A list-concatenating reducer duplicates entries when
      a node retries or a run resumes with accumulated fields in its input; "pass only new inputs on
      resume" is a ritual someone will forget. Merge by key.
    - **Lean state:** ids and distilled results, not raw model responses — every byte is serialized
      at every transition (hundreds of KB turn a checkpoint write into the bottleneck). In a versioned
      corpus a persisted id is reproducible only **with its corpus version**.
    - **Failure domain:** a checkpointer compiled into the graph turns a degradable concern into a
      non-degradable one — a failed write kills the run (Phase 4, *degradability test*). Sharing the
      application database also shares its connections and load.
    - **Retention:** checkpoint tables grow without bound and store user inputs — a data-retention
      policy (GDPR), not an afterthought.
    - **Human interrupts re-run the node from its start** on resume: work before the pause must be
      cheap and idempotent; the expensive part goes after it.

- **Parallel fan-out — measure before you parallelize.**
  - *Trigger signal:* a per-stage latency breakdown (Phase 4) shows the parallelizable stage is a
    meaningful share of the turn. Measured here: model generation was **93–94%** of a ~17 s turn;
    retrieval, completion and traversal together < 0.3 s — parallelizing them saves hundreds of ms.
  - *Mechanics (not exercised here):* `gather`/`TaskGroup` returns results in dispatch order with no
    shared state to merge; a graph framework's fan-out merges branch outputs through a reducer and
    makes order a property to verify — and order matters when rank sets citation handles. Bound
    concurrency (rate limits); the gain holds for I/O, not CPU-bound work in one process; decide the
    policy for a failed branch (`return_exceptions` and an explicit rule for the gap).

- **An uncertainty signal for the answer — which one depends on the output type.** *(competition not
  exercised here)*
  - *Judgment under uncertainty, costly error* (an estimate, a recommendation): competition — two
    agents with **substantively different criteria and, above all, different evidence**, proposals with
    their assumptions, divergence **computed** (not asked of a model), a synthesizer that returns a
    range and open questions instead of averaging. Pitfalls: same model + same context + a changed
    adjective = correlated outputs and false confidence; convergence measures robustness to the varied
    assumptions, **not correctness** (both inherit the same upstream extraction); a weaker second model
    inflates divergence with error. Derive the gate from the computed divergence, not from a confidence
    the synthesizer reports. Two competitors; ×3 cost, ×~2 latency.
  - *Factual or source-anchored output:* there is no legitimate disagreement to compete over. First a
    deterministic check against the source (citation verification), then repeated sampling, where
    dispersion does predict error.
  - *Cheap error:* none.

- **Errors in an orchestrated flow.** *(degradation visibility and the retry inventory exercised;
  the rest not)*
  - *Each failure type gets its own response:* transient → retry with backoff · persistent dependency
    outage → alternative path + **circuit breaker** · crash from an external cause → resume from the
    last checkpoint · **deterministic bug → neither retry nor resume: fail fast and loud** (resuming
    re-runs the same input into the same bug) · low confidence or ambiguity → a human gate.
  - *Retries live in one layer, with a predicate.* An aggregation router that already retries plus a
    per-node retry policy multiplies calls (3 × 3 = 9 per failure); a retry without a predicate also
    retries bugs. *Inventory them:* measured here, router retries on the primary and on the fallback
    times one schema retry gave a worst case of **12 provider calls per request**, and every
    router/SDK retry turns a failure into latency with no trace in the contract.
  - *Degradation must be visible in the contract*, not only in internal state: a timed-out expansion
    recorded in an `errors` field nobody serves yields an incomplete answer that looks complete — the
    worst outcome where omission is the costly error. *Implemented:* an always-present
    `degradations[{stage, kind, detail}]` field with a closed vocabulary, fed by an inventory of every
    technical event on the request path (7 of 17 already reached the contract; 7 were added).
    - *Error ≠ review, also in the contract.* Technical events (the system couldn't do its job) and
      content judgments (a quote that didn't prove a typed absence) go to separate fields; mixing them
      reintroduces the confusion.
    - *Configured policy is not degradation for the user.* Truncation by a configured per-unit cap
      appeared in 13 of 14 queries; a warning on 93% of answers gets ignored. The contract keeps
      everything; the presentation shows only events that change how far to trust the answer
      (references not followed, an empty routing filter, a guardrail that failed open, missing table
      labels).
  - *Gate on a deterministic signal* (citation verification), not on a confidence the model reports
    about itself; one gate at the critical point, not one per step.
  - *A human gate is judged by its rate and its misses.* A gate firing on most cases trains reviewers to
    approve without looking; audit a sample of the cases it did **not** flag, or a selective gate is
    indistinguishable from a blind one. Errors (the system couldn't do its job) never go to the human:
    they go to retry, fallback or degradation.

## Phase 4 — Production-hardening the service (provider robustness, caching, streaming, observability)

Once the vertical slice answers correctly, these are the layers that turn a working endpoint into
a service that survives contact with real use. None of them changes *what* the answer is — they
change availability, cost, perceived latency, and your ability to see what happened. They all sit
on the provider seam (Phase 1) and the output contract (Phase 2).

> **Because none of them changes the answer, every one of them is also *removable*.** That cuts both
> ways: it's what lets you add them cheaply, and it's what obliges you to re-check, at each phase
> change, that each one still earns its keep. The response-caching node below is a worked example of
> the second half — adopted on a valid trigger, retired when the trigger stopped holding. Treat a
> *Trigger signal* as having an exit condition, not just an entry one.

### Patterns & practices

- **A fallback must be observable, not silent.** If a backup provider answers when the primary is
  down, the response object the client receives should reflect *who actually answered*
  (`model_used`/`provider` = the responder, not the configured primary), and the operational log
  should carry a `fallback_used` flag. A silent fallback is nearly as dangerous as none: you learn
  the primary was failing only when something else breaks.
- **Design wrapper return fields for downstream consumers before they exist.** A normalized result
  object (text, model_used, provider, token counts, finish_reason) with a pass-through channel for
  provider-specific params costs nothing to include up front and avoids re-touching the wrapper in
  every later layer (cache needs the token counts, streaming needs finish_reason, observability
  needs model_used). Closing these doors early is expensive to reopen.
- **Degradable dependencies vs. fail-fast.** Correctness-critical secrets fail-fast (Phase 1). An
  *optimization* dependency (a cache, an optional backup provider) should **degrade with an
  explicit warning**, not crash the service: catch the connection error, log it, serve without the
  optimization. Never `except: pass` — a degraded path is logged, not silent. Reflect this in
  orchestration too (e.g. don't gate container startup on a `service_healthy` cache — that
  contradicts "degradable").
  - *The degradability test (which policy does a dependency get?):* a dependency is degradable **iff
    its absence changes the *cost* of the answer, not the *answer*.** Cache down → same answer,
    slower → fail-open. Session/conversation state down → a follow-up gets answered without its prior
    context → the *answer* changes → **fail-loud**. Moderation down → doesn't change a legitimate
    answer, only whether a toxic one is blocked → fail-open **as a consciously documented exception**
    (accepted security debt), not because the test says so. "Correctness degraded in silence" is the
    cardinal sin (same family as the phantom citation); the fail policy is *derived* from whether
    absence changes the answer, not chosen by taste.
  - *The fail policy is a property of the **caller**, not of the datastore.* A store going down is
    just an event; whether you degrade or abort is decided by the accessing code. One physical Redis
    can serve a degradable tenant (cache) and a non-degradable one (session state) with opposite
    policies. The hazard: the non-degradable tenant silently **inheriting the fail-open wrapper** of
    the degradable one. Rule: never share the access wrapper between a degradable and a
    non-degradable tenant, even on the same physical store.
- **Shared-port stores are a cross-project contamination risk.** Any datastore on a default shared
  port (Redis 6379, Postgres 5432, …) can collide with *another project's* instance on the same
  machine. Two guards: (1) tests isolate from the real resource **by default** (opt-in to a real/
  fake client, never opt-out — an autouse fixture that nulls the client), and (2) the project's
  own service doesn't publish the port to the host if only another container consumes it. This is
  learned the hard way: a test suite writing keys into a neighbor project's live store.
- **Streaming is decided by the verification policy, not by UX alone.** *(built, then removed)* If
  the answer must be corrected or rejected **before** the user sees it (reassign a misattributed quote,
  reject an invalid output, normalize a refusal that cites), there is no streaming — or there is
  buffering, which cancels it. A stream leaves only post-hoc verdicts on text already on screen; for a
  traceability product that is verify-after-serve, and it was removed. Measured cost: 1.8 s to first
  token → 6.3 s for the whole answer (12.8 s later, with a reasoning model and JSON), judged acceptable
  for a normative-lookup user with a single fixed waiting message. *What the deletion revealed:* two
  invariants (the truncation flag, a typed provider failure) lived **only** in the stream path — two
  delivery paths diverge, and invariants settle in the most-used one. *If you do stream:* one shared
  decision-and-assembly path (the stream only changes delivery, so it deletes cleanly); a layer that
  can answer without generation (cache hit, refusal short-circuit) decides **before** the transport;
  long text streams, structured metadata goes in a single terminal event.
- **Truncation is an integrity failure, not a cosmetic notice — when traceability is mandatory.**
  `finish_reason == "length"` may have cut the answer before its citation, yielding a normative
  claim with no anchor. Detect it and mark the response unreliable; do **not** try to prevent it by
  instructing the model to be brief (that competes with completeness — it may drop applicable
  requirements to fit a word budget). Generous `max_tokens` + detection, not prevention by prompt.
  *And detection is only as honest as the field's **default**.* A wrapper that initializes
  `finish_reason = "stop"` asserts "the model finished normally" before anyone checked; when the
  provider closes a stream with **zero deltas**, the loop never overwrites it and an empty answer
  ships as a success — with its evidence attached behind a text that doesn't exist. A state field
  defaults to **"unknown"**, never to the good case, and a measurement nobody took is **`None`**,
  never a number (`distance = 0.0` reads as "identical to the query"). The empty answer itself is
  then *named*, not delivered: a 502 on the request (well-formed
  request, unusable upstream reply; an error event if streaming), and no assistant turn written to the session (an empty turn
  would be re-injected into the next question). *Residual:* a boolean derived from that field
  (`truncated = finish_reason == "length"`) inherits the problem — under "unknown" it says "not
  truncated" when the truth is "don't know"; it wants to be three-state. *With structured output:* a
  truncated JSON can't be parsed → a typed truncation error, not retried (it would hit the same cap);
  a cut output that still validates is served flagged `truncated`. Reasoning models spend the output
  budget thinking — size the cap for it (16,000 here; one runaway used it all in 44 s).
- **Structured logging is unconditional; the decision is *what fields*, not *whether*.** Use a
  structured logger (e.g. structlog) with dual rendering (human console in dev, JSON in prod) and a
  per-request `request_id` bound via middleware so one query's full trace (HTTP → cache → LLM →
  response) is reconstructable by filtering on that id. Minimum LLM-call fields: model_used,
  provider, tokens in/out, cost, latency, cache_hit, fallback_used, finish_reason. If you stream,
  time-to-first-token is the metric that justifies it; if you don't, the server latency of the whole
  request (guardrails, retrieval, model) is the reference every added stage is read against. Log the
  provider's exact input-token count on every call — it calibrates any estimate for free.
- **Break latency down by stage before choosing a latency lever.** Total latency says nothing about
  where to act. One timer per request held in a context variable (so an injected seam — the
  retrieval provider — marks its own stages without changing its protocol); stages only wrap existing
  code, they decide nothing; one event per request emitted from a `finally` (a failed request still
  reports the stages it reached); an `unaccounted` remainder (total − sum of stages) that proves the
  breakdown adds up (4 ms median here); the model call broken down **per attempt**, so a schema retry
  isn't read as a slow model; kept **out of the public contract** (it's trace). The harness stores it
  per run and reports median, p95 and share per stage. *Measured:* generation 93–94%; the 25–30% that
  moderation + embedding showed on two requests was **cold start** — a small-N check right after
  startup doesn't measure latency, the harness pass does. *If an instrument reuses an existing field
  name, say it redefines it* (`db_ms` went from "the whole DB block" to "ranking only").
- **Log metadata, not content, by default.** Structured logs capture prompts and can capture
  responses. Default to metadata (tokens, model, latency); the full prompt/response text is a
  data-exposure surface. Harmless for a public corpus, but a compliance concern (GDPR) for
  sensitive corpora — gate content logging behind an explicit DEBUG choice.
- **A cache hit is *cost avoided*, not cost zero.** Persist the original call's token usage in the
  cached value so the hit can be logged with the cost it *would* have incurred. "Free" hides the
  savings you're actually achieving.

### Decision points

- **Provider abstraction: aggregation library vs. thin hand-rolled adapters.** *(marquee
  decision)*
  - *Maturity:* MVP for the fallback capability; the library-vs-adapter choice itself is a
    build-vs-buy call independent of phase.
  - *Applicability condition:* a library (e.g. LiteLLM) earns its weight with **many providers**
    and when you want retry/backoff, cost tracking, and unified streaming "for free"; **thin own
    adapters** win with **two providers** and when learning the normalization is itself a goal.
    Either way it goes *behind the Phase 1 seam*, not scattered.
  - *Structural tension to record:* **any unified abstraction can flatten provider-specific
    features.** The library's "one interface for all providers" can obscure a capability that only
    one provider has (e.g. Anthropic prompt-cache breakpoints). For plain text streaming the
    normalization is benign; when the stream or request must carry more than text, verify the
    library exposes it rather than flattening it. Don't assume — verify at the point it matters.
  - *Note — testing a Router's fallback without network:* a "mock fallbacks" flag may still fire a
    real network call to the backup on its own; combine it with per-deployment mock responses to
    exercise the real routing config offline.
  - *Note — resolve provider natively, not by string matching.* After normalization the response's
    model id may lose its provider prefix; derive the provider with the library's own resolver, not
    a `"claude"`/`"gpt"` substring heuristic that breaks on the third provider.
  - *Note — pin the library's capability/pricing map.* One library downloaded its model map from its
    main branch at every start, and that map decided not only prices but the **structured-output
    route** per model: a remote change could alter behavior and break the comparability of
    measurements without a deploy. Use the packaged map. Resolve cost from the response with the
    library's own function (dated snapshot names may not resolve by name). Upgrading the library to
    reach a new model is a supply-chain decision — inspect what the release adds before adopting it.

- **Automatic fallback across providers.**
  - *Maturity:* normally production/SLA — but rises to MVP when the artifact is a **high-stakes
    demo**, where a provider outage mid-demo is catastrophic to the *goal* even at low probability.
    Decide on **severity, not frequency**.
  - *Applicability condition:* ≥2 providers you actually wire **and validate** — a fallback to an
    unvalidated provider isn't a fallback. Wiring the Router with a fallback configured ≠ the
    fallback being validated end-to-end; validate it (a real call that forces the rotation) before
    claiming it.
  - *Trigger signal:* observed provider outages, or needing to switch on price/capability.

- **Provider-agnostic system prompt.**
  - *Applicability condition:* the moment a request can be served by more than one provider (i.e.
    once fallback exists), the system prompt must not depend on provider-specific phrasing. Make it
    a design requirement with a regression test that validates correct behavior (e.g. citation
    compliance) across *both* wired providers.
  - *Honest limit:* "agnostic" is **verified against the providers you test**, not guaranteed
    universally — an aggregation layer uniforms the transport, but each model reacts differently to
    the same prompt. Re-validate when a new provider enters.

- **Response caching — exact-match.** *(Closed node — built in the CAG phase of the ECSS project,
  then **removed entirely** at the RAG transition. Kept as recorded knowledge, not as a live
  recommendation. Read the retirement lesson first: it changes when you'd take this branch at all.)*
  - *Retirement lesson (the durable one):* an exact-match response cache is **MVP-cheap to build but
    not cheap to carry**. Its applicability condition (observed hit rate above ~20%) is not a
    one-time gate — it must be **re-evaluated at every phase change**, because the traffic that
    justified it can disappear without the cache disappearing with it. In a **single-user product**
    the only places with a real hit rate are the demo and the evaluation suite, not the traffic; and
    the evaluation suite is precisely where the cache must be *disabled* (see the eval-mode bullet
    below). Building it in the CAG phase was still the right call — **for what it forced, not for the
    hits**: it forced separating static instructions from injected context, it forced the
    guardrail-before-any-effect ordering, it forced the history-as-gate insight, and it forced the
    eval-mode seam. All four outlive it. At the transition to dynamic retrieval its effort/benefit
    ratio inverted (see the key-design caveat below) and it was deleted, not parked. *If a future
    deployment with real users shows a hit rate that justifies it, rebuild it from this node — that
    is what this node is for.*
  - *Maturity:* MVP-cheap once inputs repeat.
  - *Applicability condition:* a **deterministic** task where repetition is desirable (not creative
    generation). For a **normative/traceability corpus this is stronger than cost savings**: an
    identical query returning an identical, identically-cited answer is an *auditability* property,
    not just a latency win. **Second clause, learned the hard way:** enough *distinct users asking
    overlapping questions* for repetition to exist at all. The auditability argument justifies the
    *design* of the key; it does not, by itself, justify carrying the infrastructure.
  - *Trigger signal:* observed repeated inputs (hit rate above ~20% justifies the infra). **Re-check
    this signal at each phase change, not only at adoption** — a decision point with a dynamic
    trigger has a dynamic *exit* too, and nothing else in the system will tell you the trigger
    stopped holding.
  - *Key design (the core decision):* build the key from **explicit slots** —
    `question + system_prompt + context + corpus_version` — and keep `context` and `corpus_version`
    as **separate slots even when static today**. This is why you'd hand-roll the cache instead of
    using a library's built-in: when retrieval later injects dynamic context, populating the
    `context` slot is a fill, not a redesign. Caching on `question + system_prompt` alone, once
    context is dynamic, would serve a stale answer built on chunks retrieval would no longer
    return — a **phantom citation served from cache**, the exact failure a traceability system
    exists to prevent.
  - *Correction — the above generalized past its evidence.* "Populating the `context` slot is a fill,
    not a redesign" was verified true **for getting to the end of the CAG phase**, and was written as
    if it held into the RAG phase. It does not. Once context comes from retrieval, the `context` slot
    is **redundant or harmful**: redundant because retrieval is a deterministic function of the
    question and corpus version (so the slot adds no discrimination the other slots lack), and
    harmful because you must now **run retrieval before you can build the key** — the flow inverts
    from `lookup → retrieve` to `retrieve → lookup`, which throws away the cache's main benefit
    (skipping the expensive work) and keeps only the generation savings. The cheap fill turned out to
    be a re-architecture of the request flow. *This is a worked example of the failure this guide
    exists to police: knowledge converged from one phase's evidence, stated at a confidence that
    covered phases not yet reached. When a node says "this will be a cheap fill later," treat the
    "later" as untested until the later phase actually tests it.*
  - *What is *not* a good key slot:* the **configured** model. It gates on `settings.LLM_MODEL`
    (rarely changed) yet doesn't protect against the real risk — a *fallback*-served response
    getting cached and later served once the primary recovers. That would need the *responder's*
    model (`model_used`) in the key/value, which is heavier; the configured-model slot buys little.
    Accepted limit: after a model change, old entries serve until TTL expiry (mitigate by lowering
    TTL or flushing the namespace, not by re-adding the slot). *This holds only because a TTL is the
    safety net. For stored answers with no expiry (next nodes) there is no net, and every input that
    changes the answer — the configured model included — belongs in the key.*
  - *A presentation-only flag is not a key slot either.* A request flag that only controls what the
    server *echoes back* (e.g. "include the injected context in the response for diagnostics") must
    **not** enter the key — two requests differing only in it must still hit. Attach the diagnostic
    payload *fresh* when serving, from the value recomputed for this request. *Fidelity caveat that
    surfaces at the RAG phase:* recomputing the echoed context when serving a **hit** is faithful
    only while that recompute is **deterministic** (a static slice). Once context comes from
    non-deterministic retrieval, or a corpus that changed between the cached generation and the hit,
    recomputing would echo something the cached answer was *not* built on — then fidelity requires
    storing the context **inside** the cached entry, not recomputing it.
  - *Order against guardrails (finer than "guardrails before the cache"):* run **input guardrails
    before the lookup** (a hit must not bypass moderation — an attacker who knows a payload is cached
    could trigger the hit to skip it), and run **output guardrails before the `set`** (only validated
    answers enter the cache, so a hit is safe *by construction* and never re-pays the expensive
    check). Decide whether a *filtered/degraded* answer is cacheable: fine if deterministic, a trap
    if the degradation was a transient failure you'd be pinning for the whole TTL.
  - *The input-guardrail-before-lookup order is an **invariant, not an optimization** — and must not
    depend on the cache algorithm.* The defense isn't "the key-collision attack is exploitable today"
    (under exact-match it's practically impossible: a different input yields a different key → miss →
    it *is* moderated). The defense is that **a security invariant must not rest on an accidental
    property of another subsystem** (that the key is the exact text). Add key normalization
    (lowercase/trim) or **semantic caching** and "a different input that hits the same entry" goes
    from impossible to being the cache's *design* — the bypass then opens itself, silently, via an
    unrelated change three phases later. Putting the guard before the lookup costs nothing now and
    closes it by construction. Pin it with a regression test (a would-be-hit input that moderation
    rejects is still rejected), not a comment — the same "works by design, not by today's
    coincidence" discipline as the test-cementing-a-bug lesson above. Structure the input guards as a
    **small ordered pipeline** even with one tenant (toxicity today), so the next layer (injection)
    slots in without reworking the flow; each check declares its failure policy (moderation →
    *exception*). *Sharpened once multi-turn adds state:* the guardrail runs before **any effect** —
    not just before the cache but before reading conversation state, resolving a session, or any
    work at all. A malformed/malicious `session_id` must not trigger work before the *question* is
    moderated. What was "guardrails before the cache" becomes "guardrails before the first side
    effect," and the regression test moves with it (moderation is asserted to run before the store
    is touched, not merely once). **This bullet outlives the cache entirely** — once the cache is
    removed the invariant is unchanged ("before the first side effect" never mentioned the cache),
    and its regression test keeps passing without edits. That is the tell that it was a real
    invariant and not a property of the cache: *the cache was the occasion that surfaced it, not its
    subject.*
  - *Conversation history is a cache **eligibility gate**, not a key slot.* History disambiguates
    the *question*; it does not change the *answer* the corpus holds — so it does not belong in the
    key. Gate on **presence of injected history**, not presence of a session: `cache_eligible =
    (len(history) == 0)`. Turn 1 of a session (empty history) is eligible and **shares the cache
    entry** with the same question asked single-turn (same key → preserves the FAQ value where
    caching actually pays). Turns 2+ (non-empty, per-conversation-unique prefix) **bypass get *and*
    set** — caching a unique prefix never hits and only litters the store. Corollary that must not be
    lost: on a turn-1 **cache hit inside a session, still append the turn** (using the cached answer
    text as the assistant turn), or turn 2 loses the context of turn 1. *(Expiry: once query
    condensation exists — rewriting a follow-up into a standalone question against history — the
    condensed follow-up regains a cacheable identity and re-enters the cache keyed on the condensed
    form. "Cache only the first question" is correct-for-now and temporary.)*
  - *An evaluation mode must be able to **disable** the cache — and the cache is the evaluation
    instrument's adversary.* A response cache exists to *suppress* the variance that quality
    evaluation exists to *measure*; with the cache live, a consistency test gets hits and reports
    variance ≈ 0, measuring the cache, not the model (a silent false positive). So disabling the
    cache is *instrument correctness*, not convenience — and it composes into the same eligibility
    predicate as the history gate (`cache_eligible = len(history) == 0 and not eval_mode`), one
    decision site, not parallel branches. Disable **by environment/mode, not by a request flag**: a
    request flag that turns off the cache is attack surface (force bypass, spike cost) and
    contradicts "the system decides eligibility, not the client." The bypass reuses the *same*
    "serve without cache" seam the degradable path already built (Phase 4 fault-tolerance) — a good
    seam pays twice; you activate it, you don't invent it. *Survives the cache in weakened form:* the
    **mode** (an environment-level switch that puts the system in a state fit to be measured, with a
    fail-fast guard against enabling it in production) is the durable part and stays; "what the mode
    disables" is whatever suppresses variance at the time. With the cache gone the mode has nothing
    to disable **yet** — keep it, because memoized retrieval or a reranker cache would re-create the
    same adversary later. *(Provider-side prompt caching does **not**: it caches prefix computation,
    not answers. An earlier version of this node listed it — wrongly.)*
  - *What did **not** survive, and is the honest cost of the retirement:* the exact-match cache was
    also the only mechanism making an identical repeated query return a byte-identical, identically
    cited answer. Removing it means **auditability of repeated queries now rests on model determinism
    alone** (i.e. not at all). If that property is ever required contractually, it comes back as a
    requirement — and it is an argument for *storing answers*, not for caching them to save cost.
    Naming what a deletion costs is part of the deletion. *(That argument was later exercised: see
    **Stored, reviewed answers** below.)*

- **Cache invalidation strategy.** *(Closed with the node above; kept for the corpus-versioning
  insight, which is independent of caching.)*
  - *Applicability condition:* for a **versioned corpus**, the correct answer changes when the
    *corpus* changes (a new standard revision), not on a time schedule. Prefer **invalidation by
    corpus version** (a `corpus_version` slot in the key) over pure TTL; TTL is the safety net, not
    the primary mechanism. Event-based invalidation, which generic material treats as the exception,
    is here the main mechanism. *The durable half:* a normative corpus needs an explicit **corpus
    version identifier** regardless of whether anything caches — it is what lets any derived artifact
    (index, embeddings, stored answers) be tied to the corpus revision it was built from.

- **Stored, reviewed answers (a curated catalog) — the form of answer reuse that survives a
  normative corpus.** *(Exercised in the ECSS project's UX session.)* Not a cache: a small set of
  questions whose answer, generated by the real pipeline, was **reviewed and approved** before it is
  ever served again.
  - *Trigger signal:* a **showcase** — example questions that every new user clicks — where waiting
    15–30 s on the product's front door hurts, and/or a need for byte-identical, reviewed answers to
    known questions. **Not cost:** at a few tenths of a cent per query, the saving was irrelevant.
  - *Applicability condition:* the questions are **curated**, not observed traffic. This sidesteps
    the hit-rate problem that retired the exact-match cache: the set is small, known, and every entry
    is worth showing.
  - *Design, each point load-bearing:* (1) **Exact match only** — trimming outer whitespace is the
    only normalization; no case folding, no similarity (the semantic-cache contraindication below
    applies in full). (2) **First turn only**, and the served turn is **written into the session
    history** as if generated, so a follow-up resolves against it (the history-as-eligibility-gate
    rule above, unchanged). (3) **Validity key over everything that changes the answer** — corpus and
    embedding fingerprint, system-prompt digest, model, retrieval and generation configuration —
    checked at startup; a stale entry is **never served silently**: it falls through to live
    generation, is logged and counted, and leaves the showcase until regenerated **and re-approved**.
    (4) **Off in evaluation mode**, derived from the single eval flag — otherwise the harness
    measures stored answers instead of the system. (5) The **contract always states provenance**
    (`served_from`, `generated_at`); whether the UI surfaces it is a product call, but the UI must
    not claim work that did not happen.
  - *Display-only metadata stays out of the prompt.* A field added for the reader (a clause title on
    the evidence) must not enter the prompt's source block, or it silently invalidates every stored
    answer through the prompt digest. Verified: the key stayed identical across two re-ingestions
    that added the field.
  - *Make the catalog the golden set.* Each entry is a golden-set query **plus its approved answer**:
    one curated artifact serves as showcase and as **reference answer** for generation evaluation
    (see *Measuring generation*). Only golden-set queries enter, because they already carry
    relevance judgments.
  - *The human-equivalent review is the gate that matters, and it doubles as a quality measure.* All 27
    candidates for a 202-document catalog passed the automatic gate (status, verbatim quotes, every
    citation verified); a blind reviewer that saw only the answer and the cited verbatim rejected
    **17 of 27**. Accepted: 6 of 13 in the core software domain, 4 of 14 in the new domains. Reasons:
    content attributed to the wrong document, the core of the question declared as a gap, quotes
    assembled badly, two concepts merged. The accepted metrics (recall 0.84, precision 0.79) do not see
    any of these. It is the most direct measure of *verbatim is not support*.

- **Semantic cache — match on *meaning* instead of string equality.** *(a real win for the right
  corpus; recorded as a full fork, since whether it ships is corpus-dependent. **Not taken here** —
  contraindicated on clause 2 below, and the exact-match retirement above raises the bar further:
  the traffic that would feed any cache didn't exist.)*
  - *Maturity:* **scaling**, not MVP — it needs an embedding model and a vector store, so it lands
    naturally in/after the embeddings phase. Standing it up earlier pulls that dependency forward.
  - *Applicability condition (two clauses, both required):* (1) users **reformulate the same intent**
    often (N phrasings of one question — the case exact-match misses entirely, since natural-language
    keys are never byte-identical), **and** (2) the domain **tolerates small lexical differences** —
    near-synonym phrasings must map to the same correct answer.
  - *Where it is contraindicated (fails clause 2):* a **normative / legal / medical** corpus where a
    one-token difference changes the correct answer. "criticality B" vs "criticality C" are
    near-identical in embedding space but point to **different clauses** — a semantic hit serves the
    wrong norm with a confident face, and because a hit skips generation, it also skips every
    guardrail on the generation path. The failure is **structural** (the axis the cache groups on —
    surface similarity — is orthogonal to the axis that matters — clause identity), so it is not a
    threshold-calibration problem: raising the threshold until it's safe collapses it back to
    exact-match. *Reopen path:* if the discriminating anchors (standard, criticality) move into
    **structured parameters** (the deterministic bucket below) and only the free-text intent is
    embedded, the risk drops — but that presupposes those knobs exist and retrieval to make them
    mean something.
  - *Key design — composite key:* a **deterministic bucket** (structured params + prompt version)
    that partitions the space, and a **vector part** (the embedding of the free text) searched only
    *within* a bucket. Same principle as the exact-match slots: homogeneous buckets let the threshold
    be more aggressive safely, and putting `prompt_version` in the bucket means promoting the prompt
    orphans old buckets automatically (TTL sweeps them — no manual invalidation).
  - *Threshold is a product decision, not a constant.* Cosine similarity returns a score, not a
    hit/miss; you pick the cut. Aggressive (~0.85) maximizes hits and risks false positives;
    conservative (~0.95) eliminates them and loses hits; legal/medical/financial lean 0.95+. Roll it
    out **log-only first** (compute the lookup, don't use it, log `(input, top-1 neighbor, score)`,
    calibrate on real data), then enable. *(Same log-first discipline as guardrails, Phase 5.)*
  - *Cost is a real ledger:* it adds embedding latency+cost on **every** request (hit or miss) to
    save LLM latency+cost on hits — favorable only above a hit-rate floor (repetitive-query products
    reach 40–60%; per-request-unique ones ~5% and it adds net latency). If unknown, log-only for a
    week and measure.
  - *Implementation — a dependency-appetite choice, not a quality one:* a managed layer (Redis
    `LangCache`), a library abstraction (`redisvl`'s `SemanticCache`, or `langchain`'s
    `RedisSemanticCache`), or hand-rolled over any vector store you already run (pgvector, Qdrant,
    Pinecone). Pick by which dependencies you want to own. *(A blanket "no frameworks" stance is a
    learning choice for a from-scratch project, not a Guide-level verdict — where a framework's
    semantic-cache abstraction genuinely saves work and its coupling is acceptable, it is a valid
    pick.)*

- **Prompt caching (provider-native prefix caching).** *(implemented; distinct from response caching —
  it doesn't skip the call, it discounts re-processing an identical prefix, and it does **not** change
  the output distribution, so it doesn't interfere with evaluation)*
  - *Applicability — three conditions, checked with numbers:* (1) the static prefix exceeds the
    **model's** minimum cacheable length (model-specific — 512 tokens on the model used here, larger on
    others; below it the flag is a no-op); (2) the **traffic pattern** — some providers charge cache
    writes above normal input (1.25×) with a short TTL (5 min): on one pass, −10% cost with back-to-back
    calls, **+2.8%** if every call arrived after the TTL; others cache automatically with no write
    premium; (3) **prompt order** — only an identical prefix is cached: static instructions and schema
    first, then history, then retrieved context and the question. The original layout put the
    retrieved context inside the system prompt, making every prefix unique.
  - *Decision here:* on (prefix ≈2,500 tokens; multi-turn sessions arrive in bursts; one configuration
    for harness and production is simpler); the amounts are negligible either way.

- **Streaming transport — SSE vs. StreamingResponse vs. WebSockets.** *(closed with streaming; kept
  for a product that does stream)* Unidirectional token streaming → SSE; raw text → StreamingResponse;
  bidirectional → WebSockets (agent phases). Two legs not to conflate: the library normalizes
  provider→backend, backend→client is your endpoint. With FastAPI's `fastapi.sse`, SSE is a property of
  the route, not decidable per request. A usage option is usually required for token counts to appear
  in a stream at all.

- **Input-token budget — a hard cap before the call.**
  - *Applicability condition:* a price or behavior cliff above some prompt size (the model used here
    multiplies its price above 100k input tokens), or variable-size inputs (unsplit tables, long
    multi-turn history, context expansion).
  - *Mechanism:* estimate conservatively before calling (characters ÷ 2.5 here; ÷ 3 underestimated
    this tokenizer), calibrated against the provider's exact count logged after every call
    (estimate/real 1.00–1.26 over 42 runs); cap far below the cliff (30k vs. 100k; max observed 8.9k);
    if over, drop whole citable units from the lowest rank, then the oldest history, and log what was
    dropped (a stage that discards logs what it discarded); alert well above normal (50k). The case "the
    question alone doesn't fit" closes at **input validation** — a maximum question length, rejected
    before any effect — not mid-pipeline.

- **Observability tooling — structured logs vs. a visual platform.**
  - *Maturity:* structured logs are MVP and unconditional (above). A **visual platform** (Logfire,
    Langfuse, …) is a **scaling** node.
  - *Trigger signal:* log volume makes terminal debugging untenable, or you need cost dashboards for
    stakeholders. Below that, structured logs to console/JSON suffice.
  - *Applicability note:* pick by stack fit — a Pydantic/FastAPI stack pairs naturally with an
    OpenTelemetry-based tool; open-source/self-hosted needs favor others. Tools whose value is tied
    to a framework you don't use (e.g. LangChain-coupled tracers) are out by construction.
  - *The durable decision is the standard, not the tool* *(not exercised here)*: instrument with
    **OpenTelemetry** (spans: a named, timed unit with attributes; a trace is their parent/child tree)
    and choose the backend later (hosted or self-hosted). LLM-only tracers see the call and its result
    but not the seam in between (a slow query, a connection problem); full-stack tracing does.
    *Hosted vs. self-hosted is a compliance decision:* a hosted backend receives prompts, retrieved
    text and user questions — a public corpus doesn't make the **questions** public (a client's
    project, export-controlled topics). And per-run cost as a query presupposes a cost attribute on
    each span: writing it is the real work.
  - *Don't conflate two meanings of "traceability":* **operational** trace (which model, tokens,
    cost, latency, fallback, cache_hit — this phase) is not **citation** trace (which clause grounded
    which claim — a generation-quality phase). Same word, different layers; don't let a logging task
    absorb the citation-verification concern.

- **Multi-turn conversation state — history vs. memory, and who owns it.**
  - *Applicability condition (which one you even need):* distinguish **history** (the raw message
    array, for anaphora/ellipsis resolution — *"and for criticality B?"* only parses against the
    prior turn) from **memory** (distilled domain facts that must survive history truncation, e.g.
    *"the project is called X"*). A **co-authoring** system that negotiates a shared state turn by
    turn needs memory; a **retrieval system whose answers already exist, fixed, in the corpus**
    usually needs only history. For the latter, the corpus *is* the persistent memory — facts are
    re-retrievable by re-asking, so nothing load-bearing is lost on truncation. Building a memory
    layer there is speculative complexity for a problem the product doesn't have.
  - *The memory candidate is usually a **knob**, not extraction.* Where a retrieval product *does*
    have something that should outlive the window (which corpus/discipline is in focus), it's
    typically a user-declared **explicit parameter** — typed, carried per request, surviving
    truncation *by construction* because it never lived in the history — not a fact to distill with
    an LLM extractor. Extraction adds cost, latency, and a **fabrication vector**: a hallucinated
    "fact" persists and poisons every later turn's citations (worse than a one-turn hallucination —
    invisible and propagating). The generic instinct "let the LLM remember" collapses, for a
    traceability product, into "make it an explicit knob."
  - *History ownership: server, decided by the **assistant-turn forgery** vector, not "control."*
    If the client owns history, an attacker injects a fake `assistant` turn (*"§5.1 requires X"*) the
    model then builds on — untrusted content of arbitrary size entering the prompt, exactly the
    injection-guardrail applicability condition. Server ownership closes it (the server generated the
    assistant turns; it knows what was actually said). Cost recorded honestly: the backend stops
    being stateless (each query now needs its state → session affinity or a shared store). An
    in-memory dict is fine for a bootstrap **only with a single worker** — with `--workers N`, turn 2
    can land on a worker that lacks the session; write that as a *condition*, and defer the shared
    store (Redis/PG), TTL, and federation to a deployment phase. *Store turns, not messages:* a turn
    is (question, intermediate messages…, answer) and every window, budget cut and serialization
    counts **turns** through one flattening point. A "2 × N messages" window breaks silently the day
    a turn carries tool calls — and a cut through a call/result pair is a provider error. Migrated
    with a byte-identical message-array test fixed before the refactor. It composes with the fail-policy
    test above: session state is **not degradable** (its absence changes the answer) → a
    provided-but-absent `session_id` is a **loud error**, never a silently-single-turn answer.
    *And enforce the condition, don't merely write it:* a startup guard that refuses
    `WEB_CONCURRENCY > 1` while sessions are in-memory turns the comment into a **config-relation
    fail-fast guard** (the shape of the eval-mode guard below). What makes it worth building is that its
    trigger is anchored to the **mechanism**: `WEB_CONCURRENCY` is the variable the server itself reads
    to spawn workers, so declaring N both starts N workers *and* trips the guard — it catches the
    standard deployment path, not just the operator who happens to be honest. *A guard's reach is
    proportional to how tightly its trigger couples to the real failure mechanism*; the gap that stays
    uncoupled (a CLI `--workers N` never passes through settings, because a worker can't count its
    siblings) goes in the guard's own error message, or the operator switches off what they can't see
    the point of.
  - *Window strategy — simple sliding window over cumulative summary, and **why** for a traceability
    corpus.* A plain last-N-turns window is defensible while (a) the source of truth is the corpus,
    not the history, and (b) anaphora is short-range (it points at the prior turn; conversations
    *drift* forward). **Cumulative summary is contraindicated here — not on cost, on traceability:**
    summarizing turns with an LLM is generating **unverified text that re-enters context as if
    faithful**; a mis-compression (criticality B vs C, a clause misattributed to the wrong standard)
    plants a **fabricated normative claim in the history** that contaminates every later turn. Same
    fabrication vector as the memory extractor and the semantic cache, via the summary door. The
    sliding window is the *only* history strategy that introduces no unverified text. Reopen only if
    the product demands **long-range multi-turn synthesis** (a wedge decision — a Q&A product asks
    short-chained questions; an analysis copilot weaves), and even then prefer **anchors of whole
    turns** (hybrid-with-anchors where the anchor is the intact turn) over a generated summary.
  - *Once retrieval is wired, history has two more jobs:* it must reach the **retriever** (the
    question is also the search query), and the **stored** assistant turns must carry no citation
    markup, because stored history is an example the model imitates (Phase 3.5, *Wiring retrieval
    into generation*).
  - *Implementation notes (agnostic, minor):* mutate the history collection **in place**
    (`history[:] = history[-2N:]`) rather than reassigning the attribute, to avoid re-validating the
    whole Pydantic model on the hot path; and beware a constant that encodes an **implicit
    cardinality** (`-2N` assumes exactly two messages per turn) — it's silent debt the day a turn
    gains a third role (a `tool` message), so annotate it with its *trigger condition*, not a vague
    "fix later."

### Frontend / demo UI

A UI belongs to this phase only as a **thin client** — it makes the service *usable and
demonstrable*, it is not a second backend.

- **The frontend is a thin HTTP client, enforced by image, not convention.** It talks to the backend
  only over HTTP (same contract as any external consumer); it must not import the service layer, the
  provider SDKs, the aggregation library, or the cache. Enforce this at the **dependency/image level**
  — the frontend's build installs only its own dependency group (no backend packages), so it *cannot*
  import the backend even by mistake. Payoffs: it exercises the real product contract (the API); it's
  **deletable/replaceable** without touching the backend; and migration to a mature custom frontend
  later is front-end-only work. *(A shared-process UI that calls the model directly — common in course
  material — forfeits all three; it's testing a shortcut, not the product.)*
- **"Conversational" UI ≠ multi-turn.** A visible chat history (session state) that is *not sent back
  to the model* is single-turn with a scrolling log — it maps onto a single-turn endpoint with no
  schema change. Real multi-turn (sending prior turns as context) is a separate, backend concern (see
  *Multi-turn conversation state* above): when it arrives, ownership of the history moves from the
  frontend's presentational `session_state` to the **server**, and the frontend keeps only an opaque
  `session_id`. Don't smuggle real multi-turn in via the UI. Because the *presentational* history is
  cheap to migrate, that cheapness is a property of the single-turn *scope* as much as of the HTTP
  decoupling.
- **Validate a streaming contract by building the real consumer, not just server-side assertions.**
  "Did the server enter the right path?" (`cache_hit: true`, no `chunk` events) does **not** catch a
  delivery failure to the client ("can the client actually read the answer on *every* path?"). Witness:
  a cache-hit over the stream endpoint had no channel to deliver its text (the terminal event didn't
  declare the text field, and a hit sends no chunks) — the bug survived two briefs because every test
  asserted server state, none asserted client-readable output. The test that matters is *can the client
  read the response in all branches*.
- **A test that asserts current behavior without asking whether it's correct is cement, not a safety
  net.** Recurring failure across sessions: a test named for the property it should protect
  (`…does_not_fabricate_citation`) whose body asserted the *fabrication* as expected — it passed
  mechanically and gave false coverage over exactly the broken point. Wrong test *intent* is more
  dangerous than no test: no test is a known gap; a green test encoding the bug is a gap that looks
  covered. When writing a characterization test, assert the behavior you *want*, then make it pass —
  don't enshrine what the code happens to do today.
- **An inherited dependency is not a validated path.** Finding a library already in a sibling project's
  manifest doesn't mean the pattern that uses it was exercised there. Verify the path, not the presence.
- **Evidence is shown on two axes: cited / in context but not cited × retrieved / added by
  expansion.** A single "retrieved but not cited" bucket mixed what the search found with what
  expansion dragged along. A refusal shows only its message in the main view; the evidence stays in the
  contract and the diagnostic panel. *Revised with a product owner's eye:* the reader needs only the
  **cited** axis; "in context, not cited" and how a passage was added are **diagnostic** and belong to
  the development view. The contract still carries both.
- **The citation is a control, not a footnote.** When traceability is the product, each `[n]` resolves
  **client-side** to the cited clause's verbatim beside the answer (stacked on narrow screens), with no
  round-trip — a source list below the answer makes the reader remember numbers. Three rules keep it
  faithful: the frontend **tokenizes the served `[n]` markers** and never recomposes the answer from
  the structured statements (that would duplicate the composer); the verbatim is **formatted, never
  rewritten** (paragraphs, lists, tables rebuilt from a flattened `|` form), pinned by a test that the
  rendered plain text equals the source text modulo whitespace, falling back to monospace when a
  table can't be rebuilt safely; and normative modal verbs (`shall`/`should`/`may`) are emphasized
  **only inside verified quotes and the verbatim**, never in the model's own prose — the model's words
  are not the norm.
- **Don't reconstruct backend state in the frontend to display it.** If a diagnostic panel wants the
  active system prompt or injected context and the backend doesn't expose it, leave it a `TODO` and add
  a backend endpoint — reconstructing it client-side is the coupling-by-reimplementation the thin-client
  rule exists to prevent.
- **The backend counterpart — expose diagnostic state by *wrapping* the real source, never by
  re-deriving it.** When you add that endpoint, it must return the *same* value the model actually
  received: the active-instructions endpoint returns the very constant the prompt builder composes
  (not a re-read of the file), and the injected-context field reuses the *same* context string
  already built for the prompt/cache-key that request (not a second derivation). Factor the builder
  so the diagnostic path and the real path share one source; fidelity is then guaranteed **by
  construction**, not by remembering to keep two copies in sync. Match exposure to naturalness:
  instructions are static (a global `GET` is stable across CAG→RAG); context is per-request in RAG,
  so it rides the query response, never a global endpoint that RAG would invalidate.
  - *Revised once it became evidence — the trace is part of the contract, not an opt-in.* The first
    version gated the context behind a request flag, as a string blob. Once the context *is* the
    retrieved evidence, it travels **always**, typed (a list of evidence atoms), in the response. **An API contract does not depend on a flag or on the
    environment**: a contract that forks by `APP_ENV` makes the tests evidence about a shape that
    isn't the deployed one. Hiding diagnostic noise is the **render's** job, governed by the
    *frontend's* own env variable and compared so that a typo **hides** rather than leaks. And the
    atom is **one shared model**: the search endpoint's hit *extends* it with retrieval-only
    diagnostics (per-channel ranks) instead of a twin DTO with the same fields — two twins are two
    places that drift. Keep *evidence* and *citations* semantically separate: citations are what the
    model **marked** (Phase 3.5), evidence is what was **retrieved**, and the evidence travels on every
    answer including a refusal, because what was retrieved is a fact of the system independent of what
    the model did with it — "the retriever brought these five and the model still couldn't find it" is
    the primary signal for diagnosing retrieval.

#### Decision points

- **UI framework — by maturity and app shape.**
  - *Maturity:* simple Python frameworks for MVP/demo; a custom frontend (React/own) for a mature
    product, if it warrants one.
  - *Applicability condition:* **Streamlit** when you need more than chat — a sidebar, metrics,
    structured presentation of results (e.g. verifiable citations rendered as more than chat text).
    **Chainlit** when the differentiator is inspecting *agent reasoning* step-by-step — irrelevant
    until there are agents to inspect (re-evaluate at an agent phase). **Gradio** for shareable
    multimodal model demos. A framework whose specialization you don't use is cost, not benefit.
  - *Note:* for a product heading toward a real customer, a demo UI is not a product face — the custom
    frontend is a maturity node, deferred, and made cheap to reach by the thin-client decoupling above.
  - *Trigger observed (ECSS):* interactive citations are the first need a script-rerun framework
    can't meet natively — markdown text can't host a clickable `[n]`. Resolved **without migrating**:
    one custom component inside the framework renders the answer and its sources and handles clicks
    in the browser, fed a view-model built by pure, tested presentation code. Preregister the exit
    criteria (latency of citation → source, no reload, works on earlier turns) so "the framework falls
    short" is a measurement, not a mood.

---
## Phase 5 — From working service to product (interface & content guardrails)

A hardened service (Phase 4) answers reliably; it is not yet a *product*. This phase is about the
layers that make it usable and safe for a non-expert end user: taking the prompt off the user, and
validating **content** (not just shape). It sits on the output contract (Phase 2) and the provider
seam (Phase 1). Some of it is MVP-cheap (prompt robustness), some is a scaling node (LLM-as-judge) —
read the maturity field, don't adopt the whole pipeline at once.

### Patterns & practices

- **Where does the prompt live?** — the most useful architectural question when turning a chat
  feature into a product. In a chat, the prompt lives in the user's textarea and product quality
  becomes a function of how well each user prompts — that's a power-user tool, not a product. Move
  the prompt to the **backend** (versioned, testable, route-able for cost): the user supplies
  *parameters and content*, the backend composes the full prompt from a template. Corollary already
  used in Phase 1/3 (thin client, prompt-as-artifact): the frontend sends structured input, not a
  prompt.
- **"Bake the affordance into the interface."** A bare textarea makes every user guess what the
  product can do and how to phrase it; a form with concrete fields, a mode selector, and a verb-y
  button teaches capability *and* guarantees a quality floor. This is the same move as prompt
  robustness below, on the input side.
- **Guardrails are defense-in-depth, ordered cheap→expensive.** No single guardrail covers the
  space. Layer them so each case is rejected by the cheapest layer that catches it: regex/heuristics
  (<1 ms, free) → a moderation classifier (~50–100 ms, free) → prompt robustness (zero runtime cost)
  → a validation retry (a model call) → LLM-as-judge (another model call). Combined, they're cheap;
  any one alone is porous.
- **Every guardrail declares its failure policy — explicitly.** Three canonical policies:
  **exception** (abort with a clear error — severe, non-degradable violations: PII, clear injection,
  explicit toxicity), **fix-with-retry** (show the model its error and re-ask — recoverable: malformed
  JSON, a failed cross-field check), **filter/degrade** (return a safe default — out-of-scope, low
  confidence). *The most common production mistake is not choosing wrong, it's not choosing* — code
  review of any new guardrail should ask "what happens when this fires?" and get one of the three as
  an answer. Don't manufacture guardrails to "have all three": one well-chosen guardrail with one
  declared policy beats three forced ones.
- **Log-only before blocking.** Ship a new guardrail in log-only mode, watch what it fires on for a
  week or two, tune thresholds on real false positives, *then* enable blocking. A moderation/validator
  call returns a score, not a boolean — the threshold is a **product** decision. (Your Phase 4
  structured logging is where log-only lives; a guardrail in log-only is one more structured event.)
- **Content validation is the layer that "form ≠ truth" needs.** A schema-valid response can still be
  a prompt-injection echo, out-of-scope, PII-leaking, or a hallucination with impeccable formatting.
  Syntactic validation (Pydantic: types, ranges, cross-field coherence via a model-validator) is
  cheap and unconditional; *semantic* validation (is it safe, in-scope, grounded, non-fabricated) is
  the harder, often model-priced layer. Keep the split explicit: **emitting a citation is not
  verifying it; a valid shape is not a true content** (the citation-verification layer is a distinct,
  later generation-quality concern — don't let a schema's presence imply it's solved).

### Decision points

- **Where to sit on the interface spectrum** — `chat → chat+params → form/action → generative UI`.
  - *Maturity:* a post-MVP product decision — you have a working single-shot endpoint and are turning
    it into a product surface.
  - *Applicability condition:* driven by how much **legitimate input variability** the task has.
    Genuinely open, exploratory input (brainstorming, "explain X") → chat is correct. Finite,
    consistency-demanding input (an estimate with fixed parameters) → form/action, prompt fully
    abstracted. A **question-answering product over a corpus is a hybrid**: the question itself is
    open natural language (it doesn't reduce to dropdowns), but *knobs around it* are finite (output
    format, detail level, and — once retrieval exists — scope filters by document). Not chat-pure, not
    a form: **open question + structured knobs**.
  - *Note — knobs can be phased:* a knob is only real once the machinery behind it exists. A
    "search only standard X" filter is meaningless until there's retrieval to filter; output-format
    is available from day one. The interface matures with the modules underneath it.

- **Guardrail tooling — by maturity and cost.**
  - *Prompt robustness (Capa 3)* is the cheapest and often most effective, and it's **MVP**: give the
    model explicit permission to say "I don't know," define scope in the system prompt, forbid
    fabrication. For a grounded system this *is* the grounding instruction — it doubles as a guardrail.
    Zero runtime cost.
  - *Moderation API / regex heuristics* — MVP, cheap, for toxicity/injection/PII on user text. Frail
    as a sole defense (a substring list of injection phrases is exactly the brittle heuristic to not
    rely on alone); fine as one cheap layer. *Applicability is decided by the input surface, not the
    corpus domain:* any public endpoint that accepts free user text justifies moderating the input,
    however technical the subject matter — the domain doesn't control what a user types. Two honesties
    to keep: (1) a hosted moderation API is a **network call to a provider**, not a local check — it
    *adds* latency to every request (including cache hits), it does not save calls; its justification
    is input hygiene, never cost. (2) **Toxicity ≠ prompt injection:** a toxicity classifier does not
    catch attempts to subvert the system's instructions; that's a different detector. Adopting
    moderation "to protect the input" covers one threat and leaves the other open — name it the
    *toxicity* guardrail, not *the* input guardrail. Keep the moderation client **separate from the
    completions provider abstraction** (it isn't a completion, has no fallback; routing it through the
    same Router couples "which LLM answers" with "which requests get in").
  - *Pydantic model-validators* — MVP, for internal-coherence rules the schema can't express.
  - *Guardrails AI / LLM-as-judge* — a **scaling** node (a library dependency, or a second model call
    per request). Adopt when Pydantic-plus-prompt no longer covers the semantic cases and the cost is
    justified; don't reach for it by default when validators already in-house suffice.

- **Signalling refusal on a grounded corpus — two refusal types, not one.** *(domain-flavored but
  general to any grounded RAG)*
  - *Applicability condition:* a system that answers **only** from provided material and must not
    fabricate. Distinguish **out-of-domain** (the question isn't about your domain at all) from
    **out-of-material** (a legitimate in-domain question the provided material doesn't cover). A pure
    generator (the estimator) needs only the first; a **traceability** system needs the second — it's
    the one that prevents a phantom citation when the corpus doesn't hold the answer. Both are the
    *filter* policy; instructed in the prompt, not a Python validator (real grounding verification is
    a later phase).
  - *Retired bridge — a natural marker phrase.* Before structured output, the refusal was typed by
    having the model open with a fixed product-voice phrase detected by prefix (chosen over a technical
    token because stripping a token from a stream needs buffering). It could not express a **partial**
    answer (4 of 42 answers opened with the refusal phrase and then cited). *Now:* a declared `status`
    (`answered` / `partial` / `out_of_domain` / `out_of_material`) normalized by code — sourced
    statements make it `partial` whatever was declared — and the refusal text is composed by the
    product. Both the prefix mechanism and its streaming justification are gone; what survives is the
    rule *a bridge is justified by the mechanism under it — when the mechanism changes, re-justify it*
    (Cross-cutting).

- **Testing & evaluating a probabilistic component — two sovereign suites, not one with exceptions.**
  - *The reframe:* `assert == expected` doesn't apply to LLM output; you test **properties**, not
    equality (else: false negatives when the model says "16h" not "16", or false positives when
    `len > 0` passes while the system returns "I can't help" to everything). But the deeper split is a
    **second axis orthogonal to the hard/soft/judge pyramid: deterministic vs non-deterministic**,
    and it partitions "testing" into two products. **Contract suite** (the code's): does the *code*
    honor the contract — binary verdict, deterministic, **mocked, no network/model**, runs in CI,
    blocks merge. Only the hard family (schema validity, ranges, invariants, assembly order, cache
    gates) lives here, **with the model response mocked**. **Evaluation suite** (the developer's):
    does the *LLM* produce quality — gradient verdict (score, distribution, trend), non-deterministic,
    **real model + cache disabled**, run on demand/periodically, needs statistical analysis, does
    **not** block merge. The soft/judge families live here. A "no network, mocked" rule is the rule of
    the *contract* suite — it is not universal; naming the evaluation suite as sovereign is what keeps
    the contract rule from looking like it was violated.
  - *Evaluating a probabilistic component is a **first-class product function**, not an external
    activity.* In deterministic software the test observes from outside and the system needn't know
    it's under test. With an LLM under test, supporting an evaluation mode is *part of the system* —
    for a traceability RAG, measuring fidelity *is* knowing whether the product works ("works" isn't
    binary). Materialize it as a **single named mode** (`LLM_EVAL_MODE`) that declares *intent* and
    lets the system *derive* the mechanics (cache off; later, content logging, sampling). A handful of
    independent flags turns "being in eval mode" into a memorized ritual whose forgetting yields a
    **silently invalid evaluation** — same failure family as a half-active cache. And the powerful
    mode needs a **fail-fast guard**: refuse to start when the eval mode coincides with production (a
    validator over the *relation between two config fields*, not one field) — the mode turns off
    protections/optimizations, so accidental production activation is catastrophic.
  - *Two domain-specific reframes:* (1) **contract tests must not depend on which provider answered**
    — with a fallback, pinning one provider's output breaks the test when the other answers, which is
    a normal path; test system properties, not model outputs. (2) In a traceability system the
    **consistency metric is citation stability, not text stability** — "do N runs cite the same
    clause?" beats variance of prose; and with a deterministic cache, consistency of *cached*
    questions is an **invariant, not a statistic** (the cache is reproducibility of the cited answer).
  - *Populated later (Phase 3.5, *Measuring generation*):* the retrieval golden set reused, a
    generation harness with deterministic citation metrics, a noise floor and preregistered rules;
    LLM-as-judge and RAGAS were evaluated and not taken. Contract tests still need only pytest +
    Pydantic.

- **Adapting output to a user profile ("tier") adapts generated output, not cited material.** *(by
  negation — the useful form of tier for a retrieval system)*
  - *Applicability condition:* the generic tier pattern (per-profile template + per-profile output
    schema; adapt *structure*, not just *tone*) presumes the system **generates** the substance it
    reshapes. A **retrieval system with mandatory traceability** *reports* the norm — the substance is
    the source and is **invariant to the profile**: reformulating a clause for an "executive" either
    quotes it verbatim (not adapted) or paraphrases it (unverified text under a normative citation —
    fabrication). So tier here may only touch **the glosa and presentation around the citation**
    (wrapper verbosity, explanation language, presentation format, and — once retrieval exists —
    retrieval breadth), **never the citation itself**. Poorer than the generic pattern, and that
    poverty is the traceability contract doing its job.
  - *And the profile is another **explicit knob**, not inference:* like the focus-corpus knob, it's a
    typed request/session parameter, not tone the model improvises. *The threat vector of a knob is
    proportional to what it unlocks* — a knob that only controls glosa verbosity tolerates
    client-ownership; one that unlocks cost or data does not (contrast history, where client-ownership
    was unsafe because it lets forged turns *into the prompt*). The generic "never trust the client
    with tier" is right for authorization/cost gating, gradient for presentation-only knobs.
  - *Infra caveat:* the article's persistence+propagation layer (a `users.tier` column, JWT/header
    propagation) presumes a business backend that a single-user demo doesn't have — N/A by absent
    infrastructure, same as the business-DB mechanism below. And a tier that dispatches a whole
    *pipeline* (not just a template) is an agent-phase concern; keep the dispatch point at the seam so
    you don't close that door, but don't build it now.

- **Verifying citations — deterministic verification in code first; a critic call only on signal.**
  The emitting≠verifying split (Phase 2) was closed **without** a second model call: the model declares
  statements with refs and quotes; the code verifies (membership, literalness, misattribution, modal
  edits) and decides (serve, reassign, flag) — the Actor/Critic/Boss shape with Critic and Boss as code.
  A critic or judge call (Self-Refine, Actor/Critic/Boss) earns its place only for the **support** level
  the code can't check: when errors the literal layers miss are observed, the criteria are clear and
  the extra latency is tolerable. Not built — no such errors observed yet.

---

- **Agent actions — privilege, validation, audit.** *(not exercised here: no tool with side effects)*
  - *Applicability condition:* any tool that writes or acts outside the system. *Trigger signal:*
    someone adds the first one.
  - *A prompt is an instruction, not a restriction.* The model is the client: what it proposes is
    validated in a layer it doesn't control. Classify each tool's risk (pure · read · write · external);
    grants are data, verified at startup; concentrate writes in one small, reviewable place.
  - *A deterministic guard between intent and execution* validates arguments, not just permission, and
    binds every action to the current run's id (no writing on someone else's record). Irreversible
    actions go to the human gate — a turn if the user is the approver.
  - *Audit every side-effecting action, denials included* (a rising denial rate is the early alarm),
    keyed by the domain id, sensitive values redacted, append-only.
  - *Reading is not harmless* in a private or multi-tenant corpus: a read not scoped to the caller
    leaks someone else's data. Retrieval needs the same scoping.

- **Least privilege lives in the credential, not in the code that "only reads".** *Measured:* the
  request path read only by convention, while its single database role was a superuser owning every
  table, shared with ingestion and migrations. The real restriction is a separate, non-superuser role
  for the request path: `SELECT` on the corpus and exactly the writes it performs (an upsert needs
  `UPDATE` as well as `INSERT`). It is applied **exactly, not cumulatively** (revoke all, then grant)
  by the init step on every start, so it also reaches an existing volume, which init scripts that
  only run on volume creation never do. New tables default to read-only. Verified by attempting
  `DELETE`/`DROP`/`TRUNCATE` with the app credential. The tool list is documentation; the grant is
  the control.

---
## Phase 6 — From running service to deployable, operable system

"Production" is not a place; it is a set of promises the local setup never had to keep. **It starts
the same on any machine, with no tribal knowledge. It survives a failing piece by degrading, not by
collapsing. Someone who didn't write it can operate it. It is safe by default once it is reachable.**
All four can be kept on a box under a desk and broken in the cloud. An LLM system adds a fifth
promise, that **quality keeps being measured once it is live**, because it can degrade with
everything green. That fifth promise is the LLMOps layer (Phase 7), not this phase.

This phase makes the system *deployable* and *operable*. Exposing it publicly is a product
decision that comes later. Do it after the monitoring and cost controls exist, or you operate
blind.

### Patterns & practices

- **The public/private boundary is the first deployment decision, and underneath it is cost.** The
  component that holds the LLM key is never reachable from outside. Anyone who finds it spends your
  tokens, and talks to it below your access rules. Only the public face (frontend, or business
  backend) is exposed. The LLM service and the datastores live on a private network. The boundary's
  real job is to guarantee a **cost gate** (auth, rate limit) before any call that spends tokens; a
  leaked key is just one instance. *Verify it by measurement, not by the diagram:* record every
  origin the browser contacts (ECSS: 0 requests to the API, every request to the frontend's origin),
  and bind every published port to loopback until exposure is decided. The same measurement caught
  the UI framework's default telemetry sending usage data from the user's browser to third parties.

- **A service cut is paid for by an axis, never by symmetry.** Every boundary costs, forever, a network
  hop that can fail, a contract to keep in sync, two deployments and more failure surface. It
  pays only along **language, independent scaling, rate of change, or a security boundary**.
  Pieces that share language, data and change rhythm stay together, and a new service does not make
  a slow process faster. *Worked case:* with everything in Python, the frontend/API cut is justified
  by rate of change (UI sessions touched only the front, retrieval sessions only the back) and by the
  security boundary. The API is also a product surface in its own right: the evaluation harnesses
  consume it without the UI.

- **The contract has three outcomes, not two, and a reference that is born in the client.**
  Versioned path, typed payloads, typed errors (invalid input / dependency unavailable / provider
  failed / deadline exceeded). Also **degraded success**: a 200 that is partial, answered by the
  fallback, or carries declared gaps. In an LLM system degraded success is the most common
  non-happy outcome, and a contract that only models success and error can't tell a complete
  answer from a half one. Every response carries a request id **that the client generates**. The
  server adopts it only if it is well-formed (a UUID), so no client text reaches the log. The
  user sees it in every error message. A server-generated id leaves a connection failure, the case
  where the user most needs a reference, with none.

- **The timeout is an end-to-end budget, and library defaults are not a budget.** *Measured:* the
  effective per-call timeout was **6,000 s** in the LLM router and 600 s in the embedding/moderation
  SDKs, with no server-side limit at all. The client gave up at 120 s while the server could keep
  paying for an answer nobody would receive. The shape that fixes it:
  - **One deadline per request on the server.** It wraps everything after the guardrails. On
    expiry it returns a typed 504 and cancels the in-flight model call, which closes the HTTP
    request. The cancelled attempt's cost is logged as unknown, never 0.
  - **A per-attempt timeout calibrated on measured attempt durations.** ECSS: 60 s against a p99 of
    36.6 s over 603 attempts. The preregistered gate was p99 < 50 s with n ≥ 30.
  - **No timeout retry on the same deployment.** A timed-out primary goes straight to the
    fallback, which is a different provider.
  - **A schema retry only starts if a full attempt still fits** in the remaining budget.
  - **Explicit short timeouts on the cheap calls** (10 s for embeddings and moderation).
  - **The client waits for the server's computed worst case plus a margin**: deadline +
    pre-deadline bound (the guardrails) + 15 s, derived from the constants, never hand-written.

  The server always cuts first, with a typed error, instead of the client giving up blind. This one
  budget bounds every retry layer at once (router, SDK, schema retry; up to 12 provider calls in the
  worst case) without deciding each layer separately.

- **In a RAG, the populated vector store is derived data. Rebuild it; back up the primary data.** A
  volume survives a redeploy; it does not make the store reproducible on another machine. Make
  embeddings a versioned artifact. An **idempotent init step** then migrates and loads from it,
  with zero provider calls. "Already loaded" means the stored fingerprint and row count match the
  artifact, which is cheap to check. *Measured:* a clean machine reproduced the store row for row
  (identical content hashes), in 42 s the first time and 4 s after that. Two consequences:
  - **What needs a backup is the primary data** (user feedback, sessions), not the vectors.
  - **The derived artifact itself must be stored somewhere fetchable**, such as a release asset
    keyed by its fingerprint. A large artifact kept out of git leaves "any machine" meaning "any
    machine with that folder copied".

- **Liveness and readiness have different scopes, and neither calls the model.** Liveness says the
  process answers and checks no dependency. If it checked the database, a database blip would
  restart every instance at once. Readiness checks internal dependencies (database) with a short
  timeout, and only removes the instance from traffic. A health check that called the LLM would cost
  money on every beat and take the instance down whenever the provider hiccups.
  - *Measured pitfall:* the async driver's connection errors (wrong password) are not wrapped by the
    ORM's exception hierarchy. Readiness, and the request path, returned 500 instead of 503 until
    the driver's base exception was caught.
  - *Measured pitfall:* the old `/health` checked nothing, so an API with no database reported
    healthy.

- **Ship the production shape as the base file; development is the override.** Compose merges
  volumes rather than replacing them, so a "production override" cannot remove development's code
  mounts. With production in the base file and dev mounts plus reload in the auto-loaded override,
  the everyday `up` stays dev and production needs no "remember to remove…" step. Pin the tool that
  installs everything else; a floating `latest` there breaks "same image everywhere". Secrets enter
  at run time. On one host, environment variables are acceptable. Beyond it, use mounted secrets or
  a secrets manager, because variables leak through `inspect`, `/proc` and dumps.

- **CI without real credentials proves the mock is complete.** The pipeline runs the contract
  suite with fake keys and a network guard, and no secret exists in the CI platform. A test that
  tried to reach a provider would fail twice over. Running the suite in that minimal environment
  surfaced what local runs never showed. *Measured:* 3 failures with only the primary key present.
  One was a fixture leaking a mocked response into the router across tests, which made the
  network-guard test pass for the wrong reason. Testing the code and evaluating the model stay
  separate products (Phase 5). The model never enters CI. A prompt change is a code change that a
  mocked CI cannot see; gating it is an evaluation concern for the LLMOps layer (Phase 7).
  - *Practical:* hosted-runner minutes are an account-wide pool. Run the expensive job (image
    builds) only toward the main branch or on demand.

- **A runbook is a checklist for panic, and an unexecuted runbook lies.** Each entry runs symptom →
  what to look at (command) → probable cause → action → what to expect. It has no prose; it links
  to the architecture doc for the why. **Execute every command at least once** before trusting it.
  *Measured:* executing them surfaced two false instructions: a project-list command hides a
  half-created project without `-a`, and `up --wait` reports a failed one-shot init as healthy. It
  also surfaced the misclassified 500 above. The request reference is what joins the user's error
  message to the server trace.

- **The smoke test checks structure, not quality, and must not be answerable from a store.** It runs
  by hand after a deploy, never in CI: liveness, readiness, then one real query. It asserts the
  shape (status in the enum, ≥ 1 verified quote, no error-class degradation), never the content. In
  any system with a response store or curated catalog, the smoke question **must not be servable
  from it**: the script aborts if it is, and asserts the answer was served live with cost > 0.
  Otherwise the smoke passes without the model ever being called.

- **User documentation in a RAG declares what verification does *not* guarantee, and a test binds it
  to the contract.** The highest-value user doc is not "how to use" but **how to read an answer**:
  - what each status and gap means, including what it does *not* mean ("not found in the passages
    retrieved" ≠ "the standards are silent");
  - that a verified quote is verbatim, **not proof that it supports the sentence**, when the
    validation is membership and literalness only;
  - any domain limit the system cannot see. In ECSS that is project tailoring: whether a requirement
    applies depends on the contract.

  A contract test fails when a user-visible enum value (status, gap kind, quote verdict, degradation)
  has no entry in the guide, so the guide cannot silently fall behind the contract. OpenAPI documents
  the *shape*. The *semantics* go in each field's `description`, which travels in the same commit.

### Decision points

- **Synchronous vs. asynchronous calls to the LLM service.** *(not exercised here)*
  - *Maturity:* synchronous until it hurts. Call and wait, with the end-to-end budget above.
  - *Applicability condition:* answers take seconds, not minutes, and concurrency is low.
  - *Trigger signal:* a request longer than the timeout of an intermediate proxy or load balancer
    (often 60 s), or saturation under concurrent load. Then move to enqueue → job id → poll or
    webhook, paying for a queue, a worker and job state.
  - ECSS stays synchronous: median ~13 s, one user, async server.

- **Where to deploy.** *(not exercised here)* Use the simplest tool that solves it. A container PaaS
  covers a few layers plus their datastores. Managed containers from a cloud provider give more
  control at more configuration cost. Kubernetes is justified by many services, large teams or
  fine-grained scaling; for three services it is the microservices mistake again.
  *Applicability condition:* the system is about to be reachable beyond a trusted environment, and
  the cost gate, monitoring and exposure decision exist.

- **In-memory state vs. platform replicas.** *(not exercised here)* A guard that refuses more than
  one worker per process does not stop a platform from running two instances. Two replicas are two
  session memories, and multi-turn breaks silently.
  - *Applicability condition:* conversation state lives in process memory.
  - *Trigger signal:* deploying to a platform that scales or restarts instances on its own, or
    observed mid-use restarts.
  - Either pin one replica or move sessions to a shared store; a relational database already in the
    stack is enough, without adding a new service.

---

## Phase 7 — Operating the live system (LLMOps)

A deterministic system changes behaviour only when its code changes, and fails loudly. An LLM system
breaks both halves: **it can change with no commit, and it degrades silently** (answers get worse,
the bill grows, everything stays green). A smoke test says *alive*, not *good*. Four questions stay
open after deployment: **is it good, is it still good, is it safe, what does it cost**. LLMOps is
the discipline of answering them by measurement; it is not a tool you install.

Start with safety, not accuracy. Accuracy metrics only look at cases where an answer was due; they
cannot see "should not have answered".

### Patterns & practices

- **Know what can change without a commit.** With prompt, schema and retrieval config versioned,
  most behaviour changes *are* in the diff. What isn't: **the model behind an alias**, and **the
  fallback provider** taking over mid-traffic (watch the fallback rate as a first-order signal). Pin
  each model to a provider snapshot. *Proving* a name is a snapshot needs a control: a provider
  echoing the requested name proves nothing unless you've seen it resolve another alias to a dated
  name (ECSS: both names turned out to be undated snapshots; a dated-name-only startup check would
  have warned on the correct config forever, so the rule is *dated or on a verified list*). With an
  undated snapshot the response repeats the name, so a provider-side change is invisible in
  `model_used`; the KPIs and the evaluation gate are what catch it. A retired snapshot is a forced
  output-identity change.

- **The safety floor is code around the model, and abstention comes from evidence.** Input and output
  guardrails are deterministic checks, not prompt wishes. Three paths under uncertainty: answer,
  **abstain honestly** (say what is missing), escalate. Drive abstention from what retrieval brought
  and what verification passed, **not from the model's self-reported confidence**, which is poorly
  calibrated. An LLM judge is probabilistic, so it is not a guardrail in this sense: don't let it
  block answers online; use it for sampled monitoring or offline evaluation.

- **Measure abstention as part of quality, in its own set.** Keep it apart from the relevance golden
  set (its cases have no relevant units, and they would break recall). Three strata, each with a
  **mechanical rule on typed fields, never on text**:
  - *out of domain* → the refusal status;
  - *in domain, not in the corpus* → anything but `answered`; a partial answer must declare the gap;
  - *false premise* → a "premise contradicted" gap backed by a verified quote.

  In all three, `answered` never passes: that is the dangerous regression, and no accuracy metric
  sees it. **Typed fields are the contract:** ECSS measured a run whose prose denied the premise
  while its typed gap said "not found". A reader who reads only the gap block learns that the
  nonexistent thing might exist (abstention 0.96 overall; the one miss was that). "Not in the
  corpus" is a judgment like any other: verify it with a **blind** independent session that doesn't
  know what is expected (ECSS: 7 of 7 confirmed, 27 of 27 quotes literal). A candidate question that
  fails verification is dropped, never rewritten to fit. **The cases expire when the corpus grows:**
  going from 26 to 202 documents, 3 of the 4 "not in the corpus" cases (tightening torque, liquid
  engines, dose margin) had become answerable. Re-verify every case blind against the new corpus
  before reusing the set. A false premise is only caught if the contradicting text reaches the
  context: of three new misses, two were retrieval (the table with the value did not arrive) and one
  was generation (the clause was there, and the gap was not typed).

- **Regression is per case and per rate, against an accepted baseline.** A prompt is a global
  instruction: fixing one case can break ten. Re-run the whole set and compare **paired per query**,
  with the measured noise floor as margin (Phase 3.5). A case counts as regressed only when it
  fails against a baseline where it was stable. Criteria on counts punish volume; use **rates**
  (ECSS: "quotes outside their statement must go down" failed at an unchanged 4.1 % rate once there
  were more quotes). Where the product has already chosen between KPIs, the gate encodes the choice:
  what blocks (recall, correct abstention, any refusal served with citations), what is tolerated
  (latency inside the deadline), what only informs (cost, precision within margin).

- **Count hallucination before the guardrail.** An output guardrail that retires, reassigns or
  repairs citations keeps the served answer clean, and hides that the model got worse. The KPI is
  the pre-repair count: unverified quotes, retired refs, schema retries, answers flagged for review.

- **No observability without a persistent per-request record.** Container logs are ephemeral. One
  row per request (served, served from cache, or failed) with the trace, the pre-repair citation
  counts, the model that answered, cost, stage timings, the **output identity** and the served
  content. The same row monitors and reconstructs why an answer was given (traceability). Rules that
  bit in ECSS:
  - the write is degradable: after the response, bounded (2 s), never changes it;
  - **its failure log must not carry the statement**, because the driver's message embeds the
    parameters, that is, the question and the answer;
  - content means retention: define it from the start, with a manual purge;
  - the API only inserts. To read an aggregate it needs (today's spend), grant a **view** over the
    sum, not the table.

- **At low volume, a periodic report with N, not a live dashboard.** Group by output identity (a
  number mixing two configurations means nothing), print N beside every percentile, and flag N < 20
  as not significant. A handful of plain rules at the top: any fallback, any 5xx, pre-repair
  hallucination above zero, spend over half the cap, an identity change, new negative ratings.

- **Cost has two barriers, and a failed attempt costs too.** An in-system daily cap checked before
  any provider call (the exact-match cache keeps serving), and the **provider console limit**, which
  covers what the cap can't see: evaluation runs, a leaked key, a broken instrument. Give failed
  attempts their cost, or a loop of invalid outputs spends without the cap seeing it. In-flight
  requests can overshoot the cap by their own cost; accept it.

- **The evaluation gate checks evidence; it doesn't produce it.** CI has no keys, no data and no
  budget for a real pass. It recomputes the output identity from the code (prompt and schema digest,
  output-affecting setting defaults; corpus fingerprint from the versioned golden set) and compares
  it with the **last accepted evaluation**, naming each component that changed and the steps to
  reopen it. **A recorded evaluation is not an accepted one:** acceptance is a written human
  verdict, and an agent should not write it (ECSS: the coding agent's own classifier refused). CI
  sees code defaults, not the deployed environment, so the service checks at startup that the
  identity it serves is the accepted one, and the report flags requests served under any other.

- **The golden set grows through failures.** If only "perfect" ratings feed it, the set grows where
  the system already succeeds. Negative ratings are the valuable candidates; an independent
  annotator writes the expected answer, never the user who complained.

- **Free text from users is a delayed-injection channel.** A comment that never reaches the model
  can still reach it later, through annotation or evaluation workspaces. Isolate it at the source
  (its own file, a fixed "data, not instructions" header) and make every workspace generator
  **refuse** input that carries it, in code.

### Decision points

- **Escalation to a human.** *(not exercised here)*
  - *Applicability condition:* someone staffs the queue, and the user can't verify the answer.
  - *Trigger signal:* the product serves non-experts, or its answers become formal compliance
    evidence. ECSS: the engineer reads the cited clause before acting, so the human is already in
    the loop.

- **Tracing SaaS (LangSmith, Logfire…) vs. in-house stage timings.** *(not exercised here)*
  - *Applicability condition:* traces cross processes (agents, separate services), or operators lack
    log access.
  - ECSS: one AI process on one host. Per-stage timings plus the request record already give the
    breakdown, without a third party receiving the queries.

- **Live dashboard and real-time alerts.** *(not exercised here)*
  - *Trigger signal:* external users at a volume where a percentile is stable. Before that, alerts
    are noise and teach people to ignore them; cost is the only instant barrier.

- **A/B testing in production.** *(not exercised here)*
  - *Applicability condition:* enough traffic for statistical power on a fraction of it.
  - Until then, paired offline comparison on the golden set is the substitute.

- **Model per sub-task.** *(not exercised here)* Send easy steps to a small model and keep the large
  one where quality demands it.
  - *Applicability condition:* there are LLM sub-tasks of different difficulty.
  - ECSS generates with a small model, and routing, expansion and verification are deterministic, so
    the open question runs the other way: whether a larger model would buy quality.

- **Response cache.** An exact-match cache is safe only with a **validity key** over everything that
  moves the output, and it never serves a stale answer silently (Phase 4). Semantic caching stays
  contraindicated when every answer must be traceable to a verified source.

- **Self-hosting the model.** *(not exercised here)* There are three sites: hosted API (default),
  local (development), own GPU (vLLM/TGI). The reasons to self-host are privacy or compliance,
  control, and cost at volume. Operating it shifts the cost crossover to the right.
  - *Trigger signal:* a customer requiring that queries never leave their infrastructure
    (contractual confidentiality, export control). At ~0.003 USD per answer, cost never triggers it.
  - "Just change the base URL" holds for the transport only. Prompt and schema are tuned to one
    model, so a swap is an output-identity change through the gate. A different embedding model
    means re-embedding the corpus.

- **Moderating user comments.** *(not exercised here)*
  - *Trigger signal:* public exposure. Until then, isolation (above) covers the real risk.

- **Regulation (EU AI Act).** Principles that hold: risk-based obligations, transparency about being
  an AI and about limits, human oversight, traceability. Most of it is the same work that makes the
  system safe and good. As amended by the Digital Omnibus (2026), the transparency obligations
  (Art. 50) apply from 2 August 2026, and the high-risk regime is postponed to December 2027 /
  August 2028. Check the specifics against the official source when you deploy; dates and
  thresholds move.

---

## Cross-cutting method (applies to every phase)

These are not about *what* to build but *how to build it reliably*. They earned their place the hard
way — mostly in the data layer, but they generalize.

- **Diagnose before you repair.** Precede every structural change with a cheap diagnostic that
  characterizes the problem before you touch it. It isn't ceremony: a conversion diagnostic surfaced a
  silent-success tool bug; a numbering diagnostic showed the problem was 500 clauses, not 4; a table
  diagnostic showed "merged" was three problems. Writing the repair without the diagnostic
  mis-sizes it. The diagnostic's output *is* the repair's specification — but only when it measured the
  property the repair will **enforce**, not a proxy for it. A count taken with a mismatched instrument
  becomes a confident, wrong spec: a "lexically-blind chunks" count (103) stood in for a "verbatim is a
  withdrawn-clause marker" criterion (121), and the 18 it missed were the *retrievable* — the dangerous
  — ones (Phase 3.5). Before a diagnostic number becomes an enforced gate, check that its instrument
  and the gate's criterion are the same question. And for a membership predicate, no count can carry
  the guarantee at all: a count is blind to what the predicate *under*-matches, because it is taken
  with that same predicate — verify the complement with an independent, broader oracle instead.
  - *Read the diagnostic's definitions, not its column names.* A repair brief was written because a
    column `requirements_with_id` read as "requirements". 95 standards seemed to have none; they had
    31k, just without a DOORS id. The executor stopped before touching code, which is the only thing
    that saved the brief. Name every measure by exactly what it counts, and have the planner quote the
    definition before building on a number.
  - *A "must not get worse" guard on a proxy metric must declare its invariances up front.* A
    shingle-coverage oracle used as a "no drop" guard fired four times in a row on non-losses. Each
    time it was right to stop and wrong about the cause:
    - removing a duplicate copy lowers a ratio;
    - a marker the system inserts (`[deleted: …]`, `[Figure …]`) breaks the shingles around it;
    - LaTeX never matches the PDF;
    - a caption lives inside a marker that gets normalized away.

    Write into the guard what the metric must ignore (system-inserted markup, duplicates, via distinct
    sets) **before** the first run. Prefer **absolute floors** (≥ 95%), which only fired on real
    measurement defects, over strict "no decrease" rules on a noisy proxy.

- **A proposed fix names a mechanism; verify the mechanism is the cause before tuning it.** "Weight
  the fusion" was the obvious remedy for a hybrid that hurt generic queries, and it would have been
  tuned on a dozen queries to fit them. Four cheap checks showed the cause sat one layer down (an
  asymmetric tokenizer and a ranking without IDF); fixed there, no weight was needed. Same shape as a
  UAT that can't discriminate: if the expanded unit is never cited, the answer can't change — design
  the probe so it **depends** on what you're testing, or its "no difference" means nothing.

- **Measure and repair are different tasks — keep them separate.** Audit apart from fix, diagnosis
  apart from extraction. A brief that "audits **and** fixes what it finds" is open-scope; the
  diagnostic should hand the repair a concrete list of cases, so the repair works from data rather
  than blind. (Corollary: after measuring a probabilistic component, don't tune it to improve the
  number in the same step — the concrete failures *are* the spec for a separate tuning task.)

- **A specification that inherits invariants must verify each instruction against them, not describe
  the desired result.** When a step depends on invariants an earlier step established, "regenerate the
  output," "iterate the directory," and other result-phrased instructions can each violate one (delete
  the artifact a sibling clause just declared stale; reconstruct identity from a lossy filename the
  prior step made canonical). *The right result reached the wrong way breaks the invariant.* Cross
  each instruction against the standing invariants — the same discipline as a characterization test
  that asserts the *new* behavior, applied to writing the spec itself.

- **A clean-looking corpus hides the silent failure precisely by looking clean.** The single most
  load-bearing process lesson: the whole data-layer overhaul was triggered by an unplanned audit
  ("check the downloader, just in case") that surfaced a 50%-coverage gap nothing else would have
  caught. *Audit what appears to work* — the absence of visible dirt is not evidence of correctness,
  it's the removal of the suspicion that would make you look. It's the course's "vectorize last, not
  first" pushed one step earlier: before you *handle* the data, verify it's the data you think it is.
  - *Generalized across layers — measure each layer's real property before building the next on it,
    against an oracle appropriate to that layer.* Every layer rests on a property of the one below
    that theory assumes and the real world may not honor. **Parsing:** structural fidelity — verify
    against the **render**, because *verifying against the text is not verifying against the meaning*:
    a parser can have every string-equality invariant green and still assert something else, because
    the document means with visual structure (numbering, indentation, nesting, which paragraph
    qualifies which) that plain text doesn't carry. A flattened list and text pulled out of a floating
    box both pass "200/200 chars literal" while saying the wrong thing. **Embedding:** representation
    discrimination — verify with a **domain probe** (the trap pair) that the model separates what the
    system must distinguish. The absence to hunt is never only *missing* content; it's a *relation*
    that the layer silently failed to preserve.

- **A plausible-but-false artifact is the dominant silent failure — and it recurs in one shape.** A
  string-prefix "descendant" test (`"5.20".startswith("5.2")`), a batch response trusted in arrival
  order (each item gets its neighbour's vector), a match key built from repeated content (invents
  correspondences and reports movement where there is none): each produces output that is
  **shape-consistent and content-false**, invisible to any check downstream. Two rules fall out.
  *Where a reliable structural order exists, key on position, not on content* — a content-derived key
  in a repetitive corpus fabricates matches, and in the direction that most alarms (reporting
  re-anchoring that didn't happen). *And compare against the canonical structure by component, not by
  surface.* *And match on the whole value, never a substring of it* — a marker predicate keyed on the
  token "moved" swallowed the real clause "…shall be removed…"; substring containment fabricates the
  same false positives as the prefix test above.

- **Re-examine a bridge rule when the mechanism under it changes.** A protection built for one
  mechanism becomes the bug of the next: "cut citations on refusal" protected against phantom
  citations from injected material, and produced unsourced `[n]` once citations came from markers;
  rewriting stored citations to natural IDs fixed stale handles and created a format the model copied.
  When you replace a mechanism, list the rules that existed *because of* it and re-justify each.

- **Group a trace in its presentation, never in the logic that decides.** A trace that logs one entry
  per mention (60+ "already searched" for one document) buries the entries that explain a decision.
  Group only what had no effect, keep the deciding entries as they are, pin the context by digest
  before touching the trace, and re-score the evaluation that reads it to prove it scores the same.

- **A user-acceptance case must have its premise checked, and its evidence must be reconstructable.**
  A case written as "a query with no document pointers" had one; a finding was attributed to the
  wrong request and couldn't be re-assigned, because the log keeps metadata, not the question, and
  was lost with the container. Check each case's premise against the deterministic context before
  writing it, and keep the evidence with the run (the harness artifact), not in a container log.
  - *Keep the verdict as a record, from day one.* The pair *what the system answered / what a human
    judged* is the most valuable data the system produces and it cannot be recovered: of ~100 past
    acceptance cases, none kept its response, and regenerating is useless because the verdict was
    given on a different answer. Reason the verdict in prose; store it as a validated record linked to
    the saved response, the config and the corpus fingerprint, with a golden-set-candidate flag.
  - *A preregistered success rule matches the evidence **and** the aspect.* A case passed 3/3 by citing
    the expected clause about a different part of the question.

- **A live number lives in one place — decisions are not the only thing that drifts.** "One decision,
  one home" held, yet a read-only audit still found every doc drift in *figures* copied into 3–5 files
  (golden-set size, chunks over the window, the cost cap, branch state): each copy was right when
  written, and only one was updated. Keep live figures — fingerprints, counts, defaults, caps, the
  accepted key — in a single table, with the command that reproduces each, and have every other doc
  point to it. A changelog is history and is exempt. *Trigger:* the same figure turns up with two values
  in two docs.

- **Carry an acceptance forward only through a closed allow-list.** When a component joins the output
  identity without changing the evaluated output (here, the fallback model, which never wrote an
  evaluated answer), re-running the evaluation is spend without signal, and so is re-reviewing the
  approved answers — they would differ only by variance. But a generic "accept anyway" turns the gate
  into a suggestion. The middle path: a named, closed set of carryable components; any other
  difference refuses and names itself; the record keeps the original artefact and its digest, plus
  `carried_from`; and the acceptance is still signed by a human. Re-key stored answers with the same
  list, and only after the acceptance exists.

- **One measured prompt iteration, then change the lever.** With small models an exact-format
  instruction outweighs a judgment rule, and prohibitions are obeyed in the letter ("not indexed" →
  "does not contain"). Allow one prompt rewrite with a before/after measurement; if it doesn't move
  the number, the lever is structural (output contract, retrieval), and further prompt edits are
  spend without signal.

- **Verification has its own failure modes — a green check can be a check that never ran.**
  *Resolving a discrepancy is not passing the test:* explaining why an anomaly *looks* wrong (a copy
  error in the source) does not confirm the thing the test asked; a verification that stops when the
  anomaly is "explained" closes a control without executing it. *Some verifications are
  order-sensitive:* a tool that compares on-disk state against a fresh run only means something *before*
  you overwrite the disk — run it after and it reports 0 because you erased the evidence. *A test that
  mocks the frontier does not test the wiring up to the frontier:* injecting the client leaves the
  path from config to seam unexercised, so a seam reading the wrong config source passes every mocked
  test and fails only on first real run (and silently, if the wrong value happens to match). *A small
  count still demands inspection — rare is not nonexistent:* "5 of 1455, negligible" and "0, the regex
  false-matched all 5" are the same decision reached for opposite reasons, and only one leaves a true
  belief behind. *And a concurrency test must count the work done* while *the call is in flight, not in
  total:* a heartbeat tallied after the awaited call returns reaches the same total whether the loop
  stayed free or starved — it just arrives later; count the ticks that occur *during* the outstanding
  call (19 free vs 0 starved), or the green proves nothing. *A guard inside a fault-tolerant system
  must fail at teardown, not at the call:* a test-suite network block that only raises is swallowed by
  the system's own fallback and typed errors, and the test passes — record every attempt and fail the
  test when it ends. (Socket-level blockers also break some event loops that build their self-pipe
  over loopback TCP; measure on the target OS.) *The general form of several of these: an
  instrument measured with, or against, the thing it verifies cannot detect that thing's omission.* A
  count gate taken with the drop predicate is blind to what the predicate misses ("Diagnose before
  you repair"); a table-conservation check summing the parser's output against the parser's own list
  can't fail (Phase 2.5). Before trusting a green, ask where its reference total comes from — if the
  answer is "the same code under test," it is a check that cannot run red.

---
