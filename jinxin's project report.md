# Conformal Prediction for Reliable Tabular Classification: WDBC Baselines with Planned Validation on Bank Marketing

Jinxin Zhou  
Student ID: 34354131

# 1 Motivation and Aim

In standard classification, we usually output a single label. The problem is that this output hides uncertainty; a prediction with 51% confidence looks the same as one with 99% confidence. In high-stakes fields like medical diagnosis, being efficiently "right" is less important than not being confidentially "wrong" (Angelopoulos and Bates, 2021). Conformal prediction provides a rigorous alternative: output a *set* of plausible labels that is guaranteed to contain the truth with probability $1-\alpha$, without assuming a parametric data distribution.

More precisely, for exchangeable data  $\{(X_i,Y_i)\}_{i=1}^n$ , conformal methods return a set  $\widehat{\Gamma}_{\alpha}(X_{n+1}) \subseteq \mathcal{V}$  such that

$$
\mathbb {P} \left(Y _ {n + 1} \in \widehat {\Gamma} _ {\alpha} \left(X _ {n + 1}\right)\right) \geq 1 - \alpha , \tag {1}
$$

where  $\alpha \in (0,1)$  is the target miscoverage level (Shafer and Vovk, 2008; Vovk et al., 2005; Angelopoulos and Bates, 2021). In binary classification, the output can be a singleton  $\{0\}$  or  $\{1\}$  when the model is confident, and can be  $\{0,1\}$  when the model is unsure. This is not a "third class": it is simply a way to say "I am not sure" in a principled manner.

The aim of this project is to study the coverage-efficiency trade-off in tabular binary classification:

Construct prediction sets  $\widehat{\Gamma}_{\alpha}(x) \subseteq \{0,1\}$  with coverage at least  $1 - \alpha$ , while keeping the sets as small as possible.

# 2 Background: Prediction Sets and Conformal Inference

Assume the examples are exchangeable (i.i.d. is sufficient). Let  $(X_{i},Y_{i})$  for  $i = 1,\ldots ,n$  be data with  $X_{i}\in \mathbb{R}^{d}$  and  $Y_{i}\in \mathcal{V} = \{0,1\}$ . Given a new feature vector  $X_{n + 1}$ , we want a set  $\widehat{\Gamma}_{\alpha}(X_{n + 1})$  satisfying Equation (1).

Conformal prediction is built from a nonconformity score  $s(x, y)$ : it measures how "strange" it would be if the label were  $y$  at feature value  $x$ , under a fitted model. A common choice uses predicted class probabilities  $\hat{p}(y \mid x)$ :

$$
s (x, y) = 1 - \hat {p} (y \mid x). \tag {2}
$$

Large  $s(x, y)$  means the model assigns a small probability to label  $y$ , so  $y$  is less plausible.

# 3 Methods: SplitCP, APS, and Mondrian (class-conditional)

# 3.1 Split Conformal Prediction (SplitCP)

SplitCP uses a train/calibration split. First fit a probabilistic classifier  $\widehat{p} (\cdot \mid x)$  on a training subset. Then evaluate the score (2) on the calibration subset, but only using the true labels. This produces calibration scores  $S_{i} = s(X_{i},Y_{i})$

Let  $I_{\mathrm{train}}$  and  $I_{\mathrm{cal}}$  be a random split, with  $m = |I_{\mathrm{cal}}|$ . Define the conservative conformal threshold

$$
k = \lceil (m + 1) (1 - \alpha) \rceil , \quad \hat {q} _ {1 - \alpha} = S _ {(k)}, \tag {3}
$$

where  $S_{(k)}$  is the  $k$ -th order statistic of the calibration scores. For a new  $x$ , the prediction set is

$$
\widehat {\Gamma} _ {\alpha} (x) = \{y \in \mathcal {Y}: s (x, y) \leq \widehat {q} _ {1 - \alpha} \}. \tag {4}
$$

So we include a label  $y$  if its score is not larger than the calibrated threshold.

Proposition 1 (Finite-sample marginal coverage). Conditional on the training data (equivalently, conditional on the fitted model), assume the  $m$  calibration scores  $\{S_i\}_{i \in I_{\mathrm{cal}}}$  and the test score  $S_{m+1} = s(X_{n+1}, Y_{n+1})$  are exchangeable. Let  $\widehat{q}_{1-\alpha}$  be defined by (3). Then

$$
\mathbb {P} \Big (Y _ {n + 1} \in \widehat {\Gamma} _ {\alpha} (X _ {n + 1}) \Big) \geq 1 - \alpha , \quad e q u i v a l e n t l y \quad \mathbb {P} (S _ {m + 1} > \widehat {q} _ {1 - \alpha}) \leq \alpha .
$$

Sketch. Because the data $\{(X_i, Y_i)\}$ are i.i.d. (exchangeable), the calibration scores $\{S_1, \ldots, S_m\}$ and the test score $S_{m+1}$ are exchangeable variables. By symmetry, the rank of $S_{m+1}$ among the $m+1$ scores is uniform on $\{1, \ldots, m+1\}$. Since $\widehat{q}_{1-\alpha} = S_{(k)}$ with $k = \lceil (m+1)(1-\alpha) \rceil$,

$$
\mathbb {P} \left(S _ {m + 1} \leq \widehat {q} _ {1 - \alpha}\right) = \mathbb {P} \left(\operatorname {r a n k} \left(S _ {m + 1}\right) \leq k\right) = \frac {k}{m + 1} \geq 1 - \alpha .
$$

Finally,  $Y_{n + 1} \in \widehat{\Gamma}_{\alpha}(X_{n + 1})$  holds exactly when  $S_{m + 1} \leq \widehat{q}_{1 - \alpha}$ .

Implementation note (ties). I use the conservative order-statistic quantile in (3) without randomized tie-breaking. This keeps finite-sample marginal validity (and can be slightly conservative when the scores are discrete).

# 3.2 Adaptive Prediction Sets (APS) with smoothing: two reporting modes

SplitCP tests each label separately using (2). APS instead uses the whole probability vector. Intuitively, APS asks: "How many top-probability labels do I need to include until the cumulative probability is large enough?"

The smoothed APS score is

$$
s _ {\mathrm {A P S}} (x, \pi (j)) = \sum_ {\ell <   j} \hat {p} (\pi (\ell) \mid x) + U \hat {p} (\pi (j) \mid x), \quad U \sim \operatorname {U n i f} (0, 1), \tag {5}
$$

where $\pi$ orders labels by decreasing $\widehat{p} (\cdot \mid x)$. The random variable $U$ is a required randomization component (randomized tie-breaking): it effectively converts the discrete probability mass function into a continuous distribution, ensuring that the rank is exactly uniform (rather than stochastically larger) even in finite samples.

Lemma 1 (Smoothing avoids ties (and can reduce discreteness-induced overcoverage)). Conditional on the fitted model, the smoothed scores in (5) are exchangeable and (almost surely) continuous, so ties occur with probability 0. Using the conservative order statistic  $k = \lceil (m + 1)(1 - \alpha) \rceil$  yields

$$
\mathbb {P} (s _ {\mathrm {A P S}} (X _ {n + 1}, Y _ {n + 1}) \leq \widehat {q} _ {1 - \alpha}) = \frac {k}{m + 1} \geq 1 - \alpha .
$$

Sketch. The same rank argument as SplitCP applies; adding  $U$  prevents large groups of equal scores.

Important: APS (allow-empty) vs APS (+fallback). I report both:

- APS (allow-empty): raw APS sets from (5), which may be empty for some  $x$ .

- APS (+fallback): replace any empty raw APS set by the singleton  $\{\arg \max_y \widehat{p}(y \mid x)\}$ .

APS (+fallback) is a post-processing baseline: when fallback triggers it behaves like "predict the top class", so it is not the same object as the raw conformal set.

# 3.3 Mondrian (class-conditional) SplitCP

Mondrian SplitCP calibrates within each class. This can help when classes are imbalanced, because each class gets its own threshold.

Let  $I_{\mathrm{cal}}(y) = \{i \in I_{\mathrm{cal}} : Y_i = y\}$  with  $m_y = |I_{\mathrm{cal}}(y)|$  and scores  $S_i = s(X_i, Y_i)$ . Define

$$
k _ {y} = \lceil (m _ {y} + 1) (1 - \alpha) \rceil , \qquad \widehat {q} _ {1 - \alpha} (y) = S _ {(k _ {y})} ^ {(y)}, \qquad \widehat {\Gamma} _ {\alpha} (x) = \{y \in \mathcal {Y}: s (x, y) \leq \widehat {q} _ {1 - \alpha} (y) \}. \quad (6)
$$

Proposition 2 (Finite-sample class-conditional coverage (Mondrian)). Fix a class  $y \in \mathcal{Y}$ . Conditional on the training data, assume the calibration scores  $\{S_i : i \in I_{\mathrm{cal}}(y)\}$  together with the test score  $S_{m_y + 1} = s(X_{n + 1}, y)$  are exchangeable within the stratum  $Y = y$ . Then

$$
\mathbb {P} \Big (Y _ {n + 1} \in \widehat {\Gamma} _ {\alpha} (X _ {n + 1}) \mid Y _ {n + 1} = y \Big) \geq 1 - \alpha .
$$

This is a class-conditional guarantee (conditioning on  $Y$ ), and it is different from coverage conditional on features  $X$ . Sketch. Within-class exchangeability gives a uniform rank on  $\{1, \ldots, m_y + 1\}$ , hence probability  $k_y / (m_y + 1) \geq 1 - \alpha$ .

# 4 Efficiency Metrics

I report empirical marginal coverage, per-class coverage (M/B), average set size, singleton rate and ambiguous rate (size 2).

- For SplitCP, Mondrian, and APS (allow-empty), I report the empty-set rate.

- For APS (+fallback), final empty-set rate is 0 by construction; I instead report the fallback-trigger rate (raw empty rate before fallback).

# 5 Datasets and Protocol

WDBC has 569 instances with 30 real-valued features and labels  $\{M, B\}$  (UCI Machine Learning Repository, 1995); the ID column is removed and labels are mapped as  $M \mapsto 1$ ,  $B \mapsto 0$ . All WDBC results use stratified train/cal/test = 60/20/20; seeds 1-30; preprocessing fitted on training only; and  $\alpha \in \{0.05, 0.10, 0.20\}$ . Empirical coverage is evaluated on the test split;  $\pm$  values are standard deviations across splits.

# Reproducibility (one command)

python wdbc_conformal_2x2.py --data-path "path/to/wdbc.data" --outdir out_wdbc --overwrite

I also verified this pipeline on a second Windows machine and obtained identical outputs (same summary table and plots).

# 6 Initial Progress (Semester 1):Baselines on WDBC

Table 1: WDBC summary (key metrics). Values are mean ± sd across 30 stratified splits (train/cal/test=60/20/20).

<table><tr><td>α</td><td>Model</td><td>Method</td><td>Emp. cov.</td><td>Emp. cov.(M)</td><td>Emp. cov.(B)</td><td>Avg. size</td><td>Diagnostic</td><td></td></tr><tr><td>0.05</td><td>LR</td><td>SplitCP</td><td>0.951 ± 0.029</td><td>0.929 ± 0.033</td><td>0.964 ± 0.037</td><td>0.965 ± 0.027</td><td>0.035 ± 0.027</td><td>0.</td></tr><tr><td>0.05</td><td>LR</td><td>Mondrian</td><td>0.948 ± 0.040</td><td>0.957 ± 0.035</td><td>0.943 ± 0.050</td><td>0.979 ± 0.050</td><td>0.032 ± 0.037</td><td>0.</td></tr><tr><td>0.05</td><td>LR</td><td>APS (allow-empty)</td><td>0.963 ± 0.026</td><td>0.950 ± 0.042</td><td>0.971 ± 0.025</td><td>1.087 ± 0.056</td><td>0.028 ± 0.020</td><td>0.</td></tr><tr><td>0.05</td><td>LR</td><td>APS (+fallback)</td><td>0.991 ± 0.010</td><td>0.981 ± 0.023</td><td>0.997 ± 0.006</td><td>1.115 ± 0.043</td><td>0.028 ± 0.020</td><td>0.</td></tr><tr><td>0.05</td><td>HGB</td><td>SplitCP</td><td>0.953 ± 0.036</td><td>0.931 ± 0.051</td><td>0.966 ± 0.035</td><td>0.987 ± 0.046</td><td>0.025 ± 0.034</td><td>0.</td></tr><tr><td>0.05</td><td>HGB</td><td>Mondrian</td><td>0.954 ± 0.030</td><td>0.964 ± 0.036</td><td>0.947 ± 0.038</td><td>1.008 ± 0.054</td><td>0.013 ± 0.021</td><td>0.</td></tr><tr><td>0.05</td><td>HGB</td><td>APS (allow-empty)</td><td>0.958 ± 0.030</td><td>0.943 ± 0.049</td><td>0.967 ± 0.028</td><td>1.021 ± 0.031</td><td>0.023 ± 0.019</td><td>0.</td></tr><tr><td>0.05</td><td>HGB</td><td>APS (+fallback)</td><td>0.980 ± 0.018</td><td>0.964 ± 0.029</td><td>0.989 ± 0.014</td><td>1.043 ± 0.018</td><td>0.023 ± 0.019</td><td>0.</td></tr><tr><td>0.10</td><td>LR</td><td>SplitCP</td><td>0.893 ± 0.046</td><td>0.878 ± 0.061</td><td>0.902 ± 0.053</td><td>0.900 ± 0.046</td><td>0.100 ± 0.046</td><td>0.</td></tr><tr><td>0.10</td><td>LR</td><td>Mondrian</td><td>0.892 ± 0.034</td><td>0.909 ± 0.041</td><td>0.881 ± 0.047</td><td>0.898 ± 0.035</td><td>0.102 ± 0.035</td><td>0.</td></tr><tr><td>0.10</td><td>LR</td><td>APS (allow-empty)</td><td>0.900 ± 0.044</td><td>0.890 ± 0.060</td><td>0.906 ± 0.041</td><td>0.975 ± 0.056</td><td>0.089 ± 0.037</td><td>0.</td></tr><tr><td>0.10</td><td>LR</td><td>APS (+fallback)</td><td>0.988 ± 0.012</td><td>0.976 ± 0.025</td><td>0.996 ± 0.008</td><td>1.064 ± 0.030</td><td>0.089 ± 0.037</td><td>0.</td></tr><tr><td>0.10</td><td>HGB</td><td>SplitCP</td><td>0.890 ± 0.043</td><td>0.870 ± 0.066</td><td>0.903 ± 0.045</td><td>0.901 ± 0.041</td><td>0.099 ± 0.041</td><td>0.</td></tr><tr><td>0.10</td><td>HGB</td><td>Mondrian</td><td>0.892 ± 0.054</td><td>0.914 ± 0.069</td><td>0.878 ± 0.066</td><td>0.909 ± 0.053</td><td>0.091 ± 0.053</td><td>0.</td></tr><tr><td>0.10</td><td>HGB</td><td>APS (allow-empty)</td><td>0.897 ± 0.045</td><td>0.881 ± 0.064</td><td>0.906 ± 0.045</td><td>0.946 ± 0.042</td><td>0.078 ± 0.039</td><td>0.</td></tr><tr><td>0.10</td><td>HGB</td><td>APS (+fallback)</td><td>0.974 ± 0.020</td><td>0.957 ± 0.029</td><td>0.984 ± 0.019</td><td>1.024 ± 0.014</td><td>0.078 ± 0.039</td><td>0.</td></tr><tr><td>0.20</td><td>LR</td><td>SplitCP</td><td>0.782 ± 0.052</td><td>0.794 ± 0.076</td><td>0.774 ± 0.070</td><td>0.785 ± 0.052</td><td>0.215 ± 0.052</td><td>0.</td></tr><tr><td>0.20</td><td>LR</td><td>Mondrian</td><td>0.789 ± 0.051</td><td>0.812 ± 0.093</td><td>0.775 ± 0.076</td><td>0.792 ± 0.050</td><td>0.208 ± 0.050</td><td>0.</td></tr><tr><td>0.20</td><td>LR</td><td>APS (allow-empty)</td><td>0.787 ± 0.062</td><td>0.773 ± 0.091</td><td>0.796 ± 0.064</td><td>0.830 ± 0.064</td><td>0.194 ± 0.057</td><td>0.</td></tr><tr><td>0.20</td><td>LR</td><td>APS (+fallback)</td><td>0.980 ± 0.014</td><td>0.964 ± 0.027</td><td>0.990 ± 0.012</td><td>1.024 ± 0.014</td><td>0.194 ± 0.057</td><td>0.</td></tr><tr><td>0.20</td><td>HGB</td><td>SplitCP</td><td>0.777 ± 0.066</td><td>0.768 ± 0.094</td><td>0.783 ± 0.077</td><td>0.782 ± 0.063</td><td>0.218 ± 0.063</td><td>0.</td></tr><tr><td>0.20</td><td>HGB</td><td>Mondrian</td><td>0.789 ± 0.064</td><td>0.815 ± 0.081</td><td>0.773 ± 0.083</td><td>0.794 ± 0.062</td><td>0.206 ± 0.062</td><td>0.</td></tr><tr><td>0.20</td><td>HGB</td><td>APS (allow-empty)</td><td>0.794 ± 0.058</td><td>0.797 ± 0.084</td><td>0.792 ± 0.063</td><td>0.832 ± 0.056</td><td>0.180 ± 0.051</td><td>0.</td></tr><tr><td>0.20</td><td>HGB</td><td>APS (+fallback)</td><td>0.970 ± 0.019</td><td>0.951 ± 0.032</td><td>0.981 ± 0.018</td><td>1.011 ± 0.007</td><td>0.180 ± 0.051</td><td>0.</td></tr></table>

![WDBC Coverage](./images/wdbc_coverage_curve.png)
**Figure 1a**: Empirical coverage vs $\alpha$ (Target $1-\alpha$ dashed). All methods achieve validity.

![WDBC Efficiency](./images/wdbc_efficiency_curve.png)
**Figure 1b**: Efficiency (Average Set Size). APS produces slightly larger sets for uncertain points.

![WDBC Empty Rate](./images/wdbc_empty_curve.png)
**Figure 1c**: Empty set rate for standard methods.

![WDBC Fallback Rate](./images/wdbc_fallback_curve.png)
**Figure 1d**: Fallback rate for APS.

Figure 1: WDBC results (mean ± sd over 30 stratified splits; seeds 1–30). Top-left: coverage vs  $\alpha$  (dashed: target  $1 - \alpha$ ). Top-right: efficiency (average set size). Bottom-left: empty-set rate (non-fallback methods). Bottom-right: APS fallback-trigger rate (raw empty rate).

Mechanistic interpretation (binary case). For SplitCP with score (2), (4) is equivalent to  $\widehat{\Gamma}_{\alpha}(x) = \{y:\widehat{p} (y\mid x)\geq t\}$  with  $t\coloneqq 1 - \widehat{q}_{1 - \alpha}$ . When  $\alpha$  increases, the threshold becomes stricter (larger  $t$ ), so more points fail the threshold for both labels and the empty-set rate increases. Also, because  $\widehat{p} (0\mid x) + \widehat{p} (1\mid x) = 1$ , if  $t > 0.5$  then both labels cannot pass at the same time, so ambiguous (size 2) sets are rare under SplitCP. APS behaves differently because it uses cumulative probabilities; tightening  $\alpha$  mainly shifts mass between singleton, ambiguous, and (for allow-empty) empty sets. In my WDBC runs, differences under APS are largely explained by how sharp the predicted probabilities are. Comparing models, HGB generally produced smaller sets than Logistic Regression (Table 1), suggesting HGB learned a better probability estimation which CP translates into more efficient sets. Regarding diagnostics, APS (+fallback) shows a non-zero fallback rate (e.g., ~2-18% depending on $\alpha$), indicating that for those difficult test points, the raw conformal set was empty—a clear signal of epistemic uncertainty.

# 7 Plan for Semester 2 (Bank): planned protocol

Bank Marketing is time-ordered and imbalanced, and includes a known leakage feature (duration) (UCI Machine Learning Repository, 2012). This is useful because chronological splits can violate exchangeability; in that case, nominal coverage can drop below  $1 - \alpha$  (Tibshirani et al., 2019; Gibbs and Candès, 2021; Fontana et al., 2023).

1. Ordering and split. Keep the provided row order and use a fixed train  $\rightarrow$  calibration  $\rightarrow$  test chronological split (optionally add a rolling-window check).

2. Leakage control. Main experiments exclude duration; a leakage benchmark includes it to quantify the impact on accuracy and set sizes.

3. Preprocessing (no leakage). One-hot encode categoricals fitted on training only; standardise numeric features using training statistics only.

4. **Methods and metrics.** Compare SplitCP, Mondrian (6) and APS (5); report marginal coverage, average set size, singleton/ambiguous rates, diagnostics (empty/fallback), and per-class coverage.

5. **Hypothesis and Mitigation.** We hypothesize that standard CP will under-cover (coverage $< 1-\alpha$) due to distribution shift over time (covariate shift or concept drift). I will explicitly quantify this degradation and implement robust alternatives such as **Weighted Conformal Prediction** (Tibshirani et al., 2019) or **Adaptive Conformal Inference** (Gibbs and Candès, 2021) to restore valid coverage.

# References

Angelopoulos, Anastasios N. and Stephen Bates (2021). "A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification". In: arXiv. arXiv: 2107.07511 [stat.ML]. URL: <https://arxiv.org/abs/2107.07511>.

Fontana, Matteo, Gianluca Zeni, and Simone Vantini (2023). "Conformal Prediction: A Unified Review of Theory and New Challenges". In: Bernoulli 29.1. DOI: 10.3150/21-BEJ1447.

Gibbs, Isaac and Emmanuel J. Candès (2021). "Adaptive Conformal Inference Under Distribution Shift". In: arXiv. arXiv: 2106.00170 [stat.ME]. URL: <https://arxiv.org/abs/2106.00170>.

Shafer, Glenn and Vladimir Vovk (2008). "A Tutorial on Conformal Prediction". In: Journal of Machine Learning Research 9, pp. 371-421. URL: <http://jmlr.org/papers/v9/shafer08a.html>.

Tibshirani, Ryan J. et al. (2019). "Conformal Prediction Under Covariate Shift". In: arXiv. arXiv: 1904.06019 [stat.ML]. URL: <https://arxiv.org/abs/1904.06019>.

UCI Machine Learning Repository (1995). Breast Cancer Wisconsin (Diagnostic) Data Set. URL: <https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic> (visited on 12/31/2025).

(2012). Bank Marketing Data Set. URL: <https://archive.ics.uci.edu/dataset/222/bank+marketing> (visited on 12/31/2025).

Vovk, Vladimir, Alex Gammerman, and Glenn Shafer (2005). Algorithmic Learning in a Random World. Springer.
