# Math 3092 Project Improvement & Presentation Plan

This document outlines a strategy to elevate your project report and presentation to a **High 1st (80%+)** standard, based on the `Semester 1 Marking CriteriaV3.md`.

---

## Part 1: Report Improvement Suggestions

### Goal: High 1st Criteria

* **Math**: "Demonstrates deep and thorough understanding... accurate and advanced application."
* **Structure**: "Excellent overall layout... purposeful use of figures."
* **Communication**: "Logical and clear... sophisticated language."

### 1. Critical Fix: Image Embedding

**Current Issue:** The report uses external links for images (e.g., `https://cdn-mineru...`).
**Why it's a problem:** These may not render if the marker is viewing offline or if the content expires. It also looks unprofessional.
**Fix:**

1. Ensure the images (from your `the result i run` folder) are saved in a local `images/` or `figures/` directory relative to the report.
2. Update the markdown to point to local files, e.g., `![WDBC Coverage Results](./figures/wdbc_coverage.png)`.
3. **Add Captions**: Make sure every figure has a descriptive caption *in the text* or using markdown caption syntax if supported (or just bold text below the image). The current report has a Figure 1 text, which is good, but ensure it clearly maps to the four subplots.

### 2. Enhancing Mathematical Depth (LO1)

**Current State:** You have good definitions and proofs.
**Improvement:**

* **Connect Theory to Instinct:** In "Motivation", briefly explain *why* standard classification is insufficient for high-stakes decisions (like medical diagnosis in WDBC). This shows "sophisticated language" and "context".
* **Expand the "Sketch":** The sketches for Proposition 1 and 2 are good. To hit "High 1st", clearly state that exchangeability implies the rank is uniform. Explicitly mention that $S_{m+1}$ is exchangeable with the calibration scores *because the data points are i.i.d.* (or exchangeable). This tiny clarification shows "rigorous" understanding.
* **Clarify Eq (5):** For APS, briefly explain *why* specific smoothing (adding $U$) is needed—to handle the discreteness of the probability mass function, which guarantees exact coverage for finite samples.

### 3. Strengthening the Analysis (LO2, LO4)

**Current State:** The "Mechanistic interpretation" section is excellent but brief.
**Improvement:**

* **Discuss the "Diagnostic" more:** Your table shows $0.0\%$ fallback rate for some $\alpha$ and non-zero for others. Explicitly comment on this. "A fallback rate of X% means that for X% of test cases, the raw conformal set was empty, indicating the model was extremely uncertain."
* **Compare Methods:** You have a table. Add a sentence comparing HGB vs LR. "HGB generally produced smaller sets than LR (Table 1), suggesting it learned a better probability estimation, which CP translates into more efficient sets." This demonstrates "advanced application".

### 4. Refining the "Plan for Semester 2" (LO1)

**Current State:** You correctly identify "Bank Marketing" and "Time-series split".
**Improvement:**

* **Hypothesis:** Explicitly state your hypothesis. "We hypothesize that standard CP will under-cover (coverage $< 1-\alpha$) due to distribution shift over time."
* **Citations:** You cited Tibshirani et al. (2019). Ensure you explicitly mention *Weighted CP* or *Adaptive Conformal Inference* as potential solutions you will investigate. This shows you've done the "Literature Review" part of LO1 thoroughly.

### 5. Formatting & Polish

* **Bibliography:** Ensure the format is consistent (e.g., all BibTeX or all APA). The current references look mostly consistent but check for minor discrepancies.
* **Typos:** Read through once more. (e.g., "equi valently" -> "equivalently" in Eq 57 line in original source if it was broken).

---

## Part 2: Presentation Plan (3-5 Minutes)

### Goal: High 1st Criteria

* **Content:** "Explain main idea, what you have done so far, and plans for semester 2."
* **Delivery:** "Confident and engaging... not rushed."
* **Slides:** "Clear... slides enhance understanding without overwhelming" (Rec: Title + 3 slides).

### Slide Structure

#### Slide 1: Title & The "Why" (0:00 - 0:45)

* **Visual:** Title, Your Name, and a simple graphic illustrating the problem (e.g., a doctor looking at a probability "Cancer: 60%" vs a set "{Cancer, Benign}").
* **Key Message:** Standard AI models give point predictions that can be wrong without warning. Conformal Prediction (CP) gives us a mathematically guaranteed "safety net".
* **Audio Script Hook:** "Imagine an AI diagnosing a patient. It says 'Benign' with 51% confidence. Is that safe? My project explores Conformal Prediction, a framework that outputs *sets* of answers with guaranteed coverage—like a 95% confidence interval for any classification model."

#### Slide 2: Methodology & Key Results (0:45 - 2:30)

* **Visual:**
  * Left side: A simplified diagram of SplitCP (Train -> Calibration Scores -> Quantile).
  * Right side: **One** key plot from your results (e.g., "Efficiency vs Alpha" or your Table 1 summary). *Do not clutter with all 4 plots.*
* **Key Message:** I implemented SplitCP, Mondrian, and APS on the WDBC dataset. We achieved exact validity (95% coverage) but efficiency varies.
* **Audio Script:** "I implemented three CP methods: Split, Mondrian, and Adaptive Prediction Sets (APS). Using the Breast Cancer (WDBC) dataset, I verified that all methods satisfy the 95% coverage guarantee (point to table/plot). However, APS produced slightly larger sets for uncertain cases, trading efficiency for adaptability. This confirms that while validity is guaranteed, the *efficiency* depends on the underlying model quality."

#### Slide 3: Future Plan (Semester 2) (2:30 - 3:30)

* **Visual:** A timeline arrow or a diagram showing "Exchangeability Assumption" breaking (e.g., Data 2024 -> Model -> Data 2025).
* **Key Message:** Moving from static (WDBC) to dynamic/imbalanced (Bank Marketing). Testing robustness against distribution shift.
* **Audio Script:** "For Semester 2, I will challenge the core assumption of CP: exchangeability. I will apply these methods to the Bank Marketing dataset, which has a temporal component. I hypothesize that standard CP will fail to cover as time progresses. My goal is to implement robust methods like Weighted CP to handle this distribution shift."

#### Closing (3:30 - 3:45)

* **Visual:** "Thank You / Q&A" (can be part of Slide 3).
* **Audio Script:** "In summary, semester 1 proved the baselines work. Semester 2 is about making them work in the real, changing world. Thank you."

### Delivery Tips

1. **Pacing:** You have ~400-500 words for a 3-4 minute speech. Don't rush.
2. **Emphasis:** Stress words like **"Guaranteed"**, **"Uncertainty"**, and **"Distribution Shift"**.
3. **Recording:** Use OBS or Zoom to record yourself with slides. clear audio is crucial.

---

## Action Items Checklist

- [ ] Create `images/` directory and move result images there.
* [ ] Update Report markdown to link to local images.
* [ ] Add 2-3 sentences to "Motivation" and "Mechanistic Interpretation" as suggested above.
* [ ] Create the 3 slides (PowerPoint/Beamer/Keynote).
* [ ] Record a practice take of the presentation.
