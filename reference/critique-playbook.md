# plan-refine — Critique Playbook (Step 2 reference)

> Load this at Step 2 of the plan-refine loop. §A = attack angles for non-code products (Mode A). §B = blast-radius mapping for code changes (Mode B). §C = where to get external evidence. §D = anti-degeneration tactics. §E = learnings log (read at Step 0, append at Step 5).

---

## §A — Mode A attack angles (non-code products: plan / strategy / doc / prompt / skill / research design / SOP)

Each round, pick angles you **haven't used yet**. Each finding = `[where] + [what's wrong] + [why / evidence + source] + [proposed fix]`.

1. **"Would the opposite be better?" steelman** — for the product's central bet, argue the *reverse* in good faith (more focus vs more breadth; build vs buy; this market vs that; do it now vs later; one identity vs many). Say which wins and why. If you can't argue the reverse convincingly, you haven't understood the bet.
2. **Unrealistic-assumption hunt** — what in this product *won't actually happen / won't actually work*? ("the user will maintain 5 CVs" — no; "recruiters will engage a temp-visa grad" — mostly no.) Say *why* it's unrealistic, with evidence if you can get it.
3. **Priority inversion** — is the order wrong? Was a hard constraint (visa, budget, deadline, headcount, regulation) *acknowledged but not followed to its conclusion*, so the "top priority" items are actually the dead ones? Re-rank by what's actually achievable.
4. **"What's missing entirely"** — whole categories the product didn't consider. Tests: (a) what would a domain expert flag in 5 seconds? (b) what could the user "think of just by thinking"? (c) what does the project's own log/history reveal that the product ignores?
5. **"More process is the answer" trap / procrastination-via-engineering** — is the product adding machinery (tooling, rubrics, pipelines, more steps) when the leverage is elsewhere? Is building/tweaking the machinery a way of avoiding the actually-hard thing? Is the project already doing what the product proposes to add? (Check the code/logs — don't assume.)
6. **Bloat / scope creep** — across rounds, has it grown too long? Is "tighten / cut" the right move this round? Is there a "minimum viable core" that should be extracted and surfaced at the top? Has the product become a mini-version of everything?
7. **Confidence calibration** — separate **facts (verifiable)** / **judgment (reasonable but arguable)** / **unknowns (need user input)**. Don't state guesses as facts. If a key unknown flips the product, name it and write the product *branched* on it.
8. **Who-does-what / irreversible actions** — is it clear who executes each item? Are outward-facing / hard-to-reverse actions flagged "confirm first"? Are agent-vs-human boundaries explicit?
9. **Definition of done / success metrics / kill criteria** — does it say what success looks like, when to escalate, when to abandon? Are the metrics actually *measurable* with what the user has, or aspirational?
10. **Reality check vs project + logs** — does the product assume something the project already does/has? Does it contradict how the system actually works? Does it ignore what the logs say (funnel data, error patterns, past attempts that failed)?
11. **External-evidence check** — is there a more mature / more standard way to do the thing the product proposes? Does the data / the literature / how-others-do-it support the product's approach or undercut it? (→ §C: go look.)
12. **Self-consistency** (for a skill/prompt/SOP product) — does it follow its own rules? (Has a changelog if it preaches changelogs; has a minimal core if it preaches that; is it the length its own guidance recommends.)

Each round, also surface the "if you only do X things" minimal core at the top of the product.

---

## §B — Mode B blast-radius mapping (code / feature changes — "改一点动全身")

**Don't just change the one spot.** Each round:

### 1. Map the blast radius — *how* to find it
- **Grep the symbol** (function / class / endpoint / field / config key / env var name) across the repo — every hit is a potential touch point.
- **Check imports / callers** of the changed module; **check what it calls** (callees) for assumptions that change.
- **Run the test suite** (or at least the tests near the change) — see what breaks.
- **Read the module's README / docstring / `AGENTS.md` / `CLAUDE.md`** — documented contracts you might break.
- **Check the changelog / git log** for *related past changes* — what was last fixed here, and why.
- **Check who else assumes this** — other modules, other skills, other scripts, downstream consumers, external API clients.

### 2. What to check (the touch-point list)
- Callers & callees; tests (unit / integration / e2e — which break, which to add);
- Configs / env vars / feature flags;
- Data / schema / migrations / **backward compat with existing data**;
- Docs / README / CLAUDE.md / AGENTS.md / comments / changelog;
- Concurrency / state / cache / idempotency;
- Edge cases / error paths / rollback;
- Downstream consumers / other modules / other skills & scripts that assume the old behaviour.

### 3. Fix them *together* in the same round (not "change this first, deal with the rest later").

### 4. Critique the change + the ripple fixes
- Reality check: is this already done in the project? (Read the code — don't assume.) What do the logs / error patterns say?
- Did it solve the real problem, or just the surface symptom?
- Is there a **smaller / safer** way? (Less code? Use an existing mechanism? Down-weight instead of hard-block?)
- Which touch-point did you miss? (Go back to step 1.)
- **Risk**: is this a system the user depends on daily? → draft the **diff and show it**; don't directly refactor.

### 5. Improve → version +1 → changelog (the touch-points found this round + what changed).

---

## §C — External grounding (Step 0 (b) and Step 2 ammunition)

Go look — don't reason from memory alone:
- **GitHub** — search repos for the problem; read READMEs (how they framed it); skim issues (the real-world gotchas); look at how mature libraries / frameworks solve it. Is there a wheel you're about to reinvent?
- **Web** — current best practices; current facts/data (markets, costs, regulations, version numbers); how competitors / peers do it; relevant papers / standards / **official docs**.
- **Cross-check** — one source isn't enough; where do sources disagree, and which is more credible / more recent?
- Record what you found — it's the ammunition for Step 2 critiques (each one ideally cites a source) and the source of alternative options for the steelman.

---

## §D — Anti-degeneration tactics (Reflexion's known failure mode)

Single-LLM self-critique tends to **repeat the same flawed reasoning** ("degeneration-of-thought"). Guard against it:
- **Running "critiqued-so-far" list** — after each round, note which angles/points you've covered. Next round, pick *unused* angles.
- **New angle per round** — if a round can only re-raise earlier points (no genuinely new angle), that's a **convergence signal**, not a finding. Don't dress up a re-frame as a new problem.
- **Ping-pong guard** — before reverting a prior round's change, check the changelog: was this already tried-and-reverted? If yes, you're flip-flopping → stop, write the genuine tension as an *open question for the user*, don't keep oscillating.
- **Fresh-perspective trigger** — when you're re-raising old points / can't find a new angle / two rounds produced no substantive change: bring in a different "voice" — `oh-my-claudecode:critic` agent, `/ask` a different model (Gemini/Codex), or do the critique pass *as a deliberately different adversarial persona* (a skeptical domain expert, a budget-conscious manager, the user who "can think of a problem just by thinking"). It either finds something genuinely new or confirms convergence.
- **Degeneration symptoms to watch for** — findings that just reword the product's own text back at it; "improvements" that don't make the product actually better (check the changelog tells a coherent improvement story); rounds that only add, never cut.

---

## §E — Learnings log (read at Step 0(c); append at Step 5)

Append-only-ish. One or two lines per run. Format: `[YYYY-MM-DD] ran on <product>: <what a critique got wrong / what was missed / what tactic worked> — so next time <adjustment>`. **Prune to keep ~10-20 recurring lessons** — drop one-offs that never recurred; this section must not grow unbounded (it's the kind of thing this skill would flag in a plan).

- `[2026-05-11] ran on plan-refine SKILL.md itself: the v0.1–v0.3 version was a single ~168-line file mixing process + long checklists — violated Anthropic's "SKILL.md = process only, context in reference files" guidance; should have split from the start. Also had no degeneration-of-thought guard despite being a self-critique loop (Reflexion's documented failure mode). Lesson: when authoring/refining a *skill* product, check it against the official skill-authoring best practices and the known failure modes of the technique it implements, in round 1.`
- `[2026-05-11] ran on plan-refine again (v0.4→v0.5): even after "declared converged" at v0.4, a fresh-perspective pass found ~6 real "what's missing entirely" gaps (rounds-count guidance, large-artifact handling, time-budget-is-a-proxy, operationalised "relatively perfect", §E pruning, huge-blast-radius-is-a-finding). Lesson: "declared converged" by the same voice ≠ converged — always do at least one fresh-perspective pass before the final stop; the headline stop terms ("relatively perfect", "time budget") should be operationalised in the artifact, not left vague.`

---

## §F — Prior art & where this skill sits

- **Self-Refine** (Madaan et al. 2023, arxiv 2303.17651, github.com/madaan/self-refine) — single LLM as generator + feedback-provider + refiner; FEEDBACK→REFINE loop; feedback must include **problem localization + improvement instruction** (not just "this is bad"); `is_refinement_sufficient` stopping function is task-dependent; **feedback quality is the bottleneck**.
- **Reflexion** (Shinn et al. 2023, github.com/noahshinn/reflexion) — verbal self-reflection stored in memory, reused across attempts; documented failure mode: **degeneration-of-thought** (the agent repeats the same flawed reasoning across iterations even when failures are identified) → this skill's "new angle each round + ping-pong guard + trigger-based fresh-perspective swap" exists to counter it.
- **Multi-agent reflexion** (MAR; LangChain "reflection agents") — separating the critic from the generator (different voice/perspective) reduces degeneration → when stuck, invoke `oh-my-claudecode:critic` agent or `/ask` a different model.
- **Anthropic — Skill authoring best practices** (platform.claude.com) — SKILL.md = process steps only (~10-20 numbered steps), context in separate reference files; steps specific/testable/sequential/verb-first/file-referencing; test-driven ("if you didn't watch the agent fail without the skill, you don't know it teaches the right thing"); build a learnings loop.
- **Adjacent in this toolkit:** `oh-my-claudecode:critic` (one-shot multi-perspective critique), `self-improve` (evolutionary code improvement + tournament selection), `autoresearch` (stateful improvement loop + strict evaluator + markdown decision logs + max-runtime stop), `ralph` (self-referential loop until completion). **plan-refine = more iterative than `critic`, lighter & not code-only vs `self-improve`, more focused on "polish one artifact" vs `autoresearch`.**
