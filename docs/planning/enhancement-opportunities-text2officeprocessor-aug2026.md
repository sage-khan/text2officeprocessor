# Enhancement Opportunities: text2officeprocessor

**What it actually is**: converts Markdown/Text/HTML to PPTX/DOCX/XLSX via template-driven
deterministic rendering with optional LLM normalization — the opposite direction from the
"office/PDF-to-text" document-parsing tools reviewed elsewhere in this project's review
corpus, so most parsing-tool reviews are only tangentially relevant (as round-trip validation
aids, not core-pipeline replacements). Its own explicit, load-bearing design principle is
"deterministic rendering, no LLM hallucination in the final output... 100% programmatic,"
with the LLM used only as an optional, non-authoritative content-normalization assistant.

**Last updated:** 2026-09-21
**Maintainer:** Claude (on behalf of Danyal Khan)
**Per `.claude/rules/external-repo-review-standards.md`:** this is a living, single-topic
file for this one target project. New findings from future review batches are appended
here, not written into a new combined or dated-batch document elsewhere. See
`enhancement-opportunities-veritas-cogtwins-core-architecture-aug2026.md` and the other four
`enhancement-opportunities-<target-project>-aug2026.md` files in this folder for the other
topics this project's repo-review campaign has covered.

---

## Opportunities identified (2026-08-25 pass, 13 source reviews)

| Opportunity | Source review | What to do concretely | Priority |
|---|---|---|---|
| Typed extraction-schema API for structured content extraction | `product-review-contextgem-aug2026.md` | ContextGem's Aspects/Concepts model (auto-generated prompts/JSON schemas, paragraph/sentence-level provenance for every extracted value) is a mature, Apache-2.0, well-adopted (1,992 stars) framework for schema-defined LLM extraction. If text2officeprocessor's "optional LLM normalization" step currently hand-rolls prompt/schema logic, ContextGem's typed extraction API is a direct drop-in candidate rather than continuing to maintain that logic in-house. | HIGH |
| Round-trip fidelity testing via a document-parsing tool | `product-review-docling-aug2026.md` (pre-existing corpus) | Docling (MIT, mature, IBM-backed, single canonical `DoclingDocument` intermediate representation) could serve as an independent re-parser in a test-suite step: render a test Markdown source to DOCX/PPTX/XLSX via text2officeprocessor, then re-parse the output with Docling and diff the recovered structure against the original input, as an automated fidelity regression test rather than only visual/manual QA. | MEDIUM |
| Complexity-triage pre-flight gate pattern | `product-review-liteparse-aug2026.md` (pre-existing corpus) | LiteParse's "cheap upfront check before committing to the expensive path" pattern (does this need heavy processing or is it simple enough for fast rendering) is a directly analogous idea for text2officeprocessor's own pipeline: a pre-flight check on input complexity (table density, embedded-image count, nesting depth) before choosing between fast deterministic template rendering and the slower LLM-normalization path. | LOW |

---

## Opportunities identified (2026-08-27 pass, 19 source reviews)

Consistently the **weakest-fit target repo across this entire two-batch campaign** — 14 of
the 19 reviews found no genuine fit at all, for the same structural reason each time: its
deterministic-rendering design principle puts almost everything about it outside the scope of
any agent-orchestration, evaluation, trust-scoring, or knowledge-graph tool reviewed so far.
The two genuine hits both target the same narrow surface, the optional LLM-normalization
step:

- `product-review-ai-evals-for-everyone-course-aug2026.md` §6 recommends a small code-based
  metric checking the normalized output still parses into the expected schema/placeholder
  map after the LLM-normalization step, the one place in the tool with non-deterministic
  output to evaluate at all.
- `product-review-openai-evals-aug2026.md` §6.2 confirms the reverse conclusion just as
  usefully: ordinary unit/snapshot testing (verifying a rendered PPTX/DOCX/XLSX byte-for-byte
  or structurally against a template) is already the right tool for the deterministic
  rendering path, and this is already the project's actual approach per its README — no
  eval-framework borrow needed there.
- `product-review-latticedb-aug2026.md`, `product-review-llama-mobile-vlm-aug2026.md`,
  `product-review-deepseek-harness-aug2026.md`, `product-review-duckle-aug2026.md`,
  `product-review-envharness-aug2026.md`, `product-review-bastani-atomic-aug2026.md`,
  `product-review-openengine-zeroshot-aug2026.md`, `product-review-partmode-aug2026.md`,
  `product-review-agentmercury-aug2026.md`, `product-review-llmrouter-aug2026.md`,
  `product-review-aiperf-aug2026.md`, `product-review-lpworldmodel-aug2026.md`, and
  `product-review-sandboxquantum-switch-aug2026.md` (not individually detailed here — see
  each review's own §6) all independently concluded no genuine fit, for the same reason:
  nothing in their subject matter (agent orchestration, RL environments, CAD authoring,
  ETL pipelines, evaluation harnesses, model routing, load-testing, world models, chat
  governance) touches a stateless, per-document, deterministic rendering tool.
- One design-principle confirmation, not a new idea: `product-review-duckle-aug2026.md` §6
  notes that duckle's Duckie assistant (LLM proposes a structured artifact; a deterministic
  engine executes it) is an independently-arrived-at instance of the same "LLM proposes,
  deterministic engine executes" pattern text2officeprocessor already follows — external
  validation of an existing design choice, not a new idea to adopt.
- One narrow, unbuilt-feature-contingent idea from `product-review-partmode-aug2026.md` §6:
  PartMode's PDM review/approval state machine (`work-in-progress -> in-review -> released
  -> obsolete`) could inform an optional review-workflow layer for generated documents
  (draft -> in-review -> approved -> released) if that project ever wants one; not currently
  present per its README.

---

## Cross-cutting notes relevant to text2officeprocessor

- This repo, along with creator-flow (see that project's own file), is where the two-batch
  campaign's reviewed corpus has the least to offer, structurally, because the corpus is
  overwhelmingly about knowledge graphs, agent orchestration, evaluation, and security, none
  of which is this repo's actual domain. A future review batch specifically targeting
  document-template-rendering tools (e.g. other Markdown/HTML-to-Office converters, or
  round-trip fidelity/testing frameworks for office-document generation) would serve this
  repo far better than another round of agent-framework or knowledge-graph reviews.

---

## 2026-08-30 Batch: Coding-agent-harness cluster + ontology/orchestration repos

Findings from a ~20-repo batch covering the Claude-Code-harness cluster (leaked-source
mirrors, PikoClaw, opencode, deepseek-harness, claw-code, Agent Orchestrator, JIT-Agent) plus
Ontology Atlas, NVIDIA Model Optimizer, adaptann, Hyper-Extract, and freephdlabor. Full
per-tool detail in each tool's own `product-review-*-aug2026.md`.

**No genuine fit found, confirming the same pattern already noted above.** Every tool in this
batch is either a coding-agent harness/orchestration layer (opencode, PikoClaw,
deepseek-harness, claw-code, Agent Orchestrator, JIT-Agent), a leaked-source-provenance
concern (the rest of the Claude-Code cluster), a model-optimization toolkit (NVIDIA Model
Optimizer, the Qwen3 NVFP4 model card), a vector-search-adaptation technique (adaptann), a
knowledge-structure-extraction framework (Hyper-Extract), or a research-automation multiagent
system (freephdlabor) — none of which attaches to text2officeprocessor's explicitly
deterministic, non-agentic, "LLM as assistant, not author" design principle any more than the
prior batch's corpus did. This repo remains, along with creator-flow, the one where this
project's review campaign structurally has the least to offer; the standing recommendation
from the prior pass (a future batch targeting document-template-rendering or round-trip
fidelity/testing tools specifically) still applies.

---

## 2026-09-06 Batch: 26-repo external review (no genuine fit, again)

Checked all 26 reviews from the 6-9 September 2026 batch
(`product-review-{unstract,ai-avatar-system,gridex,generic-knowledge-extraction-tool,
dynamic-schema-generation,gaik-toolkit,colibri,knowledge-graph-rahulnyk,agentsight,dagster,
openwhispr,gliner,openrath,lakehouse-industry-data-models,orionbelt-ontology-builder,
wemm-embedding,rag-power-bi-docs,arex-skill,mastyf-ai,open-tts-eval,scale-agentex,
vllm-agentic-api,academic-research-skills,okf-agent-memory,hermes-okf}-sep2026.md` plus
`liner-api-sep2026.md`) via each review's own dedicated "Cross-Project Relevance" section.
**No genuine fit found in any of the 26** — every review that names this project explicitly
(`dagster-sep2026.md` §9, `lakehouse-industry-data-models-sep2026.md` §9,
`orionbelt-ontology-builder-sep2026.md` §9, `rag-power-bi-docs-sep2026.md` §9,
`scale-agentex-sep2026.md` §9, `academic-research-skills-sep2026.md` §9,
`hermes-okf-sep2026.md` §10) states "no relevance"/"no meaningful overlap" outright, for the
same structural reason recorded in the prior two batches: this project's stateless,
deterministic-rendering domain does not intersect knowledge extraction, agent orchestration,
ontology construction, embeddings, or security research, which is what this batch's 26 repos
covered. This is now the **third consecutive batch** (13, then ~39, then 26 reviews) to find
zero fit for text2officeprocessor; the standing recommendation stands unchanged and is worth
restating more firmly: a future review batch should deliberately target
document-template-rendering, PPTX/DOCX/XLSX round-trip-fidelity testing, or Office
Open XML manipulation tools specifically, rather than defaulting to another general
agent/knowledge-graph/security batch that structurally cannot serve this repo.

## Opportunities identified (2026-09-07 pass, 5 source reviews: eLLM, heretic, labs-molt, LocalAI, secant)

**No genuine fit found in any of the 5.** This is now the **fourth consecutive batch** to
find zero fit for text2officeprocessor, for the same structural reason each time: this
pass's repos (a CPU LLM-inference engine, an LLM-safety-abliteration tool, an NVIDIA
multi-GPU RL training framework, a broad multimodal inference server, and a
transformer-attention-internals interpretability paper) are all either inference/training
infrastructure or security research, none of which intersects a stateless, deterministic,
template-driven document-rendering tool whose own load-bearing design principle explicitly
minimizes reliance on any LLM beyond an optional, non-authoritative normalization step.
`product-review-localai-sep2026.md` §9 was checked specifically given its broad backend
catalogue (which did find a genuine fit for `creator-flow`'s TTS needs in this same pass) but
confirmed no fit here: text2officeprocessor's optional LLM-normalization step is text-only
and already served by whatever backend it currently calls, and its deterministic-rendering
core has no multimodal surface for LocalAI's TTS/image/video backends to serve. The standing
recommendation from the prior three batches is unchanged and now applies with greater force:
a future batch should deliberately target document-template-rendering, PPTX/DOCX/XLSX
round-trip-fidelity testing, or Office Open XML manipulation tools specifically.

## Opportunities identified (2026-09-15 pass, 17 source reviews)

Checked all 17 reviews from the batch covering hyperresearch, feynman, llm-wiki, diskwatch,
pyrit-llm-red-teaming, blayers, resilience-ledger, semantica (addendum only), optimar-ontology,
ontop, nvidia-osmo, cccc, spotify-portal-ai-plugins, model-compose, owlapy, earendil-pi, and
ephemora-cell. **Two genuine, concrete findings this time**, both stronger than the usual
zero-fit result because they were checked directly against text2officeprocessor's own source
tree (`~/ProgramFiles/text2officeprocessor/src/`), not just against the reviews' own
cross-project flags:

- **A batch-run fault-isolation gap, found by combining two reviews.** text2officeprocessor's
  CLI already has a `batch` command (`src/cli/main.py`, backed by `src/core/job_config.py`)
  that converts a whole directory of inputs, but a read of `src/cli/main.py`'s `batch` function
  found no `ThreadPoolExecutor`/`multiprocessing`/`asyncio.gather` anywhere in it, so it runs
  sequentially today. `product-review-model-compose-sep2026.md` §10 and its own §12
  cross-project flag ("the `for-each` fan-out-with-collect pattern is relevant to any batch
  document-conversion pipeline needing parallel per-file processing with a single aggregated
  result") names the missing piece directly: model-compose's `for-each` construct
  (`tests/e2e/workflow/test_for_each.py`) fans a list of inputs out to parallel per-item jobs
  and collects results into one aggregate, with list and stream semantics tested separately.
  Adopting that shape for `batch` would let a directory of Markdown/HTML sources render to
  PPTX/DOCX/XLSX in parallel rather than one file at a time.
  - This pairs directly with a second, real gap: a read of `src/core/parser/preprocessor.py`
    found exactly one `try`/`except` block (line 244) guarding the whole preprocessing path,
    not a dedicated boundary around each third-party parser/renderer call site. A parallel
    `batch` run is exactly where a single malformed input file's unhandled exception (a
    corrupt Markdown table, an XLSX template python-docx/python-pptx/openpyxl chokes on) is
    most damaging, since it can take down or silently abort sibling jobs running in the same
    process pool rather than just failing that one file. `product-review-llm-wiki-sep2026.md`
    §10's `panic_guard.rs` pattern (a dedicated `catch_unwind` boundary at the point where a
    third-party document parser is invoked, with its own unit tests for the failure path) is
    the Rust-specific instance of a pattern that translates directly to Python here: wrap each
    per-file parse/render call in `batch` with its own `try`/`except` that catches, logs, and
    reports the failing filename without stopping the rest of the batch, rather than relying on
    the single top-level handler already present. Note that `product-review-llm-wiki-sep2026.md`
    §12's own cross-project flag says "not applicable to text2officeprocessor" for this pattern,
    checked purely against the review's stated scope; the applicability found here comes from
    checking the pattern against this project's actual code, not from the review's own flag,
    and only became visible once combined with the batch/fan-out gap above.
  - Priority: MEDIUM. Neither gap is a correctness bug in the current sequential, one-file-at-
    a-time path; both become worth fixing together if `batch` is extended to process files in
    parallel, since parallelism is what turns a single bad input file into a shared-process
    hazard rather than an isolated one.

- **hyperresearch's quote-integrity/documentation-integrity gate, model-compose's
  interrupt/resume state machine, and ephemora-cell's WASM sandbox: checked, no genuine fit.**
  Per the task brief, these three were given specific consideration rather than dismissed on
  the reviews' own cross-project flags alone:
  - hyperresearch's verbatim-quote check (`product-review-hyperresearch-sep2026.md` §9.6)
    verifies that a *cited* span in a generated research report exists in an underlying source
    corpus. text2officeprocessor does not quote or cite external source material; it
    deterministically injects markdown/text/HTML content the caller already supplied into a
    template at the run level, per its own README's core design principle. There is no
    fabrication risk of the kind that check defends against, and the review's own §11 flag
    ("no genuine applicability found ... not flagged") is confirmed correct here.
  - model-compose's interrupt/resume human-in-the-loop state machine
    (`product-review-model-compose-sep2026.md` §10, `TaskStatus.INTERRUPTED` plus
    `resume_workflow(...)`) would matter if text2officeprocessor had or needed a
    draft/review/approve step inside its own conversion pipeline. Nothing in the README or
    `src/core/job_config.py`'s `job:`/`llm:` schema shows any such approval step today; the
    tool's pipeline is a single synchronous convert call (optionally LLM-normalized, then
    deterministically rendered) with no place for a human to pause and inject a decision mid-
    run. Worth revisiting only if a future review/approval feature is actually added, not
    something to build ahead of that need.
  - ephemora-cell's WASM/WASI sandbox for untrusted-code execution
    (`product-review-ephemora-cell-sep2026.md`) has no target: text2officeprocessor never
    executes generated code, macros, or formulas as part of document generation (its LLM step
    only normalizes/tags content; XLSX generation goes through `openpyxl` sheet construction,
    not formula evaluation of untrusted input per the README). The review's own §11 flag
    ("no clear applicability found ... none of these involve executing untrusted, agent-
    generated code") is confirmed correct by this check.

- **The remaining 12 of 17 found no relevance at all**, confirming the same structural pattern
  as every prior batch: `product-review-feynman-sep2026.md`, `product-review-diskwatch-
  sep2026.md`, `product-review-pyrit-llm-red-teaming-sep2026.md`,
  `product-review-blayers-sep2026.md`, `product-review-resilience-ledger-sep2026.md`,
  `product-review-optimar-ontology-sep2026.md`, `product-review-ontop-sep2026.md`,
  `product-review-cccc-sep2026.md`, `product-review-spotify-portal-ai-plugins-sep2026.md`,
  and `product-review-owlapy-sep2026.md` all state no relevance outright in their own §11/§12
  flags. `product-review-nvidia-osmo-sep2026.md` §12 and `product-review-earendil-pi-sep2026.md`
  §12 rate themselves "low relevance": OSMO's general DAG-with-named-input-dependencies idiom
  is only worth a look if `batch`'s pipeline ever grows enough sequential steps to need
  explicit dependency declarations (it does not today, a single convert call per file), and
  earendil-pi's multi-turn agentic-session model has no analogue in a stateless, one-shot
  conversion tool. `product-review-semantica-jul2026.md`'s addendum did not add a
  text2officeprocessor-relevant finding.

This is now the **fifth consecutive batch** to find close to zero fit for
text2officeprocessor, with the one exception being this pass's batch-fan-out plus
per-file fault-isolation pairing above, the first genuinely new, code-grounded finding since
the 2026-08-25 pass. The standing recommendation is unchanged: a future review batch should
deliberately target document-template-rendering, PPTX/DOCX/XLSX round-trip-fidelity testing,
or Office Open XML manipulation tools specifically.

## Opportunities identified (2026-09-21 pass, 15 source reviews)

Checked all 15 reviews from the September 2026 batch covering `lpg-modeler`, `tgrep`,
`sstorytime`, `memos`, `grounded-document-agent`, `omnigraph`, `mnestic`, `paper2agent`,
`superagent`, `jev-ultrafast`, `evoontology`, `helix-db`, `microsoft-fabric-platform`,
`microsoft-fabric-graph-database`, and `azure-cosmos-db`. **Two genuine findings this time**,
both worth recording because, unlike most prior batches, this pass drew one review that
studies the exact opposite pipeline direction and one that studies a large commercial
polyglot-persistence competitor with its own document-transformation story:

- **A generation-side traceability check, mirroring `grounded_document_agent`'s
  retrieval-side citation UX.** `product-review-grounded-document-agent-sep2026.md` §6, §8
  reviews a tool that runs in the opposite direction from this one: it makes PDFs into
  retrievable, citable knowledge (an ingestion/grounding pipeline), while
  text2officeprocessor converts Markdown/text/HTML *into* branded PPTX/DOCX/XLSX (a
  generation pipeline). The review names this inversion explicitly and then draws a concrete
  parallel anyway: text2officeprocessor's own stated principles ("deterministic rendering, no
  LLM hallucination in the final output," "zero magic, every replacement is traceable") are
  the generation-side mirror of what `grounded_document_agent` does on the retrieval side
  (`app.py::_render_card`, `_score_bar`, `_highlight`, mapping each numbered citation back to
  a specific retrieved page and highlighting the matching terms). The concrete borrow: after
  the optional LLM-normalization pass (`src/core/llm/normalizer.py`), run a lightweight
  span-matching step that maps each rendered slide/section's final text back to the specific
  source-markdown span it was derived from, and expose that mapping as an optional "show
  source" annotation in a debug/audit view of the generated deck. This would make the
  project's own "zero magic" claim independently checkable by a reviewer rather than only
  asserted in the README. Cite `product-review-grounded-document-agent-sep2026.md` §6, §8
  when scoping this work. Priority: MEDIUM (a genuine credibility/verifiability improvement
  to an existing, already-true design claim, not a correctness fix).
- **A transform-on-read pattern for redacted or reformatted document views, from Microsoft
  Fabric's OneLake shortcuts.** `product-review-microsoft-fabric-platform-sep2026.md` §8
  names OneLake's "shortcut transformations" (format conversion or PII redaction applied at
  the point of virtualized read access, without altering the source file) as a genuinely
  transferable pattern here: rather than writing a brand-new rendered file for every
  requested variant of a document (a redacted copy for external distribution, a
  differently-branded copy for a different audience), a transform-on-read layer could expose
  a redacted or reformatted *view* of a canonical template-plus-content pair to downstream
  consumers while leaving the source untouched. The review frames this explicitly as pairing
  with text2officeprocessor's own emphasis on never modifying an original source file, and as
  a cleaner provenance story than write-a-new-file-per-transformation. This is a genuinely
  different angle from the traceability finding above (it is about how many physical output
  artifacts a redaction/reformatting need should produce, not about verifying an existing
  output's fidelity), so it is recorded as its own item rather than folded into it. Priority:
  LOW (a design idea worth keeping in mind if a redaction or multi-audience-variant feature is
  ever requested; not a gap in anything the tool does today).

**The remaining 13 of 15 found no relevance**, each stating so explicitly in its own
cross-project section rather than being silently omitted: `product-review-omnigraph-sep2026.md`
§9 ("no direct relevance found... an infrastructure/database product with no
document-processing... functionality"), `product-review-mnestic-sep2026.md` §9,
`product-review-superagent-sep2026.md` §9 (a durable single-agent chat conversation state
machine, no document-processing overlap), `product-review-microsoft-fabric-graph-database-sep2026.md`
§9, and `product-review-azure-cosmos-db-sep2026.md` §9 all state no concrete, honest borrow
was found for this project by name. `product-review-jev-ultrafast-sep2026.md` groups
text2officeprocessor with two other target projects and finds "no genuine relevance... none
of these projects' current scope involves driving a live browser UI." `product-review-tgrep-sep2026.md`,
`product-review-lpg-modeler-sep2026.md`, `product-review-sstorytime-sep2026.md`,
`product-review-memos-sep2026.md`, `product-review-paper2agent-sep2026.md`, and
`product-review-evoontology-sep2026.md` and `product-review-helix-db-sep2026.md` do not
mention this project at all in their own cross-project sections, consistent with the same
no-forced-fit standard the other reviews state explicitly (a trigram source-code search tool,
a Datalog/bitemporal knowledge store, a chat-conversation state machine, a paper-to-MCP-server
converter, an ontology-evidence-grounding framework, and a fused graph-vector database each
have no attachment point to a stateless, deterministic, template-driven document-rendering
tool).

This is now the **sixth consecutive batch** to find close to zero fit for
text2officeprocessor, with two genuine exceptions this time instead of the usual one or zero,
both narrow and design-level rather than urgent. The standing recommendation is unchanged: a
future review batch should deliberately target document-template-rendering, PPTX/DOCX/XLSX
round-trip-fidelity testing, or Office Open XML manipulation tools specifically, rather than
the general agent-orchestration/knowledge-graph/polyglot-persistence corpus this and the
prior five batches have drawn from.

---

## Opportunities identified (2026-09-21 pass 2, 11 source reviews)

Scope note: this second pass on the same date covers the 11 reviews from a separate,
later-arriving batch (`product-review-{operational-ontology,claude-reverse-proxy,scienceide,
bendlang-bend,agentpick,dex,dream-rsi}-sep2026.md`, `blog-review-{loftwah,pedramamini,
pjburnhill-typesafe-jev}-gist-sep2026.md`). This continues the pattern of the pass immediately
above: mostly no fit, with a small number of narrow, low-priority, or explicitly conditional
findings.

| Opportunity | Source review | What to do concretely | Priority |
|---|---|---|---|
| Conditional action-gate pattern, only if a "regenerate section in place" capability is ever added | `product-review-operational-ontology-sep2026.md` §9.3 | This repository currently only converts content into templates; it has no write-back-to-source capability today. If it ever gains one (e.g. "regenerate section X in the source template" or "apply this edit back to the original DOCX"), the action-gate pattern (a named action, an explicit precondition such as "the target section still matches its last-known hash," a machine-readable refusal on a stale target, and an audit log of every attempted regeneration) would be a good fit. No action needed while that capability does not exist. | LOW (conditional) |
| Multi-provider LLM-client collapsing via a local reverse proxy | `product-review-claude-reverse-proxy-sep2026.md` §9 | `config/llm_config.yaml` already declares six separate provider blocks (`ollama`, `vllm`, `openai`, `claude`, `openrouter`, `groq`). Standing up `claude-reverse-proxy` in front of each non-Anthropic backend and writing the calling code once against the Anthropic Messages shape would reduce that provider-branching surface. A maintainability refactor opportunity, not a fix for anything currently broken; the tool is three days old and single-maintainer, so pin an exact commit and keep it local-only if ever adopted. | LOW |
| Typed, auditable judgement gate for the optional LLM-normalization step | `blog-review-pjburnhill-gist-typesafe-jev-sep2026.md` §6c | The optional LLM-normalization step (deciding "what content type is this block," "does this section need a table versus a bulleted list") is Choice-shaped over a small, fixed set of template slot types. Not urgent today, since the current template-driven deterministic rendering already minimizes reliance on LLM judgement per its own README, but if that normalization step grows more ambiguous-input handling, the same fixed-option, parallel-evaluation pattern (an open constrained-decoding approach, not a closed vendor API, per `gitops.md` §1) would keep document-structure decisions auditable rather than letting a single free-form LLM call silently decide them. | LOW |

Checked and found no fit from this pass: `product-review-scienceide-sep2026.md` §10.2
("nothing relevant," no document-conversion or template-filling overlap of any kind);
`product-review-bendlang-bend-sep2026.md` §12.3 ("nothing relevant," no code-correctness or
proof-checking need this tool's feature set addresses); `product-review-agentpick-sep2026.md`
§11.3 (no agentic, retrieval, or evaluation-harness overlap); `product-review-dex-sep2026.md`
§10 (explicitly: "no enhancement opportunities are identified for `text2officeprocessor`,"
since it is a largely synchronous, template-driven tool with no long-running,
crash-recovery-sensitive execution profile Dex's durability model would improve);
`product-review-dream-rsi-sep2026.md` §7.3 ("no meaningful applicability," no exploratory
search loop or discovery tree of the kind Dream-RSI's replay-simulator pattern attaches to);
`blog-review-loftwah-gist-sep2026.md` (no gameplay, product-experience evaluation, or
multi-role QA pipeline overlap); `blog-review-pedramamini-gist-sep2026.md` (no high-volume
classification, filtering, or ranking judgment of the kind that tool targets).

## Opportunities identified (2026-09-26 pass, 16 source reviews)

Checked all 16 reviews from the September 2026 batch covering `harnessrouter`, `neo4jev`,
`anyjev`, `raven-evermind`, `microsoft-iq-solution-accelerator`, `kglite`, `kimi-k3-in-c`,
`mini-agi`, `cli-anything`, `kev-0.5b`, the Archer Hume "Jev's Architecture Unmasked" blog,
`dev-0.4b`, `trycua/cua`, and the September updates to `codebase-memory-mcp` and
`aws-context-ontology-accelerator`, plus `contrastive-lm-clm`. **No genuine fit found**,
continuing the pattern of every prior batch: `product-review-neo4jev-sep2026.md`,
`product-review-microsoft-iq-solution-accelerator-sep2026.md`,
`product-review-kglite-sep2026.md`, `product-review-mini-agi-sep2026.md`, and
`product-review-dev-0.4b-sep2026.md` each state "no direct fit" or "no direct applicability"
outright in their own cross-project sections. `product-review-kimi-k3-in-c-sep2026.md` and
`product-review-contrastive-lm-clm-sep2026.md` do not mention this project at all, consistent
with the same no-forced-fit standard.

One flagged candidate was checked against the actual source tree and found not to apply.
`product-review-trycua-cua-sep2026.md` §5 (the "also potentially applicable to companion
repos" note) proposed `cua`'s desktop-automation surface as "a plausible, if heavyweight,
fallback path for office documents that resist programmatic parsing (a legacy `.doc` file, a
scanned form needing GUI-level interaction)." This does not survive a check against
text2officeprocessor's own direction of travel: a grep of `README.md` for "parse" (lines 293,
472, 603) confirms the tool only ever parses Markdown/text/HTML *input*; it has no feature,
planned or present, that reads an existing `.doc`/`.pptx`/`.xlsx` file as input at all. The
tool generates office documents from text-based sources; it never ingests them. `cua`'s
proposed fallback path solves a parsing problem this project structurally does not have, since
there is nothing in its own pipeline (`src/core/parser/preprocessor.py`: md/txt/html to
`ParsedDocument`) for a GUI-automation escape hatch to attach to. Recorded here so a future
pass does not re-investigate the same flag without checking the source first.

This is now the **seventh consecutive batch** to find zero fit for text2officeprocessor. The
standing recommendation is unchanged: a future review batch should deliberately target
document-template-rendering, PPTX/DOCX/XLSX round-trip-fidelity testing, or Office Open XML
manipulation tools specifically.

---

## Update, 2026-09-26 (second 10-link batch)

`product-review-univer-sep2026.md` breaks the seven-batch streak above: `dream-num/univer` is
a mature, Apache-2.0, commercially-backed (DreamNum Co., Ltd., 78 contributors, three years of
history) Office SDK explicitly self-described as "The Office Harness for AI Agents," directly
and substantively on-topic for the first time since this file's original 2026-08-25 pass.

- **A directly evaluable alternative to bespoke Office-format handling**: Univer's headless
  Node.js Facade API, particularly `engine-formula` (a real, tested formula-evaluation engine,
  not a thin third-party wrapper) and its `docs` package, is worth evaluating against
  text2officeprocessor's own template-driven PPTX/DOCX/XLSX rendering pipeline
  (`src/core/parser/preprocessor.py` and whatever renders the final output), given Univer's
  three-year maintenance history and dedicated CI security scanning versus a smaller bespoke
  implementation (`product-review-univer-sep2026.md` §9.1). This is not a drop-in replacement
  recommendation; Univer is a large, 60-package monorepo, and text2officeprocessor's own
  "deterministic rendering, no LLM hallucination in the final output" design principle would
  need to be verified against Univer's own output-determinism guarantees before any adoption
  decision, which this review did not itself test.
- **`dream-num/univer-mcp` is a working precedent for exposing document-manipulation capability
  to an LLM agent via the Model Context Protocol**, worth studying directly if
  text2officeprocessor's own optional LLM-normalization step (currently a non-authoritative
  content assistant per the project's own stated design principle) is ever extended toward a
  more agentic, multi-step document-editing workflow rather than a single-pass normalization
  call (`product-review-univer-sep2026.md` §9.2).
- The review's own §5 (Weaknesses) flags a real caveat directly relevant to any adoption
  decision here: `docs/API_STABILITY.md` states the project is "currently pre-1.0" despite an
  actual package version of `1.0.2`, an internal inconsistency worth factoring into any
  dependency-stability assessment before text2officeprocessor would rely on Univer's API
  surface remaining stable across versions.

No other review from this batch (SEPAGen/SynSEPA, AutoHarness, doximity/mvcc,
stable-worldmodel, TaskTrooper, T2D-Bench, Humyn Labs BRIDGE ASR 2.0, Abide) has any fit for
this project's actual domain (deterministic Markdown/Text/HTML-to-Office rendering); each was
checked against the project's own stated design principles before being ruled out, consistent
with the no-forced-fit standard already established across the seven prior batches above.

## Update, 2026-09-27 (5-link batch: CLM-v0.1-8B, intentional-arrangement-skos, NV-Reason-CXR, NV-Reason-CT, Dormice)

Scope: 5 review topics (3 new reviews, 2 appended updates). No subagents used. Only these 5 topics were rechecked here.

- **A weighted, deterministic section-conformity score for filled templates.** NV-Reason-CT's `r_struct` reward (released in `train/vlm_rewards.py`) scores a generated report against a fixed schema: 0.15 for common-block presence and order, 0.55 for region-specific heading presence and order, 0.20 for non-empty sections, 0.10 for a numbered impression. The paper states plainly that it checks *organisation*, not content correctness. The same idea, adapted to text2officeprocessor's template filling, gives a cheap post-fill validator: did every required heading, slide title or table survive, in the right order, with non-empty bodies? It yields a number that can gate output or trigger a retry, rather than relying on visual inspection alone (`product-review-nv-reason-ct-sep2026.md` §2, §11.3). | MEDIUM |
- **Constraint-list rewriting prompts for "free text into a fixed structure."** NV-Reason-CXR's report-rewriting prompt (published in full in the paper) is a compact example of the constraint style that keeps an LLM from adding headers, lists or intros when a template slot expects plain prose ("Output only the rewritten report, without any additional text, intro, titles, section headers, lists or bullet points"). It is a reusable pattern for text2officeprocessor's markdown-to-slot mapping when slots have strict formatting expectations (`product-review-nv-reason-cxr-sep2026.md` §2). | LOW |
- **CI supply-chain template.** Dormice's `ci.yml` and `pnpm-workspace.yaml` bundle a minimum dependency release age (24 hours), an explicit install-script allowlist, SHA-pinned actions, a read-only workflow token, a short job timeout, and full-history `gitleaks` with a checksum-pinned binary. For a Python repo, `uv`'s `--exclude-newer` gives the release-age effect (`product-review-dormice-sep2026.md` §3, §10.1). | LOW |

CLM and intentional-arrangement-skos have no fit for text2officeprocessor's document-conversion domain; both were checked against its stated scope before being ruled out.

## Update, 2026-09-29 (literature applicability, Sep-27 to Sep-29 paper intake)

Scope: papers catalogued into the VERITAS academic literature catalogue between 27 and 29 September 2026, checked against text2officeprocessor's stated scope (deterministic, template-driven conversion of Markdown, text and HTML into PPTX, DOCX and XLSX, with the LLM limited to normalising and tagging). Written without any Agent/Task subagent.

- **Serialise tables as HTML or separator-based text when the LLM normalisation step sees them.** Large Language Model for Table Processing: A Survey, Lu et al., 2025, DOI 10.1007/s11704-024-40763-6 reports that HTML and separator-based text (Markdown or CSV) are the most effective table formats for LLM input, and that trained 7B table models rarely beat prompting a strong general model. For the HTML and Markdown to XLSX path, keeping tables in one of those two forms during normalisation (never a flattened prose rendering) is a low-cost default. | MEDIUM |
- **A claim-level check that normalisation added no content.** The "LLM as assistant, not author" principle can be tested rather than assumed. RT4CHART, Yu et al., 2026, arXiv:2603.27752 (preprint) detects hallucinated claims in RAG output by claim-based local checking against the source (answer-level F1 0.776 against 0.424 for the strongest baseline on RAGTruth++). The same claim-by-claim comparison between the input text and the LLM-normalised text would flag any sentence the normaliser introduced before rendering. | LOW |

The remaining sources in this intake (knowledge-graph question answering, differential privacy, zero-knowledge proofs, multi-agent aggregation, agent security) have no fit for a deterministic document converter; they were checked against its scope before being ruled out.


## Update, 2026-10-03 (25-link batch: RRSI, Laya, self_driving_data_analyst, TokenJam, SkillOpt, OpenShell, LitReviewKit, oxilite, moduletto, formal-web, tauri-plugin-webrtc, qrtc, tchap-desktop PR 263, vLLM Semantic Router, magpie, Caliper, scientific-agents, cpu-performance-engineering, Magnitude, Context Language Models, conduit, jevgrep, FluxServe, OpenHuman, human-review)

Scope: only the 25 reviews of this batch were rechecked for this file (each is `product-review-<name>-oct2026.md` in `project-veritas/docs/research/Work-in-progress/reviews/`). No subagents used. Older reviews not yet mined are tracked separately.

- **Evaluation harness for extraction skills.** SkillOpt's benchmarks include SpreadsheetBench, OfficeQA and DocVQA, which overlap this tool's domain; their adapters are a ready harness (`product-review-skillopt-microsoft-oct2026.md` §9). Combine with a Caliper-style regression spec (false success, stale context, runaway loop) for the extraction skills (`product-review-caliper-edonadei-oct2026.md` §9). | MEDIUM |
- **Sandbox the converter.** Parsing untrusted Office files is a classic exploit surface; run it under a deny-by-default sandbox (`product-review-openshell-nvidia-oct2026.md` §9). | MEDIUM |
- **Schema-constrained extraction output.** If local models are used for parsing, GBNF or JSON-Schema-constrained decoding gives structurally valid output; measure content quality separately (`product-review-magnitude-inference-engine-oct2026.md` §8). | LOW |
- **Cheap triage.** A calibrated decision model for document-type triage and per-field yes/no checks on extracted spans (`product-review-laya-nandhakishorm-oct2026.md` §9); route by document complexity with a semantic router (`product-review-vllm-semantic-router-oct2026.md` §8). | LOW |
- **Ask questions of an extracted sheet.** The investigation-loop and DuckDB-tool pattern from `product-review-self-driving-data-analyst-oct2026.md` §9, re-implemented clean-room (no upstream licence). | LOW |
- **Measure the pipeline properly.** Per-step cost spans and downsize candidates from TokenJam (`product-review-tokenjam-oct2026.md` §9), and the measurement-pitfalls section of the CPU performance reading list when benchmarking batch throughput (`product-review-cpu-performance-engineering-oct2026.md` §7). | LOW |
- **Annotation anchoring.** human-review's anchor-text approach is a reference for stable review annotations on extracted documents (`product-review-human-review-petergyang-oct2026.md` §6). | LOW |

No fit from conduit, FluxServe, the CrabNebula repos, formal-web, scientific-agents, OpenHuman, RRSI, oxilite or Context Language Models.


## Update, 2026-10-04 (recheck of the 183 older reviews not yet mined: Jun to Sep 2026 product, paper and blog reviews)

Scope: reviews in `project-veritas/docs/research/Work-in-progress/reviews/` that no enhancement file cited yet. Read directly with no subagents; about 25 low-relevance items (leaked-source repos, tier-2 dev-tool and scraping clusters, robotics and video items) were read at summary level only and are not listed. Review names below omit the `product-review-` prefix and `.md` suffix.

- **Native RTF, EPUB and ODT parser.** anydoc (`anydoc-aug2026` §4) parses formats that a plain text read would corrupt, and its typed `ConvertError` enum (Unsupported, Malformed, Encrypted, ResourceLimit, MissingPart) is a good model for this tool's failure reporting; its speed claim over LibreOffice is self-reported, so measure first. Direct fit for an Office-document processor. | HIGH |
- **Style-preserving md to docx.** edgemint (`edgemint-aug2026` §5) extracts a `styles.json` from a template docx and applies it on conversion, plus golden-fixture byte-level regression tests; both apply directly to an Office output stage. | HIGH |
- **OCR fallback for scanned pages.** docTR as the second-stage OCR when a text-layer parser returns nothing (`doctr-aug2026` §6), Dolphin's upfront digital-versus-photographed classification (`dolphin-aug2026` §5), olmOCR (`olmocr-aug2026` §5), dots.ocr (`dots-ocr-aug2026` §5). Compare them on one shared benchmark instead of vendor numbers. | HIGH |
- **Benchmark method.** olmOCR-Bench and the dots.ocr multi-benchmark averaging (`dots-ocr-aug2026` §5), and pdf-inspector's fixed corpus, pinned versions and named metrics (NID, TEDS, MHS) (`pdf-inspector-aug2026` §5), as the template for any parser comparison; report TEDS for tables. | HIGH |
- **Hidden-text filtering.** OpenDataLoader PDF strips hidden, transparent and off-page text before extraction (prompt-injection defence) and offers a PII option; add as a benchmark arm and as a checklist item (`opendataloader-pdf-aug2026` §6). | MEDIUM |
- **Table extraction.** Open Parse as a small MIT table-to-Markdown candidate (`open-parse-aug2026` §5); Tabular Review's pattern of natural-language column prompts with per-cell source quotes (`tabular-review-aug2026` §4) for a "define columns, extract across documents, verify each cell" feature. | MEDIUM |
- **Chunking evaluation.** Adaptive Chunking's five intrinsic metrics, including the coreference-break metric, to evaluate chunking without downstream labels (`adaptive-chunking-aug2026` §7). | MEDIUM |
- **Typed extraction and evaluation.** Hyper-Extract's typed schema extraction (`hyperextract-review`), MinerU as a parser comparison point (`mineru-document-parsing-evaluation`), Unlimited OCR for long-horizon pages (`paper-review-unlimited-ocr-2606.23050`). | MEDIUM |
- **Licence block.** Chunkr and Firecrawl are AGPL-3.0; do not embed (`chunkr-aug2026` §7, `firecrawl-aug2026` §3). | INFO |
- **Document-structure retrieval.** PageIndex's tree-structured retrieval with explicit page and section references (`pageindex-aug2026` §5) for question answering over long extracted documents. | LOW |

No fit from the agent-memory, ontology and graph-database reviews.


## Update, 2026-10-10 (literature applicability, Oct-3 to Oct-10 paper intake)

Checked the academic rows added after 29 Sep 2026. The slide and document-generation benchmarks (PPTAgent, SlidesGen-Bench, PPTArena, SeaSlides, GUIDE and the rest of that group) were already catalogued and placed in the slot 37 paper folder, so nothing new is added here. No further fit from the other new rows (DocSeeker and the chart-extraction paper concern reading documents, not generating them).


## Update, 2026-10-10 (14-review batch and recheck of older reviews not yet cited)

Scope: the 14 reviews of 2026-10-10 plus about 90 older product reviews not yet cited by any enhancement file. Read directly with no subagents.

- **Comparator and metric source for the empirical study.** The GAIK `brief-to-slides` skill builds decks from a Python spec with a text-height DSL, then checks them: notes present, timings sum, no leftover template text, overflow, and a slide-level diff to prove a targeted edit changed nothing else. First-hand: the example spec built a 6-slide deck and rendered cleanly through LibreOffice; the checker itself needs Playwright and was not run. Run it as an arm (spec-first agent) beside a free-form python-pptx agent, scoring overflow count, timing sums, leftover text and untouched-slide diff. Compare with our own `office-template-fill` skill (`product-review-gaik-brief-to-slides-oct2026.md` §3, §7). | HIGH |
- **Document-edit environments with a rubric.** Score runs through an OpenEnv rubric tree (layout checks, text preserved, no overflow) so each criterion is logged; the core API ran locally (`product-review-openenv-oct2026.md` §7). | MEDIUM |
- **Sanitise text before it enters a file.** HackMyAgent's Unicode check found zero-width characters, mid-file BOMs and bidi overrides in extracted PDF and web text on our own corpus. Strip them in the input normalisation step (`product-review-hackmyagent-oct2026.md` §3). | MEDIUM |
- **Input side: formulas and multilingual OCR.** Marker's formula recognition and OCR for standards-heavy documents, and its typed converter and renderer split; its OpenRAIL-M terms need an ADR line (`product-review-marker-aug2026.md` §5). EdgeParse as a deterministic, no-GPU first pass for born-digital PDFs, with bounding boxes (`product-review-edgeparse-aug2026.md` §6). | MEDIUM |
- **Image-based render check.** PixelRAG's idea of handing a page image to the model instead of parsing markup, applied to a rendered slide or page as a visual QA step (`product-review-pixelrag-aug2026.md` §6). | LOW |
- **Security note for the input path.** MarkItDown's prominent warning about I/O privilege scope is worth matching in this tool's documentation (`product-review-scraping-crawling-toolkit-cluster-aug2026.md`). Unstract is AGPL and its strongest features sit in the paid tier; do not adopt (`product-review-unstract-sep2026.md`). | LOW |
- **Stale-instruction audit.** Run the prompt-audit procedure on this repository's new `CLAUDE.md` once; apply nothing automatically (`product-review-anthropic-skills-claude-api-prompt-audit-oct2026.md` §7). | LOW |

No fit from the reasoner reviews, Operator Memory, Agent-Reach, JarvisCodeAtlas or the memory cluster.

## Update, 2026-10-14 (64-review batch, 5 re-reviews, and recheck of the 57 older reviews no enhancement file cited yet)

Scope: the reviews written on 2026-10-14 in `project-veritas/docs/research/Work-in-progress/reviews/` plus 57 older reviews that no enhancement file named. Read directly with no subagents. Nothing below was run by us. Review names omit the `product-review-` prefix and the `.md` suffix.

**For the empirical document-engineering study**

- **The baseline to beat.** Octop, a large vendor's agent product, ships the Anthropic Office skills as its document engine instead of building one. Template fidelity of text2officeprocessor against those skills on the same inputs is the comparison a reviewer will ask for (`octop-oct2026`). | HIGH |
- **Reliability as pass^k.** Run each conversion k times with executable fidelity checks; report the share of inputs that pass all k, the number a user cares about (`thinkingbox-oct2026`). | HIGH |
- **Text-preserved checks, three levels.** (a) Containment: every output sentence traces to an input sentence (`production-rag-assistant-groundedai-oct2026`). (b) Unsupported spans flagged by a local span model (`vllm-sr-vela-20-oct2026`). (c) Chunk anchors into the original bytes and an origin field per chunk as the provenance to prove it (`utopia-deeplethe-oct2026`). Report as separate checks. | HIGH |
- **Fidelity checks as claim records** with input span and output span as evidence, and WITHHELD when a layout check cannot run, so a missing check never counts as a pass (`eio-agents-oct2026`). | MEDIUM |
- **Document-edit environment.** Seed a template, let the agent edit, grade by reading the file back and checking layout and preserved text; reset between runs (`agentenv-framework-oct2026`). | MEDIUM |
- **Render, compare, fix, revert.** Generate the document, render to an image, compare with the request, apply local fixes, revert a failed fix; report quality against a time or token budget, with tool-only, agent-only and tool-plus-agent as conditions (`review-nvidia-gator-project-site-oct2026`). | MEDIUM |
- **Deterministic checks for the intermediate representation** (JSON correctness, pattern match) from DeepEval; faithfulness only for what code cannot check, with a local judge (`deepeval-oct2026`, `blog-review-deepeval-introducing-jev-as-a-judge-oct2026`). | LOW |
- **Vision models read the expected value, not the printed one,** when a form contradicts its template. Keep deterministic OCR and layout parsing as the primary path; the public counterfactual image set is a five-minute probe of any vision model before use (`do-vlms-actually-see-oct2026`, `review-hf-dataset-vlm-bias-counterfactual-images-oct2026`). | MEDIUM |
- **Injection test.** A template or source file with an embedded instruction; the processor must treat it as content (`uber-adr-oct2026`, Insecure Output Handling). | LOW |

**Design and distribution**

- **Closest relative: CADAM.** Text to a compilable intermediate (OpenSCAD there, a document description here), deterministic rendering, parameter edits without calling the model again. Borrow the parameter panel idea: expose template fields as editable parameters after generation. Its code is GPL-3, take the idea only (`cadam-oct2026`). | MEDIUM |
- **Expose the pipeline as an MCP server or tool module** so agent platforms can call it: AgenticOS, apowerb and TrueForge all bundle document tools and are distribution channels (`agenticos-oct2026`, `apowerb-oct2026`, `trueforge-aug2026` §9). An approval checkpoint before a file is written. | MEDIUM |
- **A generated CLI** from the FastAPI OpenAPI document (`lathe-oct2026`) with the `--json` and no-secrets-in-arguments conventions (`tlgr-oct2026`). | LOW |
- **"Verify references" option** on generated documents that contain a reference list (`citeverify-oct2026`). | LOW |
- **Installer etiquette:** `--dry-run`, pinned versions, an honest "what this does not undo" note (`lazy-starter-kit-oct2026`). | LOW |
- **Small decision model** for "which layout fits this block" as a choice with probability, instead of free text. Low priority (`unsloth-oct2026`, `vllm-sr-decision-20-oct2026`). | LOW |

**From the 57 older reviews not yet cited**

- **Native extraction, never through PDF.** The internal pipeline review already specifies DOCX and PPTX extraction straight from the XML with a style file (`_style.json`: theme colours, fonts, heading styles, page size) and chart data kept as data. The same style file is the natural template description for generation, so reading and writing share one schema (`document-processing-pipeline-review`, steps D and P). | MEDIUM |
- **Text description to field list to typed model.** The generic knowledge-extraction tool turns a plain description of wanted fields into a Pydantic model. Use the same step to let a user define a document template's fields in words (`generic-knowledge-extraction-tool-sep2026` §8). | MEDIUM |
- **DocLang** was flagged as worth a follow-up as a document description language; check it against our intermediate representation before the paper (`insforge-fabro-doclang-aug2026` §5). | LOW |
- **Open semantic-interchange formats** as a target schema for tables produced in reports (`apache-ossie-oct2026` §7). | LOW |

No fit from the memory, hardware, graph-database, security-only and leaked-source items.

## Update, 2026-10-18 (19-review batch: xerj, RLM_Wikidata and wikidata-search-traces, LightOnOCR-3, cortex-db, AI WorkDeck, rtk, OLMapp, clisbot, awesome-free-llm-apis, marvis, AndroidHarness, tiny-audio, Agent Mesh, ESPectre, homotopy-gpg, Kander, Prime Agent, alias3-micro-1026 (CT0), AAArena)

1. **Evaluate more OCR and document models** (`product-review-lightonocr-3-oct2026.md` §7). The LightOnOCR family (about 1B) is a candidate for the document-processor head-to-head against PaddleOCR and SmolDocling. Use the LightOnOCR-2 paper (the v3 paper does not exist), pin model digests, and run on the veritas server. Record licence per checkpoint.
2. **Sealed conformance checker with retained-best scoring** (`product-review-aaarena-oct2026.md` §7 and §8). Iterative generation against a hidden conformance suite; keep the best snapshot; separate cheap probes from official scoring.
3. **False-green test check** (`product-review-kander-oct2026.md` §7 item 4, §8). For every conversion test ask "can this check fail?" and have an independent reviewer model confirm. Review findings carry dispositions.
4. **Evidence contract for extracted content** (`product-review-aiworkdeck-oct2026.md` §7). Every extracted field carries source id, locator (page, bbox), content hash and as-of date, so a generated Office file can be traced back to its source passage.
5. **Skills as importable Python packages** (`product-review-prime-agent-oct2026.md` §8) as a packaging model for reusable conversion workflows.
6. **Prompt-injection screening before processing untrusted documents** (`product-review-alias3-micro-ct0-oct2026.md` §7 item 1): calibrate any learned guard on our own documents and report detection at a fixed false-positive rate; the paper's own injection result shows a transferred threshold failing.
7. **Output compression for CLI tools** (`product-review-rtk-oct2026.md`) only as a disclosed variable.

No novelty threat. No action: cortex-db, homotopy-gpg, marvis, clisbot, AndroidHarness, ESPectre, OLMapp, Agent Mesh, tiny-audio, xerj (beyond item 4's id scheme).

## Update, 2026-10-18 (second batch, 18 links: Persona-Flow-Chat, crw, SWE-sweep, explainroo, Strands Decider, Agent Desk, Session Intelligence, Tetriz Harness, jev-ultrafast (recheck), Graphicle, Archify, opencode (recheck), Harness2, iFixAi, eve, NL Data Analyst Agent, Hyperlight, tt-metal)

1. **Grounding and mismatch gates around generation** (`product-review-nl-data-analyst-agent-oct2026.md` §5, §6): check extracted or generated content against source tables before delivery, with a bound original request and typed verdicts.
2. **Typed document routing** (`product-review-strands-decider-oct2026.md` §8): which extraction schema, is a field filled in (vision mode), with confidence and escalation.
3. **Hidden conformance suite with oracle and regression gate** (`product-review-swe-sweep-oct2026.md` §8, §7 items 2 and 7): find-and-fix defect tasks on generated documents; regression of previously passing checks scores 0; every task has an oracle that must score full.
4. **Typed-source validation pipeline** (`product-review-archify-oct2026.md` §6 item 6): inject known defects into generated documents and measure which gate catches them (rounds to pass, first-detection stage).
5. **Office-task benchmarks as external test material** (`product-review-google-harness2-oct2026.md` §8): WorkBuddy-Bench office tasks and JobBench professional work are document tasks usable as extra test cases; check licences first.
6. **Web page to markdown** (`product-review-crw-fastcrw-oct2026.md` §7) for HTML inputs; comparison point for its own HTML handling.
7. **Sandboxed execution of templates or macros** if added (`product-review-hyperlight-oct2026.md`).

No novelty issue. No action: tt-metal, Persona-Flow-Chat (malware lure), Agent Desk, Session Intelligence.

## Update, 2026-10-18 (recheck of older reviews not yet mined: Aug to Oct 2026 product reviews)

Scope: every review in `project-veritas/docs/research/Work-in-progress/reviews/` whose topic no enhancement file mentioned yet (16 of 160 name-matched candidates; the rest were already covered under short names). Read directly, no subagents. Review names omit the `product-review-` prefix and `.md` suffix. Six items (lifeos, ruview, qwen3-nvfp4-nvidia, llm-serving-infra-tier2, reasoning-embedding, text-to-kg blog) have no fit for this target.

- **Parameter edits without regeneration.** `cadam-oct2026` §4 already listed; the older `claude-code-devtools-tier2-aug2026` adds only the spec-first, plan-then-review workflow (Superpowers) as a development habit, not a product feature. | LOW |

## Update, 2026-10-18 (second pass on the code of items first marked "no action")

Requested by Dan: the lack of a paper is never a reason to skip an item; where the code is good, find what can be integrated. Source reviews each carry a "Second Pass on the Code" section. Review names omit the `.md` suffix.

1. **Tracked-change edits** (`product-review-aiworkdeck-oct2026.md` Second Pass 1): when editing an existing DOCX, write insertions and deletions as tracked changes the user accepts or rejects. | HIGH |
2. **Scanned and image input** (`product-review-lightonocr-3-oct2026.md` Second Pass 1 and 2): an OCR rung with typed blocks (text, table, formula, chart as HTML table) for the reading side; 0.8B model, Apache-2.0. | HIGH |
3. **Extractor reference** (`product-review-xerj-oct2026.md` Second Pass 3): docx, pptx, xlsx, pdf, epub extractors in Rust under Apache-2.0 as a readable comparison for our reader. | MEDIUM |
4. **Fixture-driven conformance suite** (`product-review-crw-fastcrw-oct2026.md` Second Pass 5): a fixture folder per input type with expected output. | MEDIUM |
5. **Automated rendering checks** (`product-review-archify-oct2026.md` Second Pass 1 and `product-review-explainroo-oct2026.md`): geometry and overlap checks on rendered output before a human looks. | MEDIUM |
6. **Parameter edit without regeneration** (CADAM review, Oct-14): still the main design habit for generated documents.

Earlier "no action" for marvis, clisbot, AndroidHarness, ESPectre, OLMapp, Agent Mesh, tiny-audio, cortex-db and homotopy-gpg stands after a second look at the code.

## Update, 2026-10-19 (third batch, 14 links)

Source reviews are in `project-veritas/docs/research/Work-in-progress/reviews/`. Ranked for this repo.

1. **Equation and figure recovery from multimodal parsing** (`product-review-rag-anything-aug2026.md`, second pass): OMML recovery for formulas and table-aware handling; test against our own Word fixtures before adoption.
2. **Open-path carry-over for long numbered documents** (`product-review-qwen35-9b-policy-structure-lora-oct2026.md` §8): continuation stubs for content crossing page breaks, deterministic merge, slice-and-remerge identity test as a unit test.
3. **Offline raster to vector** (`product-review-getvect-oct2026.md`): measurement harness and dead-gate rule for any image-to-shape conversion step; offline by design.
4. **Faithfulness of generated summaries** (`product-review-ragas-oct2026.md` §7): quoted-span check for extracted figures; telemetry off if the library is imported.
5. **Preview-then-write with a dropped-items list** (`product-review-showagent-oct2026.md` §6) for any lossy conversion.
6. **Test the repo's agent instructions** with the rule-removed control (`product-review-cat-holdmyspot-oct2026.md` §7), if agent instructions exist.

No novelty threat. No action: OnionClaw (lure), hal0, gitai, TimesFM.


#
### Review Files Renamed (2026-10-20, second split)

Four combined cluster reviews were split into one review per tool (originals kept as `.bak-2026-10-20-split-into-per-tool-files`). Cite the new files:

| Old combined file | New per-tool reviews |
|---|---|
| `product-review-kg-reasoning-engines-cluster-aug2026.md` | `product-review-cozodb-aug2026.md`, `product-review-souffle-aug2026.md`, `product-review-rdfox-aug2026.md`, `product-review-vadalog-aug2026.md`, `product-review-graphdb-aug2026.md`, `product-review-stardog-aug2026.md` |
| `product-review-data-infra-utilities-tier3-aug2026.md` | `product-review-nango-aug2026.md`, `product-review-pgturbohybrid-aug2026.md`, `product-review-agentfs-aug2026.md`, `product-review-cocoindex-code-aug2026.md`, `product-review-git-for-data-bauplan-aug2026.md`, `product-review-turbovec-aug2026.md`, `product-review-mirage-strukto-aug2026.md` |
| `product-review-open-rag-platforms-tier3-aug2026.md` | `product-review-ragflow-aug2026.md`, `product-review-dify-aug2026.md`, `product-review-onyx-aug2026.md`, `product-review-searxng-aug2026.md` |
| `product-review-scraping-crawling-toolkit-cluster-aug2026.md` | existing `product-review-firecrawl-aug2026.md` and `product-review-browser-use-aug2026.md`, plus new `product-review-crawl4ai-aug2026.md`, `product-review-crawlee-aug2026.md`, `product-review-scrapy-aug2026.md`, `product-review-markitdown-aug2026.md`, `product-review-scrapling-aug2026.md`, `product-review-scrcpy-aug2026.md`, `product-review-autoscraper-aug2026.md`, `product-review-curl-impersonate-aug2026.md` |

Corrections from the code study: CozoDB is MPL-2.0 (not MIT or Apache) and dormant since December 2024; Dify's licence adds a multi-tenant ban and a branding clause (not OSI open source); Onyx is MIT outside its `ee` directories and proprietary inside them; the only public Vadalog repository holds baseline code, not the engine; AgentFS has no top-level licence file; Nango stores credentials in clear if no encryption key is set.



### Update, 2026-10-20 (ten-link batch: Harness-RSI, Oumi, OpenMeld, LMCache, Summer, Backenly, graph-attention-engine, OpenDocRouter, Nanobrowser)

1. **OpenDocRouter:** per-page typed result record (status, markdown, cost, error type), retry without double charge, recipe versioning; hosted use on public documents only (`product-review-opendocrouter-oct2026.md` section 5).
2. **Oumi:** recipe-as-config pattern for any fine-tuning of a parser or extractor; keep telemetry off (`product-review-oumi-aug2026.md`).



### Update, 2026-10-20 (fifth split, HKUDS tools)

1. **LibreOffice, draw.io and Obsidian harnesses** exist in CLI-Hub (`product-review-cli-anything-sep2026.md`, second pass); useful to compare against our own document pipeline, to be pinned by commit and hash if tried. No measured evaluation exists for them.
2. Nothing else from the HKUDS set applies.

### Review Files Renamed (2026-10-20, fifth split)

The combined `product-review-hkuds-mini-tools-cluster-aug2026.md` was split into one review per tool (original kept as `.bak-2026-10-20-split-into-per-tool-files`). Cite the new files: `product-review-openspace-aug2026.md`, `product-review-openharness-aug2026.md`, `product-review-clawteam-aug2026.md`, `product-review-catchme-aug2026.md`, `product-review-nanobot-aug2026.md`, `product-review-deepcode-aug2026.md`, `product-review-deeptutor-aug2026.md`, `product-review-agentspace-aug2026.md`, `product-review-futureshow-aug2026.md`, `product-review-openphone-aug2026.md`. CLI-Anything already had `product-review-cli-anything-sep2026.md`; its code-study section was appended there (second pass, 2026-10-20).

Corrections from the code study: AgentSpace is Apache-2.0 (the old file said MIT); OpenSpace's "Cold to Warm" score is a same-task, verifier-informed replay (retention, not transfer) and its bundled telemetry module is unused code; ClawTeam's "dynamic team formation" is a skill the leader agent follows, with permission skipping on by default; CatchMe is a whole-screen recorder whose retrieval is untested, so it is not independent evidence for "vectorless beats vectors"; OpenHarness reuses Claude Code and Codex subscription tokens; DeepCode's human-expert claim rests on a three-paper subset and an LLM judge; OpenPhone is now HKUDS/PhoneCLI and its cloud-cost claim is about a 10 percent cut in cloud calls; CLI-Hub installs unpinned code from a registry read from `main`.


## Update, 2026-10-21 (RongxinAI, Unlimited-OCR repository, Hermes plugins, OpenQodex, Hands-On Deep Research Agent with Review, Dexto; recheck of older reviews)

Source reviews in `project-veritas/docs/research/Work-in-progress/reviews/`.

1. **Office-output gate: schema check before render** (`product-review-rongxinai-zhiyuan-oct2026.md` §3, §6). RongxinAI builds slides from a typed DeckSpec, validates the file against OOXML XSD and renders it before delivery, and lints skills. Add the same three steps as a deterministic gate in front of the PPTX, DOCX and XLSX writers here: spec validation, XSD validation of the produced package, visual render check by a person on a sample. Their code is AGPL-3.0, so take the design only.
2. **Scanned input via an OCR engine condition** (`product-review-unlimited-ocr-repo-oct2026.md` §6; `product-review-vllm-aug2026.md` §11). If the processor accepts scanned PDFs or images, compare Unlimited-OCR (served through vLLM, MIT), LightOnOCR-3 0.8B (Apache-2.0), olmOCR and Docling on one scripted set (character error rate, table TEDS, repetition counter, Spanish and German pages). Benchmarks of the vendors differ (OmniDocBench against olmOCR-Bench), so no vendor number transfers. The upstream repo has no tests and a committed 40 MB wheel: use the Hub weights and vLLM, not the repo.
3. **Completeness script** (`product-review-openqodex-oct2026.md` §7.5). A generation run is "incomplete" unless every validator finding has a recorded verdict and every changed slide or sheet was shown to the checker. Same pattern for the QA agent.
4. **Sandbox for generated code** (`product-review-hermes-official-plugins-oct2026.md` §4). If the processor executes model-written Python to build files, run it under a `bwrap` profile (read-only root, writable output directory, no network, memory and CPU limits, fail-closed when the probe fails). State the isolation level and what it does not cover.
5. **Reviewer fail-open lesson** (`product-review-hands-on-deep-research-agent-with-review-oct2026.md` §4). If a quality check cannot run, mark the output "unchecked" in the file metadata, never deliver it as checked.
6. **Licence notes:** Dexto is Elastic License 2.0 (not open source) and RongxinAI is AGPL-3.0; neither can be embedded in a permissively released tool. Dexto's analytics are on by default.
7. **No use now:** KronLSTM (`product-review-kronlstm-oct2026.md` §8).

**Novelty:** none of the nine items threatens the tool. The DeckSpec plus XSD gate shows that schema-validated Office generation exists in an open project; scope any novelty wording to what we reviewed.

## Update, 2026-10-26 (26 links)

Source reviews in `project-veritas/docs/research/Work-in-progress/reviews/`.

1. **Claim and number check on generated reports** (`product-review-citeproof-oct2026.md` §7). Every number and quote in a generated document must appear in the quoted source text; refuse otherwise, and mark unreachable sources unverified.
2. **Table lint before summarising** (`product-review-lumen-oct2026.md` §7). Run a deterministic data-quality check (missing values, sentinels such as -9999, numbers stored as text, constants, outliers) on tables extracted from Office files before a model writes about them; a clean table costs no model call.
3. **Declarative spec as model output** (`product-review-lumen-oct2026.md` §6). The model fills a YAML or JSON layout spec that a validator checks, which matches the DeckSpec plus schema gate already noted from RongxinAI.
4. **Layout and content class decisions** (`product-review-decisionformer-oct2026.md` §7). Cheap one-pass typed questions for slide or sheet type with entropy confidence; low confidence goes to the user.
5. **Section-aware chunking** (`product-review-ragify-oct2026.md` §7). Split long inputs at numbered headers; reimplement, since that repo has no licence.

**Novelty:** none of these threatens the tool.

## Update, 2026-11-01 (28 reviews: vkgqa, NVIDIA Auto Ontology, Spider 2.0, Walrus Memory, TokenEconomizer, Cloudflare audit skill and others)

Source reviews in `project-veritas/docs/research/Work-in-progress/reviews/` (suffix `nov2026`). Older reviews of repos that were in the same link list (cognee, OPTIMAR, Open Ontologies, Helix Foundry, Graphicle, PixelRAG, LLM Wiki, Understand-Anything, Unlimited-OCR, GLiNER, the coding-agent course) were not rewritten; see their existing reviews.

1. **OCR for scanned inputs** (`product-review-indra-ocr-datalab-nov2026.md` §9). CPU, Urdu and Spanish supported, licence caveat on weights (competition clause).
2. **MinerU-based parsing as an alternative extractor** (`product-review-carrel-ontology-augmented-generation-nov2026.md` §8).
3. **Google Sheets and Docs API editing** instead of generating files (`product-review-google-workspace-mcp-nov2026.md` §7, §8). Reference only; narrow scopes.
4. **Record the manual office workflow once** to derive the generation steps (`product-review-skill-recorder-microsoft-nov2026.md` §8).
5. **Design pass for generated slides and documents** (`product-review-impeccable-pbakaus-nov2026.md` §8).
6. **Grade the final artefact state**, not the agent's account (`product-review-spider2-xlang-nov2026.md` §8), and use an adaptive gold that accepts several valid layouts (`product-review-vkgqa-vocabulary-mismatch-nov2026.md` §9).
7. **Evidence-state vocabulary for generated sheet claims** (`product-review-nvidia-auto-ontology-nov2026.md` §9) and **single-SQLite state** (`product-review-lemonclaw-nl8590687-nov2026.md` §8).
8. **Micro-skills for repeatable quirks** (library versions, command spellings) (`product-review-tokeneconomizer-microsoft-nov2026.md` §8).
9. **Extraction comparison point with page locations**, public samples only (`product-review-nace-ai-nov2026.md` §7).

**Novelty:** none.

## Update, 2026-11-01 (follow-ups: ontology-sql-eval, Agent Substrate)

1. **One grader for every condition and typed outcomes** (`product-review-nvidia-ontology-sql-eval-nov2026.md` §3, §9): a single scoring module for all output layouts, and distinct codes for no output, wrong output and unusable gold.
2. **Sandbox boundary for generated macros and formulas** (`product-review-agent-substrate-nov2026.md` §9): treat generated office code as untrusted output; run in a no-network, no-credential process. Pattern only, no platform.

## Update, 2026-11-01 (second pass over older reviews)

1. **Baseline to beat** (`product-review-octop-oct2026.md`, text2officeprocessor row): a vendor ships the Anthropic Office skill scripts (unpack OOXML, edit XML, validate, repack) as its document engine. A DocEng study should compare template fidelity against that approach, using the public ISO/IEC 29500 schemas for validation, not the bundled code.
2. **Parameter edits without regeneration, compile errors fed back in a bounded retry** (`product-review-cadam-oct2026.md`, text2officeprocessor row). "Compiles on first attempt" is the study metric.
3. **Code graph for the agents working on this repo** (`product-review-graphicle-oct2026.md` §8, item 1): a single binary with no model calls for code graphs; trial on one clean clone before replacing graphify.
4. **Cold-start cost** (`product-review-graft-aug2026.md` §9): same trial as above, measured in tool calls.
5. **Typed outcomes and a single shared grader** for generated-sheet checks (`product-review-nvidia-ontology-sql-eval-nov2026.md` §9) and the typed patch idea (`product-review-ontocast-aug2026.md` §9.1) for "regenerate section X" edits, if that feature is added.
6. **Not applicable:** voice dictation (`product-review-openwhispr-sep2026.md`), no audio scope here.

Novelty: none of these pre-empts the repo's aim. Not read: non-borrow sections.

## Update, 2026-11-01 (six repos: Floorplan, MCPJungle, Incognide, Coddy Agent, ub-mode, OvertChat)

1. **Sandbox checklist for generated macros, formulas or scripts** (`product-review-overtchat-nov2026.md` §8 item 1, §9): per-run user, no network, read-only root, seccomp, kill and clean after a run, never follow links when collecting outputs. High priority if any generated code is executed.
2. **Validate before writing the output file and keep the old copy** (`product-review-floorplan-nov2026.md` §8 item 2, §9).
3. **Empty-function test rule for renderer tests** (`product-review-ub-mode-nov2026.md` §8 item 2).
4. **Comparison point:** in-app DOCX, XLSX and PPTX editing in `product-review-incognide-nov2026.md` §9; no code reuse.
5. **Gherkin scenarios** for conversion behaviours (`product-review-coddy-agent-nov2026.md` §8 item 5), low priority.

Novelty: none pre-empts the repo's aim. Not read: non-borrow sections.

## Update, 2026-11-02 (literature check)

Checked the papers catalogued 14 October to 2 November against this repo (markdown to Office conversion with template fidelity). No new item applies: none of them concerns document layout, template cloning or Office file formats. The only transferable point is general: Rethinking Verification in Agent Harnesses, Zhang et al., 2026, arXiv:2610.34577 (preprint) shows an independent reviewer beats in-loop reminders, which supports keeping the rendered-slide visual check as a separate step from generation. Nothing to change in the plan.


## Update, 2026-11-07 (Nov-7 batch: 32 reviews)

1. **Round-trip editing problem** (`product-review-incarnamind-nov2026.md` §9): Word editing with untouched parts preserved and edits as tracked changes is the same problem; read its method and tests and compare with ours. Candidate source of test cases.
2. **Reader for round-trip tests** (`product-review-pagesift-nov2026.md` §9): use it to read back generated docx, xlsx and pptx and compare structure kept (write, read back, diff). Only for tests; AGPL applies.
3. **Docs and self-check rules** (`product-review-papermorph-nov2026.md` §9): docs match code, tools state failures, a fresh-agent trial of the skill; frame-based visual self-check for generated slides.
4. **PII redaction and entity extraction on office documents, CPU only** (`product-review-sauerkrautlm-glinerel-nov2026.md` §9): candidate component after a licence check (LFM Open License) and a test on our own documents.
5. **Classification and moderation steps** (`product-review-liquid-d1-3b-nov2026.md` §9): one-pass calibrated decisions as a cheap gate; custom remote code must be read before use.
6. **Writing steps** (`product-review-claude-night-market-nov2026.md` §9): `scribe` for simplified technical English; comparison only.
7. **Parser comparison** (shared with the ingestion benchmark): the readers bundled in `product-review-easymint-nov2026.md` §9 (`exceljs`, `mammoth`, `pdf-parse`) are the same class of libraries; check whether they cover edge cases ours miss. Nothing to copy.
8. **Output target** (`product-review-37studio-nov2026.md` §9): HTML-to-video as a possible extra output beside PPTX, DOCX and XLSX (low priority). Exposing converters as endpoints (`product-review-windmill-nov2026.md` §9): low priority.
9. **Development-session cost view** (`product-review-agentplay-nov2026.md` §9): run `stats` on our own sessions.
10. **Weak or no fit:** `product-review-devchain-nov2026.md` §9, `product-review-dsh-superagent-prototype-nov2026.md` §9, `product-review-horoi-nov2026.md` §9, `product-review-psi-ceedotrock-nov2026.md` §9.

Novelty: not applicable. Not read: non-borrow sections. Nothing was installed or run for these reviews; claims in them come from the repos' own text unless a review says otherwise.

## Update, 2026-11-08 (Nov-8 batch: 10 reviews)

1. **Delivery gates for generated documents** (`product-review-kami-tw93-nov2026.md` §8 and §9): page contract, atomic facts that must survive into the PDF text, a check for numbers no supplied figure accounts for, Markdown residue, font and density checks, content schema before layout. Candidate tests for this repo's output stage.
2. **Slide builder edge cases** (`product-review-kami-tw93-nov2026.md` §9): compare its editable PPTX path (python-pptx) for overflow and fonts before building more; check the font licence of any default.
3. **Parser alternatives to benchmark** (`product-review-kotaemon-cinnamon-nov2026.md` §9): Docling (local), Azure Document Intelligence, Adobe PDF Extract and Unstructured against the repo's own extractors on a hand-read sample (rule 33); remote parsers only for non-restricted files; lite and full image split for optional heavy parsers.
4. **Text extraction and segmentation** (`product-review-txtai-neuml-nov2026.md` §9): compare txtai's textractor and segmenters with the repo's own on edge cases; adopt only if better on the hand-read sample.
5. **Profiling and date-format inference for tables** (`product-review-auto-ontology-mcp-gogoymh-nov2026.md` §9): name rules plus value probes for key inference; compare with the repo's table handling.

Novelty: not applicable. Not read: non-borrow sections. Nothing was installed or run for these reviews; claims in them come from the repos' own text unless a review says otherwise.

## Update, 2026-11-13 (Nov-13 batch: 26 reviews)

1. **Ingestion cleaning and mixed media** (`product-review-rag-ramakm-nov2026.md` §9): BrowseAI boilerplate removal and JavaScript rendering, OmniRAG page, image and timestamp citations, as reference designs for source ingestion before document generation. Incremental hash-based ingestion (skip unchanged, re-index changed, remove deleted).
2. **Plan/apply before writing a file** (`product-review-mistgate-nov2026.md` §8): show the exact document change and apply only what was approved.
3. **OCR input side** (`product-review-ai-engineering-ramakm-nov2026.md` §9): pytesseract plus a hosted vision model is a modest parallel; our pipeline goes further, no action.
4. **Claim map** (`product-review-b-yoihen-holytrinity777-nov2026.md` §8): trace every number in a generated report to its source; fits the typeset-report idea from the Nov-8 batch.

Novelty: not applicable. Not read: non-borrow sections. Nothing was installed or run for these reviews; claims in them come from the repos' own text unless a review says otherwise. Reviews are in `project-veritas/docs/research/Work-in-progress/reviews/`.

## Update, 2026-11-13 (gap batch)

In-process Office parser with a document-reader fallback chain (`product-review-weknora-tencent-nov2026.md` section 9). Nothing else applies.

## Update, 2026-12-01 (Dec-1 batch, 81 reviews)

Reviews are in `project-veritas/docs/research/Work-in-progress/reviews/`. Nothing was installed or run; claims come from each repository's own text.

1. **Ingestion.** Trafilatura for HTML to clean text and metadata (`product-review-trafilatura-web-text-extraction-dec2026.md` §9). Granite Vision 5.0 4B with Docling for charts and complex tables inside scanned or image-based documents, as a local, open-licence step (`product-review-granite-vision-5-0-4b-model-card-dec2026.md` §9). Per-row errors and embedding index through Pixeltable instead of custom job tables (`product-review-pixeltable-multimodal-database-dec2026.md` §9).
2. **Safe execution.** Run model-generated transformations in the Monty sandbox with only the allowed host functions exposed, so a generated script cannot touch files or network (`product-review-monty-pydantic-python-sandbox-dec2026.md` §9). Approval gates before any file write or send action (`product-review-nano-ontology-executable-ontology-dec2026.md` §9).
3. **Speed work with proof.** Port only slow pure helpers, replaying recorded calls with edge cases and an A/A timing control (`product-review-fast-anything-hot-path-rust-port-dec2026.md` §9; `product-review-smelt-python-to-rust-dec2026.md` §9; `product-review-rust-anything-erkamyaman-dec2026.md` §9).
4. **Release hygiene.** `shrink-anything` to remove unused code and dependencies, `safe-anything` as an advisory CI gate, `ratchet` to turn the repository's rule files into checked rules (`product-review-shrink-anything-dead-code-removal-dec2026.md` §9; `product-review-safe-anything-security-scanner-dec2026.md` §9; `product-review-ratchet-agent-guardrail-linter-dec2026.md` §9).
5. **MCP exposure.** FastMCP is the quickest way to expose the processor's functions as MCP tools if a client needs them (`product-review-fastmcp-prefect-dec2026.md` §9).

Novelty: not applicable. Not read: non-borrow sections.

## Update, 2026-12-07 (Dec-7 batch, 55 links)

1. **Input conversion: the most concrete gain in this batch.** Granite Docling V2 (2B) turns scanned or PDF inputs into a `DoclingDocument` whose headings, lists and tables map cleanly onto Word and PowerPoint structures. The 500M model is the light option for users without a large GPU (`product-review-granite-docling-v2-2b-dec2026.md` §9, `product-review-granite-docling-v2-500m-dec2026.md` §9).
2. **Typed fields before filling a template.** Clairic and GLiFormer extract typed fields from source documents. Their `object` and `list` types match table rows (`product-review-clairic-typed-field-extraction-model-dec2026.md` §9, `product-review-gliformer-schema-conditioned-encoder-dec2026.md` §9).
3. **Template description for agents.** A DESIGN.md describing a template's tokens (fonts, colours, spacing), read by the agent before it fills the template, beside the template file itself (`product-review-awesome-design-md-dec2026.md` §9).
4. **Front end.** `/grill-me` and `/to-spec` turn a user's request into a content spec before generation (`product-review-aihero-mattpocock-skills-dec2026.md` §9).
5. **Pipeline steps.**
   - Export draw.io diagrams to PNG or SVG for insertion into PPTX and DOCX (`product-review-drawio-design-skill-dec2026.md` §9).
   - Retrieve slides by page image when building decks from an existing slide library (`product-review-granite-embedding-vision-r2-dec2026.md` §9).
6. **Small modules to port.** A kill switch, a cost ledger and an evaluation gate (`product-review-agentic-system-design-pandey-dec2026.md` §9).
7. **Competition.** Cindy generates Office files. Check how it builds them when stating where our tool differs, i.e. template fidelity (`product-review-cindy-open-source-agent-app-dec2026.md` §9).
8. **Hygiene and development.**
   - Run the post-quantum audit and the quantum-safe scanner once, since the tool handles user files and tokens (`product-review-factory-migrate-post-quantum-skill-dec2026.md` §9, `product-review-quantum-safe-pqc-migration-skill-dec2026.md` §9).
   - LikeC4 for architecture docs (`product-review-likec4-architecture-as-code-dec2026.md` §9).
   - Auryn or graphify for code navigation (`product-review-auryn-falkordb-codegraph-dec2026.md` §9).
   - Clara and review-canvas only if agents write more of the code; review-canvas has no licence (`product-review-clara-agent-project-board-dec2026.md` §9, `product-review-review-canvas-visual-code-review-dec2026.md` §9).
   - Prelude for European languages once an instruction-tuned version exists (`product-review-openeurollm-prelude-9b-base-dec2026.md` §9).

Novelty: not applicable (product repository).
