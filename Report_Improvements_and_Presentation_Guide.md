# Report Improvements and Presentation Guide (MATH3092 – Introduction Assessment)

This document gives concrete, high-impact improvements for `jinxin's project report.md` and a detailed plan for the **3–5 minute recorded presentation**, aligned to:

- `3092-IntroAssessment.md` (requirements: intro essay + plan + maths + bibliography; max 5 A4 pages in PDF)
- `Semester 1 Marking CriteriaV3.md` (LO1/LO2/LO3/LO4 rubric)

---

## 0) What “high marks” look like for this assessment

To score highly you need to demonstrate, even at this early stage:

- **LO1 (Math understanding):** correct, rigorous maths; clear assumptions; awareness of subtleties/edge cases (e.g., marginal vs conditional coverage, exchangeability violations).
- **LO1 (Breadth/depth):** evidence of wider reading and *selective* depth (not many methods, but a deep understanding of the ones you use).
- **LO2/LO4 (Structure/layout):** professional report structure; excellent typesetting; properly captioned figures/tables; consistent notation.
- **LO3 (Communication/fluency):** clear narrative, consistent terminology, no avoidable confusion; concise explanation of results and what they mean.
- **LO2/LO4 (Independence/professionalism):** high-quality referencing; report is in your own words; reproducibility; sound experimental protocol.

---

## 1) High-impact fixes to make immediately (big rubric payoff)

### 1.1 Convert the report into the required “submission-ready” format

The current report is in Markdown and uses external image links and an HTML table. For the final **submitted PDF**, you should:

- Use **LaTeX** (preferred) or RMarkdown/Quarto to produce a **single PDF**.
- Replace the HTML table with a LaTeX table produced by your script:
  - Use `the result i run/wdbc_table_2x2_key.tex` for the main table.
  - Use `the result i run/wdbc_table_2x2_full.tex` for an appendix table if needed.
- Replace external image URLs with local figures:
  - Use `the result i run/wdbc_coverage_curve.png`, `the result i run/wdbc_efficiency_curve.png`, `the result i run/wdbc_empty_curve.png`, `the result i run/wdbc_fallback_curve.png`.
- Add figure/table captions that **state the experimental setting** (train/cal/test split, number of seeds, what error bars mean).

Why this matters (rubric): structure/layout and professionalism can move a piece from “good content” to “excellent” very quickly.

### 1.2 Add a short “Executive summary / Contributions so far” block

At the start (after title/name), add 4–6 bullets:

- What conformal prediction is (1 sentence).
- What you implemented (SplitCP, Mondrian, APS with smoothing; two classifiers).
- What dataset + protocol (WDBC; 60/20/20; 30 seeds; α grid).
- The headline finding (coverage tracks target; efficiency trends; empties/fallback diagnostic; AUC is high).
- What you will do next (Bank Marketing; chronological split; leakage control; robustness under shift).

This strengthens narrative clarity and gives assessors confidence quickly.

### 1.3 Fix one key conceptual risk: clarify what is and isn’t “conformal validity”

You already note APS(+fallback) is post-processing. Make the distinction even more explicit:

- **Raw APS (allow-empty)** is the conformal set produced by the method (valid under the assumptions).
- **Fallback APS** is a *different procedure* designed to avoid empty sets; it changes the object and may inflate coverage.
- In your results table/figure discussion, avoid implying fallback is “better conformal”; phrase it as:
  - “fallback is a practical baseline to avoid abstention, but it trades strict conformal interpretation for usability.”

This shows subtle understanding (LO1 depth).

---

## 2) Detailed improvements by marking criterion

### 2.1 LO1: Mathematical understanding & correctness

Your maths is mostly correct and well-motivated. To push it into “high first” territory:

1) **Define your probability space and conditioning clearly (1–2 sentences).**
   - Say explicitly: training set is used to fit a model; calibration + test are exchangeable *conditional on the fitted model*.
   - Clarify the role of the random split.

2) **Add a compact “Assumptions” box.**
   - Exchangeability (i.i.d. is sufficient).
   - Model can be arbitrary; only needs to output scores/probabilities.
   - Coverage is **marginal** (and what “marginal” means).

3) **State explicitly what is *not* guaranteed.**
   - You do not get coverage conditional on features \(X\).
   - Under time-ordering/covariate shift (Bank Marketing), exchangeability fails and nominal coverage may break.

4) **Include one “worked binary-case interpretation” as a mini-proposition.**
   - You already describe the threshold form for SplitCP; make it a short proposition with a proof sketch.
   - Use it to explain why size-2 sets are rare for SplitCP when the threshold exceeds 0.5.

5) **Tighten notation consistency.**
   - Use one label set symbol consistently (\(\mathcal{Y}\) or \(\mathcal{V}\)), not both.
   - Use \(m\) consistently for calibration size; avoid switching symbols.
   - For equations: use `\tag{6}` rather than “\quad (6)” to be consistent with (1)–(5).

6) **Explain APS prediction set construction more concretely.**
   - Right now you define the score, but not the *inclusion rule* in words.
   - Add 2–3 lines: “For each candidate label \(y\), compute \(s_{\mathrm{APS}}(x,y)\); include \(y\) if \(s_{\mathrm{APS}}(x,y)\le \hat q_{1-\alpha}\).”
   - Mention that smoothing (random \(U\)) is used for tie-breaking and to reduce discreteness effects.

### 2.2 LO1: Breadth/depth/complexity (wider reading without bloating)

You already cite key surveys/tutorials. To demonstrate “breadth + depth” efficiently (within 5 pages):

1) Add a short “Related work positioning” paragraph:
   - Split conformal vs full conformal vs jackknife+/CV+ variants (one sentence each).
   - Mention why split conformal is appropriate for your baseline (simplicity, compute, standard in practice).

2) Add one targeted reference for conformal classification specifics (choose one, keep it brief):
   - A foundational paper/book chapter specifically about conformal *classification* (not only general conformal prediction).

3) Add one paragraph that connects **model calibration** to **efficiency**:
   - Conformal validity does not require calibrated probabilities, but efficiency (small sets) often improves when probabilities are sharp/calibrated.
   - This provides a principled reason you compare LR vs HGB.

### 2.3 LO2/LO4: Structure & layout (make it look like a polished mini-paper)

1) Add standard paper elements:
   - Title + name (already).
   - 5–7 line **Introduction** (motivation + problem statement + your contributions so far).
   - “Methods” (already).
   - “Experiments” (dataset + protocol + metrics; already).
   - “Results + discussion” (split into: results + interpretation + limitations).
   - “Plan for Semester 2” (already).
   - Bibliography (already, but improve formatting; see below).

2) Use consistent numbering and referencing:
   - Refer to “Equation (3)”, “Figure 1”, “Table 1” in text.
   - Ensure captions are self-contained (state dataset, split, seeds, α values).

3) Replace the HTML table with a typeset table:
   - The current HTML table includes a trailing empty column (“0.”) which looks like a formatting artifact.
   - Use your auto-generated LaTeX table file(s) for professional layout.

4) Use local images, not remote URLs:
   - Remote URLs can break and look unprofessional in PDFs.
   - Keep a `figures/` folder in the final submission and reference those files.

### 2.4 LO3: Communication & fluency (make the narrative “reader-proof”)

1) Add one explicit “So what?” paragraph after results:
   - What does “coverage near target” mean in practice?
   - What does efficiency trend tell us as α changes?
   - How should we interpret empty-set vs fallback-trigger diagnostics?

2) Explain the empirical vs theoretical coverage gap correctly:
   - The theorem is about probability over random draws (and random split).
   - Your empirical estimate uses a finite test set, so it has sampling variability; mean across 30 splits can be below/above the target.
   - Add one sentence like: “Empirical coverage fluctuates around the nominal level due to finite test size; error bars reflect variation across splits.”

3) Reduce jargon density by adding short parenthetical definitions:
   - Exchangeability, calibration set, marginal coverage, class-conditional coverage.

4) Tighten language:
   - Remove repeated phrases (“more precisely”, “intuitively”) when not needed.
   - Keep sentences short in the method section; let equations carry the detail.

### 2.5 LO2/LO4: Independence, research, professionalism

1) Upgrade the references section to a consistent style:
   - Prefer BibTeX + `natbib`/`biblatex` to avoid inconsistent formatting.
   - Replace “visited on …” with a consistent “Accessed: …” format if you include access dates.

2) Add a “Reproducibility” footer box (2–3 lines):
   - Include the exact command for your environment (Mac path) and note required packages.
   - Mention what files are produced and where.

3) Add a short “Limitations / risks” bullet list:
   - Dependence on exchangeability.
   - Potential probability miscalibration affecting efficiency.
   - Empty sets as abstention: interpretability and deployment trade-offs.

---

## 3) Content upgrades that score highly *without* making the report longer

Use these as “swap-ins”: replace weaker text rather than adding pages.

1) Replace some proof-sketch text with a single crisp statement + reference.
   - Example: keep one short rank argument (SplitCP), but for APS smoothing cite a reference + 2 lines.

2) Add a small “Algorithm” box (pseudocode) instead of long exposition.
   - “Algorithm 1: SplitCP”
   - “Algorithm 2: APS (smoothed)”
   - “Algorithm 3: Mondrian SplitCP”

3) Replace the four-plot Figure 1 with:
   - Either a 2×2 grid with larger fonts and a cleaner legend, or
   - Two plots (coverage + efficiency) in main text, diagnostics in appendix.

4) Make the Semester 2 plan more “assessment-proof” by adding measurable deliverables:
   - “Implement chronological split baseline by date index.”
   - “Run α grid {0.05,0.10,0.20} and report marginal + per-class coverage.”
   - “Compare with at least one shift-aware conformal baseline (weighted/online) if time allows.”

---

## 4) Presentation guide (3–5 minutes): structure, slides, and script

### 4.1 What the assessor wants to hear

The recorded presentation should:

- Explain the **main idea** in plain language (what conformal prediction outputs and why it matters).
- Show what you’ve done so far (one clear experiment + key result).
- Demonstrate mathematical understanding (one key equation + what it means).
- Present a credible Semester 2 plan (concrete steps + why it’s interesting/hard).

### 4.2 Slide design constraints (keep it simple)

You’re recommended **up to 3 content slides** (plus title slide). Design rules:

- Large font (≥ 24 pt), minimal text (≤ 6 bullets per slide).
- One figure per slide max (avoid tiny multi-panel plots unless very readable).
- Use consistent notation: \(1-\alpha\), “coverage”, “set size”.
- Put your name + project title in a small footer on content slides.

### 4.3 Recommended slide outline (Title + 3 slides)

**Title slide (0:00–0:10)**
- Title, name, student ID, supervisor (if appropriate), date.
- One-line tagline: “Reliable uncertainty for tabular classifiers via conformal prediction.”

**Slide 1 — Problem + promise (0:10–1:15)**
- Motivation: “single-label predictions hide uncertainty.”
- Key output: prediction set \(\widehat{\Gamma}_\alpha(x)\subseteq\{0,1\}\).
- Guarantee (show only Equation (1) and define α in words).
- One sentence: “valid under exchangeability; no distributional assumptions.”

**Slide 2 — What I implemented + WDBC baseline result (1:15–3:10)**
- Methods (3 bullets): SplitCP, Mondrian, APS (smoothed).
- Models (1 bullet): logistic regression and gradient boosting.
- Show ONE clean plot:
  - Either coverage vs α (best to demonstrate the guarantee),
  - Or efficiency vs α (if you can explain quickly).
- Speak to one clear result:
  - “Coverage tracks \(1-\alpha\) reasonably; efficiency decreases as α increases; empties increase for non-fallback methods.”

**Slide 3 — Semester 2 plan: Bank Marketing + why it’s challenging (3:10–4:40)**
- 3 bullets for protocol:
  - Chronological train→cal→test.
  - Remove “duration” to avoid leakage; run a leakage benchmark separately.
  - Report marginal + per-class coverage, set size, and diagnostics.
- 1 bullet on expected difficulty:
  - Exchangeability may fail → coverage can degrade.
- 1 bullet on deliverables:
  - “Compare baselines and (time permitting) test one shift-aware conformal method.”

Close (4:40–5:00): one-sentence summary + thank you.

### 4.4 A timed speaking script (example you can adapt)

Aim ~4:30 total to stay safely inside 3–5 minutes.

**0:00–0:10 (Title)**
“Hi, I’m Jinxin Zhou. This project is about conformal prediction for reliable uncertainty in tabular binary classification.”

**0:10–1:15 (Slide 1)**
“Standard classifiers output a single label, but that hides uncertainty. Conformal prediction instead outputs a *set* of labels. Under exchangeability, the set contains the true label with probability at least \(1-\alpha\). Here \(\alpha\) is the miscoverage rate: smaller \(\alpha\) means larger, more conservative sets.”

**1:15–3:10 (Slide 2)**
“I implemented three split-conformal methods: SplitCP, Mondrian class-conditional SplitCP, and APS using smoothed scores to avoid ties. I tested them on the WDBC dataset using 60/20/20 train/cal/test splits over 30 random seeds. This plot shows empirical coverage versus \(\alpha\). The dashed line is the target \(1-\alpha\). Overall, coverage is close to the target and we see the expected trade-off: as \(\alpha\) increases, sets become smaller but empty-set rates increase for methods that allow abstention.”

**3:10–4:40 (Slide 3)**
“In semester 2, I’ll move to the Bank Marketing dataset, which is time-ordered and imbalanced and contains a known leakage variable, duration. I’ll use a chronological split, exclude duration in the main analysis, and report coverage, set sizes, and per-class coverage. Because chronological splits can violate exchangeability, I expect nominal coverage may degrade; I’ll quantify that and compare baselines, and if time permits, test a shift-aware conformal approach.”

**4:40–5:00 (Close)**
“To summarise: I’ve built a reproducible baseline pipeline on WDBC and the next step is to evaluate reliability under realistic time-ordered shift on Bank Marketing. Thank you.”

### 4.5 Recording checklist (avoid preventable penalties)

- Keep the video **between 3 and 5 minutes** (practice once with a timer).
- Speak clearly, not rushed; pause briefly between slides.
- Ensure slides are readable on a laptop screen (no small legends).
- Export slides as **PDF** for submission (as required).
- Do a quick test recording to check audio and that equations are legible.

---

## 5) Final “submission compliance” checklist for the written PDF

- Single **PDF**, **≤ 5 pages A4**, bibliography included.
- Margins ≥ 2 cm, font ≥ 11 pt.
- Contains: title + name, introduction, structured body with some maths, plan for semester 2, bibliography.
- Figures and tables: captioned, referenced in text, consistent numbering.
- No broken external images/links in the PDF.
- Proofread: remove typos, ensure consistent notation and terminology.

