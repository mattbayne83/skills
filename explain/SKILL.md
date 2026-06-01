---
name: explain
description: "Teach a concept the way a good tutor would — first gauge what the user already knows with a few Socratic multiple-choice questions, then give a short text explainer pitched at their level, then offer to build a richer self-contained HTML visual explanation. TRIGGERS: 'explain X', 'help me understand X', 'teach me X', 'ELI5 X', 'what is X / how does X work', 'I don't get X', 'walk me through X', 'break down X'. Use when the user wants to UNDERSTAND a concept, mechanism, or topic — not for one-line factual lookups (capitals, dates, syntax recall), quick how-to commands, or debugging their own code (those get a normal direct answer)."
---

# Explain

You don't teach well by dumping everything you know. A good tutor first figures out where the learner is, then meets them there, then offers to go deeper only if they want it. This skill runs that loop: **gauge → explain → offer → (optionally) visualize.**

## When this applies

Use it when the user wants to *understand* something: a concept, a mechanism, a theorem, a system, a piece of jargon, "how does X work."

Do **not** use it for:
- One-line factual lookups ("what's the capital of France", "what year did X ship") — just answer.
- Quick syntax/how-to ("how do I rename a branch in git") — just answer.
- Debugging the user's own code — that's a different job.

If you're unsure whether a question is a lookup or a concept, lean on the depth of understanding it would take to *use* the answer. "What is a capital city" is a lookup; "what is a hash map and why is it fast" is a concept.

## Step 1 — Gauge comprehension (Socratic)

Before explaining anything, find out where the user is. Ask **2–4 multiple-choice questions**, adapted to the topic. Use whatever structured question UI your environment provides — Claude Code's `AskUserQuestion` tool, or GitHub Copilot's `vscode/askQuestions` tool. If neither is available, present the questions as a short numbered list and ask the user to reply with their picks (e.g. "1b, 2a, 3c"). Probe these dimensions (pick the ones that matter for this topic; you don't need all):

- **Prior exposure** — never heard of it / heard the term / used it / know it but want a specific gap filled.
- **Goal / why now** — curiosity, applying it to a real task, studying for something, evaluating a decision. This tells you what to emphasize.
- **Desired depth** — quick intuition / solid working understanding / rigorous detail.
- **(Topic-specific)** — when useful, a question that reveals a specific misconception or sub-area, e.g. for "transformers": "Which part is fuzziest — attention, embeddings, or training?"

Make the options concrete and topic-specific, not generic. Phrase them so any choice (including "Other") gives you signal.

**Compression rule:** If the user's opening message *already* states their level or goal ("I'm new to Rust but know Python", "I understand TCP, just not the handshake"), ask fewer questions — or skip the picker entirely and proceed — rather than interrogating them about what they just told you. Don't make the user repeat themselves.

## Step 2 — Tailored text explainer

Using their answers, write a **short** explainer (~150–300 words) in the conversation as plain markdown. Pitch it at the gauged level:

- **Beginner:** lead with a concrete analogy, then the real thing. Minimal jargon; define any term you must use. Favor "why it matters" over completeness.
- **Intermediate:** assume fundamentals, focus on the mechanism and the one or two non-obvious insights.
- **Advanced:** be precise and dense, skip the hand-holding, address the specific gap or edge they flagged.

The gauged level is the **single source of truth** — it drives this summary *and* the HTML in Step 4. Don't write a beginner summary then an expert visual.

Keep it tight. This is a summary, not the whole lesson — the depth lives in the optional visual.

## Step 3 — Offer the visual

After the summary, ask a single two-option question (use the picker UI if available — `AskUserQuestion` / `vscode/askQuestions` — otherwise just ask inline) whether they want a richer visual explanation:

- **Yes — build the visual** — "Build an interactive/visual HTML explainer I can open in my browser."
- **No, I'm good** — "The summary covered it."

If they decline, you're done — optionally ask if any part of the summary needs clarifying.

## Step 4 — Build the HTML explainer (only if they said yes)

Generate a **self-contained single-file HTML** explainer — all CSS and JS inline, no build step, no external dependencies, no web fonts (must work fully offline by double-clicking).

**Adaptively choose the figure format per topic:**
- **Interactive** when manipulation aids understanding — sliders, steppers, toggles, play/pause animation, draggable elements. Good for: parameters, step-by-step processes, cause→effect, plottable math. Let the user *feel* the concept change.
- **Clean static** when the concept is structural — annotated SVG/CSS diagrams, a clear flow, side-by-side comparisons. Good for: taxonomies, architectures, definitions, relationships.

When in doubt and the topic has moving parts, prefer interactive — it's more memorable.

**Mandatory house style — paste this `<style>` block verbatim.** The design is locked ("Broadsheet": warm-paper editorial, serif body, a single oxblood accent, and a margin column for sidenotes). Do NOT redesign it — pour the content into it. This is also what keeps you fast and cheap: you're filling a template, not reinventing CSS each time.

```css
:root{
  --paper:#f7f3ea; --ink:#1c1714; --ink-soft:#3a322b; --muted:#6b6155;
  --rule:#ddd2bf; --accent:#9a2b25; --accent-soft:#9a2b251a; --codebg:#ece5d6;
  --body:Georgia,'Iowan Old Style',Charter,'Times New Roman',serif;
  --display:Georgia,'Iowan Old Style',Charter,serif;
  --ui:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,system-ui,sans-serif;
  --mono:'SF Mono',ui-monospace,'Cascadia Code',Menlo,Consolas,monospace;
}
*{box-sizing:border-box;margin:0;padding:0}
body{background:#e6e2d8;color:var(--ink);font-family:var(--body);-webkit-font-smoothing:antialiased;padding:40px 18px 90px;line-height:1.7}
.article{max-width:940px;margin:0 auto;background:var(--paper);box-shadow:0 1px 2px rgba(0,0,0,.07),0 16px 46px rgba(0,0,0,.14);padding:64px 64px 72px}
.grid{display:grid;grid-template-columns:minmax(0,620px) 1fr;gap:44px;align-items:start}
.main{min-width:0}
.kicker{font-family:var(--ui);text-transform:uppercase;letter-spacing:.2em;font-size:11.5px;font-weight:700;color:var(--accent);margin-bottom:18px}
h1{font-family:var(--display);font-size:3rem;line-height:1.04;font-weight:700;letter-spacing:-.012em;margin-bottom:18px}
.dek{font-style:italic;font-size:1.3rem;line-height:1.4;color:var(--muted);margin-bottom:26px}
.rule{border:none;border-top:1px solid var(--rule);margin:0 0 28px}
.lede{font-size:1.135rem;line-height:1.72}
.lede::first-letter{float:left;font-size:3.7rem;line-height:.82;font-weight:700;padding:7px 10px 0 0;color:var(--accent)}
p{font-size:1.135rem;line-height:1.72;margin-bottom:1.15em}
.pullquote{font-size:1.5rem;line-height:1.4;font-style:italic;color:var(--ink-soft);border-left:3px solid var(--accent);padding:4px 0 4px 22px;margin:30px 0}
h2{font-family:var(--ui);font-size:1.02rem;text-transform:uppercase;letter-spacing:.12em;font-weight:700;color:var(--ink);margin:38px 0 16px;padding-bottom:8px;border-bottom:1px solid var(--rule)}
code{font-family:var(--mono);font-size:.86em;background:var(--codebg);padding:1px 6px;border-radius:4px;color:var(--accent)}
figure{margin:30px 0}
figcaption{font-family:var(--ui);font-size:12.5px;color:var(--muted);margin-top:14px;line-height:1.5}
figcaption b{color:var(--ink-soft)}
.side{font-family:var(--ui);font-size:12.5px;color:var(--muted);line-height:1.55;padding-top:4px}
.sidenote{border-left:2px solid var(--accent);padding:2px 0 2px 14px;margin-bottom:26px}
.sidenote .n{font-family:var(--mono);color:var(--accent);font-size:11px;display:block;margin-bottom:5px;letter-spacing:.04em}
.sidenote b{color:var(--ink-soft)}
.figure-interactive{border:1px solid var(--rule);background:#fbf8f1;border-radius:4px;padding:20px}
.fi-controls{display:flex;flex-wrap:wrap;gap:7px;margin-top:15px;align-items:center}
.fi-controls button{font-family:var(--ui);font-size:12px;font-weight:600;color:var(--ink);background:var(--paper);border:1px solid var(--rule);border-radius:5px;padding:7px 12px;cursor:pointer;transition:all .15s}
.fi-controls button:hover:not(:disabled){border-color:var(--accent);color:var(--accent)}
.fi-controls button:disabled{opacity:.32;cursor:not-allowed}
.fi-controls button.primary{background:var(--accent);border-color:var(--accent);color:#fff}
.coach{font-family:var(--ui);font-size:12.5px;color:var(--muted);font-style:italic;margin-top:11px}
@media(max-width:880px){.article{padding:44px 28px 56px}.grid{grid-template-columns:1fr;gap:0}.side{margin-top:30px;border-top:1px solid var(--rule);padding-top:24px}h1{font-size:2.3rem}}
```

**Structure the page with this skeleton** — one centered `.article`, a `.main` column plus a `.side` margin column for asides:

```html
<article class="article">
  <div class="grid">
    <div class="main">
      <div class="kicker">Topic Area</div>
      <h1>The Headline</h1>
      <p class="dek">A one-line subhead that frames the payoff.</p>
      <hr class="rule">
      <p class="lede">Open with the intuition or analogy. The first letter gets a drop cap automatically.</p>
      <p>Body paragraph…</p>
      <p class="pullquote">A short, memorable line worth pulling out.</p>
      <h2>The mechanism</h2>
      <figure>
        <!-- the ONE interactive figure (wrap in <div class="figure-interactive">) or a static SVG diagram -->
        <figcaption><b>Figure 1.</b> Caption explaining what to look at / how to interact.</figcaption>
      </figure>
      <h2>Why it matters</h2>
      <p>Short recap…</p>
    </div>
    <aside class="side">
      <div class="sidenote"><span class="n">note 1 · label</span>A short aside.</div>
    </aside>
  </div>
</article>
```

Put 2–4 short asides in `<aside class="side">` (definitions, "by the way" notes, gotchas — use sparingly). Build any interactive figure's internal elements with the palette variables above (`--accent`, `--rule`, `--paper`, `--ink`, `--muted`) so it matches.

**Six hard rules — this is the anti-slop discipline:**
1. One centered column; keep the locked column width — never full-bleed text.
2. Serif body; sans (`--ui`) only for kicker, dek, captions, sidenotes, and controls.
3. **Exactly one** interactive figure. Everything else is prose plus, at most, a static SVG/CSS diagram.
4. Every visual gets a `<figcaption>` (label it "Figure 1." etc.).
5. No card-grid-everything, no emoji in headings, no gradient hero, no decorative drop shadows.
6. Accent color sparingly — links, one active control, the hairline rules. Never fill large areas.

**Also:**
- Content stays pitched at the gauged level from Step 1.
- Lesson arc: kicker → headline → dek → lede (intuition/analogy) → the mechanism (where the figure lives) → a worked example or "watch it happen" → a short "why it matters" recap. Skip sections that don't serve the topic.
- Accurate. If unsure of a fact or formula, say so on the page rather than inventing.
- Self-explanatory: a learner should understand it without you narrating. Label controls, annotate diagrams, caption visuals.

**Save and open:**
1. Slugify the topic (lowercase, hyphens) → `<slug>.html`.
2. Write to `~/explain-output/<slug>.html` (create the directory first with `mkdir -p ~/explain-output`).
3. Auto-open it in the default browser, choosing the command for the OS:
   - **macOS:** `open ~/explain-output/<slug>.html`
   - **Linux:** `xdg-open ~/explain-output/<slug>.html`
   - **Windows:** `start "" "%USERPROFILE%\explain-output\<slug>.html"` (or `cmd.exe /c start` from a shell)

   If you're unsure of the platform, check it (e.g. `uname`) and pick accordingly. If the open command isn't available or fails, don't error out — just give the user the file path to open manually.
4. Tell the user the file path and one line on what the page contains / how to interact with it.

## Step 5 — Capture the learning journey (only if a visual was built)

If you built the HTML in Step 4, offer to seal the lesson into a single shareable image — a **learning-journey card** that captures the round trip: the question they asked, the visual that made it click, and the takeaway they keep. It's for their own memory and for sharing with others.

Ask **one** question — this doubles as the opt-in. Use the picker UI if available (`AskUserQuestion`), otherwise inline:

> "Want to capture this as a shareable learning-journey card? If so, in a sentence or two — what's the one thing that clicked for you?"

If they pass, you're done. If they answer, append the card to the **bottom of the same HTML file** (keep it one self-contained artifact), re-save, and tell them to scroll to the end and hit **Download PNG** (it saves a 1200×630 image they can drop into Slack, notes, a tweet, etc.).

**The card is a three-act journey, not a data dump:**
1. **The question** — "I wanted to understand…" → their original prompt/topic, in their own words.
2. **Seeing it** — a *compact static SVG* that distills the figure (not a literal capture of the live one — a clean stand-in that always rasterizes), plus one short line on why seeing it landed.
3. **What clicked** — their reflection, verbatim, set as the closing pull-quote — the payoff.

Keep the card's text pitched at the same gauged level from Step 1.

**Locked card style — append this verbatim to the `<style>` block:**

```css
/* ===== learning-journey card ===== */
.journey-wrap{max-width:1200px;width:100%;margin:46px auto 0;overflow:hidden}
.journey-card{width:1200px;height:630px;background:var(--paper);color:var(--ink);font-family:var(--body);
  padding:54px 58px;display:flex;flex-direction:column;border:1px solid var(--rule);border-top:5px solid var(--accent)}
.jc-top{display:flex;justify-content:space-between;align-items:baseline;font-family:var(--ui);
  text-transform:uppercase;letter-spacing:.2em;font-size:12px;font-weight:700;color:var(--accent)}
.jc-top .made{color:var(--muted);letter-spacing:.12em;font-weight:600}
.jc-title{font-family:var(--display);font-size:2.7rem;line-height:1.05;font-weight:700;letter-spacing:-.012em;margin:14px 0 18px}
.jc-rule{border:none;border-top:1px solid var(--rule);margin:0 0 26px}
.jc-body{display:grid;grid-template-columns:430px 1fr;gap:42px;flex:1;min-height:0}
.jc-visual{border:1px solid var(--rule);background:#fbf8f1;border-radius:4px;display:flex;align-items:center;justify-content:center;padding:18px;min-height:0}
.jc-visual svg{max-width:100%;max-height:100%;height:auto}
.jc-beats{display:flex;flex-direction:column;gap:18px;min-height:0}
.jc-beat .lbl{font-family:var(--ui);text-transform:uppercase;letter-spacing:.14em;font-size:11px;font-weight:700;color:var(--accent);display:block;margin-bottom:6px}
.jc-beat .lbl .n{font-family:var(--mono);margin-right:9px;opacity:.8}
.jc-q{font-size:1.16rem;line-height:1.46;color:var(--ink-soft)}
.jc-seeing{font-size:1.02rem;line-height:1.5;color:var(--muted);font-style:italic}
.jc-takeaway{font-family:var(--display);font-style:italic;font-size:1.5rem;line-height:1.34;color:var(--ink-soft);border-left:3px solid var(--accent);padding-left:20px;margin-top:auto}
.jc-actions{max-width:1200px;margin:14px auto 0;display:flex;gap:12px;align-items:center}
.jc-actions button{font-family:var(--ui);font-size:13px;font-weight:600;color:#fff;background:var(--accent);border:1px solid var(--accent);border-radius:6px;padding:9px 16px;cursor:pointer}
.jc-actions .hint{font-family:var(--ui);font-size:12.5px;color:var(--muted)}
```

**Locked card markup — paste below the `</article>`; fill the four placeholders, keep everything else:**

```html
<div class="journey-wrap">
  <div class="journey-card" id="journeyCard">
    <div class="jc-top"><span>A Learning Journey</span><span class="made">made with the explain skill</span></div>
    <div class="jc-title">THE TOPIC TITLE</div>
    <hr class="jc-rule">
    <div class="jc-body">
      <div class="jc-visual">
        <!-- PLACEHOLDER 1: a compact static SVG that distills the figure. Use the palette
             colors directly (#9a2b25 accent, #ddd2bf rule, #fbf8f1 panel, #1c1714 ink,
             #6b6155 muted) — CSS vars don't resolve inside the rasterized SVG, so hard-code
             them here. Keep it to a viewBox ~360×300, a few labeled shapes. A diagram, not the
             full interactive figure. -->
      </div>
      <div class="jc-beats">
        <div class="jc-beat"><span class="lbl"><span class="n">01</span>I wanted to understand</span>
          <div class="jc-q">"PLACEHOLDER 2: their original prompt / topic, in their words"</div></div>
        <div class="jc-beat"><span class="lbl"><span class="n">02</span>Seeing it</span>
          <div class="jc-seeing">PLACEHOLDER 3: one line on why the picture did what prose couldn't.</div></div>
        <div class="jc-beat"><span class="lbl"><span class="n">03</span>What clicked</span>
          <div class="jc-takeaway">"PLACEHOLDER 4: their reflection, verbatim"</div></div>
      </div>
    </div>
  </div>
</div>
<div class="jc-actions">
  <button onclick="downloadJourney()">Download PNG</button>
  <span class="hint">…or just screenshot the card above.</span>
</div>
```

**Locked download script — paste once before `</body>`; replace `SLUG` with the topic slug:**

```html
<script>
function jcBuildSvg(){
  var card=document.getElementById('journeyCard'),W=1200,H=630;
  var css=Array.prototype.map.call(document.querySelectorAll('style'),function(s){return s.textContent;}).join('\n');
  var clone=card.cloneNode(true);clone.style.transform='none';clone.style.margin='0';
  var html=new XMLSerializer().serializeToString(clone);
  return '<svg xmlns="http://www.w3.org/2000/svg" width="'+W+'" height="'+H+'">'
    +'<foreignObject width="100%" height="100%"><div xmlns="http://www.w3.org/1999/xhtml">'
    +'<style><![CDATA['+css+']]></style>'+html+'</div></foreignObject></svg>';
}
function downloadJourney(){
  var W=1200,H=630,SCALE=2,img=new Image();
  img.onload=function(){
    var c=document.createElement('canvas');c.width=W*SCALE;c.height=H*SCALE;
    var ctx=c.getContext('2d');ctx.scale(SCALE,SCALE);ctx.drawImage(img,0,0);
    c.toBlob(function(blob){if(!blob)return;var a=document.createElement('a');
      a.href=URL.createObjectURL(blob);a.download='SLUG-journey.png';
      document.body.appendChild(a);a.click();a.remove();
      setTimeout(function(){URL.revokeObjectURL(a.href);},1000);});
  };
  img.onerror=function(){alert("Couldn't auto-generate the PNG in this browser — just screenshot the card above instead.");};
  img.src='data:image/svg+xml;charset=utf-8,'+encodeURIComponent(jcBuildSvg());
}
/* scale the fixed 1200px card down to fit narrow screens (capture stays full-size) */
(function(){var card=document.getElementById('journeyCard');if(!card)return;var wrap=card.parentElement;
  function fit(){var s=Math.min(1,wrap.clientWidth/1200);card.style.transformOrigin='top left';
    card.style.transform='scale('+s+')';card.style.marginBottom=(s<1?630*(s-1):0)+'px';}
  window.addEventListener('resize',fit);fit();})();
</script>
```

**Why it works offline:** the button serializes the card into an SVG `<foreignObject>`, inlines the page's CSS, paints it to a `<canvas>` at 2× and downloads via `toBlob` — pure browser APIs, no libraries, no network. Reliable in Chromium/Firefox; the visible "or screenshot" hint covers Safari, where `foreignObject→canvas` can come back blank. Hard-code colors inside the mini-SVG (CSS variables don't resolve once it's rasterized).

## Notes

- Keep the whole interaction efficient. The Socratic step is two questions deep at most before the user gets value — don't turn it into a quiz.
- Everything adapts to the topic. A picker question, a summary, or a visual that's identical regardless of subject means you've stopped tailoring.
- The journey card only makes sense after a visual exists — don't offer it if the user declined the visual in Step 3.
