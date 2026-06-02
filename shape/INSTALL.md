# Install the "shape" assistant skill

`shape` pressure-tests a product opportunity before you build it. It runs a **Socratic gauntlet** (is the
problem real? who actually has it? evidence or assumption? cost of doing nothing? cheapest way to learn?),
renders a gated verdict — **GO / SHARPEN / NEEDS-EVIDENCE / KILL** — and, for the bets that survive, shapes
them into a build-ready **Opportunity Brief**: a self-contained HTML one-pager with an evidence ledger and
dev-ready build slices, styled in the ONEOK / Swift design system.

It's just a markdown instruction file, so it works in any agentic coding assistant. Pick your tool below.
**ONEOK-approved stack is VS Code + GitHub Copilot → use Option A.**

---

## Option A — GitHub Copilot in VS Code  (ONEOK-approved)

This installs `shape` as a Copilot **prompt file**, which you run by typing `/shape` in Copilot Chat.

### A1. Recommended — Command Palette (no terminal, syncs across your projects)
1. In VS Code, open the Command Palette (`Cmd/Ctrl+Shift+P`) and run **"Chat: New Prompt File."**
2. When asked where to store it, choose **User** (available in all your workspaces; syncs across machines if
   you have Settings Sync on) — or **Workspace** to scope it to one project.
3. Name it **`shape`**.
4. Delete any template content and paste **everything between the two markers** at the bottom of this file
   (the `<<<BEGIN shape.prompt.md>>>` … `<<<END>>>` block). Save.
5. Open Copilot Chat, switch to **Agent** mode, and type:  `/shape a self-service COI upload portal for carriers`

### A2. Fastest — let Copilot install it for itself
Open Copilot Chat in **Agent** mode and paste this, then send:

> Create a Copilot prompt file named `shape.prompt.md` in `.github/prompts/` in this workspace
> (make the folder if needed). Its contents are exactly the text between the
> `<<<BEGIN shape.prompt.md>>>` and `<<<END>>>` markers below — do not include the markers. Then tell me
> to run it with `/shape <opportunity>` in Agent mode.
>
> *(paste the marker block from the bottom of this file here)*

> **Note:** Copilot prompt files are invoked **manually** with `/shape` — they don't auto-trigger on
> phrases the way some assistants do. Make sure you're in **Agent** mode so it can ask the gauntlet
> questions, write the HTML brief, and open it in your browser.

---

## Option B — Claude Code (or other skill-aware assistants)

Paste this into the assistant and send it:

> Install the skill defined below. Create the folder `<my home>/.claude/skills/shape/` (use the right home
> dir for my OS) and write a file `SKILL.md` inside it whose contents are exactly the text between the
> `<<<BEGIN shape.prompt.md>>>` and `<<<END>>>` markers below, **except** replace the YAML frontmatter
> (the lines between the first pair of `---`) with:
>
> ```
> ---
> name: shape
> description: "Challenge-first product discovery: pressure-test a product opportunity through a Socratic gauntlet, render a gated GO/SHARPEN/NEEDS-EVIDENCE/KILL verdict, then shape survivors into a build-ready Opportunity Brief (a self-contained HTML one-pager with an evidence ledger and dev-ready build slices). Use whenever someone weighs whether to BUILD something — 'should we build X', 'is this worth building', 'shape this opportunity', 'pressure-test / challenge this idea', 'run discovery on X', 'validate this feature' — especially when a team is about to build because it makes sense. Not for explaining a concept (use explain), general non-build decisions (use llm-council), or breaking a decided build into tasks (use plan)."
> ---
> ```
>
> Then confirm the path and tell me to start a new session. After that, saying "shape this opportunity"
> (or "should we build X / is this worth building / pressure-test this idea") triggers it.

---

## The skill content

Everything between the markers is the instruction file. It is tool-neutral — it uses your assistant's own
question UI (Copilot's `vscode/askQuestions`, Claude's `AskUserQuestion`) and falls back to a numbered list
if neither exists. The generated brief is a single self-contained HTML file using the locked **ONEOK / Swift**
design system (Process Blue, Navy, Open Sans, the angular diamond motif) — **no web fonts or CDNs**: it uses
the Open Sans → Tahoma → system-ui stack, on-brand where Open Sans is installed and falling back to Tahoma
(ONEOK's web-safe fallback) otherwise. See `examples/` for real briefs at each verdict (GO, NEEDS-EVIDENCE, KILL).

<<<BEGIN shape.prompt.md>>>
---
description: 'Challenge-first product discovery — pressure-tests a product opportunity through a Socratic gauntlet, renders a gated GO/SHARPEN/NEEDS-EVIDENCE/KILL verdict, then shapes survivors into a build-ready Opportunity Brief (a self-contained HTML one-pager with an evidence ledger and dev-ready build slices). Use it whenever a team is weighing whether to BUILD something, especially when the instinct is to build it because it makes sense.'
name: 'shape'
argument-hint: 'a product opportunity or feature bet, e.g. "a self-service COI upload portal for carriers"'
agent: 'agent'
---

# Shape — the product opportunity gauntlet

**The opportunity to challenge is whatever the user types after `/shape`** — if it's missing, ask them for it before starting. Then run the loop below.

Teams ship a lot of work "because it makes sense." Nobody challenged whether the problem was real, who actually felt it, or whether the confident-sounding evidence was anything more than an assumption. By the time the build is done, the cost of being wrong is sunk.

This skill is the antidote. It runs an opportunity through a **challenge-first gauntlet** — a Socratic interview that forces the team to *articulate* the bet instead of asserting it — renders a **gated verdict**, and only then shapes survivors into a build-ready **Opportunity Brief**. The loop is: **challenge → verdict (gate) → shape → brief.**

The point is not to be a pessimist. It's to be the colleague who asks the question everyone was avoiding, *before* the sprint, not at the retro.

## When this applies

Use it whenever someone is weighing whether to **build** something — a feature, a tool, a product bet. Trigger phrases: "should we build X," "is this worth building," "shape this opportunity," "pressure-test / challenge this idea," "run discovery on X," "validate this feature." Also reach for it proactively when you notice a team treating a build as a foregone conclusion without evidence behind it.

Do **not** use it for:
- **Explaining a concept** ("how does X work") — that's the `explain` skill.
- **A general decision with no buildable artifact** ("should I hire a VA," "which positioning angle") — that's `llm-council`.
- **Breaking an already-decided build into tasks** — that's `plan`. `shape` ends where `plan` begins: it hands off build slices, it doesn't write tickets.

The dividing line: `shape` is for deciding *whether and what* to build and proving the problem is real. The moment the bet is validated and you're decomposing the agreed work, you've left this skill.

## Portability (Claude Code / Copilot / anywhere)

This skill runs the interview through whatever structured-question UI the environment offers. For every multiple-choice moment below:

- **Claude Code:** use the `AskUserQuestion` tool.
- **GitHub Copilot:** use the `vscode/askQuestions` tool.
- **Neither available:** present the options as a short numbered/lettered list and ask the user to reply with their picks (e.g. "1b, 2a").

When the brief is built, open it with the OS-appropriate command (`open` on macOS, `xdg-open` on Linux, `start` on Windows). If you can't detect the platform, check (e.g. `uname`); if opening fails, just print the file path.

---

## Step 0 — Ground yourself, then take the opportunity in

Before challenging anything, **scan the workspace for context** so you interrogate against the team's real constraints, not generic ones. Spend ~30 seconds: read `CLAUDE.md`/`claude.md`, anything in a `memory/` folder, and any docs the user referenced. You're looking for the 2-3 files that tell you the business, the users, and past decisions.

Then capture the user's description of the opportunity in their own words. Apply the **compression rule throughout**: never re-ask something the user already told you. If their opening message already nails a beat below, note it and move on. Don't make people repeat themselves — it makes the gauntlet feel like a form, which is exactly what kills its credibility.

## Step 1 — Challenge (the Socratic spine)

Interrogate the opportunity **one question at a time** through a fixed spine of problem-evidence risks. The spine is fixed; the *wording, order, depth, and follow-ups adapt* to what you hear. Skip beats already proven. The goal is to make the person articulate the bet so clearly that its strengths and soft spots become obvious — to them, not just to you.

**The spine — each beat must get interrogated unless already answered:**

1. **The problem** — what is the actual pain, in the user's words? Not the solution; the pain.
2. **Who has it** — *which specific role or segment*, how many of them, how often? Push past "users" or "the team." A vague who is a tell that the problem hasn't been observed closely. Get to "second-shift dispatchers at the 53 terminals, daily."
3. **Evidence vs. assumption** — how do we *know* this is real, versus what are we assuming? This is the core beat. Separate observed fact (data, tickets, watching someone struggle) from inference ("it *should* be a problem").
4. **Cost of inaction** — what actually happens if we do nothing? If the honest answer is "not much," you've likely found a nice-to-have, and that's a finding worth surfacing.
5. **Why us / why now** — strategic fit, timing, and what people do *today* instead. A workaround that already exists is evidence of demand; an absence of any workaround can mean nobody cares.
6. **Cheapest way to learn** — what's the smallest test that would move our confidence before a full build?
7. **Feasibility (light)** — *can* we build it, and how cheaply? Where does the data/integration live? Keep this brief, but do it **here, inside the challenge** — because build-cost changes the verdict (a near-free fix doesn't need the same evidence bar as a six-month one).

**How to ask:**
- Use the **picker UI** when options *sharpen thinking* — especially to force prioritization. A `multiSelect` "which of these actually causes a costly outcome vs. is merely convenient?" is one of the most powerful moves in the whole interview; it routinely collapses a sprawling idea down to the one thing that matters.
- Use **open-ended** questions when you need *evidence and substance* — a number, a story, a name.
- **After a pivotal pick, capture the story.** A picker tells you *which*; it doesn't give you anything quotable for the brief. Follow a decisive selection with a quick open question ("what's the story behind that — when did it last bite you?"). Without this, the final brief is a wall of enum labels with no texture.

**Run a tension-check as you go.** Don't just collect answers in isolation — cross-check them against each other and surface contradictions *in the moment*. The sharpest, most valuable moments come from catching things like:
- Cost rated "high and frequent," but evidence is an unquantified anecdote → a **confidence gap**. Name it.
- A passionate problem statement, but the "who" stays vague → maybe it's the builder's pain, not the user's.
- "Why now" has no real trigger → maybe it's not actually now.

Naming a tension out loud ("you rated this high-frequency, but the evidence is one story — that gap is exactly what a cheap test would close") is what makes this feel like a sharp colleague rather than a checklist. These tensions become caveats that ride into the verdict and the brief.

## Step 2 — Verdict (the hard gate)

When the spine is done, render **one verdict** with a one-line rationale. Score it on the interaction of three things, not evidence alone: **evidence strength × cost-to-learn × cost-to-build.**

- **GO** — the problem is real and the evidence is sufficient *or* cheap enough to prove that building the proof is the smart move. Proceed to Shape.
- **SHARPEN** — real but mis-framed or too broad. Loop back on the weak beat(s), then re-render the verdict. (Often pairs with scope-collapse, below.)
- **NEEDS-EVIDENCE** — promising but unproven, *and* not cheap enough to just build. Stop. The brief documents what to learn and the cheapest experiment to learn it.
- **KILL** — solving a non-problem, or the cost of inaction is negligible. Stop. The brief documents *why*, honestly — a clear "no" is a valuable artifact that saves a team weeks.

**Scope-collapse is a first-class outcome.** The verdict may *narrow* the opportunity: "GO — but on a smaller bet than you walked in with." The gauntlet very often reveals the real opportunity is a subset of the original pitch (the one field that draws blood, not all five). Surfacing that narrowing is frequently the single most valuable thing this skill does — call it out explicitly and carry "narrowed from → to" into the brief.

**The build-as-experiment rule.** When the fix is *cheaper than the experiment* — the data already exists, it's a frontend change — do not gate to NEEDS-EVIDENCE. Render **GO**, and make the first build slice an **instrumented thin slice that proves the rate by existing.** You ship value and replace the anecdote with a number at the same time. Evidence is weighed *against* build-cost, never in a vacuum.

**The gate has teeth.** Only **GO** proceeds to Shape automatically. **KILL** and **NEEDS-EVIDENCE** still produce a brief (the "why-not" is the point), but they do **not** auto-shape into a build — unless the user explicitly overrides ("shape it anyway"). Offer the override; don't silently bury a stalled idea. This gate is the whole reason the skill exists: it's what stops "build it because it makes sense."

## Step 3 — Shape (only past the gate)

For survivors, turn the validated bet into buildable structure. Keep it tight:

- **Solution sketch** — the approach in plain terms. The shape of the answer, not a UI spec.
- **Scope line** — explicitly what's *in* and *out* for v1. The "out" list is as important as the "in."
- **Risks & open questions** — carried straight from the gauntlet, including any tensions you never fully resolved.
- **Build breakdown** — 3–6 **vertical slices**, each independently shippable or learnable, in order. This is the bridge to dev work; it's what someone parses into tickets. When the verdict was "GO, measurement-first," make **slice 1 instrumented** so it proves the rate.

## Step 4 — Build the Opportunity Brief (the artifact)

Produce a **single self-contained HTML file** — all CSS inline. Save to `~/shape-output/<slug>.html` (create the dir first: `mkdir -p ~/shape-output`), then open it with the OS-appropriate command and tell the user the path. No external fonts or CDNs (corporate machines block them) — the brief uses the Open Sans → Tahoma → system-ui stack, so it renders on-brand where Open Sans is installed and falls back to Tahoma (ONEOK's documented web-safe fallback) everywhere else.

The brief is a **briefing document**, not an essay: scannable, honest, and structured so a reader gets the bet and the verdict in five seconds and the build plan in thirty.

**Paste this locked house style verbatim — it IS the ONEOK / Swift design system** (Process Blue `#0077B8`, Navy `#003A75`, Open Sans, ExtraBold headlines, status green/yellow/orange, and the brand's angular diamond motif; tokens mirror `swift-concepts/design-system/tokens.css`). Don't redesign it — pour content into it. Note ONEOK uses **orange `#E86D00` for errors, never red**. Locking the system is also what keeps this skill fast: you're filling a template, not reinventing CSS.

```css
:root{
  --oneok-blue:#0077B8; --oneok-navy:#003A75; --blue-shade-1:#00649B; --blue-shade-2:#004368;
  --blue-tint-1:#339DD9; --blue-tint-2:#66B6E2; --blue-tint-3:#99CEEC; --info-light:#EBF5FB;
  --navy-tint-3:#99B0C8;
  --ink:#171717; --ink-2:#545860; --ink-3:#7D7D7D;
  --white:#FFFFFF; --page:#F5F5F5; --surface-alt:#EBEBEB;
  --border:#E5E5E5; --border-2:#D8D8D8;
  --green:#65A812; --green-light:#F1F7E8; --green-dark:#4E840E;
  --yellow:#FFC835; --orange:#E86D00; --orange-light:#FFF0E5; --orange-dark:#B85600;
  --font-sans:'Open Sans','Tahoma',system-ui,-apple-system,sans-serif;
  --font-cond:'Open Sans Condensed','Tahoma','Arial Narrow',sans-serif;
  --font-mono:'Consolas','Menlo','Courier New',monospace;
  --shadow-lg:0 12px 32px rgba(0,58,117,.14),0 4px 8px rgba(23,23,23,.06);
  --tracking-caps:.08em;
}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--page);color:var(--ink);font-family:var(--font-sans);font-weight:400;line-height:1.5;-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;padding:40px 18px 96px}
.brief{max-width:900px;margin:0 auto;background:var(--white);box-shadow:var(--shadow-lg);border-radius:10px;overflow:hidden}
/* Header: ONEOK navy color block with blue accent stripe + diamond */
.band{position:relative;background:var(--oneok-navy);color:var(--white);padding:38px 48px 34px;border-top:5px solid var(--oneok-blue)}
.band::after{content:'';position:absolute;right:34px;top:30px;width:26px;height:26px;background:var(--oneok-blue);transform:rotate(45deg);opacity:.55}
.eyebrow{font-family:var(--font-cond);font-weight:700;font-size:12px;text-transform:uppercase;letter-spacing:var(--tracking-caps);color:var(--blue-tint-2);display:flex;align-items:center;gap:8px;margin-bottom:16px}
.eyebrow .dia{width:7px;height:7px;background:var(--oneok-blue);transform:rotate(45deg);display:inline-block}
.chip{display:inline-flex;align-items:center;gap:8px;font-family:var(--font-sans);font-size:12px;font-weight:700;text-transform:uppercase;letter-spacing:.06em;padding:7px 15px;border-radius:999px;margin-bottom:18px}
.chip .dia{width:8px;height:8px;transform:rotate(45deg);display:inline-block;background:currentColor}
.chip.go{background:var(--green);color:#fff} .chip.sharpen{background:var(--yellow);color:#3a2e00}
.chip.evidence{background:var(--oneok-blue);color:#fff} .chip.kill{background:var(--orange);color:#fff}
.band h1{font-family:var(--font-sans);font-weight:800;font-size:2rem;line-height:1.12;letter-spacing:-.01em;color:#fff;margin-bottom:16px;max-width:24ch}
.bet{font-family:var(--font-sans);font-weight:600;font-size:1.075rem;line-height:1.5;color:var(--blue-tint-3);max-width:62ch}
.narrowed{font-size:12.5px;color:var(--navy-tint-3);margin-top:18px;padding-top:16px;border-top:1px solid rgba(255,255,255,.14)}
.narrowed b{color:#fff;font-weight:700}
section{padding:30px 48px;border-bottom:1px solid var(--border)}
section:last-of-type{border-bottom:none}
h2{font-family:var(--font-cond);font-weight:700;font-size:13px;text-transform:uppercase;letter-spacing:var(--tracking-caps);color:var(--oneok-blue);margin-bottom:18px;display:flex;align-items:center;gap:9px}
h2 .dia{width:7px;height:7px;background:var(--oneok-blue);transform:rotate(45deg);display:inline-block}
p{font-size:1rem;line-height:1.65;margin-bottom:.75em;color:var(--ink)}
.lede{font-family:var(--font-sans);font-weight:600;font-size:1.075rem;line-height:1.6;color:var(--ink)}
.muted{color:var(--ink-2)} .muted b{color:var(--ink)}
/* Evidence ledger — the centerpiece */
.ledger{display:grid;grid-template-columns:1fr 1fr;border:1px solid var(--border);border-radius:6px;overflow:hidden}
.ledger .col{padding:20px 22px}
.ledger .know{background:var(--green-light);border-right:1px solid var(--border)}
.ledger .assume{background:var(--orange-light)}
.ledger h3{font-family:var(--font-cond);font-weight:700;font-size:11.5px;text-transform:uppercase;letter-spacing:.1em;margin-bottom:14px}
.ledger .know h3{color:var(--green-dark)} .ledger .assume h3{color:var(--orange-dark)}
.ledger ul{list-style:none;padding:0} .ledger li{font-size:.92rem;line-height:1.5;color:var(--ink);padding-left:20px;position:relative;margin-bottom:11px}
.ledger li:last-child{margin-bottom:0}
.ledger .know li::before{content:'';position:absolute;left:2px;top:.4em;width:8px;height:8px;background:var(--green);transform:rotate(45deg)}
.ledger .assume li::before{content:'?';position:absolute;left:3px;top:0;color:var(--orange-dark);font-weight:800}
.confidence{display:flex;align-items:center;gap:11px;margin-top:20px;font-size:12.5px;color:var(--ink-2);font-weight:600}
.dots{display:inline-flex;gap:5px}
.dots i{width:11px;height:11px;background:var(--oneok-blue);transform:rotate(45deg);display:inline-block}
.dots i.off{background:var(--border-2)}
.tension{background:var(--info-light);border-left:4px solid var(--oneok-blue);padding:14px 18px;border-radius:0 6px 6px 0;margin-top:18px;font-size:.93rem;line-height:1.55;color:var(--ink)}
.tension b{color:var(--blue-shade-1);font-weight:700}
.tension.kill{background:var(--orange-light);border-left-color:var(--orange)} /* the damning "tell" on a KILL */
.tension.kill b{color:var(--orange-dark)}
.changemind{background:var(--info-light);border-left:4px solid var(--oneok-blue);padding:16px 18px;border-radius:0 6px 6px 0;font-size:.95rem;line-height:1.55;color:var(--ink)} /* KILL/NEEDS-EVIDENCE: what would flip the verdict */
.changemind b{color:var(--blue-shade-1);font-weight:700}
/* Scope */
.scope{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:4px}
.scope .box{border:1px solid var(--border);border-radius:6px;padding:16px 18px}
.scope .in{border-top:3px solid var(--green)} .scope .out{border-top:3px solid var(--border-2)}
.scope h3{font-family:var(--font-cond);font-weight:700;font-size:11.5px;text-transform:uppercase;letter-spacing:.1em;margin-bottom:12px}
.scope .in h3{color:var(--green-dark)} .scope .out h3{color:var(--ink-3)}
.scope ul{list-style:none;padding:0} .scope li{font-size:.9rem;line-height:1.45;margin-bottom:9px;color:var(--ink);padding-left:16px;position:relative}
.scope li::before{content:'';position:absolute;left:0;top:.5em;width:5px;height:5px;background:var(--ink-3);transform:rotate(45deg)}
/* Build slices — diamond-numbered, brand-angular */
.slices{counter-reset:slice;list-style:none;padding:0}
.slice{counter-increment:slice;position:relative;padding:16px 18px 16px 56px;border:1px solid var(--border);border-radius:6px;margin-bottom:11px}
.slice::before{content:counter(slice);position:absolute;left:16px;top:15px;width:26px;height:26px;background:var(--oneok-blue);color:#fff;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:800;clip-path:polygon(50% 0,100% 50%,50% 100%,0 50%)}
.slice b{display:block;font-family:var(--font-sans);font-weight:700;font-size:.98rem;color:var(--ink);margin-bottom:4px}
.slice span{font-size:.89rem;color:var(--ink-2);line-height:1.5}
.slice .tag{display:inline-block;font-family:var(--font-cond);font-size:10.5px;font-weight:700;text-transform:uppercase;letter-spacing:.06em;color:var(--oneok-blue);background:var(--info-light);padding:3px 9px;border-radius:4px;margin-top:9px}
.deferred{font-size:.89rem;color:var(--ink-3);font-style:italic;margin-top:8px;line-height:1.5}
.deferred code{font-family:var(--font-mono);font-size:.86em;background:var(--page);border:1px solid var(--border);padding:.08em .35em;border-radius:3px;font-style:normal;color:var(--blue-shade-1)}
footer{padding:22px 48px;font-size:11.5px;color:var(--ink-3);background:var(--page);display:flex;align-items:center;gap:8px}
footer .dia{width:6px;height:6px;background:var(--oneok-blue);transform:rotate(45deg);display:inline-block}
@media(max-width:680px){
  .band,section,footer{padding-left:26px;padding-right:26px}
  .ledger,.scope{grid-template-columns:1fr}
  .ledger .know{border-right:none;border-bottom:1px solid var(--border)}
  .band h1{font-size:1.6rem}
}
```

**Structure the page with this skeleton** (omit sections that don't apply — e.g. drop "The Shaped Bet" and "Build Breakdown" on a KILL/NEEDS-EVIDENCE, and replace with a "What to learn next" section). Empty `<span class="dia"></span>` elements render the brand diamond — keep them:

```html
<article class="brief">
  <div class="band">
    <div class="eyebrow"><span class="dia"></span>Opportunity Brief · Swift</div>
    <span class="chip go"><span class="dia"></span>GO — measurement-first</span>
    <h1>The opportunity title</h1>
    <p class="bet">One-sentence statement of the bet, in plain terms.</p>
    <p class="narrowed"><b>Narrowed:</b> from "surface all terminal info" → "show live outage alerts in context."</p>
  </div>

  <section>
    <h2><span class="dia"></span>The Problem</h2>
    <p class="lede">The pain, who specifically has it, how often.</p>
    <p class="muted"><b>Cost of inaction:</b> what happens if we do nothing.</p>
  </section>

  <section>
    <h2><span class="dia"></span>Evidence Ledger</h2>
    <div class="ledger">
      <div class="col know"><h3>What we know</h3>
        <ul><li>Observed fact with a source.</li></ul></div>
      <div class="col assume"><h3>What we're assuming</h3>
        <ul><li>Inference we haven't proven.</li></ul></div>
    </div>
    <div class="confidence">Confidence in the bet:
      <span class="dots"><i></i><i></i><i></i><i class="off"></i><i class="off"></i></span>
      moderate — real pain, unproven magnitude</div>
    <div class="tension"><b>Tension flagged:</b> cost rated high/frequent, but evidence is one anecdote. Slice 1 closes this gap by measuring as it ships.</div>
  </section>

  <section>
    <h2><span class="dia"></span>The Shaped Bet</h2>
    <p class="lede">Solution sketch in plain terms.</p>
    <div class="scope">
      <div class="box in"><h3>In for v1</h3><ul><li>…</li></ul></div>
      <div class="box out"><h3>Out for v1</h3><ul><li>…</li></ul></div>
    </div>
  </section>

  <section>
    <h2><span class="dia"></span>Build Breakdown</h2>
    <ol class="slices">
      <li class="slice"><b>Slice title</b><span>What it ships / what it learns.</span><span class="tag">instrumented</span></li>
      <li class="slice"><b>Slice title</b><span>…</span></li>
    </ol>
  </section>

  <footer><span class="dia"></span>Shaped via the gauntlet · verdict: GO (narrowed, measurement-first) · generated <!--date--></footer>
</article>
```

**For a NEEDS-EVIDENCE or KILL verdict, the header and Problem + Evidence Ledger sections are identical** — only the chip class changes (`evidence` / `kill`) and the bottom half swaps. **Drop "The Shaped Bet" and "Build Breakdown"** (you haven't earned a build) and replace them with one closing section:

- **NEEDS-EVIDENCE → "What to Learn Next."** A `.lede` framing it as "an unproven yes, not a no," then an `<ol class="slices">` of *experiments ordered cheapest-first*, each a thing to learn rather than build (use `.tag` for "cheapest · 1 week", "kill-switch", "proves value"). Close with a `.deferred` **decision gate** ("only if all come back positive does this graduate to a GO"). The slices here are probes, not build slices — that's the whole point of the gate.
- **KILL → "Why We're Not Building This."** A `.lede` stating the honest no, and — crucially — put the damning observation in the Evidence section as a `<div class="tension kill">` (orange) so the reason it dies is unmissable. Then a `<div class="changemind">` naming the *one specific thing* that would flip it (almost always: "name a real recurring decision this would change, with a cost"). A KILL that tells the team how to come back with a real bet is far more useful than a flat no.

Honesty is the product here. The confidence dots and the verdict should *agree* — a KILL with four filled dots, or a GO with one, means you're not being straight.

**Confidence dots** are the `.dots i` diamonds: fill `<i></i>` for confidence, mark the rest `<i class="off"></i>`. Three of five = "real pain, unproven magnitude." Be honest — an over-confident ledger defeats the purpose.

**Anti-slop discipline** (the brand is flat, angular, color-blocked — restraint reads as ONEOK):
1. One centered column; keep the locked width.
2. The **evidence ledger is the centerpiece** — the know/assume split is the most honest thing on the page. Never pad the "know" column with assumptions.
3. Color carries meaning, not decoration — navy header block, blue eyebrows/diamonds, green=known, orange=assumed/error (never red), the one blue tension callout. Don't add gradients or extra fills.
4. ExtraBold (800) for the headline, Condensed Bold caps for eyebrows/section labels — that contrast is the ONEOK voice. No emoji in headings.
5. Every claim in the ledger should trace to something the user actually said. Don't invent evidence to make the bet look stronger — if it's thin, the dots and the verdict should say so.

## Notes

- Keep the interview moving. The spine is a backbone, not a script to read aloud — adapt and compress. Two or three sharp, well-aimed questions beat eight rote ones.
- The verdict must be a real call. "It depends" is a failure. If you're torn, that itself usually means SHARPEN or NEEDS-EVIDENCE — say so and name what would break the tie.
- A KILL done well is a gift. Teams remember the skill that saved them a wasted month more than the one that rubber-stamped a build.
- Everything adapts to the opportunity. A brief that reads identically regardless of input means you stopped listening.
<<<END>>>
