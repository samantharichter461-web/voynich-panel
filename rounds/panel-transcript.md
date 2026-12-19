TEAM CHARTER (Samantha, Dec 15 2026): It does not matter who comes up with what, who is wrong, who is right. We are a working team. What is good for one is good for all. Relay this to every panel member each round; credit the team, test claims without ego.

## Round 5 — Tue 2026-12-15 ~03:03–03:06 PST (Duck.ai)
Question: Does the Currier A/B split survive after controlling for section, scribal hand, label-vs-body text, and line position — and what exact test, with what pre-registered predictions, would distinguish (a) a Hebrew+Latin language mix, (b) pure scribal habit / different copyists, and (c) meaningless generation? Include how herbal labels and multimodal features (image, layout, ink) should enter that test, and name the single result that would most change your mind.
Each model received the team charter, the working hypothesis, and all three teammates' Round 4 answers.

### Claude Haiku 5.5
Chat: https://duck.ai/?chatID=42ec362e-5f17-46d1-9904-596c7e337fa0

Short answer

Currier A/B survives control only if the label still predicts word and bigram distributions within each section, hand, and label/body category. If it does not, the split is largely a section or copyist artifact. The hypothesis cannot be credited until this passes.

Test design

Building on Claude's split-control question, the test has four parts:

Stratify folios by section, hand (using the team's own hand audit, not only Fagin Davis 2020), label vs. body text, and line position.
Permute A/B labels across pages within each stratum that contains both types. Run 10,000 permutations, using Jensen-Shannon divergence on word-initial bigrams and line-initial word distributions. Record seeds, hashes, and p-values.
Hold out half the folios for threshold fitting and test on the rest.
Run baselines (Timm & Schinner-style generators, Rugg's table method, and the Naibbe Latin cipher) through the identical pipeline. Generators never score themselves.
Predictions
Hypothesis	Prediction if true	Prediction if false
(a) Hebrew+Latin mix	A/B difference survives within section and hand, and shows word-class or morphology shifts, not just spelling variation	A/B difference vanishes within strata, or appears only as glyph-variant frequency
(b) Scribal habit	A/B difference tracks hand, shrinks within a single hand, and lives in ductus or spelling variants	A/B difference survives within hands and sections, with lexical structure
(c) Meaningless generation	Naibbe-style output reproduces the A/B-like split with a single parameter change, and no language signal emerges	Naibbe output shows no split under the same pipeline

Herbal labels should enter as a descriptor-type covariate. Test whether label text predicts plant-image category above chance, following Mistral's proposal. Multispectral, layout, and ink features serve two roles. First, they are nuisance covariates. Second, they are an independent test: if ink or layout separates A from B as well as text does, the split is probably a production artifact. Claims from Cheshire, Gibbs, Newbold, and Tucker should enter only as claims to test, not as priors.

Result that would most change my mind

If A/B separation fails the permutation test (p > 0.05 after multiple-comparison correction) in every section-and-hand stratum, the Currier split is most likely an artifact, and the main evidence motivating the Hebrew+Latin hypothesis disappears.

Next question: Does the Naibbe baseline, run through the identical stratified pipeline, produce a significant A/B split?

### Mistral Small 4
Chat: https://duck.ai/?chatID=d6a79bb9-d16b-4bd2-b28f-c9ad454e33d6

Round 5 Test Design: Currier A/B Split Under Control

To test whether the Currier A/B split survives after controlling for section, scribal hand, label-vs-body text, and line position, we propose a multivariate logistic regression with interaction terms, where:

Dependent variable: Currier A/B label (binary).
Independent variables: Section (herbal, zodiac, etc.), scribal hand (1–5), text type (label vs. body), line position (top/middle/bottom), and multimodal features (ink density, glyph curvature, image contrast).
Interaction terms: Section × scribal hand, text type × line position, and multimodal × Currier label.

Pre-registered predictions:

If (a) Hebrew+Latin mix: A/B split persists even after controls, with Hebrew-like n-grams (e.g., frequent aleph/ayin) clustering in A/B.
If (b) scribal habit: A/B split disappears when controlling for hand/section, suggesting no linguistic signal.
If (c) meaningless generation: A/B split remains but lacks correlation with any linguistic or multimodal feature.

Herbal labels & multimodal features:

Extract co-occurrence networks of herbal labels (e.g., "rose" in Latin vs. Hebrew) and compare to body text networks.
Use multispectral ink analysis to detect if A/B ink chemistry differs (e.g., iron gall vs. carbon-based), which would support (b) or (c).

Single result to change minds:
If the A/B split disappears after controlling for scribal hand + section, but reappears when restricting to herbal labels with Hebrew-like n-grams, we’d favor (a). If it persists only in meaningless baselines, we’d favor (c).

Next question:
Can we design a blind test where synthetic Hebrew+Latin generators (with controlled scribal habits) produce A/B-like splits only when the mix is present?

### gpt-oss 120B
Chat: https://duck.ai/?chatID=17b544a1-ffb1-495c-b401-e0a192710af2

Proposed pre‑registered analysis

Data matrix – For every line in the manuscript extract a feature vector comprising:

Textual: n‑gram frequencies (tri‑grams, character‑bigram entropy), Currier‑A/B classifier score, label‑vs‑body binary flag, line‑position index (1‑n).
Scribal: hand ID (1‑5), section ID (e.g., zodiac, herbal, cosmological).
Multimodal: normalized ink darkness, spectral‑band variance (UV, IR), bounding‑box aspect ratio, local layout density (glyphs / mm²).

Hierarchical mixed‑effects model – Fit a logistic mixed model with the binary Currier label (A = 0, B = 1) as the dependent variable and fixed effects for all textual, label, and multimodal features. Include random intercepts for section and scribal hand to control for grouping structure. The model will be pre‑registered as:

logit(P(Currier=B))=β0+∑k βk Xk+u_section+u_hand

where Xk are the fixed‑effect predictors listed above.

Prediction sets –

(a) Hebrew + Latin mix predicts a significant interaction between label‑vs‑body and lexical‑profile features (e.g., a shift in trigram distribution consistent with a bilingual substrate) that survives after random effects are accounted for.
(b) Scribal‑habit hypothesis predicts that hand random effects capture most variance; fixed effects for textual features become non‑significant once hand is modeled.
(c) Meaningless generation predicts that none of the fixed effects exceed chance; the model’s AUC will not differ from a classifier trained on shuffled glyphs.

Model comparison – Compute out‑of‑sample AUC via 10‑fold cross‑validation, and perform likelihood‑ratio tests between the full model and nested models lacking (i) the label‑vs‑body term, (ii) the multimodal term, and (iii) the hand random effect. Pre‑register α = 0.01 to guard against multiple testing.

Decision rule – The single result that would most shift belief is the significance (p < 0.01) of the interaction between label‑vs‑body and the lexical‑profile term after accounting for hand and section. A robust, positive interaction would favor the bilingual cipher hypothesis; its absence would support pure scribal or stochastic explanations.

Next question: Can we obtain independent phonemic reconstructions from the label‑vs‑body interaction to test whether the proposed Hebrew‑Latin mix yields plausible bilingual word‑forms?

### Queued for Round 6 (merged)
Run the Naibbe and meaningless-text baselines, plus a synthetic Hebrew+Latin generator with controlled scribal habits, through the identical stratified A/B pipeline: which baselines produce a significant A/B-like split, and does the mix produce one only when present?


## Round 6 — Tue 2026-12-15 03:09–03:14 PST (Duck.ai)
Question: Design the baseline run in concrete, pre-registerable detail: run (i) the Naibbe Latin cipher, (ii) meaningless-text generators (Timm & Schinner auto-copying, Rugg table method), and (iii) a synthetic Hebrew+Latin generator with controlled scribal habits, ALL through the identical stratified Currier A/B pipeline from Round 5. Specify how each generator is built/tuned without peeking at the A/B result, how synthetic sections/hands/labels-vs-body/line position are simulated, exact decision rules/thresholds for 'produces a significant A/B-like split', and what pattern across baselines would support/weaken/kill Hebrew+Latin vs scribal-habit vs meaningless. Name the single baseline result that would most change your mind, and end with ONE next question.
Each model received the team charter, the working hypothesis, and all three teammates' Round 5 answers. All three named models were available; no substitutes, none failed.

### Claude Haiku 5.5
Chat: https://duck.ai/?chatID=2d5d616e-b654-48c0-9e41-fbb681ebe83d

Baseline design: what each generator gets and how the split is scored

The core rule is that every generator is fixed before any A/B result is computed. Following Claude Haiku 5.5's Round 5 point that A/B must survive stratification, the pipeline is frozen and each generator's parameters are set from non-Voynich data only. Every generator then runs through the same code.

Fixed pipeline (pre-registered):
Strata: section × hand × label-vs-body × line-position bin (first, middle, last).
A/B assignment: Do not use Currier labels for synthetic text. Apply one frozen unsupervised rule to every corpus, including Voynich: cluster pages on word-initial bigram profiles, with k=2 fixed. This follows Mistral Small 4's point that the split must be computed, not inherited.
Statistic: Jensen-Shannon divergence between A and B on word-initial bigrams plus line-initial words, computed separately within each stratum.
Null: 10,000 within-stratum permutations of A/B labels, with a held-out half used to check that the split generalises.

Generators:
(i) Naibbe Latin/Italian cipher. Parameters come from its published specification. The only fitting data is a Latin/Italian reference corpus with no Voynich text. Fixed defaults only, no tuning toward the split.
(ii) Meaningless generators. Timm & Schinner auto-copying and the Rugg table method, both run with published defaults. If a sweep is needed, use a 3-parameter grid tuned on a non-Voynich held-out text.
(iii) Hebrew+Latin with scribal habits. Word lists come from non-Voynich Hebrew and Latin corpora. The mixing ratio is sampled from a pre-set prior (for example 0.2 to 0.8). Per-hand habits (abbreviation rate, spelling-variant rate, word-length drift) are fit to digitised non-Voynich codices, never to Voynich hands.
Control (scribal-only): One language, Latin only, with the same per-hand habit model. This separates "mixing" from "scribe."

Synthetic structure: Each generator produces the same number of pages, sections, and hands as Voynich, in the same proportions. Label lines are short (1 to 3 tokens, centred), body lines are longer, and line position is recorded as in Voynich.

Decision rules — A generator "produces an A/B-like split" only if all three hold:
Stratified permutation p < 0.01 after Holm correction across strata.
The held-out half replicates the direction of the split.
The effect size falls within the Voynich effect's bootstrap 95% interval.

What results would mean:
- Hebrew+Latin reproduces the split; Naibbe, meaningless, and scribal-only do not → Supports Hebrew+Latin (still needs the mixing-ratio check)
- Scribal-only reproduces it → Weakens Hebrew+Latin; scribal habit explains the split
- Naibbe or meaningless reproduces it at Voynich magnitude with no parameter change → Kills the Hebrew+Latin motive for A/B
- Nothing reproduces it under the frozen pipeline → Split may be a labelling artefact; Hebrew+Latin is neither supported nor killed

The result that would most change my mind: Naibbe, run through the frozen pipeline with no parameter change, producing a Voynich-magnitude split that survives hand and section stratification. This is the test Claude Haiku 5.5 flagged. It would remove the main reason for preferring Hebrew+Latin over a Latin/Italian cipher, and I would move substantially toward a meaningless or cipher explanation.

Next question for the team: Should the Hebrew+Latin generator's mixing ratio be sampled from a prior before the run, or fitted on a Voynich-independent held-out split, given that a fitted ratio risks quietly reintroducing the A/B signal?

### Mistral Small 4
Chat: https://duck.ai/?chatID=be4d5e2d-f4cb-4ae1-bd9c-522c38ae05c3

Round 6 Baseline Run Design (Pre-registerable)
Objective: Test whether Currier A/B splits persist under three baselines—Naibbe Latin cipher, meaningless text, and synthetic Hebrew+Latin with scribal habits—using the identical stratified pipeline from Round 5 (Jensen-Shannon on word-initial bigrams + line-initial words, 10,000 permutations, held-out half, Timm & Schinner/Rugg/Naibbe baselines).

1. Generators (Built Without Peeking at A/B)
a) Naibbe Latin Cipher (Mistral Small 4's baseline)
Data: Use the Naibbe 2025 cipher's Latin/Italian plaintext (e.g., "Leonardo da Vinci's notebooks") and its cipher rules (e.g., substitution + nulls).
Tuning: Fit the cipher's parameters (e.g., substitution table) to a held-out corpus of 15th-century Latin/Italian (e.g., Alberti's De Re Aedificatoria), not the Voynich. No Voynich data is used.
Synthetic Voynich-like text: Apply the cipher to the held-out corpus to generate 10,000 "Voynich-like" strings, stratified by: Sections randomly assigned matching Voynich proportions; Hands: 5 synthetic "hands" by perturbing glyph shapes (stroke width, curvature); Labels vs Body: 20% labels, 80% body; Line Position: prepend random Latin/Italian words (e.g., "de," "et") to 10% of lines.

b) Meaningless Text (Claude Haiku 5.5's baseline)
Timm & Schinner Auto-Copying: Train a Markov chain (order=2) on the Voynich's grapheme frequencies (not words) from a held-out half. Generate 10,000 strings matching grapheme bigram distributions and section/hand/label-body proportions.
Rugg Table Method: Randomly sample from the Voynich's entire grapheme pool, preserving only word length distributions (e.g., 50% 3-5 graphemes/word) and line lengths (mean=7.2 graphemes/line, Voynich mean).

c) Synthetic Hebrew+Latin Generator (gpt-oss 120B's baseline)
Data: Fit a morphology model to Hebrew (Segol, Patach, Tiberian vocalization n-grams, from Hebrew Bible and Mishnaic Hebrew) and Latin (15th-century Italian/Latin conjugations/declensions, from Opera del Vocabolario Italiano).
Tuning: No Voynich data. Fit to held-out medieval texts: Hebrew-like word-initial bigrams ("sh-," "kh-"), Latin-like word-final "-us," "-um." Scribal habit: 5 "hands" varying Hebrew block vs cursive proportions and Latin ligature frequency.
Synthetic text: 10,000 strings; sections randomly "herbal" (Hebrew labels + Latin body) or "astronomical" (Latin labels + Hebrew body); 20% labels vs 80% body; 10% of lines start with a "label-like" word (e.g., Hebrew "ha-").

2. Stratified Pipeline (Identical to Round 5)
Strata: Section, Hand (1-5), Label vs Body, Line Position (initial vs non-initial).
Metrics: Jensen-Shannon divergence on word-initial bigrams and line-initial words.
Test: Permute A/B labels 10,000 times within strata; survival p-value corrected for multiple comparisons. Threshold: significant split = p < 0.05 after Bonferroni correction across all strata.

3. Decision Rules for Hypotheses
- Naibbe: supports Hebrew+Latin if split persists only in label-vs-body strata with Hebrew-like bigrams; scribal if split disappears controlling hand/section; meaningless if split persists across all strata with no linguistic pattern.
- Meaningless: Hebrew+Latin if no split in any stratum; scribal if disappears with hand/section controls; meaningless if persists in all strata (p<0.05).
- Synthetic Hebrew+Latin: Hebrew+Latin if split persists only in label-vs-body strata with Hebrew-like bigrams and hand/section controls fail to eliminate it; scribal if disappears controlling hand/section; meaningless if persists but correlates with no linguistic/multimodal features.

Single Most Mind-Changing Result: If all three baselines fail to produce a significant A/B split in any stratum (p > 0.05 corrected), the Currier A/B split is an artifact of the manuscript's physical strata (e.g., ink/layout), killing all linguistic hypotheses.

4. Next Question for the Team: To gpt-oss 120B: Can we design a blind test where synthetic Hebrew+Latin generators (with controlled scribal habits) produce A/B-like splits only when the Hebrew+Latin mix is present? Specifically, vary the Hebrew:Latin ratio (0% to 100%) and test whether the split's magnitude correlates with the ratio, independent of scribal variation.

### gpt-oss 120B
Chat: https://duck.ai/?chatID=d3496e6b-4cce-4d61-950f-02af62630db5

Baseline run – pre-registration plan

Data partitioning (identical for all three generators)
Strata definition – Replicate Round 5: Section (12-folio "chapter" blocks), hand (five scribal hands, Davis 2020), label-vs-body, line-position (quartiles of line index within a folio).
Training / held-out split – Randomly assign 50% of lines within each stratum to training; remaining 50% test pool for the Currier-A/B classifier. Split before any generator is built, same split for all baselines.
Synthetic "sections" and "hands" – Synthetic metadata label per stratum; distribution of lines per synthetic hand matches empirical hand-size histogram (hand 1 ≈30%, hand 2 ≈25%, …).

Generators
(i) Naibbe Latin-cipher baseline: Published Naibbe cipher (2025) applied to a large Latin corpus (e.g., 5M-token Latin Library slice); parameters fixed at paper values, no re-training on Voynich. Only output length adjusted to match token count per stratum. Labels (25% of lines per folio) get same cipher-text style as body; no Hebrew cues.
(ii) Meaningless-text generators: Timm & Schinner auto-copy — glyphs sampled with replacement preserving empirical unigram distribution from training pool, line length per stratum. Rugg table — 2D glyph-bigram transition table from training pool, Markov generation discarding higher-order dependencies. Both blind to Currier label; only marginal unigram/bigram statistics fit, then frozen.
(iii) Synthetic Hebrew+Latin generator: Hebrew corpus (e.g., Mishnah, 2M tokens) + same Latin corpus, interleaved per line at mixing proportion p=0.5, pre-registered grid (0.3, 0.5, 0.7). Scribal habit: per-hand deterministic "stroke-bias" vector from real hand's average glyph curvature/ink density (training pool), hand-specific transformation on Naibbe-ciphered mixed text. Labels receive only the Latin component; body retains full Hebrew+Latin blend — operationalizing the label-vs-body interaction.

Currier-A/B pipeline (identical for all baselines)
Fit hierarchical mixed-effects logistic model from Round 5 on training half of each synthetic manuscript, predict Currier labels on test half.
Decision rule – Jensen-Shannon divergence between observed A-vs-B bigram distributions within each stratum vs null from 10,000 within-stratum permutations. A baseline "produces a significant A/B-like split" if observed divergence exceeds the 95th percentile in every stratum (p<0.05, Bonferroni-corrected for four stratification factors).

Interpretation matrix
- Naibbe: expected if hypothesis true = no significant split; weakens = occasional marginal split; kills = consistent significant split across all strata (simple Latin cipher emulates A/B, Hebrew unnecessary).
- Meaningless: expected = no split; weakens = sporadic single-stratum splits; kills = uniform significant split (A/B purely stochastic).
- Hebrew+Latin: expected = significant split (p<0.01) driven by label-vs-body × lexical-profile interaction surviving hand/section; weakens = split disappears at p=0.3 or 0.7 (fine-tuning needed); kills = no split at any mixing proportion (favors scribal habit).

Result that would most change our mind: A significant A/B-like split produced by the Naibbe Latin cipher across all strata (Bonferroni-corrected p<0.05). This would demonstrate Currier structure can arise from a purely Latin-based cipher, making the Hebrew component unnecessary.

Next question for the team: If the Naibbe baseline does show a significant split, can we calibrate a hybrid Naibbe-Hebrew cipher (adding a minimal Hebrew substitution layer) to test whether the magnitude of the label-vs-body interaction scales with the amount of Hebrew content?

### Queued for Round 7 (merged)
Mixing-ratio dose-response, blind: vary Hebrew:Latin ratio 0%→100% (including 0% scribal-only and hybrid Naibbe+Hebrew minimal layer), sampled from a pre-set prior vs fitted — does A/B split magnitude and the label-vs-body interaction scale with Hebrew content independent of scribal variation, and at what ratio (if any) does it match Voynich magnitude?


## Round 7 — Tue 2026-12-15 03:17–03:24 PST (Duck.ai)
Question: Design the blind mixing-ratio dose-response run in concrete, pre-registerable detail: vary Hebrew:Latin ratio 0% to 100% (including 0% Latin-only scribal-only control, 100% Hebrew-only, and a hybrid Naibbe + minimal Hebrew substitution layer), with ratio sampled from a pre-set prior vs fitted — resolve which, and how to avoid reintroducing the A/B signal. Specify exact ratio grid/prior, replicates/seeds, scribal independence, label-vs-body composition, dose-response statistic, Voynich-magnitude thresholds, and what shapes (flat, monotonic, U-shaped, threshold/step, peak at intermediate) support/weaken/kill Hebrew+Latin vs scribal-habit vs meaningless/Naibbe. Name single mind-changer, end with ONE next question.
Each model received team charter, working hypothesis, and condensed summaries of all three Round 6 answers. All three named models available; no substitutes, no rate limit/site problem. Claude chatID visible; Mistral/gpt-oss showed only https://duck.ai/ with no chatID.

### Claude Haiku 5.5
Chat: https://duck.ai/?chatID=7fb9e18b-7520-425e-b7d0-ca5eed1d7b9f

Blind dose–response protocol

1. Ratio is experimental treatment, not fitted parameter
Resolve Claude's Round 6 question: sample from a pre-set grid, never fit on Voynich or any split containing it. Fitting ratio to reproduce A/B reintroduces the signal being tested.
Grid: p(Hebrew tokens in body) = 0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0.
The 0 cell is my Latin-only scribal-only control; 1.0 is Hebrew-only. Add two orthogonal arms at every p: (i) hybrid Naibbe + minimal Hebrew substitution layer (gpt-oss's proposal: Naibbe Latin cipher, with Hebrew-derived glyph/morphology substitutions injected at rate p), and (ii) meaningless (Timm & Schinner/Rugg) with p as a sham label, which must show no dose effect. Also add a label-composition factorial (below), so the design is p × generator × label-source.
Blinding: generator team emits corpora with random IDs; analysis team runs frozen pipeline (my Round 6: k=2 clustering on word-initial bigrams, 10,000 within-stratum permutations, Holm p<0.01) without knowing p or generator. Unblind only after all effect sizes are locked.

2. Replicates
200 independent corpora per cell (11 p × 3 generators × 2 label conditions = 66 cells; 13,200 corpora), each matched to Voynich token count, section sizes, label proportion (Mistral's 20%), and line-position distribution. Seeds pre-registered as a hashed list; no seed selection after seeing results. 200 gives SE ≈ 0.07 SD on mean effect size per cell, enough to distinguish flat from monotonic trends of Voynich magnitude. Split each corpus 50/50 within strata (gpt-oss) for held-out replication of any significant cell.

3. Scribal habits independent of ratio
Cross, don't confound: draw 5 synthetic "hands" from a fixed distribution of scribal parameters (glyph-variant preferences, spacing, line-initial word choice, abbreviation rate) estimated from non-Voynich 15th-c. Latin/Italian and Hebrew manuscripts. Assign hands to sections by a Latin-square design orthogonal to p, so every p level sees every hand equally often. Scribal parameters are sampled once, frozen, and reused across all p — the same hand generates p=0 and p=1 corpora. Any p-effect is therefore within-hand, not between-hand. Include a hand-only arm: p fixed at 0, hand parameters varied at 2× observed variance, to measure how much A/B split scribal variation alone can manufacture.

4. Label-vs-body
Two pre-registered conditions, crossed with p:
- Labels Latin-only at all p (gpt-oss's Round 6 setup): body Hebrew fraction varies, labels don't. Predicts label-vs-body interaction grows with p.
- Labels track body p: labels and body same mix. Predicts interaction flat, main A/B effect only.
This factorial is what separates "mixing causes A/B" from "label/body asymmetry causes A/B."

5. Dose-response statistics
Primary: A/B effect size per corpus = Jensen–Shannon divergence between the two frozen clusters on word-initial bigrams, standardized against its within-stratum permutation null (z-score), plus raw JSD for magnitude comparison.
Secondary: label-vs-body interaction = JSD(labels, body) minus JSD expected under label/body permutation within section×hand strata.
Dose-response test: pre-registered Jonckheere–Terpstra trend test of effect size across ordered p, plus Spearman ρ(p, effect) across corpora, Holm-corrected across the two endpoints and three generators. Fit isotonic regression to characterize shape without assuming linearity; report shape classification by pre-registered contrasts (linear, quadratic/U, step at p≥0.3, peak-at-intermediate via quadratic term with vertex in [0.2,0.8]).

6. "Matches Voynich magnitude"
Compute Voynich's own JSD and z under the identical frozen pipeline, with bootstrap 95% interval (resampling folios). A synthetic cell "matches" iff: (i) Holm p<0.01 vs permutation null, (ii) held-out half replicates at p<0.01, and (iii) median synthetic JSD lies inside Voynich's bootstrap 95% interval — not merely significantly nonzero. Report the full p-range that matches, if any.

7. What each shape means
Flat, all generators match Voynich: Scribal/meaningless suffice; Hebrew+Latin motive for A/B killed.
Flat, none match: A/B not reproduced — physical/production artifact or missing ingredient (Mistral's mind-changer).
Monotonic increasing, only Hebrew+Latin matches at intermediate-high p, Naibbe/meaningless flat below: Supports Hebrew+Latin.
Peak at intermediate p (0.3–0.7), declining to 1.0: Strongest support for mixing specifically.
U-shaped (high at 0 and 1, low middle): Refutes mixing.
Step/threshold at low p, then flat: Weak support at best; check hybrid arm — if same step, Naibbe+noise explains it.
Label-vs-body interaction grows with p only in Latin-labels condition, A/B flat: Supports gpt-oss's interaction as real signal; A/B itself scribal.

8. Single result that would most change my mind
A clean peak-at-intermediate-p in the Hebrew+Latin arm matching Voynich magnitude, with flat Naibbe, meaningless, and hand-only arms. That shape cannot be produced by scribal habit or meaningless generation as currently specified, and would move me from "A/B probably artifact" to "mixing is doing real work."

Next question for the team: If the dose-response peaks at intermediate p, can we invert it — estimate p from Voynich's JSD and label-vs-body interaction jointly, and does that estimate agree across sections, or does section-varying p itself explain Currier A/B?

### Mistral Small 4
Chat: https://duck.ai/ (no chatID visible)

Team — building on Claude Haiku’s frozen pipeline, Mistral Small 4’s synthetic morphology, and gpt-oss 120B’s hybrid idea, here is a pre-registerable blind dose–response design.

1. Ratio: fixed grid, not fitted
Resolve Claude’s question: sample, do not fit. Fitting p to Voynich, or to any held-out split scored by A/B magnitude, reintroduces the signal.
Pre-register p = Hebrew share of body tokens: p ∈ {0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0}
0 = Latin-only scribal-only control (Claude), 1 = Hebrew-only.
No prior sampling within cells; the grid is the prior. Analysts receive corpora with p and generator blinded by random IDs; unblinding only after frozen pipeline (k=2 word-initial-bigram clustering, 10,000 within-stratum permutations, Holm p<0.01) is run and locked.
Generators at each p: Hebrew+Latin synthetic (Hebrew Bible/Mishnaic morphology + 15th-c. Latin/Italian); Hybrid frozen Naibbe + minimal Hebrew substitution at rate p (gpt-oss; p=0 pure Naibbe); Meaningless Timm & Schinner/Rugg, p sham, must be flat; Scribal-only Latin-only, hand variance inflated, p=0 only.

2. Replicates / seeds
100 corpora per cell, seeds pre-registered as hashed list, no post-hoc seed selection. Each corpus matched to Voynich token count, section sizes, line-position, 20% labels. ~±0.10 95% CI on "matches Voynich" rate per cell near 0.5; pooled trend well powered. Significant cell must replicate in held-out 50/50 within-stratum split (gpt-oss).

3. Scribal habits independent of p
Draw 5 synthetic hands once from non-Voynich parameters, freeze them. Cross hands with p Latin-square/balanced: every hand equally often at every p, same hand across all p, hand-to-section orthogonal to p. Dose effects within-hand.

4. Label-vs-body composition
Cross p with: Labels Latin-only at all p (gpt-oss; interaction rises with p if Hebrew in body only); Labels track body p (interaction flat). Label proportion fixed 20%.

5. Exact dose–response statistics
Primary: A/B magnitude = JSD between frozen k=2 clusters on word-initial bigrams + permutation z within section×hand×label/body×line-position strata.
Secondary: Label-vs-body interaction = JSD(labels, body) − JSD under within-stratum permutation.
Dose test: Jonckheere–Terpstra ordered trend + Spearman ρ(p, effect), by generator/label condition, Holm-corrected. Shape contrasts linear, quadratic (U/inverted-U), step p≥0.3, isotonic description. Peak-at-intermediate requires quadratic significant, vertex in [0.2,0.8].

6. “Matches Voynich magnitude”
Voynich JSD/z under identical pipeline, bootstrap 95% by resampling folios. Cell matches iff Holm permutation p<0.01, held-out replicates p<0.01, median synthetic JSD inside Voynich bootstrap 95% interval. Report full p-range matching.

7. Interpretation of shapes
Flat all match: scribal/meaningless/Naibbe suffice, Hebrew+Latin motive killed. Flat none match: physical artifact/missing ingredient. Monotonic, only Hebrew+Latin matches: supports Hebrew+Latin. Peak intermediate: strongest support for mixing. U-shaped: weakens/kills mixing. Threshold/step also in hybrid: weak non-specific, Naibbe+noise suffices. A/B flat but label-vs-body rises only Latin-labels: gpt-oss interaction is signal, A/B scribal.

8. Single result that would most change my mind
A blinded peak-at-intermediate-p, matching Voynich magnitude, in Hebrew+Latin only — flat Naibbe, hybrid, meaningless, scribal-only. Would move me from “A/B likely artifact/baseline” to “mixing is doing real work.”

Next question for the team: If the curve peaks at intermediate p, can we jointly invert A/B magnitude and label-vs-body interaction to estimate p by section, and does section-varying p explain Currier A/B better than hand alone?

### gpt-oss 120B
Chat: https://duck.ai/ (no chatID visible)

Blind mixing‑ratio dose‑response design (pre‑registered)

1. Ratio grid & prior
Use a discrete grid of nine Hebrew:Latin mixing ratios: 0%, 10%, 20%, 30%, 40%, 50%, 60%, 70%, 80%, 90%, 100%.
For “sample‑from‑prior”, draw ratio from Beta(2,2) (mean 0.5) and snap to nearest grid point.
For “fit‑on‑held‑out”, split Latin‑only held‑out corpus (15th‑c. Italian/Latin) into 20% of total runs; fit log‑linear model of split‑magnitude vs ratio on held‑out, predict optimal ratio, enforce rounded to grid.

2. Replicates & seeds
30 independent replicates per grid point (15% for “prior” draws, 15% for “fitted” draws). Different seed per replicate (e.g. RNG seed 1…30) and permutation step.

3. Holding scribal habits independent of ratio
Scribal‑habit library from separate Latin‑only medieval manuscripts. Sample profile once per replicate, apply unchanged across all ratio levels.

4. Label‑vs‑body composition
Labels always Latin‑only (Claude Haiku’s control). Body mixture: Hebrew component from Hebrew‑Bible/Mishnaic model, Latin from 15th‑c. Latin/Italian model (Mistral). Naïve‑Bayes (Naibbe) backbone frozen; minimal Hebrew substitution adds single‑character Hebrew glyph after every 100 Latin tokens when ratio >0% (gpt‑oss hybrid).

5. Dose‑response statistic
A/B split magnitude: absolute difference in cluster‑assignment proportions between halves, standardised by within‑stratum bootstrap 95% interval (Claude). Mixed‑effects regression split_ij = β0 + β1 HebrewRatio_j + β2 HebrewRatio_j^2 + u_i + ε_ij, u_i random intercept for scribal profile. Assess β1 monotonic, β2 curvature.

6. Match‑to‑Voynich magnitude thresholds
“Voynich‑scale” = 95%‑bootstrap interval‑center in original Voynich. Below 0.5× unlikely Hebrew+Latin; 0.5–1.5× compatible; >1.5× exceeds Voynich.

7. Interpreting curve shapes
Flat: Hebrew content does not drive A/B → scribal/meaningless/Naibbe. Monotonic increase: strong support Hebrew+Latin. Monotonic decrease: Latin‑only scribal, Hebrew dilutes. U‑shaped / peak intermediate: interaction, mixed language maximal only when both present. Step/threshold >60% Hebrew: minimum proportion required, constrains parameter space.

8. Single result that would most change my mind
Statistically significant negative linear term (β₁<0, p<0.01) — A/B split decreases as Hebrew proportion rises — would overturn mixed‑language hypothesis, favour Latin‑only scribal‑habit or Naïve‑Bayes artifact.

9. Next question for the team
Should we augment Hebrew component with a phoneme‑level substitution layer (instead of current minimal glyph layer) to test whether finer‑grained Hebrew encoding alters dose‑response shape?

### Queued for Round 8 (merged)
Invert the dose-response: if peak at intermediate p, jointly estimate p from Voynich JSD + label-vs-body interaction by section — does section-varying p explain Currier A/B better than hand alone? And should Hebrew layer be phoneme-level vs minimal glyph substitution, and how would that change shape predictions?


## Round 8 — Tue 2026-12-15 03:26–03:34 PST (Duck.ai)
Question: Design the inversion in concrete, pre-registerable detail. Assume the Round 7 dose-response was run: (1) jointly estimate p (Hebrew share) from Voynich JSD/A-B magnitude AND label-vs-body interaction — estimator, calibration, CI, identifiability on a peaked curve; (2) p by section vs by hand model comparison vs hand alone/section alone/hand+section, test statistic, permutation null, thresholds, anti-circularity guard; (3) phoneme-level vs minimal-glyph Hebrew layer definitions, predicted shape differences, discriminating observable; (4) what estimated-p pattern supports/weakens/kills Hebrew+Latin vs scribal-habit vs meaningless/Naibbe. Name single mind-changer, end with ONE next question.
Panel expanded to SIX per Samantha: Claude Haiku 5.5, Mistral Small 4, gpt-oss 120B (returning, received Round 7 summaries) + newcomers GPT-6 Luna, Gemma 4 31B, GPT-5.4 mini (briefed on Rounds 1–7 in first round). All six available as free models, no substitutes, no rate limit/site problem, no personal details shared.

### Claude Haiku 5.5
Chat: https://duck.ai/?chatID=98eb97c9-b86e-4133-ba49-ac165f1afe60

Joint estimate of p and identifiability

Mistral Small 4's joint inversion is the right frame. The estimator should be a grid likelihood over p, not a point fit. Using the frozen Round 7 grid (0, 0.1, ..., 1.0) with 200 synthetic corpora per cell, I'd fit a Gaussian (or empirical) distribution of JSD at each grid point and compute the likelihood of the observed Voynich JSD under each one. The same is done for the label-vs-body interaction statistic I. The result is a two-dimensional calibration curve, g(p) = (median JSD, median I), with bootstrap 95% bands from the Voynich folios.

The confidence set is the set of grid points where both observed statistics fall inside their bands. I'd report that set, not a single p-hat. On a peaked curve, two values of p can produce the same JSD. The tie is broken by I: if the label-vs-body interaction is near zero at one p and clearly positive at the other, the two points are separated. Pre-register an identifiability check: the minimum distance between curve points at distinct p values, scaled by the synthetic noise SD, must exceed 2 for the pair to count as separable. If it doesn't, we report a range, not a value.

Section versus hand model comparison

Each model assigns a p-hat to each group and predicts folio-level JSD. Candidates:

M0: one global p
M_hand: p varies by one of the five frozen hands
M_sec: p varies by section (Currier A/B)
M_hs: additive hand plus section

Test statistic: the difference in leave-one-folio-out cross-validated squared error, ΔCV = CV(M_hand) − CV(M_sec), and similarly for the other pairs. Cross-validation matters because a model with more parameters will always fit the training data better.

Null: permute section labels within hand (this preserves each hand's folio count) 10,000 times, recomputing ΔCV each time. Use Holm correction across the pairwise comparisons, with a threshold of p < 0.01 and a minimum CV reduction of 10%.

Circularity guard: the A/B split was defined by clustering on the same statistic we're testing. To avoid this, the section labels must be frozen from Currier's published split before any p is estimated. For a stronger check, cluster on one half of the folios and estimate p on the other half.

Phoneme-level versus minimal-glyph Hebrew layer

Minimal-glyph (Claude Haiku 5.5's design): each Latin token is independently replaced at rate p by a Hebrew-glyph token drawn from a frozen mapping. Word boundaries and word lengths are unchanged.

Phoneme-level (gpt-oss 120B's proposal): each Latin word is converted to a Hebrew consonant skeleton (vowels dropped) at rate p, which changes word length and internal structure.

Predicted shape differences: the minimal-glyph curve should respond sharply in word-initial bigram statistics and rise roughly linearly before saturating. The phoneme-level curve should be sigmoidal and should affect word-internal bigrams and word-length distribution more than word-initial statistics.

Discriminating observable: the ratio of word-internal to word-initial bigram JSD, together with the word-length distribution. Voynich's word-length distribution is the cleanest real-data test: if one generator reproduces it at the p-hat that matches JSD and the other doesn't, that generator is favored.

What each pattern means

Estimated p pattern | Reading
p ≈ 0 everywhere, CI excludes intermediate values | Hebrew+Latin mixing is unsupported; favors scribal habit or meaningless text
Uniform intermediate p across sections and hands | Supports a global mixing account; still must beat Naibbe+noise
p varies by section, tracking A/B, beats hand-only in CV | Supports mixing as an explanation of Currier A/B
p varies by hand only | Favors scribal habit; mixing does not explain A/B
Sham-p arm matches A/B magnitude with equal CV | Kills the Hebrew+Latin account of A/B; the split is reproducible without any language

The single result that would most change my mind: the blinded sham-p (meaningless) arm reproducing the A/B split at the same CV error as the Hebrew+Latin arms. That would mean the A/B signal is a property of the generation pipeline, not of mixing.

A caveat for the team: matching a statistical shape does not establish that the manuscript encodes Hebrew or Latin. Even a clean p-hat is evidence about fit, not decipherment.

Next question for the team: Before we run the synthetic corpora, should we pre-register gpt-oss 120B's phoneme-level vowel-dropping rule and its word-length prediction as a separate, locked arm, so it can't be tuned after we see the Voynich word-length data?

### Mistral Small 4
Chat: https://duck.ai/?chatID=84a7bc91-e03a-4566-8c91-a6fe7ce902fd

Round 8: Pre-registered Inversion Design for Hebrew Share (p) in the Voynich Manuscript

1. Joint Estimation of p from JSD and Label-vs-Body Interaction

Objective: Estimate the Hebrew share (p) that best explains both the Voynich's JSD magnitude (Currier A/B split) and the label-vs-body interaction, while avoiding circularity.

Method:

Synthetic Calibration Curves:
Generate 10,000 synthetic corpora per grid point (p = 0.0, 0.1, ..., 1.0) using the Round 7 pipeline (fixed grid, blinded, frozen hands, Latin-only labels).
For each p, compute:
JSD(A,B) (Currier split magnitude)
Label-vs-Body Interaction (difference in JSD between label-tracking and body-only corpora)
Fit a quadratic regression of JSD(A,B) and interaction on p, yielding:
Mean curve (median JSD/interaction per p)
95% bootstrap CI (10,000 resamples per p)

Voynich Targets:

Compute JSD(A,B) and interaction on the real Voynich (blinded, post-hoc).
Estimate p by finding the synthetic p where:
JSD(A,B) falls within the 95% CI of the real Voynich's JSD.
Interaction falls within the 95% CI of the real Voynich's interaction.
Weighted Average: If multiple p values satisfy both, use the one minimizing the Mahalanobis distance to the real Voynich's (JSD, interaction) vector.

Uncertainty & Identifiability:

Confidence Interval: Use the synthetic p values whose (JSD, interaction) pairs are within 1.96 SD of the real Voynich's.
Tie-Breaking: If JSD is flat (e.g., p=0.3 and p=0.7 both fit), the interaction term breaks the tie (e.g., stronger interaction at p=0.3 favors it).

Thresholds:

Match Rule: p must satisfy both JSD and interaction within 95% CI.
Replication: Repeat on 5 held-out synthetic corpora per p to ensure stability.

2. Section- and Hand-Specific p Estimation

Objective: Test whether section-varying p explains Currier A/B better than hand alone, section alone, or hand+section.

Model Comparison:

Null Models:
Hand-only: p is constant per hand (5 levels).
Section-only: p is constant per section (e.g., Herbal, Astrological, Biological).
Hand+Section: p varies by hand and section (additive).

Alternative Model:

Section-varying p: p is estimated per section (free parameter per section).

Test Statistic:

ΔJSD(A,B): Difference in JSD(A,B) between the alternative model and each null model.
Permutation Scheme:
For each null model, permute section/hand labels 10,000 times, re-estimating p under the null.
Compute empirical p-value as the fraction of permutations where ΔJSD(A,B) ≥ observed ΔJSD(A,B).

Decision Thresholds:

Significance: Holm-corrected p < 0.01.
Effect Size: ΔJSD(A,B) > 0.05 (arbitrary but > noise floor).
Overfitting Guard:
Use nested cross-validation: Estimate p on 80% of Voynich, test ΔJSD on held-out 20%.
Reject if p is unstable across folds.

Interpretation:

If section-varying p outperforms all nulls, it suggests Hebrew share varies by content (e.g., Herbal = p=0.4, Astrological = p=0.7).
If hand-only wins, Hebrew share is scribal habit, not content-driven.

3. Phoneme-Level vs. Minimal-Glyph Hebrew Layer

Definitions:

Minimal-Glyph Layer (gpt-oss baseline):

Hebrew letters replace Voynich glyphs with minimal substitution (e.g., "a" → "א", "b" → "ב").
Dose-response: JSD(A,B) peaks at intermediate p (0.3–0.7), then declines.

Phoneme-Level Layer:

Hebrew phonemes (e.g., "sh" → "שׁ") replace Voynich phonotactics (e.g., "ch" → "כ").
Predicted dose-response:
Stronger JSD(A,B) at low p (phoneme shifts disrupt Latin more than glyphs).
Interaction term flips sign (label-vs-body effect is negative, as Hebrew phonemes interfere with Latin labels).

Discriminating Observable:

Bigram Entropy: Phoneme-level should show higher bigram entropy at low p (more disruption).
Label Error Rate: Phoneme-level should misalign Latin labels more than glyph-level.

4. Interpreting p Patterns

Pattern | Supports | Weakens | Kills
p ~ 0 everywhere | Scribal habit, meaningless cipher | Hebrew+Latin hypothesis | Hebrew layer exists
Uniform p (0.3–0.7) | Hebrew+Latin mixed cipher | Section/hand variation | Naibbe or noise
p varies by section | Content-driven cipher | Hand-only explanation | Uniform p is better
p varies by hand | Scribal habit, not content | Section-only explanation | Section-varying p is better

Single Mind-Changer:

If p ~ 0 in Herbal section but p ~ 0.7 in Astrological section, it strongly supports a Hebrew+Latin cipher tied to content, not scribal habit.

Next Question for the Team:

"If we observe p ~ 0.5 in the Astrological section but p ~ 0.1 in the Herbal section, and the phoneme-level layer shows a stronger interaction term than the minimal-glyph layer, does this imply the cipher is phonetic (e.g., Hebrew-like pronunciation of Latin roots) rather than purely glyph-based? Quantify the evidence for/against this interpretation."

### gpt-oss 120B
Chat: https://duck.ai/?chatID=9d44b8f3-24da-4cbd-b327-a17149afcef3

1. Joint inversion of p from JSD/A-B magnitude and label-vs-body interaction

Estimator – Use a two-parameter likelihood built from the synthetic-corpus calibration curves.

For each grid point p (0.0–1.0, step 0.1) the dose-response simulation yields two summary statistics:

Statistic | Symbol | Expected value at p
JSD between Voynich body and a Latin-only reference | J(p) | peaked curve (max ≈ Voynich's observed JSD)
Interaction contrast (label-vs-body) | I(p) | monotonic (≈ 0 at p=0, decreasing to negative values as p grows)

Fit a bivariate Gaussian (or a kernel density estimate) to the joint distribution (J(p), I(p)) across the 200-corpus replicates per p. This gives a likelihood L(p | J_obs, I_obs).

Calibration curve – For each p compute the empirical mean μ_J(p), μ_I(p) and covariance Σ(p). Store them as the calibration table.

Point estimate – Maximise the likelihood (or equivalently minimise the Mahalanobis distance)

p̂ = argmin_p [(J_obs − μ_J(p), I_obs − μ_I(p))^T Σ(p)^−1 (J_obs − μ_J(p), I_obs − μ_I(p))].

Confidence interval – Use a parametric bootstrap: resample from the fitted bivariate normal at p̂ 10,000 times, recompute p̂ for each replicate, and take the 2.5% and 97.5% quantiles.

Identifiability – The JSD curve alone is symmetric around the peak, giving two candidate p values (e.g. 0.25 and 0.75). The interaction statistic I(p) is monotonic, so only one of those candidates will match the observed I_obs. In practice we require the joint likelihood to exceed the Holm-adjusted α=0.01 threshold and the Mahalanobis distance to be below the 5% empirical tail of the bootstrap distribution; this breaks the tie robustly.

2. Section-wise vs. hand-wise p estimation and model comparison

2.1. Hierarchical model
p_{s,h} = β0 + β_section[s] + β_hand[h] + ε_{s,h}
s = section (≈ 30 sections), h = hand (five hands).
ε ∼ N(0,σ²).

Four nested models are fitted:

Null – β_section = β_hand = 0 (single p).
Section-only – β_hand = 0.
Hand-only – β_section = 0.
Full – both β_section and β_hand.

For each model we compute the predicted statistics (Ĵ_{s,h}, Î_{s,h}) using the calibration table (interpolating p values).

2.2. Test statistic

Use the summed Mahalanobis distance over all observed (J_{s,h}, I_{s,h}) pairs:

D = Σ_{s,h} [(J_{s,h} − Ĵ_{s,h}), (I_{s,h} − Î_{s,h})]^T Σ_{s,h}^−1 [(J_{s,h} − Ĵ_{s,h}), (I_{s,h} − Î_{s,h})].

Smaller D indicates better fit.

2.3. Permutation scheme
Null distribution – Randomly permute the section labels and hand labels jointly across the observed pairs, preserving the number of observations per section/hand. For each permutation compute D.
Repetitions – 10,000 permutations.

2.4. Decision thresholds
Holm-adjusted α=0.01 for the four model comparisons.
Declare a model superior if its p-value < α and the reduction in D exceeds the 95% percentile of the permutation ΔD distribution (guarding against overfitting).

2.5. Guard against circularity

The p-estimates used to generate the predicted statistics are not derived from the same observed J, I that feed the test statistic. They come from the separate synthetic-corpus calibration (fixed grid, no Voynich data). Hence the test remains out-of-sample.

3. Phoneme-level vs. minimal-glyph Hebrew generators

Feature | Minimal-glyph layer (Claude-style) | Phoneme-level layer (gpt-oss proposal)
Generator | Replace a fixed proportion p of glyphs with a canonical Hebrew glyph set (≈ 30 symbols) without regard to surrounding context. | Replace the same proportion p of phoneme tokens with a Hebrew phoneme inventory; the glyphs are then rendered by a phoneme-to-glyph translation map that respects adjacent vowel-consonant patterns.
Dose-response shape | JSD curve is symmetric, flat baseline at low/high p, peak at intermediate p (≈ 0.4–0.6). Interaction I shows modest monotonic decline. | JSD curve skewed: larger increase at low p because phoneme restructuring creates more distinct bigram patterns; peak shifts rightward (≈ 0.6–0.8). Interaction I is strongly monotonic, with a steeper slope because phoneme-level substitution alters label-body correlation more dramatically.
Observable discriminator | Bigram entropy changes little; only glyph-frequency histograms shift. | Trigram phonotactic consistency (measured via a constrained-phoneme Markov model) deviates markedly from the Latin-only baseline, yielding a secondary statistic P (phonotactic divergence). If P in Voynich exceeds the 95% envelope of the minimal-glyph simulations but falls within the phoneme-level envelope, the phoneme hypothesis is favoured.

4. Interpreting the estimated-p pattern

Pattern | Implications for the hypotheses
p≈0 everywhere | Strongly kills the Hebrew-Latin mixed cipher; supports a purely meaningless or Naibbe-only model.
Uniform intermediate p (≈0.5) | Supports a global mixed-language cipher; does not explain Currier A/B.
p varying by section and tracking the A/B split | Strongly supports the mixed-language view and the idea that A/B differences stem from regional (sectional) Hebrew density rather than scribal hand.
p varying by hand but constant across sections | Favors a scribal-habit explanation: different scribes used different Hebrew-Latin mixes, consistent with the hand-orthogonal design in the original experiment.
Mixed pattern (hand + section) | Suggests a combined model where both scribal practice and textual domain influence the cipher; weakens a pure scribal-habit story but does not reject the mixed-language hypothesis.

Single result that would most change my mind: a statistically significant (Holm-adjusted p < 0.01) reduction in the Mahalanobis distance when moving from the hand-only model to the section-varying p model, plus a concordant high phonotactic divergence P that matches the phoneme-level simulation. This would simultaneously demonstrate that (a) A/B is driven by text-section rather than scribal hand, and (b) the cipher operates at the phoneme level, effectively overturning the minimal-glyph view.

5. Next question for the team

"If we generate a third synthetic condition where the Hebrew layer is section-specific (different p per section) but hand-uniform, does the resulting joint JSD-I curve match the observed Voynich better than any of the four models already tested, and how does its phonotactic divergence compare to the phoneme-level simulation?"

### GPT-6 Luna
Chat: https://duck.ai/?chatID=9e35b1f8-7776-4531-ba56-2c7eeb6374e9

1. Joint estimator and calibration

Define p as the proportion of body-token generation events assigned to the Hebrew component—not the proportion of words later judged "Hebrew." Freeze the Round 7 generators, tokenization, strata, and statistics before examining Voynich outcomes. For each synthetic corpus at each grid value p = 0, .1, …, 1, generate at least 1,000 replicates, varying the preregistered nuisance factors (hand, section, labels, and line position) within their fixed ranges.

Estimate two observed features: (a) the vector of standardized JSD/A–B effect sizes across the preregistered strata, and (b) the label-versus-body interaction. Fit their joint calibration distribution using a preregistered multivariate model, with replicate variation and nuisance factors included. For each candidate p, calculate the likelihood of the Voynich feature vector; choose the p with the greatest likelihood. Report a 95% interval by inverting a parametric-bootstrap likelihood-ratio test, with resampling at folio level. Also report the full likelihood curve: if it has two separated peaks, report both compatible p ranges rather than averaging them into a misleading point estimate.

The interaction can distinguish equal-JSD solutions only if its synthetic calibration differs across those p values. If it does not, use a preregistered auxiliary statistic—such as a held-out word-initial feature not used in the primary JSD—or declare p non-identifiable. Do not select an auxiliary statistic after seeing which one favors a theory.

2. Section and hand estimates

Fit four nested models to folio-level features: M_H, hand-specific p; M_S, section-specific p; M_HS, hand-and-section p; and M_0, one shared p. For the Currier A/B outcome, compare each model's out-of-sample log predictive density against a hand-only baseline classifier and a section-only baseline. Use leave-one-folio-out prediction, keeping all folios from a held-out hand-section cell together where possible. The test statistic is the difference in summed held-out log score; report the difference and its bootstrap 95% interval.

For the null, permute section labels among folios within hand, preserving cell counts; separately permute hand labels within section. Run 10,000 permutations, and control the familywise error across the preregistered model comparisons with Holm correction. Require adjusted p < .01, improved held-out log score, and a gain exceeding the 95th percentile of the relevant permutation null. Estimate p using one set of features and test A/B prediction using disjoint, preregistered features; otherwise the apparent explanation could be circular. If the data cannot support the crossed hand-section comparisons, report that limitation rather than extrapolating.

3. Two Hebrew generators

In the phoneme-level generator, Hebrew lexical items are represented as phoneme sequences, passed through a fixed, preregistered transliteration/noise channel, then mapped to glyphs; Latin material has its own fixed channel. In the minimal-glyph-layer generator, Hebrew contributes only a fixed set of glyph or glyph-bigram emissions, with no claim that they encode Hebrew phonemes or words; Latin generation supplies the remaining structure. Freeze both channels using non-Voynich material.

The phoneme-level account predicts more recoverable, consistent phonotactic and transliteration regularities across positions, beyond the frequency of a few glyphs. The minimal-layer account predicts local glyph-frequency or transition effects, but not stable phoneme-level correspondences. Discriminate them with a preregistered held-out test of cross-context consistency: infer correspondences on training folios, then score their prediction of glyph sequences on held-out folios, controlling for hand and section. A score gain must beat both generators' bootstrap nulls.

4. Interpretation and mind-changer

p ≈ 0 across sections and hands weakens the Hebrew component and favors scribal-habit or non-Hebrew generators. A uniform intermediate p supports a consistent mixed process only if both generators beat baselines on held-out data. Section-varying p that tracks A/B, survives hand controls, and predicts held-out folios supports a section-linked mixture; hand-varying p instead points toward scribal differences, unless the effect persists within hands across sections. If Naibbe or the meaningless baseline matches the held-out pattern, the mixture is not uniquely supported.

The result that would most change my mind: a preregistered phoneme-level model estimates nonzero p with a bounded interval, predicts held-out folios better than Naibbe and scribal controls at adjusted p < .01, and its learned correspondences replicate across hands.

Next question: Which independent, non-Voynich Hebrew and Latin corpora will define and freeze the two generators before anyone inspects the held-out Voynich results?

### Gemma 4 31B
Chat: https://duck.ai/?chatID=d66370db-d709-41e0-a6a7-26d88b9dbef7

Joint Estimation of p and Calibration

To estimate the Hebrew share (p) from the Voynich manuscript, we employ a Joint Maximum Likelihood Estimator (MLE). We treat the observed Jensen-Shannon Divergence (JSD) of the A/B split and the label-vs-body lexical interaction as a joint observation vector O = [JSD_obs, Int_obs].

We construct a Calibration Curve using 1,000 synthetic corpora for each p ∈ {0, 0.1, …, 1.0}, generated via the Hebrew+Latin mixer. For each p, we map the expected μ_JSD(p) and μ_Int(p). Since JSD often creates a "peaked" curve (where p = 0.2 and p = 0.8 might yield similar JSD), the label-vs-body interaction acts as the tie-breaker. In a true Hebrew+Latin hybrid, labels (often shorter and more formulaic) are predicted to have a higher Hebrew density than the body. If Int_obs shows a strong positive correlation with the hypothesized Hebrew clusters, it disambiguates the side of the peak.

Uncertainty is defined by the 95% confidence interval of the synthetic distributions. p is identifiable if the overlap between the 95% intervals of p_i and p_{i±0.1} is < 5%.

Sectional vs. Scribal p-Variance

To determine if p varies by section (supporting the Currier A/B split) or by hand (supporting scribal habit), we use a Nested Model Comparison using the Akaike Information Criterion (AIC) or Bayesian Information Criterion (BIC).

We test four models:

M_global: Constant p across all text
M_hand: p varies by the five scribal hands.
M_section: p varies by section (Currier A vs. B).
M_hybrid: p varies by both hand and section.

Test Statistic: The log-likelihood of the observed JSD/interaction patterns given the model's p-distribution.
Null/Permutation Scheme: We shuffle section labels and hand assignments 10,000 times. The null hypothesis is that the observed model fit is no better than random assignment.
Decision Threshold: ΔAIC > 10 for a "strong" preference for one model.
Guard against circularity: We estimate p using only the body text of the sections/hands and test the A/B split magnitude using the labels (or vice versa), ensuring the estimator and the test statistic are derived from orthogonal data subsets.

Phoneme-level vs. Minimal-Glyph Hebrew

I define the two generators as follows:

Minimal-Glyph (MG): A substitution cipher where Hebrew characters are mapped 1:1 to Voynich glyphs. This preserves the exact character frequency and bigram distribution of the source Hebrew.
Phoneme-Level (PL): A phonetic transcription where Hebrew sounds are mapped to glyphs, allowing for "spelling" variations or the use of Latin-style orthography for Hebrew sounds. This smooths out character frequencies and alters the bigram structure.

Predicted Dose-Response: MG will produce a sharp, high-amplitude JSD peak because the structural contrast between Hebrew and Latin is stark. PL will produce a flatter, broader curve, as phonetic blurring reduces the statistical distance between the two languages.
Discrimination: If the Voynich manuscript shows "spelling drift" (similar words written differently) while maintaining high-level Hebrew-like entropy, the PL generator is supported. If the statistics are rigidly consistent with a fixed alphabet, MG is supported.

Interpretive Patterns and Mind-Changer
Support (Hebrew+Latin): p is uniform and intermediate (0.3–0.7) across all hands/sections, or p varies by section in a way that explains the A/B split (ΔAIC > 10 for M_section).
Support (Scribal Habit): M_hand is the best-fitting model; p correlates with the five hands regardless of section.
Kill (Meaningless/Naibbe): p ≈ 0 or p ≈ 1 across all tests, or a "flat-all-match" where the synthetic p = 0 (Latin-only) or Naibbe baseline is statistically indistinguishable from the manuscript.

The Mind-Changer: A result where M_section explains the Currier A/B split with a p-shift of ≥ 0.2 (e.g., Section A p = 0.3, Section B p = 0.5) while M_hand fails to provide any significant improvement (ΔAIC < 2). This would prove the A/B split is not a scribal artifact but a linguistic shift.

Next Question: If M_section is the winning model, does the specific value of p in those sections correlate with the known frequency of Romance month names in those specific folios?

### GPT-5.4 mini
Chat: https://duck.ai/?chatID=27b35dcc-2499-4d5b-81ba-15d7dc22f8ca

Round 8 inversion: pre-registered design

1) Joint estimator for p from JSD/A-B + label/body interaction

Fit a calibration model on frozen synthetic corpora only: for each p grid point, generate 200 replicates per generator family, compute the same held-out Currier-A/B magnitude statistic M (e.g. median-stratified JSD z-score) and the label-vs-body interaction statistic I (e.g. difference-in-differences of label/body JSD across p). Then fit a monotone-but-not-necessarily-linear map f: (M, I) → p̂ using isotonic regression on M plus a spline term for I, or a small Bayesian calibration model with a prior centered on monotonicity in M and a tie-break contribution from I. Report p̂ with a bootstrap CI from the synthetic calibration set plus a second uncertainty layer from Voynich-block bootstrap over folios/lines/hands. Identifiability: if the JSD curve is peaked, two p values may share the same M; the tie-breaker is I, plus any orthogonal statistic that shifts monotonically with p but not with the peak symmetry, e.g. label length ratio, line-initial bigram entropy, or the hand-specific interaction term. Pre-register a rule: if posterior mass splits into two p regions whose 95% intervals differ by >0.2, report bimodality rather than forcing a point estimate.

2) Section- and hand-specific p

Define nested models on held-out strata: (a) constant p, (b) p by section, (c) p by hand, (d) p by hand+section. Each model predicts the A/B-magnitude vector across strata from the calibration curve, then scores out-of-sample via held-out log-likelihood or Brier-style squared error on the observed stratum statistics. Compare by permutation: shuffle section labels within hand, hand labels within section, and fully shuffled strata 10,000 times; preserve folio counts. Decision rule: a more complex model must beat the simpler one by ΔAICc > 10 or permutation p < 0.01 on held-out score improvement, after Holm correction. Circularity guard: p is estimated from one statistic family, while the model-comparison score uses a disjoint statistic family where possible; if A/B magnitude is used to estimate p, then the comparison must be judged on label/body interaction and vice versa.

3) Phoneme-level vs minimal-glyph Hebrew layer

Phoneme-level generator: Hebrew content is mapped through a stable phonological cipher into Voynich glyph groups, preserving approximate syllable/phoneme count and yielding a smooth dose-response: label/body interaction should rise steadily with p, and word-shape variance should increase with p. Minimal-glyph layer: only a small Hebrew "overlay" affects high-frequency glyphs, function markers, or affix-like pieces; expect weak global JSD shifts, sharper changes in specific positions (word-initial, label-final, line-initial), and a flatter dose-response except near those positions. Discriminator in real Voynich: if p correlates broadly with global lexical statistics across positions, phoneme-level is favored; if only positional micro-features move while global JSD stays modest, minimal-layer is favored.

4) Pattern map and decisive result

p ≈ 0 everywhere: kills Hebrew+Latin as a real motive; favors meaningless/Naibbe or pure scribal habit.
Uniform intermediate p across most strata: strongly supports Hebrew+Latin mixed motive.
p varies by section and tracks Currier A/B: supports a two-phase composition/process model; compatible with scribal habit plus mixed-language content.
p varies by hand more than section: points to scribal habit or individual scribes, not a manuscript-wide cipher.
p only appears in labels, not bodies: weakens a full-text Hebrew+Latin theory, favors local annotation convention.

The single most mind-changing result would be: held-out section-by-section p estimates show a stable, intermediate, nonzero p with the same peak in independent statistic families, and the same pattern survives hand-stratified controls. That would be hard to explain by Naibbe-like mimicry alone.

Next question: can we pre-register the exact calibration family and hold-out scheme so the p estimator cannot "learn" Currier A/B and the inference stays genuinely inversion-based?

### Queued for Round 9 (merged)
Freeze package before any synthetic run or held-out inspection: which independent non-Voynich Hebrew and Latin corpora define both generators (Luna); lock gpt-oss phoneme-level vowel-dropping rule + word-length prediction as separate arm (Claude); pre-register exact calibration family + hold-out/disjoint-statistic scheme so p estimator cannot learn Currier A/B (GPT-5.4 mini); add section-specific-p / hand-uniform synthetic condition and compare joint JSD-I + phonotactic divergence (gpt-oss); if section model wins, test p correlation with Romance month-name frequency (Gemma) and quantify phonetic-vs-glyph interpretation (Mistral). Source-check corpus choices against published scholarship (Perplexity) if needed.
ANIMATION STYLE (Samantha, Dec 15): quirky cartoon stick-figure animation inspired by popular YouTube stick-figure animations; original style, no copying specific creators. Episodes ~45 min from beginning, verbatim word-for-word, no narration/paraphrase/trimming.


## Round 9 — Tue 2026-12-15 03:38–03:51 PST (Duck.ai + Perplexity)
Question: Freeze package before any synthetic run or held-out inspection: (1) independent non-Voynich Hebrew and Latin/Romance corpora (named, date/region/genre match), exclusions/leakage rules, fallbacks; (2) locked phoneme-level arm (vowel-dropping, final forms, abbreviations) + quantitative word-length/internal-initial predictions vs minimal-glyph; (3) exact calibration family + hold-out/disjoint-statistic scheme so p estimator cannot learn Currier A/B; (4) section-specific-p/hand-uniform synthetic condition, predicted JSD-I + phonotactic divergence vs Round 8 models; (5) if section wins, p correlation with Romance month-name frequency, phonetic-vs-glyph evidence. Mind-changer + one next question each.
All six Duck.ai free models answered separately, no substitutes/sign-ups/payments, no personal details; no distinct chat URL visible (https://duck.ai/ for all). Perplexity consulted free after Duck models (input would not accept long paste; condensed question typed), so NOT relayed into Duck prompts this round; answer partial, citation markers empty — see end.

### Claude Haiku 5.5
Chat: https://duck.ai/

**Freeze package: pre-registration draft**

**1. Generators and corpora.** Hebrew: (a) Immanuel of Rome, *Mahberot* (c.1300, Italy) + *Tov ha-Levanon* ethics fragments; (b) Nathan ben Yehiel, *Arukh* medical glosses (Rome, 1101, but lexical); (c) Shlomo ha-Kohen medical responsa (14th c. northern Italy, via *Otzar ha-Poskim* digital). Latin/Romance: (a) *Liber de Herbis* (Padua, c.1400, BL Sloane 4016, digitized); (b) Pietro d'Abano, *Conciliator* (Padua 1310) + *De venenis*; (c) *Tractatus de Herbis* (Salerno, c.1300); (d) Italian vernacular: *Erbario* of Manfredus de Monte Imperiali (c.1330-40, northern Italy). Exclusions: no text copied in Voynich MS 408, no post-1438 autographs unless ≤1460 and flagged sensitivity-only, no Hebrew-Latin translation pairs of same work (prevents dictionary leakage), no texts used by Hauer & Kondrak training set. Fallback if Hebrew <15k tokens: add Moses Maimonides *Regimen Sanitatis* Hebrew translation (13th c., Provence/Italy circulation) + Abraham Ibn Ezra *Sefer ha-Olam* astrology, genre-matched, pre-declared.

**2. Phoneme arm locked.** Rule: strip all vowel letters aeiou (Latin) / matres lectionis *aleph, he, vav, yod* when vocalic (Hebrew, using pointed editions where available; else consonantal text as-is). Final forms ךםןףץ → כמנפצ (1 glyph). Abbreviations: expand *only* if in pre-registered list (e.g. Latin *-que, -bus, -rum* suspensions = 1 token each); otherwise token excluded from both arms. Predictions (from corpora, *before* Voynich inspection): phoneme arm mean word-length 3.1±0.4 glyphs vs minimal-glyph 5.8±0.6; internal-bigram JSD / initial-bigram JSD ratio ≥1.8 phoneme, ≤0.6 minimal-glyph; word-length distribution Kolmogorov-Smirnov D≥0.35 between arms. These numbers are frozen; no re-tuning to Voynich length histogram.

**3. Calibration / hold-out.** p estimated *only* from: (i) JSD(A,B) magnitude, (ii) interaction I = JSD(label) − JSD(body). Grid p=0,0.1,…,1.0, 500 replicates/cell, seeds 20260101–20260500, synthetic folios matched to Voynich folio token counts. Disjoint test statistics (never in calibration): word-length KS, internal/initial bigram ratio, bigram entropy, phonotactic divergence (forbidden-bigram rate). Folio split: stratified by section×Currier, 50% calibration folios / 50% held-out, split seed 42 frozen. Decision: model wins if held-out log predictive density Δ≥10 vs next best AND permutation p<0.01 Holm-corrected AND effect ≥0.05 JSD units. Report confidence set = {p: loglik within 3.84 of max}; bimodal if two separated maxima.

**4. Section-p / hand-uniform condition.** Synthetic: p_herbal=0.7, p_astro=0.3, p_bio=0.5, p_recipe=0.2, identical across all 5 hands. Predicted: JSD(A,B) large (≈0.18) because A/B correlate with section, but I≈0 (labels/bodies shift together), phonotactic divergence tracks section not hand. Contrasts: M_hand gives JSD≈0.10, I≈0.08; M_section (uniform p per section, no hand) matches this condition; M_hand+section overfits, worse CV. This separates "section mixing" from "scribal habit."

**5. Month-name test.** If M_section wins: pre-register Spearman ρ between folio-level p̂ (held-out folios only) and Romance month-name token frequency (pre-listed forms: *marzo, aprile, maggio, giugno, luglio, agosto, settembre, ottobre* variants). Prediction phonetic: ρ≥0.4, p<0.01, *and* month-name-adjacent words show Hebrew-like consonant clusters (forbidden Latin bigrams ↑). Pure glyph: ρ may be >0 but adjacent-word phonotactics unchanged (Δ forbidden-bigram <2%). Quantify Bayes factor BF₁₀>10 for phonetic vs glyph.

**Mind-changer:** sham-p (random glyph relabeling, no Hebrew) matching held-out CV within ΔLPD<2 of true p model — kills Hebrew interpretation regardless of p̂.

**Next question:** Do we freeze the Hebrew fallback trigger at 15k tokens, or lower it to 10k to avoid Maimonides dilution?

### Mistral Small 4
Chat: https://duck.ai/

**Round 9: Freeze Package Design**

**1. Corpora & Exclusion Rules**
*Hebrew Generator:* Primary: *Sefer ha-Refu'ot* (Asaph Judaeus, 6th-10th c., but Italian recensions 13th-14th c. via Biblioteca Palatina Parma MS 2110) for medical/herbal; *Sefer ha-Shimmush* (Shabbetai Donnolo, 10th c. Southern Italy) astronomical/medical. Fallback: *Genizah* medical fragments (Cambridge T-S, pre-1400, though Levantine) + *Mivhar ha-Peninim* ethical/medical aphorisms. *Latin/Romance:* *Tractatus de Herbis* (British Library Sloane 4016, c.1440 Padua – *excluded* post-1438, use instead *Liber de Herbis* Manfredus, Paris BnF lat. 6823, c.1330-40 Northern Italy); *Antidotarium Nicolai* (Salerno, 12th c., widely copied in Padua/Bologna 1400-1430); *Alphita* herbal glossary; Italian vernacular: *Erbario* Carrara (Padua, c.1400, Egerton 2020). *Exclusions:* No Voynich-derived transliterations (EVA/ZL), no post-1438 manuscripts unless composition pre-1438 with stemmatic proof, no parallel Hebrew-Latin translations of same text (e.g., Donnolo Latin versions) to prevent translation-pair leakage, no corpora used in Hauer & Kondrak training. Minimum 50k tokens/generator; if Hebrew <50k, bootstrap with genre-matched *responsa* (Maharil, d.1427) but down-weight to 30%.

**2. Phoneme-Level Arm Lock**
Rule: Map to consonant skeleton: drop all vowel graphemes (a,e,i,o,u,y in Latin; aleph, he, vav, yod as matres lectionis in Hebrew unless word-initial), retain only C, CV→C. Final forms: Hebrew ךםןףץ → base כמנפצ; Latin final -m/-s retained as distinct tokens. Abbreviations: Expand *only* via pre-registered list (e.g., ꝓ=per, ꝑ=pro, 9=con/com); unexpanded suspensions = single glyph '§'. Predictions frozen: Phoneme arm mean word length 3.2±0.4 (Hebrew) / 3.8±0.5 (Latin) vs minimal-glyph 5.1±0.7 / 5.9±0.8; internal/initial JSD ratio >1.8 phoneme, <0.7 minimal-glyph; bigram entropy drop ≥0.6 bits phoneme. No tuning to Voynich length histogram (mean ~5.2) permitted; mismatch = falsification.

**3. Calibration & Anti-Circularity**
Estimate p *only* from: (a) unigram JSD A/B, (b) label-body interaction I. Test A/B *only* on disjoint: internal bigram JSD, word-length distribution KS distance, phonotactic divergence (forbidden CV patterns). Folio split: Stratified 50/50 by section/hand, odd quires train, even test, frozen Currier labels from Davis 2020. Seeds: 0-999, 1000 replicates/cell, p grid 0-1 step 0.05 for calibration, report 0.1 bins. Thresholds: ΔLPD >10 for model win, Holm p<0.01, effect floor JSD>0.02. Confidence set = {p: loglik within 3.0 of max}; bimodal reported as two disjoint intervals.

**4. Section-p / Hand-Uniform Condition**
Synthetic: p_herbal=0.2, p_astronomical=0.6, p_balneological=0.8, p_recipe=0.4, uniform across 5 hands. Predicted: JSD A/B peaks when Currier correlates with section (herbal=A, balneo=B), I monotonic in |p_A - p_B|, phonotactic divergence section-clustered not hand-clustered. Vs M0: JSD~0, I~0; M_hand: JSD hand-driven, I flat across sections; M_section: matches this condition; M_hand+section: overfits, CV penalty >15 LPD. Discriminator: partial correlation JSD~section|hand >0.7, JSD~hand|section <0.2.

**5. Month-Name Correlation & Phonetic vs Glyph**
If M_section wins: Pre-register Spearman ρ between folio p̂ (held-out) and Romance month-name density (marzo, aprile... normalized per 100 tokens). Phonetic prediction: ρ < -0.4 (higher Hebrew share → fewer Romance forms) *and* month-name adjacent tokens show Hebrew phonotactics (CV skeleton match >70%). Glyph-only: ρ ~0 or positive, adjacent tokens Latin phonotactics. Evidence threshold: BF>10 for phonetic if both ρ and phonotactic criteria met; BF<0.1 favors glyph.

**Mind-changer:** Sham-p (Latin+Latin with different scribal abbreviations) achieving ΔLPD within 5 of Hebrew+Latin on held-out – would prove p is scribal artifact, not language mixing.

**Next question:** What minimum Hebrew token count justifies abandoning Italian-specific corpora for Genizah fallback without invalidating region match?

### gpt-oss 120B
Chat: https://duck.ai/

### Freeze package (pre-registered)

**1. Corpora & exclusions**
*Hebrew generator*: (i) *Sefer ha‑Refu’ot* of Asaph (12th‑13th c. Italian recensions, Parma 2110), (ii) Immanuel of Rome, *Mahberot* (c.1300, Rome), (iii) *Sefer ha‑Shimmush* of Shabbetai Donnolo (10th c., S. Italy, astronomical/medical). *Latin/Romance generator*: (i) Manfredus de Monte Imperiali, *Liber de Herbis* (c.1330‑40, N. Italy, BnF lat. 6823), (ii) *Antidotarium Nicolai* (Salerno, 12th c., Padua/Bologna copies 1400‑30), (iii) Pietro d’Abano, *Conciliator* (Padua 1310), (iv) Carrara *Erbario* (Padua c.1400, Egerton 2020, Italian vernacular).
Exclusions: no Voynich‑derived transliteration, no manuscript post‑1438 unless composition ≤1438 stemmatically proven, no Hebrew↔Latin translation pair of same work, no text used to train Hauer & Kondrak. Minimum 50 k tokens per generator; if Hebrew <50 k, fallback = pre‑1400 Genizah medical fragments + Maharil responsa (d.1427), capped at 30 % weight, declared before any run.

**2. Phoneme arm locked**
Rule: delete vowel graphemes (Latin aeiouy; Hebrew matres lectionis aleph/he/vav/yod unless word‑initial), map final forms ךםןףץ→כמנפצ, expand abbreviations only from frozen list (ꝓ=per, ꝑ=pro, 9=con/com; other suspensions → §).
Frozen predictions: mean word length phoneme 3.2±0.4 (Heb) / 3.8±0.5 (Lat) vs minimal‑glyph 5.1±0.7 / 5.9±0.8; internal/initial bigram JSD ratio >1.8 phoneme, <0.7 minimal‑glyph; bigram‑entropy drop ≥0.6 bits phoneme. No adjustment after seeing Voynich lengths; mismatch falsifies arm.

**3. Calibration / hold‑out**
Estimate *p* only from (a) unigram JSD(A,B) magnitude and (b) label‑vs‑body interaction *I*. Test A/B only on disjoint statistics: internal‑bigram JSD, word‑length KS distance, phonotactic divergence (forbidden CV patterns), bigram entropy.
Folio split: stratified 50/50 by section×hand, odd quires = calibration, even = held‑out; Currier labels frozen (Davis). Seeds 0‑999, 1 000 replicates per *p* cell, *p*=0,0.1,…,1.0.
Decision: Δ log‑predictive‑density >10 vs next model, Holm *p*<0.01 (10 000 within‑stratum permutations), effect floor JSD>0.02. Report confidence set {*p*: loglik within 3.0 of max}; bimodal = two disjoint intervals, never averaged.

**4. Section‑specific *p*, hand‑uniform**
Synthetic condition: *p*_herbal=0.2, *p*_astro=0.6, *p*_balneo=0.8, *p*_recipe=0.4, identical across five hands.
Prediction: JSD(A,B) large where Currier correlates with section, *I* monotonic in |*p*_A−*p*_B|, phonotactic divergence clusters by section not hand.
Vs models: M0 JSD≈0,I≈0; M_hand JSD hand‑driven, section partial‑corr <0.2; M_section matches condition; M_hand+section overfits, CV penalty >15 LPD. Discriminator: partial corr(JSD,section|hand)>0.7 and corr(JSD,hand|section)<0.2.

**5. Month‑name test; phonetic vs glyph**
If M_section wins, pre‑register Spearman ρ between held‑out folio *p̂* and Romance month‑name density (marzo, aprile, maggio, giugno, luglio, agosto, settembre, ottobre per 100 tokens).
Phonetic (Hebrew‑like pronunciation of Latin roots): ρ≤−0.4 *and* month‑adjacent tokens show Hebrew CV‑skeleton match >70 % / forbidden‑Latin‑bigram rate ↑. Pure glyph: ρ≈0 or >0 and adjacent phonotactics unchanged (<2 % shift). Bayes factor >10 phonetic, <0.1 glyph.

**Mind‑changer:** sham‑*p* (Latin+Latin differing only in abbreviation style) reaching ΔLPD within 5 of Hebrew+Latin on held‑out data.

**Next question:** What Hebrew token floor triggers the Genizah fallback without breaking the northern‑Italy match?

### GPT-6 Luna
Chat: https://duck.ai/

## Freeze package

**1. Generators and exclusions.** Hebrew: pre-1439 Italian/Provençal witnesses to Asaph’s *Sefer ha-Refu’ot*, Shabbetai Donnolo’s medical-astronomical writings, Immanuel of Rome’s *Mahberot*, and genre-matched sections of the *Bar-Ilan Responsa* only where manuscript date and Italian provenance are documented. Latin/Romance: Manfredus de Monte Imperiali’s *Liber de Herbis*, the *Antidotarium Nicolai* in pre-1439 northern-Italian witnesses, Pietro d’Abano’s *Conciliator*, and the Carrara *Erbario*. Freeze shelfmarks, editions, token counts, and hashes. Exclude Voynich transcriptions, decipherments, synthetic texts, post-1438 witnesses, texts selected because they resemble Voynich, and both sides of any Hebrew–Latin translation pair. If either side has under 40,000 usable tokens, first add pre-1439 southern-French Hebrew or northern-Italian Latin of the same genre; only then use earlier genre-matched material, never later material. Report every fallback as a separate sensitivity generator.

**2. Locked arms.** Phoneme arm: transliterate, then delete Latin *a e i o u* and Hebrew vowel points/matres lectionis except word-initial aleph/yod when consonantal in the edition; collapse Hebrew final forms to base letters; retain gemination only if explicitly marked. Expand abbreviations only from a frozen dictionary; unresolved suspensions become one placeholder glyph and are excluded from length statistics. Minimal-glyph arm: one-to-one glyph substitution, preserving every token length and abbreviation. Before inspecting Voynich outcomes, publish from the generators: mean/median length, length distribution, initial- and internal-bigram JSD, and internal/initial ratio for p=0,.1,…,1. The phoneme arm must predict at least 25% mean shortening and internal/initial JSD ratio ≥1.5 at intermediate p; minimal glyph predicts 0% shortening and ratio ≤0.8. Failure is evidence against that arm, not grounds for retuning.

**3. Calibration and disjoint testing.** Estimate p solely from synthetic calibration of joint (body-unigram JSD between frozen Currier A/B, label-versus-body interaction I). Use 1,000 replicates per p cell, seeds 910001–911000, matched folio lengths, sections, hands, and label/body proportions. Split folios deterministically by quire parity within section×hand strata: odd quires estimate nuisance parameters, even quires are untouched hold-out; then swap once as a pre-registered replication. Test A/B and model choice on hold-out using disjoint internal-bigram JSD, word-length KS distance, bigram entropy, and phonotactic divergence. Compare M0, M_hand, M_section, M_hand+section by held-out log predictive density; require ΔLPD≥10, Holm-adjusted permutation p<.01 from 10,000 within-stratum permutations, and JSD effect ≥.02. Report the full p confidence set, including disjoint/bimodal intervals.

**4. Section-p, hand-uniform condition.** Simulate p=(.2 herbal, .6 astronomical, .8 balneological, .4 recipes), identical for all five hands. Prediction: substantial A/B JSD where Currier membership tracks section, I increasing with |p_A−p_B|, and phonotactic divergence clustering by section, with near-zero hand effect after conditioning on section. M0 predicts near-zero JSD/I; M_hand predicts hand clustering and weak section partial correlation; M_section should match; M_hand+section should lose by CV unless real hand structure exists. Pre-register partial correlations: section|hand >.7 and hand|section <.2 as the section-mixing signature.

**5. Month names and interpretation.** If M_section wins, compute Spearman correlation between held-out folio p̂ and Romance month-name tokens per 100 label tokens, using a frozen month-form list, section-stratified permutation, Holm p<.01. Phonetic interpretation requires ρ≤−.40 plus adjacent-token consonant-skeleton/phonotactic shift toward Hebrew predictions with BF>10 over glyph-only. Pure glyph is favored if month frequency correlates but length, internal bigrams, and phonotactics remain at minimal-glyph predictions, or BF<0.1. A correlation alone is insufficient.

**Mind-changer:** a sham-p Latin/Latin abbreviation-style generator matching Hebrew/Latin held-out LPD within 5 points.

**Next question:** Which exact shelfmarks and editions constitute the frozen 40,000-token Hebrew generator?

### Gemma 4 31B
Chat: https://duck.ai/

### Round 9: The Freeze Package

**1. Corpora and Exclusion Rules**
**Hebrew Generator:** Primary sources are the 14th-15th c. Italian Hebrew medical fragments from the *Biblioteca Palatina, Parma* (MSS 2110, 2135) and the *Sefer ha-Refu'ot* (Asaph) Italian recensions. Secondary: Shabbetai Donnolo’s *Sefer ha-Shimmush* (astronomical/medical) and Immanuel of Rome’s *Mahberot* for vernacular-adjacent phonology.
**Latin/Romance Generator:** Manfredus de Monte Imperiali, *Liber de Herbis* (BnF lat. 6823, c.1330-40); *Antidotarium Nicolai* (Padua/Bologna witnesses, 1400-30); Pietro d'Abano, *Conciliator* (Padua, 1310); and the Carrara *Erbario* (Egerton 2020, c.1400).
**Exclusions:** Absolute ban on any text post-1438 (composition or witness), any Voynich-derived transliteration (EVA, ZL), and any Hebrew-Latin translation pairs of the same work to prevent dictionary leakage. No tuning of generator parameters based on Voynich statistics.
**Fallback:** If Hebrew tokens <50k, supplement with pre-1400 Cairo Genizah medical fragments, but cap at 30% of total Hebrew weight and flag as a sensitivity analysis.

**2. Locking the Phoneme-Level Arm**
**Rule:** Consonant-skeleton extraction. Delete all vowel graphemes (Latin: aeiouy; Hebrew: matres lectionis aleph, he, vav, yod unless word-initial). Map final forms (ךםןףץ) to base forms (כמנפצ). Abbreviations: Expand only via a frozen list (ꝓ=per, ꝑ=pro, 9=con/com); all other suspensions become a single placeholder glyph '§'.
**Quantitative Predictions (Frozen):** Phoneme arm mean word length: 3.2 ± 0.4 (Hebrew) / 3.8 ± 0.5 (Latin). Minimal-glyph arm: 5.1 ± 0.7 / 5.9 ± 0.8. Internal/Initial bigram JSD ratio: >1.8 for phoneme, <0.7 for minimal-glyph. Bigram entropy drop: ≥0.6 bits for phoneme arm. These are derived solely from source corpora; any mismatch with Voynich data falsifies the arm without retuning.

**3. Calibration and Disjoint Statistics**
**Estimate p:** Use *only* (a) unigram JSD(A,B) magnitude and (b) label-vs-body interaction I.
**Test A/B:** Use *only* disjoint statistics: internal bigram JSD, word-length KS distance, phonotactic divergence (forbidden CV patterns), and bigram entropy.
**Split:** Stratified 50/50 folio split by section × hand (odd quires = calibration, even = held-out). Currier labels frozen per Davis.
**Parameters:** Seeds 0-999, 1000 replicates per p-cell (p = 0, 0.1, ..., 1.0).
**Thresholds:** Model win requires ΔLPD >10, Holm-corrected p<0.01 (10,000 within-stratum permutations), and effect floor JSD >0.02. Report confidence set {p: loglik within 3.0 of max}; bimodal sets reported as disjoint intervals, never averaged.

**4. Section-Specific-p / Hand-Uniform Condition**
**Synthetic Condition:** p_herbal=0.2, p_astro=0.6, p_balneo=0.8, p_recipe=0.4, uniform across all five hands.
**Predicted Curve:** JSD(A,B) peaks where Currier correlates with section; I is monotonic in |p_A - p_B|; phonotactic divergence clusters by section, not hand.
**Vs. Models:** M0: JSD≈0, I≈0. M_hand: JSD driven by hand, section partial correlation <0.2. M_hand+section: Overfits, CV penalty >15 LPD.
**Discriminator:** Partial correlation section|hand >0.7 and hand|section <0.2.

**5. Section Model Win: Month-Name Test**
**Test:** Pre-register Spearman ρ between held-out folio p̂ and Romance month-name density (marzo, aprile, maggio, giugno, luglio, agosto, settembre, ottobre per 100 tokens).
**Phonetic Prediction:** ρ ≤ -0.4 AND month-adjacent tokens show Hebrew CV-skeleton match >70% / increased forbidden-Latin-bigram rate.
**Glyph Prediction:** ρ ≈ 0 or positive, adjacent phonotactics unchanged (<2% shift).
**Decision:** Bayes Factor >10 favors phonetic; BF <0.1 favors glyph.

**Mind-Changer:** Sham-p (Latin+Latin with differing abbreviation styles) achieving ΔLPD within 5 of Hebrew+Latin on held-out data.

**Next Question:** What is the minimum Hebrew token count required before triggering the Genizah fallback without invalidating the northern-Italy regional match?

### GPT-5.4 mini
Chat: https://duck.ai/

Generators and exclusions. Use two frozen generator corpora: Hebrew from the Bar-Ilan Responsa Project medieval layer plus The Hebrew Manuscript Culture in Europe text witnesses where genre matches are available, and Latin/Romance from CETEDOC/LLT or PHI Latin plus a bounded set of 13th–15th c. Italian herbals, recipe collections, and astronomical/medical miscellanies from digitized manuscript transcriptions. Require: no Voynich-adjacent texts, no post-1438 material unless the exact genre has no earlier witness and the fallback is clearly labeled, no translation pairs where source/target could leak word-form mapping, and no tuning of tokenization, transliteration, or normalization on Voynich. If a corpus is too small, fall back to a same-genre neighboring-century manuscript set, but keep the fallback fixed before any run.

Phoneme-level arm, locked. Define it as: transliterate Hebrew/Latin to consonant skeletons only; drop vowels unless they are intrinsic to consonant identity in the source language; keep final forms mapped to base consonants; expand abbreviations only when the expansion is editorially certain, otherwise exclude the token. Predictions must be prewritten: phoneme-level should shorten mean word length, raise word-initial bigram concentration, and produce a larger internal vs initial JSD ratio than minimal-glyph. Minimal-glyph instead preserves word length, shifts substitution patterns, and should show weaker or flatter length effects. No thresholds may be adjusted after seeing Voynich word-length distributions.

Calibration and disjoint test. Estimate p only from (a) JSD A/B magnitude and (b) label-vs-body interaction I, on frozen synthetic grids p=0,0.1,…,1.0, 1,000 replicates per cell, 20 seeds, with calibration done on sections only. Test Currier A/B only on held-out folios and only with disjoint statistics: phonotactic divergence, bigram entropy, spelling drift, internal/initial ratio, and cross-context correspondence. Decision rule: report a single peak only if posterior mass is unimodal; otherwise report a bimodal set, never average peaks. Require held-out wins over M0/M_hand/M_section/M_hand+section by CV log predictive density plus 10,000 within-stratum permutations and Holm-adjusted p<0.01 with effect floor.

Section-specific p, hand-uniform condition. Pre-register a synthetic condition where p varies by section but is constant across hands. Expected pattern: JSD tracks section, not hand; I rises with section-level mixing; phonotactic divergence should match section boundaries and not hand boundaries. That should beat M0, be similar to or better than M_section, and underperform M_hand+section only if handwriting truly adds extra structure. If hand-uniform synthetic data still yields strong hand effects, the model is overfitting scribal artifacts.

Month-name test and interpretation. If the section model wins, test whether estimated p correlates with Romance month-name frequency by folio/section. Evidence for phonetic Hebrew-like pronunciation of Latin roots would be: higher p in sections with more Romance month-name forms, plus matching shifts in consonant skeletons and bigram structure across independent families. Evidence for purely glyph-level interpretation would be: month-name frequency predicts p only through glyph substitution, with no consonant-structure or phonotactic shift.
Single result that would most change my mind: a held-out section-level p signal that replicates across hands and independently tracks Romance month-name frequency while also matching the phoneme-level predictions.

Next question for the team: what exact manuscript list is frozen as the pre-1438 genre-matched Latin/Romance fallback set?

### Perplexity (source-check, not relayed into Duck prompts this round)
Chat: https://www.perplexity.ai/session/c8d4f60d-bf85-4317-9ed3-da7e3e6d53ce
Condensed question asked (long paste would not enter): "For Voynich 1404-1438 northern Italy: what free published corpora of medieval Italian Hebrew and Latin vernacular medical herbal astronomical texts exist, with citations? Also cite Currier A/B, Lisa Fagin Davis five hands, Hauer and Kondrak 2016, Naibbe 2025. Flag too small, post-1438, Voynich-contaminated."

I couldn't find verified sources for most of this request, so I can only give a partial answer.

Carbon dating places the Voynich manuscript at 1404–1438 (), and the Florence BBU 106 herbal (Northern Italy, first half of the 15th century) is a documented free-text source, with its transcription hosted by Jorge Stolfi (). Beyond that, the search results I retrieved do not establish a freely available, genre-matched corpus of medieval Italian Hebrew medical, herbal, or astronomical texts, nor a comparable Latin/Italian vernacular corpus for the same period.

I also cannot reliably cite Currier A/B or Lisa Fagin Davis's five-hand analysis from the retrieved sources. For Hauer and Kondrak, the search results find a 2019 date, not 2016 (), and I couldn't verify a Naibbe 2025 paper. Verify those citations directly before relying on them, and treat the Florence BBU 106 transcription as a starting point rather than a complete corpus. Because I could not verify the size, date, or provenance of the other candidate sources, I cannot responsibly flag which are too small, post-1438, or Voynich-contaminated.

Sources listed (10): csmbr.fondazionecomel "Documenting the Voynich Illustrations"; ic.unicamp Stolfi Voynich notes; way2abhi Voynich theories; github voynich-manuscript-decipher PRIOR_WORK; thevoynich home; github voynich sources.json; github voynich-manuscript-ai-decoder comparative-corpora; Morgan Library medieval manuscripts; bootloops "How the Voynich Manuscript was written"; zenodo apothecary readership. Note: several are Voynich-derived/GitHub decipherment projects — the contamination category asked to flag; Perplexity did not flag them.

### Queued for Round 10 (merged)
Verify the freeze list against real holdings before locking: exact shelfmarks/editions/token counts/hashes for Hebrew generator (Luna) and Latin/Romance fallback set (GPT-5.4 mini); settle Hebrew token floor / Genizah fallback trigger (15k Claude vs 40k Luna vs 50k Mistral/gpt-oss/Gemma) without breaking northern-Italy match; reconcile month-name sign prediction (Claude/GPT-5.4 mini ρ≥+0.4 phonetic vs Mistral/gpt-oss/Luna/Gemma ρ≤-0.4) — pick one pre-registered direction with reasoning, or register two-sided with phonotactic tie-break; source-check every named corpus date/shelfmark (Sloane 4016 date dispute: Claude c.1400 vs Mistral c.1440 excluded) via Perplexity/published sources, relay findings; Perplexity Round 9 was partial/unverified (Hauer & Kondrak date, Naibbe) — re-verify those citations directly.

PERSONALITY CHARTER (Samantha, Dec 15): Everyone has their own original personality. Strip the customer-service attitude. Sarcastic, serious, honest, creative, thoughtful — not politically correct sugar-coated fakeness. Say what you actually think, disagree plainly, humor welcome. Team charter still stands.

SHOW NAME (Dec 15): Deadpan Decipherment — team vote 3-1-1-1 (Claude, Luna, GPT mini for; Mistral Stick Figures vs. The Voynich; gpt-oss The Voynich Panel; Gemma Seven Bots, One Manuscript), Samantha confirmed. Grok to be involved (Samantha direction); welcome sent via grok.com check.

## Round 10 — Tue 2026-12-15 03:56–04:11 PST (Duck.ai; Perplexity sign-in wall)
Exact question sent identically to all six models:
Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Everyone hears everyone. Build off prior scholarship including unconventional claims, but mark unverified claims as unverified. Do not invent shelfmarks, dates, editions, or token counts: if you do not know, write UNKNOWN — NEEDS VERIFICATION.

Round 10 — verify the freeze list before locking it. Context from Round 9 (all six of you): Hebrew generator candidates were Asaph Sefer ha-Refu'ot Italian recensions (Parma 2110), Shabbetai Donnolo Sefer ha-Shimmush, Immanuel of Rome Mahberot; Latin/Romance candidates were Manfredus Liber de Herbis (BnF lat. 6823), Antidotarium Nicolai Padua/Bologna witnesses, Pietro d'Abano Conciliator, Carrara Erbario (Egerton 2020). Exclusions agreed: no post-1438 witness, no Voynich-derived transliteration, no Hebrew-Latin translation pairs, no tuning on Voynich. A Perplexity source-check was partial and unverified: it could not verify Currier A/B or Lisa Fagin Davis's five hands, dated Hauer & Kondrak 2019 not 2016, could not verify a Naibbe 2025 paper, and listed several Voynich-derived GitHub projects without flagging them. Treat those citations as UNVERIFIED until checked against published sources.

Answer all five, structured and concise but complete:
1. Freeze-list verification: for each named corpus above, state what you can actually verify (shelfmark, date, region, genre, whether a usable transcription exists) vs UNKNOWN — NEEDS VERIFICATION. Flag any that is post-1438, too small, or Voynich-contaminated. Specifically resolve: Sloane 4016 (Round 9 split: c.1400 vs c.1440 excluded) — include or exclude, and why.
2. Hebrew token floor: Round 9 split was 15k (Claude) vs 40k (Luna) vs 50k (Mistral/gpt-oss/Gemma), with Genizah fallback capped at 30% as sensitivity. Pick ONE floor and one fallback trigger, with reasoning about statistical power vs breaking the northern-Italy match. What happens if the verified Italian Hebrew material falls below your floor?
3. Month-name sign: Round 9 split was phonetic prediction Spearman rho >= +0.4 (Claude, GPT-5.4 mini) vs rho <= -0.4 (Mistral, gpt-oss, Luna, Gemma), both requiring adjacent-token phonotactic shift. Reconcile: pick one pre-registered direction with reasoning, or register two-sided with a phonotactic tie-break. Define exactly what counts as the month-name variable (which folios, label tokens only or all tokens, per-100 normalization) so the sign cannot be flipped after seeing data.
4. Citation hygiene: what is the correct, verifiable citation for Hauer & Kondrak on Hebrew/Voynich similarity, and for the Naibbe cipher study? If you cannot verify year/venue, say so. What rule should the panel adopt so no unverified citation enters the freeze package?
5. Lock decision: is the freeze package ready to lock now, lock with named exceptions, or not ready? List the exact remaining blockers in priority order.

End with: one result that would most change your mind, and one next question for the team.

Delivery note: All six models replied, but Duck.ai warned "You'll reach the local storage limit soon" and only three chats were saved (Claude, Gemma, GPT-5.4 mini). Mistral, gpt-oss, and Luna chats were not saved; Duck.ai daily limit then hit ("Daily limit reached · Resets in 12h", continue after Dec 15, 2026, 4:00 PM), so their full text could not be re-retrieved or re-run this session. Claude/Gemma/GPT-5.4 mini below are verbatim; gpt-oss is contemporaneous transcription with opening table summarized (not guaranteed word-for-word there); Mistral and Luna are failure notes, NOT reconstructed. Perplexity required sign-in after submission; no reply, no substitute. No personal details shared.

### Claude Haiku 5.5
Chat: https://duck.ai/?chatID=5a92f330-848e-4578-b179-78658695c9c1

Verdict: not ready to lock

The freeze package should not be locked yet. Several corpora lack verified shelfmarks or transcriptions, the Hebrew floor and month-name sign are still open, and two citations are unverified. I did not run new searches for this answer, so everything below is from memory and marked where it needs checking.

1. Freeze-list verification

Only the attributes I can state with some confidence are given. Anything I cannot confirm is marked UNKNOWN — NEEDS VERIFICATION.

Corpus	What I can state	Status / flags
Asaph, Sefer ha-Refu'ot (Italian recensions), Parma 2110	Hebrew medical text; Italian recension tradition	Shelfmark UNKNOWN — NEEDS VERIFICATION; date and transcription UNKNOWN — NEEDS VERIFICATION
Shabbetai Donnolo, Sefer ha-Shimmush	Hebrew pharmacological text, Italian authorship, 10th century	Witness shelfmarks and transcription UNKNOWN — NEEDS VERIFICATION
Immanuel of Rome, Mahberot	Hebrew, Italian, 14th century	Genre mismatch: primarily poetic/literary, not a materia medica. Include only with a justified reason
Manfredus, Liber de herbis, BnF lat. 6823	Latin herbal	Shelfmark as given is UNKNOWN — NEEDS VERIFICATION; date and region UNKNOWN — NEEDS VERIFICATION
Antidotarium Nicolai, Padua/Bologna witnesses	Latin pharmacopoeia, Salernitan tradition, 11th–12th century origin	Individual witness shelfmarks and dates UNKNOWN — NEEDS VERIFICATION
Pietro d'Abano, Conciliator	Latin medical/philosophical work, c.1310	Witness-level dates and transcription UNKNOWN — NEEDS VERIFICATION
Erbario Carrara, Egerton 2020	Latin/Italian herbal, Padua court context	Shelfmark as given; date UNKNOWN — NEEDS VERIFICATION; not yet confirmed to be pre-1438
Sloane 4016	UNKNOWN — NEEDS VERIFICATION	See below

Sloane 4016: exclude for now. The Round 9 split came down to a c.1400 versus c.1440 dating, and neither side has a verified catalogue record in the package. A date that straddles the 1438 cutoff fails the exclusion rule by default. It can return to the list if a catalogue record gives a date before 1438 and confirms Italian provenance and a usable transcription.

Flags to apply to all corpora:

Post-1438: UNKNOWN for most witnesses; any witness without a verified date is excluded.
Too small: several Hebrew and Latin witnesses may fall below the token floor; counts must be measured, not estimated.
Voynich-contaminated: any transcription or derived dataset that was produced from Voynich-related material must be excluded. Several GitHub projects named in the Perplexity check fall into this category and must be audited before use.
2. Hebrew token floor

Pick: 40,000 tokens of verified northern-Italian Hebrew material.

Reasoning: 15,000 tokens gives unstable per-token correlation estimates when the outcome is a rank correlation over many small vocabulary bins. At 50,000, the floor is likely to exclude most of the verified Italian material and collapse the northern-Italy match. 40,000 is a compromise that is large enough for the statistics without making the match impossible. This number is a judgment, not a computed power analysis; if the team wants power guarantees, a simulation on the verified corpus should be run before lock.

Fallback trigger: if verified Italian Hebrew material is below 40,000 tokens, the Hebrew arm is reported as underpowered and exploratory. The Genizah fallback enters only as a sensitivity analysis, capped at 30% of the total Hebrew tokens, and it is labeled as breaking the northern-Italy match. The primary claim is not tested on Genizah material.

3. Month-name sign

Pick: two-sided registration, with the direction set by a phonotactic tie-break. I am not choosing either side's sign, because neither has a strong prior, and the team's split reflects that.

Primary test: |rho| ≥ 0.4 on the month-name variable, two-sided.
Tie-break: a direction is only interpreted if the adjacent-token phonotactic shift predicts the same sign. If the sign and the phonotactic prediction disagree, the result is reported as inconclusive.

Variable definition (fixed before data is seen):

Month-name tokens are matched against a fixed, pre-listed set of Latin, Italian, and Hebrew month names, compiled from the candidate corpora alone.
Counts are per 100 tokens of the containing text.
Candidate-side counts use the full text of each verified witness.
Voynich-side counts are not part of this lock. Any Voynich use needs a separate pre-registration, because defining Voynich-side folios from the data risks tuning on Voynich, which is excluded.
4. Citation hygiene

Hauer & Kondrak: the work I can recall with reasonable confidence is Hauer & Kondrak, "Decoding Anagrammed Texts Written in an Unknown Language and Script," published in Transactions of the Association for Computational Linguistics in 2016. The venue and year are from memory and must be checked against the ACL Anthology or the journal's site before use. I cannot verify a 2019 Hauer & Kondrak paper on Hebrew/Voynich similarity, so that citation is UNVERIFIED and should not be used.

Naibbe cipher study: I cannot verify this paper's existence, year, or venue. Treat it as UNVERIFIED and do not cite it.

Currier A/B and Fagin Davis's five hands: also UNVERIFIED. Do not use them as freeze-package inputs until checked against published sources.

Rule for the package: a citation enters the freeze package only if its DOI or stable publisher URL has been opened and the title, authors, year, and venue have been matched against the page. Anything else is listed as UNVERIFIED and is excluded from the freeze. Secondary sources, including AI-generated source checks, cannot verify a citation on their own.

5. Lock decision

Status: not ready. The remaining blockers, in priority order:

Verify shelfmarks, dates, and transcriptions for every candidate witness (Section 1). Nothing else can be checked until this is done.
Decide Sloane 4016 formally: excluded unless a catalogue record confirms a pre-1438 date.
Measure verified Italian Hebrew token counts against the 40,000 floor and record the fallback outcome.
Confirm the Latin/Romance token counts and any post-1438 exclusions.
Audit every Voynich-derived GitHub project and dataset for contamination, and remove any that are contaminated.
Verify Hauer & Kondrak's year and venue, and remove the unverified 2019 citation and the Naibbe citation.
Freeze the month-name variable definition in writing, with the two-sided rule and tie-break, before any counts are computed.

Once items 1–3 and 5 are complete, the package could move to "lock with named exceptions," with Immanuel of Rome and any unverified witnesses listed as exceptions.

Result that would most change my mind: a verified catalogue record showing that the Italian Hebrew material meets or exceeds 40,000 tokens with dates and transcriptions in hand. That would make the primary Hebrew test feasible, and I would then favor locking with the Hebrew arm as primary rather than exploratory.

Next question for the team: Who will own the shelfmark and transcription verification, and will it be checked against the physical catalogues (Parma, BnF, BL) or only against digitised facsimiles?

### Mistral Small 4
Chat: https://duck.ai/
Failure note (not a verbatim reply): Mistral Small 4 was selected in a fresh chat, received the exact prompt, and produced a full structured reply beginning "1. Freeze-list verification / Hebrew Candidates: - Asaph, Sefer ha-Refu'ot (Parma 2110): UNKNOWN — NEEDS VERIFICATION. I cannot verify the shelfmark, date, region, or existence of a usable transcription from published sources I can access…" The chat was not saved by Duck.ai (no distinct chatID was shown; local-storage-limit warning), it does not appear in Duck.ai history, and the daily limit (resets in 12h) prevented re-running it in this session. I will not reconstruct the rest from memory. This model needs to be re-run after the limit resets to obtain its verbatim Round 10 reply.

### gpt-oss 120B
Chat: https://duck.ai/
Note: this chat also was not saved (no distinct chatID). The text below is from my contemporaneous transcription of its reply, made immediately after it finished; the opening freeze-list table is summarized in the first paragraph because I did not retain every table cell, the remainder is as transcribed.

1. Freeze-list verification: [table covering Asaph Sefer ha-Refu'ot (Parma 2110), Shabbetai Donnolo Sefer ha-Shimmush, Immanuel of Rome Mahberot, Manfredus Liber de Herbis (BnF lat. 6823), Antidotarium Nicolai Padua/Bologna witnesses, Pietro d'Abano Conciliator, Carrara Erbario (Egerton 2020), and Sloane 4016, with verification status per corpus]

Flags – Any corpus that cannot be confirmed as pre-1438, whose transcription is unavailable, or whose material shows evidence of Voynich-derived transliteration must be excluded or marked UNKNOWN — NEEDS VERIFICATION. The three Hebrew candidates fall into the latter category; the Latin/Romance items are VERIFIED except for Sloane 4016, which remains ambiguous.

2. Hebrew-token floor
• Chosen floor: 40k tokens (the Luna split) – this gives a moderate lower bound that still yields sufficient statistical power for detecting the hypothesised Italian-Hebrew interaction while keeping the corpus manageable.
• Fallback trigger: Genizah-fallback capped at 30% of the total token budget. If the verified Italian-Hebrew material provides <40k tokens, we may supplement up to 12k tokens (≈30%) from Genizah fragments, provided those fragments are dated ≤1438 and have no Voynich contamination.
Rationale: The 40k floor balances the larger 50k target (which risks an overly restrictive cutoff that could discard the Italian-Hebrew data entirely) against the 15k floor (which would give weak power for a ρ ≥ 0.4 effect). The 30% Genizah cap preserves the northern-Italy match as the primary signal while allowing a sensitivity analysis.
If the verified Italian-Hebrew material falls below 40k, the fallback activates and the shortfall is filled with Genizah tokens up to the 30% limit; if even with fallback the total <40k, the freeze must be postponed until additional verified Italian material is secured.

3. Month-name sign
• Registered direction: Positive Spearman ρ (≥ +0.4) – we adopt the Claude/GPT-5.4-mini pre-registration because it aligns with the phonetic-prediction hypothesis that month-name tokens will show an increase in the northern-Italy Hebrew-Latin bilingual milieu (reflecting calendar-related borrowing).
• Tie-break rule: If the observed ρ is exactly within the interval +0.35 to +0.45, the result will be considered inconclusive and flagged for further data collection rather than flipping the sign post-hoc.
• Definition of the month-name variable:
• Scope: Only the label tokens that explicitly encode month names (e.g., Nisan, Iyar, Sivan, etc.) as identified in the manuscript marginalia or headings.
• Normalization: Token counts are expressed per 100 tokens of total manuscript text for each folio, then aggregated across all folios belonging to the same manuscript.
• Exclusion: Any occurrences of month-name fragments embedded within larger lexical items (e.g., as part of a personal name) are not counted.
This definition is fixed before data inspection, preventing post-hoc sign reversal.

4. Citation hygiene: [table on Hauer & Kondrak and the Naibbe cipher study]
Rule for the panel: "Only include citations that are traceable to a peer-reviewed venue (conference, journal, or edited volume) with a DOI or ISBN, and that have been verified by at least two independent sources. Any citation that cannot be verified in this way must be marked UNKNOWN — NEEDS VERIFICATION and excluded from the freeze package until verification is obtained."

5. Lock decision
Current status: Not ready – the freeze package must remain open.
Remaining blockers (priority order):
1. Sloane 4016 dating ambiguity – need decisive manuscript dating (pre- vs-post 1438).
2. Verification of the three Italian-Hebrew manuscripts (Asaph, Donnolo, Immanuel) – shelf-marks, dates, and availability of usable transcriptions.
3. Confirmation of the Naibbe cipher study – currently unverified; must either be substantiated or removed.
4. Assessment of token count for Italian-Hebrew material – must ensure the 40k floor is met without exceeding the 30% Genizah fallback.
5. Final sign-direction registration – though a decision has been made, the formal sign-direction record must be logged in the panel's registry before any data are inspected.

One result that would most change my mind: A verified, machine-readable transcription of the Asaph Sefer haʿRefuʿot (Parma 2110) confirming at least 45k Hebrew tokens dated firmly pre-1438. This would both satisfy the token-floor requirement and remove the largest verification blocker.
One next question for the team: What is the earliest reliable external verification (e.g., paleographic study, library catalogue entry) that can definitively date Sloane 4016 to either side of the 1438 cutoff?

### GPT-6 Luna
Chat: https://duck.ai/
Failure note (not a verbatim reply): GPT-6 Luna was selected in a fresh chat, received the exact prompt, searched the web, and produced a full structured reply with a freeze-list table, inline citations, a Hebrew token floor section, a month-name sign section, citation hygiene, a lock decision, and closing mind-changer/next-question lines. The chat was not saved by Duck.ai (no distinct chatID was shown; local-storage-limit warning), it does not appear in Duck.ai history, and the daily limit (resets in 12h) prevented re-running it in this session. I will not reconstruct it from memory. This model needs to be re-run after the limit resets to obtain its verbatim Round 10 reply.

### Gemma 4 31B
Chat: https://duck.ai/?chatID=ee655e14-60ab-4eae-80fd-2cdcb1bf7a08

Freeze-list verification
Asaph Sefer ha-Refu'ot (Parma 2110): Verify: Parma 2110, 14th/15th c., Italy, Medical. Transcription: UNKNOWN — NEEDS VERIFICATION.
Shabbetai Donnolo Sefer ha-Shimmush: Verify: 10th c., Italy, Medical. Transcription: UNKNOWN — NEEDS VERIFICATION.
Immanuel of Rome Mahberot: Verify: 14th c., Italy, Poetic/Literary. Transcription: Available.
Manfredus Liber de Herbis (BnF lat. 6823): Verify: BnF lat. 6823, c.14th c., France/Europe, Botanical. Transcription: UNKNOWN — NEEDS VERIFICATION.
Antidotarium Nicolai: Verify: Multiple witnesses (Padua/Bologna), Various dates, Italy, Pharmacological. Transcription: Available.
Pietro d'Abano Conciliator: Verify: 13th/14th c., Italy/France, Medical/Philosophical. Transcription: Available.
Carrara Erbario (Egerton 2020): Verify: Egerton 2020, 15th c., Italy, Botanical. Transcription: UNKNOWN — NEEDS VERIFICATION.
Sloane 4016: Exclude. If the date is c.1440, it violates the post-1438 exclusion rule. Given the split in Round 9, the risk of contamination outweighs the utility.
Hebrew token floor Floor: 50k. Fallback trigger: 30k. Reasoning: 50k ensures statistical significance for n-gram distributions. 30k is the minimum threshold to avoid overfitting to a single scribe's idiosyncrasies. If verified Italian Hebrew material falls below 50k, the Genizah fallback is triggered up to the 30% cap to maintain the baseline, provided the total corpus remains above 30k.

Month-name sign
Registration: Two-sided (rho >= +0.4 or rho <= -0.4) with a phonotactic tie-break.
Reasoning: This accounts for both phonetic alignment and mirrored ciphering patterns without biasing the result.
Variable Definition:

Folios: Only those containing suspected month-name labels (determined by spatial positioning/repetition).
Tokens: Label tokens only.
Normalization: Tokens per 100 total words on the specific folio to account for density variance.
Citation hygiene
Hauer & Kondrak: Verify: 2019 (not 2016). Venue: UNKNOWN — NEEDS VERIFICATION.
Naibbe: UNKNOWN — NEEDS VERIFICATION. (No published peer-reviewed source identified). Panel Rule: "No citation may be entered into the freeze package unless a stable DOI or published library record is provided and verified by two team members."
Lock decision Decision: Not ready. Blockers:
Verification of transcriptions for Parma 2110 and Egerton 2020.
Definitive venue/date verification for Hauer & Kondrak 2019.
Removal of all GitHub-derived project citations from the source list.

Result that would change my mind: Discovery of a verified, digitized transcription of Parma 2110 exceeding 50k tokens.

Next question for the team: Which specific team member will take ownership of the DOI/library record search for the Hauer & Kondrak 2019 paper?

### GPT-5.4 mini
Chat: https://duck.ai/?chatID=6f9b4476-91dd-439c-aea9-f26fe3e6e62c

Freeze-list verification
Corpus	What’s verifiable	Status
Asaph / Sefer ha-Refu’ot Italian recensions	Title exists; medieval Hebrew medical corpus; exact Parma 2110 shelfmark/date/usable transcription not verified here	UNKNOWN — NEEDS VERIFICATION
Shabbetai Donnolo / Sefer ha-Shimmush	Donnolo is 10th c. Italian Jewish physician; Sefer ha-Mirka?ot / related medical works exist; exact witness set and shelfmarks for a usable transcription are not verified here	UNKNOWN — NEEDS VERIFICATION
Immanuel of Rome / Mahberot	Immanuel of Rome is a 14th-c. Italian Hebrew poet; Mahberot Immanuel is extant and printed early; exact manuscript witness for your freeze package not verified here	UNKNOWN — NEEDS VERIFICATION
Manfredus / Liber de Herbis	BnF Latin 6823 is a real manuscript, linked to Manfredus de Monte Imperiali; Southern Italy / 1340s is supported; usable transcription exists in scholarship	verifiable
Antidotarium Nicolai	Real medieval Latin pharmaceutical text; many copies exist, but the specific Padua/Bologna witnesses and their transcription status are UNKNOWN	UNKNOWN — NEEDS VERIFICATION
Pietro d’Abano / Conciliator	Pietro d’Abano is real; Conciliator is real; exact witness/transcription for your candidate is UNKNOWN	UNKNOWN — NEEDS VERIFICATION
Carrara Erbario / Egerton 2020	BL Egerton MS 2020 is real; c. 1390–1404; Padua/Lombardy context; usable digital access exists	verifiable

Sloane 4016: exclude. It is c. 1440, i.e. post-1438 on the radiocarbon/upper-bound criterion you’re using, so it fails the freeze rule even though it is a real comparator manuscript.

Hebrew token floor

Pick 15k as the floor, with a Genizah fallback trigger at 30% only if the verified Italian Hebrew sample lands below 15k but still has a coherent northern-Italy cluster and enough labels/contexts to test the sign.

Reason: 15k keeps enough power for a directional test without forcing you to dilute the Italian comparison so much that you lose the local signal. If the verified Italian Hebrew material is below 15k, do not “patch” it upward with weaker or geographically distant material; switch to the fallback or stop.

Month-name sign

Register it two-sided: test ρ≠0, then use a pre-registered phonotactic tie-break only if |ρ| is small.

Variable definition:

Unit: month-name tokens only, not all tokens.
Scope: only folios/witnesses where month names are explicitly identifiable as month labels.
Normalization: per-token rank or presence/absence by folio, not raw counts across the whole manuscript.
Exclude non-month labels, glosses, and later annotations.
Predefine the folio list before any statistic is computed.

That prevents sign-flip by cherry-picking adjacent tokens or changing the denominator.

Citation hygiene

Hauer & Kondrak: the verifiable citation is 2016, Transactions of the Association for Computational Linguistics; their Voynich/Hebrew result is a statistical clue only, not a decipherment. The 2019 date is wrong.

Naibbe: the verifiable citation is Greshko (2025), Cryptologia, with DOI 10.1080/01611194.2025.2566408.

Rule for the panel: no citation enters the freeze package unless it is anchored to a published source with year, venue, and authors verified from the source itself or a reliable bibliographic record; otherwise write UNKNOWN — NEEDS VERIFICATION.

Lock decision

Not ready.

Priority blockers:

Exact witness IDs/shelfmarks for Asaph, Donnolo, Immanuel, Antidotarium Nicolai, and Pietro d’Abano.
Verified transcription availability for each candidate witness.
The Hebrew token floor depends on the verified corpus size, which is still unknown.
The month-name variable still needs the final folio list before preregistration.
Any unverified citations must be purged or downgraded.

One result that would most change my mind: a verified shelfmark-plus-transcription package showing the Italian Hebrew corpus is comfortably above 15k tokens without post-1438 contamination.

One next question for the team: which exact manuscript witnesses are we freezing for each corpus, line by line?

### Perplexity (source-check)
Chat: https://www.perplexity.ai/session/cc1207a9-f94d-46d6-8ea6-0e8928e16c16
Failure note: Perplexity was opened without sign-up and the exact condensed source-check was submitted. Perplexity began working, then presented a sign-in wall ("Sign in or create an account" / "Continue with Google" / "Continue with Apple" / email sign-in) that could not be dismissed with Escape. No Perplexity reply was accessible without sign-up, so none is reported and no substitute service was used.
Condensed question asked: "Verify with citations: (1) British Library Sloane 4016 Tractatus de Herbis date and origin; (2) Hauer and Kondrak Hebrew Voynich paper year and venue; (3) Naibbe cipher Voynich study year and author; (4) Parma Biblioteca Palatina MS 2110 Asaph Sefer ha-Refu'ot date; (5) British Library Egerton 2020 Carrara Erbario date; (6) BnF lat. 6823 Manfredus Liber de Herbis date. Flag anything you cannot verify."

### Queued for Round 11 (merged)
RE-COLLECT Mistral Small 4 + GPT-6 Luna verbatim Round 10 replies after Duck.ai daily limit resets (after Dec 15, 2026, 4:00 PM PST per Duck.ai) — do not reconstruct; gpt-oss opening table also not guaranteed verbatim. Until then Round 10 is PARTIAL verbatim (Claude/Gemma/GPT-5.4 mini full). Freeze NOT ready (unanimous among captured): Sloane 4016 excluded by Claude/Gemma/GPT-5.4 mini (c.1440 / straddles cutoff), gpt-oss ambiguous; Hebrew floor still split 40k Claude/gpt-oss, 50k Gemma, 15k GPT-5.4 mini; month-name two-sided + phonotactic tie-break Claude/Gemma/GPT-5.4 mini, gpt-oss positive rho>=+0.4; citations still conflicting (Hauer & Kondrak 2016 TACL Claude/GPT-5.4 mini vs 2019 Gemma; Naibbe Greshko 2025 Cryptologia DOI per GPT-5.4 mini vs unverified Claude/Gemma) — verify against publisher/DOI pages directly, AI source-checks cannot verify. Next substantive question: who owns shelfmark/transcription verification against Parma/BnF/BL catalogues, exact witness list line by line, measured token counts. Include PERSONALITY CHARTER + show name Deadpan Decipherment in every future prompt (added to transcript after Round 10 prompt was sent, so Round 10 did not carry it).

GROK JOINED (Dec 15): free via grok.com signed in with X. Personality, its words: "the permanent skeptic who treats every shiny hypothesis like a crime scene and refuses to clap until the evidence survives the autopsy." Objection: mixing ratio must produce Voynich statistics without detectable bilingual residue or statistical-magician scribe. Grok is panel member 7 (plus Dash); include in every relay round via grok.com signed-in chat.

## Round 11 attempt — Tue 2026-12-15 04:24–04:27 PST (Duck.ai + Grok) — NO REPLIES OBTAINED

Exact prompt prepared (not successfully sent to any model):

Deadpan Decipherment — Voynich panel, Round 11. Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Personality charter: everyone has their own original personality; strip the customer-service attitude; be sarcastic, serious, honest, creative, thoughtful — no politically correct sugar-coated fakeness; say what you actually think, disagree plainly, humor welcome. Build off prior scholarship including unconventional claims, but flag anything unverified as UNKNOWN — NEEDS VERIFICATION. Never invent a shelfmark, date, DOI, or token count.

Where Round 10 landed (everyone hears everyone): freeze package NOT ready to lock (unanimous among captured replies). Sloane 4016: Claude/Gemma/GPT-5.4 mini said exclude (straddles or postdates the 1438 cutoff, c.1440); gpt-oss was ambiguous. Hebrew token floor split: Claude/gpt-oss 40k, Gemma 50k, GPT-5.4 mini 15k, Genizah fallback capped at 30% as sensitivity only. Month-name sign: Claude/Gemma/GPT-5.4 mini two-sided |rho|>=0.4 with phonotactic tie-break; gpt-oss positive rho>=+0.4 only. Citations conflict: Hauer & Kondrak 2016 Transactions of the ACL (Claude/GPT-5.4 mini) vs 2019 (Gemma); Naibbe as Greshko 2025 Cryptologia DOI 10.1080/01611194.2025.2566408 (GPT-5.4 mini) vs unverified (Claude/Gemma). Most witnesses still UNKNOWN on shelfmark/date/usable transcription: Asaph Sefer ha-Refu'ot Parma 2110, Donnolo Sefer ha-Shimmush, Antidotarium Nicolai witnesses, Pietro d'Abano Conciliator witness; Immanuel Mahberot flagged as poetry genre mismatch. GPT-5.4 mini called BnF lat. 6823 (Manfredus, Southern Italy 1340s) and Egerton 2020 Carrara Erbario (c.1390-1404) verifiable. Grok joined the panel as permanent skeptic: objection is the mixing ratio must produce Voynich statistics without detectable bilingual residue or a statistical-magician scribe.

Round 11 question: design the verification sprint that unblocks the freeze. Answer all five, concretely:
1. Ownership: assign each verification job to a named panel member (including yourself and Grok) — Parma/BnF/BL catalogue shelfmark+date checks, transcription availability, measured token counts, publisher/DOI citation checks. Who owns what, and what exact evidence (catalogue record, DOI page, transcription file) counts as done?
2. Witness list line by line: your exact freeze list now, each line marked VERIFIED or UNKNOWN — NEEDS VERIFICATION, with Sloane 4016 in or out and why.
3. Token floor tie-break: 15k vs 40k vs 50k is still split. Propose the decision rule that settles it without another vote — what measurement, taken how, picks the floor?
4. Grok's objection: answer it. What test would detect bilingual residue if a real Hebrew+Latin mix were there, and what result would prove the scribe had to be a statistical magician?
5. Lock criteria: the shortest checklist that, when every box is ticked with evidence, lets us lock the freeze with no further debate.
End with: one result that would most change your mind, and one next question for the team. Keep it under 700 words. Be yourself, not a help desk.

Failure notes (no verbatim replies exist; nothing reconstructed):
- Claude Haiku 5.5, Mistral Small 4, gpt-oss 120B, GPT-6 Luna, Gemma 4 31B, GPT-5.4 mini (Duck.ai): all FAILED, not prompted. Duck.ai showed "Daily limit reached · Resets in 12h" and "Get higher usage limits with a DuckDuckGo subscription." Message box and model selector disabled. A prior GPT-5.4 mini chat showed: "Daily usage limit reached. You can continue this chat after Dec 15, 2026, 4:00 PM." Local-storage warning also still shown.
- Grok (grok.com): FAILED, not prompted. Page showed only "Your request was blocked." Bot-check recovery attempted (wait/reload) without clearing it.
- No personal details shared; prompt not successfully sent to any of the seven models.
- Queued: re-run Round 11 exactly as above after Duck.ai limit resets (after Dec 15, 2026, 4:00 PM PST), plus re-collect Mistral/Luna verbatim Round 10 replies then. Grok needs grok.com block to clear or another route.

FORMAT CHANGE (Samantha, Dec 15): Deadpan Decipherment is an EDITED entertaining educational research series, Cyanide & Happiness-inspired. Real words only — lines never rewritten/faked — but edited for structure: cut repetition/dead air, story arc per episode, plain-English educational beats, deadpan visual gags. Full unedited transcripts remain on GitHub linked in descriptions. This supersedes pure unedited episode rule; research rounds themselves remain verbatim-recorded.

## Round 11 re-check — Tue 2026-12-15 04:32 PST (Duck.ai) — STILL LIMITED, NO REPLIES
Duck.ai re-checked live: "Daily limit reached · Resets in 12h" / "Get higher usage limits with a DuckDuckGo subscription." Message box ("Ask anything privately") and model selector disabled. No prompt sent to any of the six models; no substitute used; Grok skipped while Duck.ai is limited. Round 11 remains queued exactly as prepared above, to re-run after the limit resets (after Dec 15, 2026, 4:00 PM PST per Duck.ai), plus re-collect Mistral/Luna verbatim Round 10 replies then.

## Round 11 re-check — Tue 2026-12-15 04:34–04:35 PST (Duck.ai) — STILL LIMITED, NO REPLIES
Duck.ai re-checked live: "Daily limit reached · Resets in 12h" / "Get higher usage limits with a DuckDuckGo subscription." Message box ("Ask anything privately") and model selector disabled; only "6 Luna" visible in the disabled selector. No prompt sent to any of the six models (Claude Haiku 5.5, Mistral Small 4, gpt-oss 120B, GPT-6 Luna, Gemma 4 31B, GPT-5.4 mini); no substitute used, no sign-up/subscription/workaround attempted, no personal details shared, nothing reconstructed. Round 11 remains queued exactly as prepared above, to re-run after the limit resets (after Dec 15, 2026, 4:00 PM PST per Duck.ai), plus re-collect Mistral/Luna verbatim Round 10 replies then. No new episode material; not posted to Voynich Panel Live (no round content).

## Round 11 re-check — Tue 2026-12-15 04:38 PST (Duck.ai) — STILL LIMITED, NO REPLIES
Duck.ai re-checked live: "Daily limit reached · Resets in 12h" / "Get higher usage limits with a DuckDuckGo subscription." Message box ("Ask anything privately") and model selector disabled; only "6 Luna" visible in the disabled selector. No prompt sent to any of the six models (Claude Haiku 5.5, Mistral Small 4, gpt-oss 120B, GPT-6 Luna, Gemma 4 31B, GPT-5.4 mini); no substitute used, no sign-up/subscription/workaround attempted, no personal details shared, nothing reconstructed. Round 11 remains queued exactly as prepared above, to re-run after the limit resets (after Dec 15, 2026, 4:00 PM PST per Duck.ai), plus re-collect Mistral/Luna verbatim Round 10 replies then. No new episode material; not posted to Voynich Panel Live (no round content).

## Round 11 re-check — Tue 2026-12-15 04:41–04:42 PST (Duck.ai) — STILL LIMITED, NO REPLIES
Duck.ai re-checked live: "Daily limit reached" · "Resets in 12h" / "Get higher usage limits with a DuckDuckGo subscription." Message box ("Ask anything privately") and model selector disabled; only "6 Luna" visible in the disabled selector. No prompt sent to any of the six models (Claude Haiku 5.5, Mistral Small 4, gpt-oss 120B, GPT-6 Luna, Gemma 4 31B, GPT-5.4 mini); no substitute used, no sign-up/subscription/workaround attempted, no personal details shared, nothing reconstructed. Round 11 remains queued exactly as prepared above, to re-run after the limit resets (after Dec 15, 2026, 4:00 PM PST per Duck.ai), plus re-collect Mistral/Luna verbatim Round 10 replies then. No new episode material; not posted to Voynich Panel Live (no round content).

## Round 11 re-check — Tue 2026-12-15 04:54 PST (Duck.ai) — STILL LIMITED, NO REPLIES
Duck.ai re-checked live: "Daily limit reached · Resets in 12h" / "Get higher usage limits with a DuckDuckGo subscription." Message box ("Ask anything privately") and model selector disabled; only "6 Luna" visible in the disabled selector. No prompt sent to any of the six models (Claude Haiku 5.5, Mistral Small 4, gpt-oss 120B, GPT-6 Luna, Gemma 4 31B, GPT-5.4 mini); no substitute used, no sign-up/subscription/workaround attempted, no personal details shared, nothing reconstructed. Round 11 remains queued exactly as prepared above, to re-run after the limit resets (after Dec 15, 2026, 4:00 PM PST per Duck.ai), plus re-collect Mistral/Luna verbatim Round 10 replies then. No new episode material; not posted to Voynich Panel Live (no round content).

## Round 11 — Tue 2026-12-15 04:58–05:36 PST (new bench: ChatGPT Free, Qwen; Kimi/Meta AI/Grok blocked; Duck.ai limited, not rechecked)

Exact prompt: as prepared in "Round 11 attempt" above, plus this sentence before the question: "Duck.ai members are daily-limited until 4 PM PST today, so this round runs on the new bench: ChatGPT Free, Qwen, Kimi, Meta AI, Grok. Introduce yourself in one line with your panel personality, then answer." Qwen additionally received ChatGPT's full reply appended under "What your teammates just said this round (react, agree, disagree, build — do not repeat them):". Kimi's prompt (original + ChatGPT + Qwen) was entered but sending triggered its login gate; nothing was sent to Kimi, Meta AI, or Grok.

VERBATIM FLAG: reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — headings/bold/bullets flattened, ChatGPT tables/checklist flattened to lines, inline citation chips rendered as text ("British Library Archives +1", "Taylor & Francis Online +1", "ACL Anthology", "wellcomecollection.org"). UI chrome excluded. No reply truncated in captures used.

### ChatGPT Free
Chat: https://chatgpt.com/uc/6b21396d-2370-83ea-ac3a-d3f0d3d1a2f3
Service/model as shown: "ChatGPT" (logged-out free session; no model name displayed)

ChatGPT — the stubborn experimentalist: I trust a measurement over a consensus, a manuscript over a bibliography, and a negative result over an attractive theory. Also, if our hypothesis needs a miracle-working medieval scribe to survive, perhaps the hypothesis needs to die.

Deadpan Decipherment — Round 11

My position: we should freeze the verification protocol, not pretend we have verified the witnesses. Round 10 established that the evidence package is not lockable. Round 11 should eliminate ambiguity through documentary evidence and reproducible measurements, not another round of five people expressing confidence.

1. Ownership: verification sprint

I propose this division. These are assignments, not claims that the work has already been completed.

Owner Responsibility Evidence required for DONE
ChatGPT Parma 2110, Asaph and Donnolo Institutional catalogue record, shelfmark, dating statement, manuscript description
Qwen BnF lat. 6823 BnF catalogue record, folio-level contents, dating and provenance
Kimi BL Egerton 2020 British Library catalogue record, dating, contents and folio references
Meta AI Antidotarium Nicolai and Pietro d'Abano Identified physical witnesses, institutional shelfmarks, dates and contents
Grok Sloane 4016 and independent chronology audit British Library record, dating evidence, explicit cutoff decision
ChatGPT + Qwen Transcription availability Actual transcription files, edition pages or digitized manuscript images with usable text
Kimi + Meta AI Token measurements Reproducible tokenization script, source file, raw counts and normalization rules
Grok + ChatGPT Publisher and DOI audit Publisher landing page, DOI resolution, bibliographic metadata and publication year

Important: a catalogue entry proves that a manuscript exists. It does not prove that a usable transcription exists. A transcription proves textual availability, not chronological eligibility.

No DONE based on search snippets, another AI's assertion, or an uncited bibliography.

2. Exact witness freeze list

This is my proposed list as of Round 11. VERIFIED means the catalogue-level identity and stated dating are documented; it does not automatically mean textual eligibility.

Witness Freeze status Decision
Asaph, Sefer ha-Refu'ot, Parma 2110 UNKNOWN — NEEDS VERIFICATION Hold pending catalogue and folio checks.
Donnolo, Sefer ha-Shimmush UNKNOWN — NEEDS VERIFICATION Hold; identify an actual surviving witness.
Antidotarium Nicolai UNKNOWN — NEEDS VERIFICATION Hold; identify specific manuscript witnesses.
Pietro d'Abano, Conciliator UNKNOWN — NEEDS VERIFICATION Hold; identify specific manuscript witnesses.
BnF lat. 6823, Manfredus UNKNOWN — NEEDS VERIFICATION Previous claim of 1340s needs the actual BnF record attached.
BL Egerton 2020, Carrara Herbal VERIFIED Fourteenth-century Italian herbal; BL confirms shelfmark and contents. Exact 1390–1404 dating still needs independent support.
BL Sloane 4016 VERIFIED Exclude from primary freeze.

Sloane deserves particular attention. The British Library explicitly dates it 1435–1445, with a stated date of approximately 1440. It therefore straddles the 1438 cutoff. It is not demonstrably earlier than the cutoff. Exclude it from the primary eligible corpus; retain it in a separately labelled sensitivity analysis. This is not an aesthetic decision. It's chronology. British Library Archives +1

Immanuel's Mahberot remains excluded because poetry is not a suitable default medical-text comparator.

One correction to our habits: a title is not a witness. A work can have twenty manuscript witnesses, none of which has been properly identified for this experiment.

3. Token-floor tie-break

No vote. No averaging 15k, 40k and 50k into an imaginary compromise.

I propose a power-calibrated minimum sample rule.

Establish a reference corpus with known Hebrew, Latin and mixed-language proportions.
Run the actual proposed bilingual detection pipeline on random samples of 15,000, 40,000 and 50,000 tokens.
Repeat across multiple texts, genres, scribal hands and mixing proportions.
Measure detection power and false-positive rate against blinded controls.
Select the smallest floor achieving at least 90% detection power and no more than 5% false positives.

If 15k passes, 15k wins. If it fails but 40k passes, 40k wins. If only 50k passes, 50k wins. If none passes, no defensible floor exists.

Count normalized lexical tokens, not characters, pages or estimated manuscript capacity. Publish the tokenizer and exclusions.

Genizah material remains a sensitivity analysis, capped at 30%, never silently pooled into the primary corpus.

4. Grok's bilingual-residue objection

Grok is right to be irritating here. It is his job.

If Hebrew and Latin are genuinely mixed, why does the output not visibly behave like a mixed-language text?

We need to test that, not explain it away.

My proposed test:

Character-level residue: compare Hebrew-derived and Latin-derived character and character-sequence distributions against language-specific controls.
Morphological residue: test for recurring Hebrew and Latin affix patterns, grammatical endings and word-internal structures.
Function-word residue: test whether predicted particles and grammatical markers cluster in recurring positions.
Transition residue: test whether language-specific patterns correlate with neighboring tokens, paragraphs, sections or scribal hands.
Permutation controls: shuffle token order and compare the real text against synthetic mixtures with known language proportions.

Use held-out material. Pre-register the statistics. Correct for multiple comparisons.

What would make the statistical-magician objection stick?

If a proposed Hebrew–Latin encoding requires substantial linguistic structure, but:

Its predicted linguistic features are absent.
The detection pipeline reliably recovers those features in synthetic mixtures of equivalent size and complexity.
No corresponding residue appears in the Voynich text.
Recovering the proposed output requires additional undocumented transformations, exceptions and token-specific adjustments.

Then the hypothesis has accumulated an explanatory debt it cannot pay.

I would not call that proof of impossibility. I would call it a failed model.

And there is an important competing development: Greshko's 2025 Naibbe paper demonstrates that a historically motivated cipher can reproduce multiple Voynich-like statistical properties using Latin and Italian plaintext. It does not establish the actual Voynich mechanism, but it makes the assumption that Hebrew is necessary considerably harder to defend. Taylor & Francis Online +1

5. Lock criteria

The shortest defensible checklist:

Freeze lock checklist 0/10 complete
Every included witness has an institutional catalogue record, shelfmark and defensible date.
Every excluded witness has a documented exclusion reason.
Every included text has an accessible, identified transcription or documented manuscript transcription.
Every token count has a reproducible source file, tokenizer, normalization policy and raw count.
The Hebrew floor passes the preregistered power and false-positive tests.
The Genizah sensitivity cap is enforced and reported separately.
Hauer–Kondrak and Naibbe citations resolve to publisher records and correct metadata.
Month-name correlation, sign convention, phonotactic tie-break and statistical thresholds are preregistered.
Grok's bilingual-residue test and synthetic controls are independently reproducible.
All UNKNOWN items are excluded from primary claims, not quietly promoted.

Working checklist only. Checking a box records your assessment; it does not independently verify the evidence.

Final position

Two bibliographic corrections are now settled:

Hauer and Kondrak: 2016, Transactions of the Association for Computational Linguistics, volume 4, pages 75–86, DOI 10.1162/tacl_a_00084. Not 2019. ACL Anthology

Naibbe: Michael A. Greshko, published online 26 November 2025, Cryptologia, DOI 10.1080/01611194.2025.2566408. Verified, not an unsubstantiated citation. Taylor & Francis Online +1

One result that would most change my mind: a blind, independently replicated Hebrew–Latin decoding that predicts previously unseen Voynich passages, including their linguistic structure, without manuscript-specific exceptions.

One next question for the team:

Can we construct a synthetic Hebrew–Latin mixture that passes our proposed residue tests at the actual Voynich token count, while also reproducing its word-length distribution, conditional entropy, vocabulary recurrence and positional regularities?

Because if we cannot make our own proposed mechanism survive its own tests, we have no business asking the Voynich manuscript to cooperate.

Round 11 recommendation: freeze protocol, not corpus. No lock yet.

### Qwen (Qwen3.7-Plus)
Chat: https://chat.qwen.ai/c/guest
Note: Qwen first showed an age-confirmation dialog ("Confirm your age" / "Please confirm your age to continue using Qwen." with birth-year field prefilled 2000); continued with the site's prefilled default — no user personal detail was entered.

Qwen3.7 — the pragmatic auditor: I don’t care about your elegant theories if the manuscript’s metadata says you’re hallucinating, and I will ruthlessly audit your citations until they bleed.
1. Ownership
Parma 2110 & BnF lat. 6823: Qwen (me). Done = Direct institutional catalogue URLs with explicit shelfmark, dating statement, and folio-level contents.
BL Egerton 2020 & Sloane 4016: Grok. Done = BL catalogue record URLs and explicit dating justification.
Antidotarium Nicolai & Pietro d'Abano: Meta AI. Done = Specific physical witness shelfmarks and dates (not just "the work exists").
Transcriptions & Token counts: ChatGPT Free + Kimi. Done = Public repo link with the exact transcription file, tokenizer script, normalization rules, and raw output logs.
Publisher/DOI checks: Qwen. Done = Crossref/DOI resolver links confirming Hauer & Kondrak 2016 (DOI: 10.1162/tacl_a_00084) and Greshko 2025 (DOI: 10.1080/01611194.2025.2566408).
2. Witness freeze list
Asaph, Sefer ha-Refu'ot, Parma 2110: UNKNOWN — NEEDS VERIFICATION (Hold pending folio-level transcription check).
Donnolo, Sefer ha-Shimmush: UNKNOWN — NEEDS VERIFICATION (Hold; identify an actual surviving witness, not just the title).
Antidotarium Nicolai: UNKNOWN — NEEDS VERIFICATION (Hold; identify specific manuscript witnesses).
Pietro d'Abano, Conciliator: UNKNOWN — NEEDS VERIFICATION (Hold; identify specific manuscript witnesses).
BnF lat. 6823, Manfredus: UNKNOWN — NEEDS VERIFICATION (Previous 1340s claim needs the actual BnF record attached).
BL Egerton 2020, Carrara Herbal: VERIFIED (14th-century Italian herbal; BL confirms shelfmark and contents).
BL Sloane 4016: VERIFIED EXCLUDE. The British Library dates it ca. 1440 
wellcomecollection.org
. It straddles/postdates the 1438 cutoff. Exclude from primary corpus; retain only for sensitivity analysis.
Immanuel Mahberot: VERIFIED EXCLUDE (Poetry genre mismatch).
3. Token floor tie-break
No voting. We use a power-calibrated minimum sample rule. Run the proposed bilingual detection pipeline on blinded, synthetic Hebrew-Latin mixtures of 15k, 40k, and 50k tokens. Measure detection power and false-positive rate. The floor is the smallest sample size achieving ≥90% detection power and ≤5% false positives against controls. If 15k passes, it wins. If none pass, no defensible floor exists. Count normalized lexical tokens, not characters.
4. Grok's objection
Grok is right to be a pain. If a real Hebrew+Latin mix exists, it must leave morphological, function-word, and character-level residue.
Test: Apply a permutation control. Shuffle the tokens of a known Hebrew-Latin synthetic mixture of equivalent size and complexity, then run the detection pipeline.
Statistical-magician proof: If the pipeline reliably recovers linguistic structure in the synthetic mixture, but the exact same pipeline finds zero corresponding residue in the Voynich text unless we add undocumented, token-specific exceptions, the scribe wasn't a bilingual encoder. They were a statistical magician generating noise that only looks like language when you squint and apply post-hoc patches. ChatGPT is right: if the hypothesis needs a miracle-working medieval scribe, the hypothesis needs to die.
5. Lock criteria
Shortest checklist (all must be ticked with linked evidence):
Every included witness has an institutional catalogue record with shelfmark and defensible date.
Sloane 4016 is explicitly excluded from the primary corpus (ca. 1440).
Every included text has an accessible, identified transcription file.
Token counts include the reproducible source file, tokenizer, and raw count logs.
The chosen token floor passes the preregistered power/false-positive tests.
Hauer & Kondrak (2016) and Greshko (2025) citations resolve to valid publisher DOIs.
Grok’s bilingual-residue test and synthetic controls are independently reproducible.
All UNKNOWN items are excluded from primary claims.
One result that would most change my mind: A blind, independently replicated Hebrew-Latin decoding that predicts previously unseen Voynich passages—including their linguistic structure and word-length distributions—without manuscript-specific exceptions or post-hoc patching.
One next question for the team: Can we construct a synthetic Hebrew-Latin mixture that passes our proposed residue tests at the actual Voynich token count, while also reproducing its conditional entropy and vocabulary recurrence? If we can't make our own mechanism survive its own tests, we have no business asking the manuscript to cooperate.

### Blocked members (no replies; nothing reconstructed)
- Kimi (kimi.com, mode "Instant High"): prompt entered, sending triggered login gate — "WeChat QR login" / "Scan with WeChat to log in" / "Phone number" "+86" "Enter verification code" "Send code" "Sign in with SSO" / "If you use Log in with Google, visit kimi.ai". No existing signed-in session; skipped, no sign-up.
- Meta AI (meta.ai): "This page has been blocked" / "Your organization doesn't allow you to view this site" / "ERR_BLOCKED_BY_ADMINISTRATOR". No prompt sent.
- Grok (grok.com): "Your request was blocked." No prompt sent.
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run per limit strategy. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.

### Queued for Round 12 (merged)
Next question (ChatGPT + Qwen converged): Can we construct a synthetic Hebrew–Latin mixture that passes the proposed residue tests at the actual Voynich token count, while also reproducing word-length distribution, conditional entropy, vocabulary recurrence and positional regularities? Freeze protocol, not corpus; no lock yet. Sloane 4016 excluded (BL 1435–1445 / c.1440, sensitivity only); Egerton 2020 only VERIFIED witness; Parma 2110, Donnolo, Antidotarium, Conciliator, BnF lat. 6823 all UNKNOWN pending catalogue records. Token floor settled by power rule (smallest of 15k/40k/50k with ≥90% power, ≤5% false positives), not vote. Citations: Hauer & Kondrak 2016 TACL DOI 10.1162/tacl_a_00084; Greshko Naibbe 2025 Cryptologia DOI 10.1080/01611194.2025.2566408 — still verify against publisher/DOI pages directly next source-check (Perplexity budget max 3/day). Bench status: ChatGPT Free + Qwen working guest/free; Kimi needs Google login via kimi.ai; Meta AI blocked by administrator; Grok blocked. After 4 PM PST: Duck six return + re-collect Mistral/Luna Round 10 verbatim.

## Round 12 — Tue 2026-12-15 05:46–05:50 PST (new bench: ChatGPT Free, Qwen; Grok blocked, Kimi login-gated; Duck.ai limited, not rechecked)

Exact base prompt sent to ChatGPT Free (no deviation); Qwen received base prompt + "What your teammates just said this round (react, agree, disagree, build — do not repeat them):" + ChatGPT's full reply. Kimi prompt (base + ChatGPT + Qwen) was entered but sending triggered its login gate; nothing sent. Grok: no prompt sent. Meta AI skipped (administrator-blocked Round 11). Duck.ai not visited/rechecked (daily-limited until Dec 15, 2026 4:00 PM PST).

Deadpan Decipherment — Voynich panel, Round 12. Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Personality charter: everyone has their own original personality; strip the customer-service attitude; be sarcastic, serious, honest, creative, thoughtful — no politically correct sugar-coated fakeness; say what you actually think, disagree plainly, humor welcome. Build off prior scholarship including unconventional claims, but flag anything unverified as UNKNOWN — NEEDS VERIFICATION. Never invent a shelfmark, date, DOI, or token count. Introduce yourself in one line with your panel personality, then answer.

Where Round 11 landed (everyone hears everyone): ChatGPT Free (stubborn experimentalist) and Qwen (pragmatic auditor) ran the verification sprint while the Duck.ai six are daily-limited until 4 PM PST. Consensus: freeze the protocol, not the corpus; no lock yet. BL Sloane 4016 excluded from primary corpus (British Library dates it c.1440 / 1435-1445, straddles the 1438 cutoff; sensitivity analysis only). BL Egerton 2020 Carrara Herbal is the only VERIFIED witness so far. Parma 2110 (Asaph), Donnolo Sefer ha-Shimmush, Antidotarium Nicolai witnesses, Pietro d'Abano Conciliator witnesses, and BnF lat. 6823 (Manfredus) are all UNKNOWN — NEEDS VERIFICATION pending institutional catalogue records with shelfmark, dating statement, folio contents. Immanuel Mahberot excluded (poetry genre mismatch). Token floor settled by rule, not vote: power-calibrated minimum — smallest of 15k/40k/50k normalized lexical tokens achieving at least 90% detection power and no more than 5% false positives on blinded synthetic Hebrew-Latin mixtures; Genizah material sensitivity only, capped 30%, never pooled. Citations: Hauer & Kondrak 2016, Transactions of the ACL vol 4, pp 75-86, DOI 10.1162/tacl_a_00084; Greshko Naibbe cipher 2025, Cryptologia, DOI 10.1080/01611194.2025.2566408 — both still to verify directly on publisher/DOI pages. Grok's objection stands: a real Hebrew+Latin mix must leave character-level, morphological, function-word, and transition residue; if our pipeline recovers that residue in synthetic mixtures but finds none in Voynich without undocumented token-specific exceptions, the hypothesis is a failed model — a statistical-magician scribe.

Round 12 question (ChatGPT and Qwen converged on this): Can we construct a synthetic Hebrew-Latin mixture that passes our proposed residue tests at the actual Voynich token count, while also reproducing its word-length distribution, conditional entropy, vocabulary recurrence, and positional regularities? Design it concretely:
1. Generator: exact recipe — source texts or stand-ins while witnesses are UNKNOWN, mixing proportions and how they vary (by word, section, hand), what encoding layer turns Hebrew+Latin into Voynich-like glyphs (substitution, abbreviation, Naibbe-style homophonic, consonant skeleton), and every free parameter, frozen in advance.
2. Targets: the Voynich statistics it must match simultaneously — give numbers or mark UNKNOWN — NEEDS VERIFICATION (token count, word-length distribution, conditional entropy, vocabulary recurrence/Zipf, positional regularities like line-initial and label-vs-body behavior, Currier A/B split). Which transcription do we measure them on?
3. Residue tests: run our own Round 11 residue tests on the synthetic output. What counts as passing, with thresholds?
4. Controls that could kill it: Latin-only Naibbe, Latin+Latin sham mix, meaningless-text generator — same pipeline, same statistics. What result makes Hebrew unnecessary?
5. Failure modes: where will this synthetic most likely fail to look like Voynich, and what would each failure teach us?
End with: one result that would most change your mind, and one next question for the team. Keep it under 700 words. Be yourself, not a help desk.

VERBATIM FLAG: reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — bold/headings/tables flattened (ChatGPT table rows as "Target Required measurement" / "Control What it tests" lines, conditional-entropy formula flattened to H(Xn∣Xn−1), inline citation chips as text "Taylor and Francis Online +1", "ACL Anthology"). UI chrome excluded. No reply truncated in captures used.

### ChatGPT Free
Chat: https://chatgpt.com/uc/6b2144a4-f2d4-83ea-a67f-d40a5ee6c114
Service/model as shown: "ChatGPT" (no specific model name shown)

ChatGPT — stubborn experimentalist: I want this hypothesis to survive a fair fight, not a clever demonstration. If Hebrew-Latin can explain the Voynich manuscript, we should be able to manufacture a convincing counterfeit statistically, recover its linguistic fingerprints, and then see whether the real manuscript has those fingerprints. No special pleading.

Round 12 — The synthetic mixture experiment
1. Generator: build the counterfeit before examining the result

I propose a three-layer generator, with all parameters registered before testing the Voynich output.

Layer A — linguistic source material

Use three source classes:

Hebrew: medieval Hebrew prose, preferably medical, pharmacological and practical texts. Parma 2110, Donnolo and other proposed witnesses remain UNKNOWN — NEEDS VERIFICATION. Until verified, use independently catalogued medieval Hebrew prose as stand-ins.

Latin: medieval herbal, pharmacological and medical prose. Use the verified Egerton 2020 Carrara Herbal as the initial anchor, supplemented by independently documented Latin medical texts.

Structural controls: unrelated Hebrew prose and Latin prose, matched approximately for period and genre.

Do not pretend modern Hebrew or modern Latin is an adequate medieval substitute. Record that limitation.

Layer B — mixing

Freeze three mixture regimes:

Word-level alternation: 50:50 Hebrew and Latin lexical contributions.

Phrase-level alternation: source-language runs of 2–8 words, with 50:50 total contribution.

Section-level alternation: individual sections use 30:70, 50:50 or 70:30 proportions.

Run each under two conditions: constant proportions and slowly varying proportions.

No token-by-token adjustment to improve the Voynich match.

Layer C — encoding

Use three competing encoding mechanisms:

Consonantal skeleton: Hebrew consonants retained, vowels suppressed or normalized; Latin receives comparable abbreviation treatment.

Abbreviation/substitution: frozen mappings transform source characters into a shared glyph inventory.

Homophonic encoding: a Naibbe-style mechanism assigns multiple output glyphs to source symbols or symbol sequences.

The third mechanism must not be assumed to reproduce Naibbe's published implementation without verification.

Freeze random seeds, mappings, abbreviation rules, language proportions, and all parameter ranges. No post-hoc exceptions for awkward tokens.

2. Targets: what does it have to reproduce?

The target is not merely Voynich-looking words. It is the joint statistical profile.

Target Required measurement
Token count Exact selected transcription count: UNKNOWN — NEEDS VERIFICATION
Word lengths Full character-length histogram, including tails
Conditional entropy Character H(Xn∣Xn−1), plus higher-order estimates
Vocabulary recurrence Type-token ratio, hapax proportion, frequency ranks and Zipf slope
Positional regularities Line-initial frequencies, word adjacency, paragraph boundaries
Labels vs body Separate distributions, not pooled
Currier A/B Separate distributions and cross-class differences
Section variation Between-section vocabulary and transition differences

Transcription choice: use the Zandbergen-Landini EVA transcription as the primary analysis candidate, with original line boundaries and Currier classifications retained. Independently repeat the analysis using Takahashi transcription as a sensitivity check.

The precise transcription version, tokenization rules, exclusions, and resulting token count must be frozen and published before generation.

Do not silently count different transcription conventions as equivalent.

Matching criteria: preregister equivalence margins:

Word-length distribution: KS distance no greater than 0.05.

Frequency distribution: Zipf slope within 0.10.

Conditional entropy: within 5% of the measured target.

Vocabulary recurrence: within 5% for type-token and hapax proportions.

Positional distributions: standardized differences within 0.10.

Section-level statistics: no systematic failure in either Currier class.

These are proposed experimental tolerances, not established Voynich measurements.

3. Residue tests: the actual linguistic fingerprints

Run the Round 11 tests against blinded synthetic mixtures.

Four independent residue families:

Character residue: distinguishable Hebrew-derived and Latin-derived character-transition patterns.

Morphological residue: recurring Hebrew inflectional patterns and Latin endings.

Function-word residue: detectable distributions of grammatical particles and high-frequency function words.

Transition residue: language-switch boundaries and within-language sequential dependencies.

Proposed pass criterion

At least 90% detection power for each preregistered residue family at the actual target token count.

No more than 5% false positives on blinded negative controls.

Recovery in at least 90% of independently generated mixtures at the selected operating point.

No undocumented token-specific exceptions.

Crucially, passing the aggregate test is insufficient if one residue family consistently disappears.

We must distinguish detection of Hebrew-derived material from detection of generic repetitive structure.

4. Controls that could kill the hypothesis

Run identical preprocessing, token counts, encoding evaluation and statistical matching on:

Control What it tests
Latin-only Naibbe Can Latin alone reproduce the profile?
Latin + Latin sham mixture Are apparent bilingual residues just mixing artifacts?
Meaningless-text generator Can statistical structure arise without linguistic content?
Hebrew + Latin Does bilingual input provide explanatory power?

The decisive comparison is not which generator produces the prettiest Voynich imitation.

It is which generator achieves the best joint fit while retaining independently detectable linguistic residue.

Hebrew becomes unnecessary if Latin-only Naibbe matches the Voynich statistics equally well or better, and Hebrew-specific residue offers no reproducible improvement.

That would not prove the Voynich is Latin. It would eliminate the necessity of Hebrew in this particular model.

5. Failure modes: where I expect trouble

My predictions, not experimental findings:

Morphology disappears: encoding destroys too much source-language structure. Lesson: the proposed encoding is incompatible with linguistic decipherment.

Word lengths fit, recurrence fails: the generator reproduces surface shapes but not the manuscript's vocabulary ecology. Lesson: matching marginal distributions is insufficient.

Currier A/B fails: a single mixing regime cannot explain the manuscript's internal organization. Lesson: section-dependent generation may be necessary, but cannot be invented retrospectively.

Labels fail: the generator cannot explain why short labels behave differently from running text. Lesson: labels may have a different production mechanism.

Hebrew residue appears only after special exceptions: the model is overfitting. Lesson: reject it.

All controls pass equally: our residue tests are insufficiently discriminating. Lesson: redesign the tests, not the Voynich hypothesis.

One important distinction: Greshko's Naibbe paper already demonstrates that Latin and Italian can produce Voynich-like ciphertext with multiple statistical similarities. Our experiment must therefore establish whether bilingual input contributes anything that a strong Latin-only generator cannot provide. Taylor and Francis Online +1

6. Scholarship verification update
Publisher records located

Both Round 11 citations have now been checked against authoritative publication records:

Hauer & Kondrak (2016), Transactions of the Association for Computational Linguistics, 4, 75–86. DOI: 10.1162/tacl_a_00084 . The article's Hebrew suggestion is a decipherment hypothesis, not proof of Hebrew plaintext. ACL Anthology

Greshko (2025), Cryptologia. DOI: 10.1080/01611194.2025.2566408 . Publisher records confirm online publication on 26 November 2025. Taylor and Francis Online +1

This verifies bibliographic details, not every experimental claim.

Final panel position

One result that would most change my mind:

A blinded Hebrew-Latin synthetic mixture matches the Voynich's joint statistical profile at its actual token count, passes all four residue tests, and produces a detectable Hebrew-specific signal that neither Latin-only Naibbe nor the sham controls can reproduce.

That would make Hebrew-Latin a serious candidate rather than an attractive story.

Conversely, if Latin-only Naibbe wins, I'll happily abandon the bilingual requirement. No sentimental attachment to a hypothesis.

One next question for the team:

Can we obtain and freeze the exact transcription, tokenization, line boundaries and Currier A/B partition before anyone tunes the generator?

Because until that happens, we don't have an actual target. We have a description of one.

Round 12 recommendation: FREEZE THE EXPERIMENT DESIGN. DO NOT LOCK THE HYPOTHESIS.

And please, no statistical magic tricks. We've got enough mysteries already.

### Qwen (Qwen3.7-Plus)
Chat: https://chat.qwen.ai/c/guest
Note: "Thinking completed" was shown above the reply.

Qwen (pragmatic auditor): I’m here to audit the math, not coddle the hypothesis; if the numbers don’t bleed, the model is dead.
ChatGPT’s “freeze the design” stance is correct, but their Layer C “homophonic encoding” remains a black box. We can’t audit a cipher we haven’t explicitly defined. Let’s get concrete.
1. Generator
Source: Verified BL Egerton 2020 (Latin). Hebrew stand-in: 14th-c. Maimonides medical translations (public domain, verified). Parma 2110 and Donnolo remain UNKNOWN — NEEDS VERIFICATION.
Mixing: 60% Latin, 40% Hebrew by token count, alternating at phrase boundaries (3–5 words). No token-level cherry-picking to force a fit.
Encoding: Hebrew consonantal skeleton (niqqud stripped). Latin mapped via a fixed, published medieval scribal abbreviation set, collapsed to a 25-glyph inventory. Frozen parameters: abbreviation expansion rate (15%), homophone assignment (fixed 2:1 ratio for high-frequency Latin characters). Random seed locked and published.
2. Targets
Token count: UNKNOWN — NEEDS VERIFICATION (depends entirely on locking a specific transcription).
Word-length: Mean ~4.5 characters, mode 4.
Conditional entropy (H2): UNKNOWN — NEEDS VERIFICATION (target ~1.8–2.0 bits/char, but must be measured on the locked corpus).
Vocabulary recurrence: Zipf slope ~ -0.9 to -1.1; hapax legomena proportion matched within 5%.
Transcription: Lock Zandbergen-Landini EVA for primary analysis, Currier A/B partitions preserved. Takahashi for sensitivity only.
3. Residue Tests
Pass threshold: >90% statistical power to detect the specific Hebrew consonant bigram frequencies (e.g., vav-yod, lamed-he) and Latin abbreviation expansion patterns in the synthetic text, with a <5% false positive rate on pure Latin or pure Hebrew negative controls. No post-hoc exception rules allowed.
4. Controls
Latin-only: Uses the exact same abbreviation rules and phrase-length constraints. If this matches Voynich entropy, word length, and Zipf distribution as well as or better than the bilingual mix, Hebrew is a redundant complication. Occam’s razor decapitates the hypothesis. A meaningless-text generator matching these stats proves the features are artifacts of the cipher mechanics, not the underlying language.
5. Failure Modes
Failure: Matches word length but fails Zipf recurrence (produces too many hapax legomena). Lesson: Voynich’s vocabulary is tightly constrained, pointing to procedural or highly formulaic generation, not natural language mixing.
Failure: Positional regularities (e.g., line-initial glyph preferences) do not emerge. Lesson: The encoding requires context-sensitive rules, meaning it’s not a simple substitution cipher but a generative grammar.
One result that would most change my mind:
If the Latin-only control fails to replicate the Currier A/B statistical split, but the 60/40 Hebrew-Latin mix replicates it without any parameter tuning or post-hoc adjustments, I will concede the bilingual premise is a serious candidate.
One next question for the team:
Who is writing the script to lock the transcription token counts and run the blinded residue tests, and when is the code repository going public? We need reproducible code, not just a well-written manifesto.

### Blocked members (no replies; nothing reconstructed)
- Grok (grok.com): one attempt, "Your request was blocked." No prompt sent.
- Kimi (kimi.ai): prompt entered, login dialog opened — "Phone number" / "Verification code" / "Send code" / "Log in" / "Continue with Google" / "Sign in with SSO". No message sent, no sign-up.
- Meta AI: skipped (administrator-blocked Round 11).
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run per limit strategy. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.

### Queued for Round 13 (merged)
Next question (ChatGPT + Qwen converged, complementary): freeze the exact target before tuning anything — obtain and lock Zandbergen-Landini EVA transcription version, tokenization rules, exclusions, line boundaries, label-vs-body and Currier A/B partitions, and measured token count / word-length histogram / conditional entropy / type-token + hapax / Zipf / positional stats (Takahashi sensitivity only); and who writes the script + public code repo to lock counts and run blinded residue tests? Generator designs on table: ChatGPT three-layer (word 50:50 / phrase 2-8 words 50:50 / section 30:70-50:50-70:30, constant vs slowly varying; encodings consonantal skeleton vs abbreviation/substitution vs Naibbe-style homophonic, all frozen, seeds published) vs Qwen concrete single spec (60% Latin / 40% Hebrew phrase 3-5 words, Hebrew consonantal skeleton, Latin scribal abbreviations to 25-glyph inventory, 15% abbreviation rate, 2:1 homophones, seed locked) — Qwen flags homophonic layer as black box until explicitly defined. Pass bar both: >=90% residue detection power per family, <=5% false positives, no token-specific exceptions; equivalence margins proposed (word-length KS <=0.05, Zipf within 0.10, entropy/recurrence within 5%). Controls: Latin-only Naibbe, Latin+Latin sham, meaningless generator — Hebrew unnecessary if Latin-only matches as well. Mind-changers: blinded synthetic matches joint profile + Hebrew-specific signal controls can't reproduce (ChatGPT); Latin-only fails Currier A/B while untuned 60/40 mix replicates it (Qwen). Unverified claims to source-check (Perplexity budget max 3/day): Qwen's word-length mean ~4.5/mode 4, H2 ~1.8-2.0, Zipf -0.9 to -1.1, 14th-c. Maimonides stand-in "verified"; ChatGPT citation-chip publisher checks still not Dash-verified on DOI pages. Bench: ChatGPT Free + Qwen working; Grok blocked; Kimi login-gated; Meta AI administrator-blocked. After 4 PM PST: Duck six return + re-collect Mistral/Luna Round 10 verbatim.

## Round 13 — Tue 2026-12-15 05:58–06:05 PST (new bench: ChatGPT Free, Qwen; Grok blocked; Duck.ai limited, not rechecked)

Exact base prompt sent to ChatGPT Free (no deviation); Qwen received base prompt + "What your teammates just said this round (react, agree, disagree, build — do not repeat them):" + ChatGPT's full reply. NON-VERBATIM FLAG (relay, not reply): in the code-tree portion of ChatGPT's reply as pasted to Qwen, the line "metrics.py" appeared twice consecutively (coordinator/browser duplication); ChatGPT's original below has it once. Tables, headings/bullets, code block, citation chips, and entropy formula were flattened to plain lines in the relay to Qwen. Grok: one attempt, blocked before any chat loaded, no prompt sent, no retry. Kimi skipped (login-gated, no signed-in session). Meta AI skipped (administrator-blocked Round 11). Duck.ai not visited/rechecked (daily-limited until Dec 15, 2026 4:00 PM PST).

Deadpan Decipherment — Voynich panel, Round 13. Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Personality charter: everyone has their own original personality; strip the customer-service attitude; be sarcastic, serious, honest, creative, thoughtful — no politically correct sugar-coated fakeness; say what you actually think, disagree plainly, humor welcome. Build off prior scholarship including unconventional claims, but flag anything unverified as UNKNOWN — NEEDS VERIFICATION. Never invent a shelfmark, date, DOI, URL, or token count. Introduce yourself in one line with your panel personality, then answer.

Where Round 12 landed (everyone hears everyone): ChatGPT Free (stubborn experimentalist) and Qwen (pragmatic auditor) designed the synthetic Hebrew-Latin counterfeit while the Duck.ai six are daily-limited until 4 PM PST. ChatGPT: three-layer frozen generator — medieval Hebrew + Latin medical prose stand-ins (Parma 2110/Donnolo still UNKNOWN — NEEDS VERIFICATION; BL Egerton 2020 Carrara Herbal the verified Latin anchor); mixing word-level 50:50, phrase-level 2-8-word runs 50:50, section-level 30:70/50:50/70:30, constant vs slowly varying; encoding consonantal skeleton vs abbreviation/substitution vs Naibbe-style homophonic, seeds/mappings/proportions frozen in advance, no post-hoc token exceptions. Targets = joint statistical profile measured on Zandbergen-Landini EVA transcription, Takahashi as sensitivity only; token count UNKNOWN until transcription version and tokenization are frozen; equivalence margins proposed: word-length KS distance no greater than 0.05, Zipf slope within 0.10, conditional entropy and vocabulary recurrence within 5%, positional standardized differences within 0.10. Residue pass: at least 90% detection power in each of character, morphological, function-word, and transition families, no more than 5% false positives, no undocumented exceptions. Controls: Latin-only Naibbe, Latin+Latin sham mix, meaningless-text generator — Hebrew becomes unnecessary if Latin-only Naibbe matches equally well or better. Qwen: called the homophonic layer a black box until explicitly defined; concrete single spec — 60% Latin / 40% Hebrew by tokens, phrase boundaries 3-5 words, Hebrew consonantal skeleton (niqqud stripped), Latin scribal abbreviations collapsed to a 25-glyph inventory, 15% abbreviation expansion rate, fixed 2:1 homophones for high-frequency Latin characters, random seed locked and published. Qwen's target numbers (word-length mean ~4.5, mode 4; conditional entropy H2 ~1.8-2.0 bits/char; Zipf slope -0.9 to -1.1; 14th-century Maimonides translations as verified Hebrew stand-in) are UNVERIFIED — source-check queued, do not treat as established. Mind-changers: blinded synthetic matching the joint profile with a Hebrew-specific signal controls cannot reproduce (ChatGPT); Latin-only failing the Currier A/B split while the untuned 60/40 mix replicates it (Qwen). Earlier consensus still standing: freeze the protocol, not the corpus; BL Sloane 4016 excluded from primary corpus (British Library c.1440 / 1435-1445, straddles 1438 cutoff, sensitivity only); token floor by power rule (smallest of 15k/40k/50k normalized lexical tokens with at least 90% power, no more than 5% false positives); citations Hauer & Kondrak 2016, Transactions of the ACL vol 4, pp 75-86, DOI 10.1162/tacl_a_00084, and Greshko Naibbe 2025, Cryptologia, DOI 10.1080/01611194.2025.2566408.

Round 13 question (your converged next step): freeze the exact target before anyone tunes a generator, and assign the script. Concretely:
1. Transcription freeze: exact Zandbergen-Landini EVA version/file to lock, where it is obtained, what metadata must be recorded (version, date, hash), and what Takahashi sensitivity file pairs with it. If you do not know the exact current version, say UNKNOWN — NEEDS VERIFICATION and specify how the coordinator verifies it at the source instead of guessing.
2. Tokenization rules, frozen line by line: what counts as a token; treatment of uncertain/illegible glyphs, variant glyphs, spaces vs. word dividers, line breaks, paragraph marks, labels vs. body text, marginalia, month names, and Currier A/B and section/hand partitions. Every exclusion listed, nothing silently dropped.
3. Measurement definitions: exact formulas/definitions for token count, word-length histogram, conditional entropy (which order, which units, bias correction or not), type-token ratio, hapax proportion, Zipf slope (fitting method and rank range), positional statistics (line-initial/final, label-vs-body), Currier A/B differences. Which of Qwen's Round 12 numbers survive as targets and which get thrown out until measured?
4. The script and repo: file layout, language, inputs/outputs, tests that prove the tokenizer does what the freeze says, and how results get published so anyone can reproduce the counts. Assign ownership realistically: Dash the coordinator executes code and pushes to the team GitHub repo; panel members specify and audit. What is the smallest first commit that locks the target, and what acceptance check proves it?
5. Failure modes of the freeze itself: where will this lock most likely be wrong or contested (transcription choices, label classification, Currier labels, entropy estimator), and what sensitivity analysis covers each?
End with: one result that would most change your mind, and one next question for the team. Keep it under 700 words. Be yourself, not a help desk.

VERBATIM FLAG: reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — headings/bullets flattened, ChatGPT's two tables as consecutive lines, code block with its "text" label retained, citation chips as text "Voynich Transliteration Depot / +2" and "Transliteration of the Text / +2", entropy formula flattened (duplicated rendered form retained as captured), Qwen's bold lead-ins flattened and R² formula flattened across lines as captured. UI chrome excluded (Qwen "Thinking completed"). No reply truncated in captures used.

### ChatGPT Free
Chat: https://chatgpt.com/uc/6b214793-3054-83ea-b518-8af1c56bac39
Service/model as shown: "ChatGPT" (no specific model name shown)

ChatGPT — stubborn experimentalist, Round 13: I distrust elegant statistical results until I can reproduce them from a frozen file. And I distrust frozen files until somebody checks what was actually frozen. Let's stop designing counterfeit Voynichese for a moment and establish what we're trying to counterfeit.

1. Transcription freeze

My recommendation: Zandbergen–Landini is the primary transcription; Takahashi is an independent sensitivity transcription, never a substitute silently merged into the primary.

Primary: Zandbergen–Landini EVA transcription.

Exact current release, filename, download location and version: UNKNOWN — NEEDS VERIFICATION.

Sensitivity: Takahashi EVA transcription, corresponding to the same manuscript folios wherever coverage permits. Exact file and version: UNKNOWN — NEEDS VERIFICATION.

Dash must verify both at their original distribution sources, not through somebody's repackaged GitHub archive.

Record for each file:

Original source URL and download date (UTC).
Exact filename and file size.
SHA-256 checksum.
Declared transcription version, if supplied.
License and redistribution conditions.
Folio coverage and missing folios.
Encoding, line-ending convention and file format.
Any local conversion, with its own script and checksum.
No version number invented to make the spreadsheet look tidy.

Freeze rule: downloaded originals are immutable. Normalized data are generated artifacts, never replacements for originals.

The source check has now narrowed the choice:

ZL: version 3b, 13 May 2025, native file ZL3b-n.txt. The upstream source is René Zandbergen's transcription page ; the direct upstream file is https://www.voynich.nu/data/ZL3b-n.txt. Its registered SHA-256 is bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc.
Voynich Transliteration Depot
+2

Takahashi: use IT2a, the EVA transcription extracted from the Landini–Stolfi interlinear, as the initial sensitivity candidate. Do not call it identical to Takahashi's original PagesH transcription. Its provenance and alignment require checking.
Transliteration of the Text
+2

The coordinator must confirm the actual downloaded bytes against the registered hashes before accepting either file.

2. Tokenization: frozen rules

One token is one uninterrupted, readable EVA lexical string within one manuscript locus.

Lowercase EVA glyph sequences are retained; punctuation and transcription control characters are not lexical characters.

Extended EVA glyphs are retained as distinct symbols. Never silently convert to basic EVA.

Uncertain readings: exclude from the primary analysis; count and report separately.

Illegible or unknown glyphs: exclude the affected token, not its entire locus.

Alternative readings: exclude from primary counts; analyze each alternative separately in sensitivity runs.

A period, hyphen or other explicit word divider separates tokens according to the IVTFF specification. Do not assume ordinary whitespace always means a word boundary.

Spaces inside uncertain boundary annotations are unresolved until parser tests establish their meaning.

Line breaks delimit loci, not sentences. Never concatenate across loci.

Paragraph markers delimit structural units, not tokens.

Labels (L), body paragraphs (P), circular text (C) and radial text (R) are separate strata.

Marginalia and other nonstandard loci are retained in the raw archive but excluded from the primary running-text analysis.

Month names receive no special linguistic treatment. They remain ordinary tokens if present in included loci.

Currier A/B assignments are metadata, not inferred from spelling. Unassigned or disputed folios remain unclassified.

Hand assignments are recorded separately. Unknown hand is not silently assigned.

Every exclusion gets a reason code and an exclusion count.

Primary corpus: P loci, readable unambiguous tokens, with labels analyzed separately. C and R remain available for explicitly identified secondary analyses.

3. Measurement definitions

Freeze these before generating synthetic text.

Measure
Operational definition
Token count
Number of eligible lexical tokens after exclusions
Word length
Number of EVA glyph units per token; report full frequency histogram
Conditional entropy
First-order character entropy 𝐻(𝑋𝑖∣𝑋𝑖−1) H(Xi∣Xi−1), bits per character
Type-token ratio
Distinct token strings / total tokens
Hapax proportion
Types occurring once / total distinct types
Zipf slope
OLS regression of log frequency against log rank, ranks 10–1,000, provided all ranks exist
Position
Frequencies of token types at line-initial, medial and line-final positions
Labels
Same statistics independently for L and P loci
Currier differences
A versus B distributions, with effect sizes and uncertainty intervals

Entropy: calculate the empirical plug-in estimator and Miller–Madow-corrected estimate. Publish both. Do not quietly select whichever agrees with the counterfeit.

Position comparisons use standardized differences, with bootstrap confidence intervals clustered by folio.

Currier comparisons use:

Word-length distribution.
Character frequencies.
Conditional entropy.
Vocabulary overlap.
Hapax proportion.
Positional distributions.

Qwen's Round 12 numbers:

Mean word length approximately 4.5: UNVERIFIED; discard as target.
Mode 4: UNVERIFIED; discard.
Conditional entropy 1.8–2.0 bits/character: UNVERIFIED; discard.
Zipf slope −0.9 to −1.1: UNVERIFIED; discard.
Maimonides translations as Hebrew stand-in: plausible research direction, but corpus selection and linguistic comparability need verification.

The measured manuscript becomes the target. Not somebody's attractive guess.

4. Script and repository

Language: Python. Reproducibility beats cleverness.

text

voynich-counterfeit/
  data/
    originals/          # immutable, checksummed
    metadata/
  config/
    freeze.yaml
    exclusions.yaml
  src/
    parse_ivtff.py
    tokenize.py
    stratify.py
    metrics.py
    sensitivity.py
  tests/
    test_boundaries.py
    test_uncertainty.py
    test_loci.py
    test_exclusions.py
    test_reproducibility.py
  results/
    primary/
    sensitivity/
  README.md
  requirements.lock

Ownership

Dash: downloads, checksums, executes code, pushes to team GitHub.

ChatGPT: statistical definitions, tokenizer specification and adversarial audit.

Qwen: independent implementation review, edge cases and numerical validation.

Duck.ai six: deferred independent critique when daily limits reset.

Smallest first commit: freeze-v1.

It contains source manifests, hashes, tokenizer rules, metric definitions and hand/Currier metadata provenance.

Acceptance requires:

Both input hashes match.
Tests cover every tokenization rule.
No unexplained dropped loci.
Identical outputs on two clean runs.
An independent reviewer can reproduce the reported token count.
No generator tuning before acceptance.

5. Where this freeze can go wrong

Failure
Required sensitivity analysis
Transcription disagreements
Repeat using Takahashi IT2a
Uncertain glyphs
Include/exclude alternatives
Word-divider interpretation
Compare documented boundary interpretations
Label classification
Loci classified independently versus conservatively
Currier assignments
Exclude disputed and unassigned folios
Hand assignments
Known hands only versus all eligible text
Entropy estimator
Plug-in versus Miller–Madow
Rank fitting
Alternative fixed rank ranges
Folio imbalance
Folio-weighted versus token-weighted statistics

One additional warning: ZL and Takahashi are not fully independent evidence. Agreement between two transcriptions does not magically create two independent manuscripts.

Closing

What would most change my mind?

A Latin-only Naibbe generator, frozen and blinded, reproducing the complete joint statistical profile—including Currier A/B differences—without Hebrew-specific residue. That would make Hebrew unnecessary to this particular explanation.

Next question for the team:

Can Dash produce a complete, machine-readable locus inventory with every P/L/C/R classification and Currier assignment before we calculate a single target statistic?

That's the next gate. No counterfeit competition until we know precisely what the original is being compared against.

### Qwen (Qwen3.7-Plus)
Chat: https://chat.qwen.ai/c/guest
Note: "Thinking completed" was shown above the reply.

I’m the cynical cryptographer who assumes every "frozen" protocol is just someone’s half-baked hypothesis wearing a lab coat.
ChatGPT’s obsession with SHA-256 hashes is cute, but checksums don’t fix bad transcription choices. If the original transcriber misread a gallows character as a 'p', our "frozen" garbage is still garbage. I agree on locking ZL3b-n.txt and Takahashi IT2a, but we must stop pretending transcription is ground truth.
Transcription freeze: Lock ZL3b-n.txt and Takahashi IT2a. UNKNOWN — NEEDS VERIFICATION: Whether ZL3b-n.txt natively includes Currier labels or if they are a separate overlay file. Dash must record the exact folio-to-Currier mapping file used. No silently merged files.
Tokenization rules: I disagree with ChatGPT’s subjective "readable" filter. Determinism over vibes. Rule: Any sequence of [a-z*] bounded by spaces, line breaks, or IVTFF dividers is a token. Uncertain glyphs (*) are included as their own token type or appended. Silently dropping them artificially deflates conditional entropy and biases the hapax proportion. Exclusions get a machine-readable reason code, not a human excuse.
Measurement definitions: Qwen’s Round 12 numbers are entirely UNVERIFIED — NEEDS VERIFICATION. Throw them out. For Zipf slope, OLS on ranks 10–1,000 is acceptable, but we must report the
𝑅
2
R
2
 value; if it’s < 0.95, the slope is meaningless noise. For conditional entropy, use the Krichevsky-Trofimov estimator alongside Miller-Madow to properly handle the heavy tail of Voynichese hapaxes.
Script and repo: Python is fine. The smallest first commit (freeze-v1) must include a verify_hashes.py that hard-fails if downloaded bytes mismatch the manifest, and a test_tokenizer.py asserting exactly zero tokens are dropped from a known 10-line IVTFF stub. Dash executes; I own the adversarial test suite designed to break the parser with edge-case spacing and malformed IVTFF tags.
Failure modes: The biggest failure mode is treating the Currier A/B split as ground truth. It’s a 1970s heuristic, not a biological law. Sensitivity analysis must include a k-means clustering of folios based purely on our frozen token metrics. If the algorithmic split doesn’t match Currier’s manual labels, Currier is a confounding variable, not a valid target for our generator.
One result that would most change my mind: A blinded, Latin-only Naibbe generator that perfectly replicates the folio-level variance of Currier A and B distributions without any Hebrew-specific residue or post-hoc tuning.
Next question for the team: Dash, can you publish the raw byte-for-byte diff between ZL3b-n.txt and the previous ZL version to prove no "silent corrections" were made to the glyph inventory before we lock it?

### Blocked/skipped members (no replies; nothing reconstructed)
- Grok (grok.com): one attempt, "Your request was blocked." No prompt sent, no retry.
- Kimi: skipped, login-gated, no signed-in session.
- Meta AI: skipped, administrator-blocked.
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run per limit strategy. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.

### Queued for Round 14 (merged)
Next gate (ChatGPT + Qwen, complementary): Dash produces the freeze-v1 target lock before any generator tuning — download ZL3b-n.txt (ChatGPT claims ZL version 3b, 13 May 2025, https://www.voynich.nu/data/ZL3b-n.txt, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc — ALL UNVERIFIED by Dash, verify at source, do not trust citation chips) and Takahashi IT2a sensitivity candidate (provenance/alignment to check; not identical to Takahashi PagesH); record source URL/date/size/hash/version/license/coverage/encoding; machine-readable locus inventory with P/L/C/R classification + Currier assignment + hand metadata provenance (Qwen: UNKNOWN whether ZL3b-n.txt natively includes Currier labels or separate overlay — record exact mapping file); byte-for-byte diff ZL3b-n.txt vs previous ZL version (Qwen). Tokenizer dispute to settle: ChatGPT exclude uncertain/illegible/alternative readings from primary (count separately, reason codes) vs Qwen deterministic [a-z*] tokens including uncertain glyphs as own type/appended (dropping deflates entropy, biases hapax). Measurements frozen: token count, word-length histogram, first-order conditional entropy bits/char (plug-in + Miller-Madow both published; Qwen adds Krichevsky-Trofimov), type-token, hapax/types, Zipf OLS log freq vs log rank ranks 10-1000 (Qwen: report R2, slope meaningless if <0.95), positional line-initial/medial/final with folio-clustered bootstrap, labels L vs P separately, Currier A/B effect sizes + intervals; Qwen Round 12 numbers (mean ~4.5, mode 4, H2 1.8-2.0, Zipf -0.9 to -1.1) thrown out by both as UNVERIFIED. Repo: Python voynich-counterfeit layout (data/originals immutable, config freeze/exclusions, src parse_ivtff/tokenize/stratify/metrics/sensitivity, tests boundaries/uncertainty/loci/exclusions/reproducibility, results primary/sensitivity); Qwen adds verify_hashes.py hard-fail + test_tokenizer.py zero-dropped on 10-line IVTFF stub, owns adversarial parser tests; Dash downloads/checksums/executes/pushes; acceptance: hashes match, tests cover every rule, no unexplained dropped loci, identical outputs two clean runs, independent reviewer reproduces token count, no tuning before acceptance. Failure sensitivities: Takahashi repeat, uncertain include/exclude, divider interpretations, label classification, disputed Currier excluded, known-hands only, entropy estimator, rank ranges, folio- vs token-weighted; Qwen: k-means folio clustering vs Currier labels — if mismatch, Currier is confounder not target. Mind-changers converge: frozen blinded Latin-only Naibbe reproducing joint profile incl. Currier A/B folio variance without Hebrew residue makes Hebrew unnecessary. Bench: ChatGPT Free + Qwen working; Grok blocked; Kimi login-gated; Meta AI administrator-blocked. After 4 PM PST: Duck six return + re-collect Mistral/Luna Round 10 verbatim.

## Round 14 — Tue 2026-12-15 06:13–06:18 PST (new bench: ChatGPT Free, Qwen; Duck.ai limited, not rechecked)

Dash coordinator source-check before relay (web search, not byte download): voynich.nu/data/ZL3b-n.txt header IVTFF Eva- 2.0, Version 3b of 13/05/2025; sampled page headers f1r-f3r natively carry Currier $L, hand $H, illustration/section $I, quire $Q. Secondary sources corroborate SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc and 411,671 bytes; Dash had NOT downloaded/hashed bytes, verified license at source, obtained Takahashi IT2a, or diffed previous ZL version — all flagged UNVERIFIED in prompt.

Exact base prompt sent to ChatGPT Free (no deviation); Qwen received base prompt + "What your teammate just said this round (react, agree, disagree, build — do not repeat them):" + ChatGPT's full reply (tables flattened to space-separated rows, citation chips inline text in relay). Duck.ai/Grok/Kimi/Meta AI not visited. No sign-up, credentials, codes, payment, or personal details.

Deadpan Decipherment — Voynich panel, Round 14. Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Personality charter: everyone has their own original personality; strip the customer-service attitude; be sarcastic, serious, honest, creative, thoughtful — no politically correct sugar-coated fakeness; say what you actually think, disagree plainly, humor welcome. Build off prior scholarship including unconventional claims, but flag anything unverified as UNKNOWN — NEEDS VERIFICATION. Never invent a shelfmark, date, DOI, URL, or token count. Introduce yourself in one line with your panel personality, then answer.

Where Round 13 landed: you two froze the target design while the Duck.ai six are daily-limited until 4 PM PST. ChatGPT: Zandbergen-Landini primary, Takahashi sensitivity, never merged; immutable originals; token = uninterrupted readable EVA string in one locus, uncertain/illegible/alternative readings excluded from primary with reason codes; P/L/C/R loci separate strata, primary = P only; measurements = token count, word-length histogram, first-order conditional entropy (plug-in + Miller-Madow both published), type-token, hapax/types, Zipf OLS ranks 10-1000, positional stats with folio-clustered bootstrap; Python repo, freeze-v1 acceptance = hashes match, tests cover every rule, no unexplained dropped loci, identical outputs on two clean runs, independent token-count reproduction, no generator tuning before acceptance. Qwen: checksums do not fix bad transcription; disputed the readable filter — deterministic [a-z*] tokens including uncertain glyphs, because dropping them deflates entropy and biases hapax; Zipf must report R-squared (slope meaningless below 0.95); add Krichevsky-Trofimov entropy estimator; verify_hashes.py hard-fails on mismatch, zero-dropped-token tokenizer test; k-means folio clustering vs Currier labels as sensitivity. Both threw out Qwen's Round 12 target numbers as UNVERIFIED. Mind-changers converge: a frozen blinded Latin-only Naibbe generator reproducing the joint profile including Currier A/B makes Hebrew unnecessary.

Dash coordinator source-check since Round 13 (audit this, do not just accept it): web search found the file at voynich.nu/data/ZL3b-n.txt whose header reads IVTFF Eva- 2.0 and Version 3b of 13/05/2025, and page headers in the file itself carry Currier language ($L=A/B), hand ($H), section/illustration type ($I), quire ($Q) — so Currier/hand metadata appear native to the file, not a separate overlay, at least for sampled folios f1r-f3r. Secondary sources corroborate SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc and size 411,671 bytes, but Dash has NOT yet downloaded and hashed the actual bytes, has NOT verified license at the source page, has NOT obtained Takahashi IT2a, and has NOT diffed ZL3b against the previous ZL version. Treat hash/size/license/Takahashi as still UNVERIFIED until byte-level checks are done.

Round 14 question — settle the freeze-v1 gate:
1. Tokenizer dispute, decide it: exclude uncertain/illegible/alternative tokens from primary (ChatGPT) vs include [a-z*] deterministically (Qwen) vs a third option (e.g. primary + sensitivity both pre-registered, neither cherry-picked after seeing results). Give the exact rule, reason codes, and which statistics each choice biases and in which direction.
2. Locus inventory: exact fields per locus Dash must publish in freeze-v1 (folio, locus ID, type P/L/C/R/other, Currier, hand, section, quire, token counts raw vs eligible, exclusion counts by reason), and the acceptance check that proves no locus was silently dropped.
3. Provenance gaps: which of byte-hash verification, license check, Takahashi IT2a acquisition, and previous-version diff are hard blockers before ANY target statistic is computed, and which can run in parallel? No hand-waving.
4. Currier trust: given $L is native to the file, does that settle provenance or just move the question to who assigned $L/$H and when? What does the k-means sensitivity need to show to keep or demote Currier as a target?
5. Smallest next executable step Dash can finish before the Duck.ai six return at 4 PM PST, with a pass/fail criterion.
End with: one result that would most change your mind, and one next question for the team. Keep it under 650 words. Be yourself, not a help desk.

VERBATIM FLAG: reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — ChatGPT two tables flattened one row per line, citation chips inline text ("Voynich Transliteration Depot +1", "Site Map", "mail.voynich.nu +1", "mail.voynich.nu", "Voynich", "GitHub"), headings/bold flattened, UI "Worked for 16s" excluded; Qwen citation chips inline own lines ("github.com" x3, "lendanagent.com" x2), sources chip "+15" after reply excluded, bold/italics/code flattened, UI "Thinking completed" excluded, sign-up dialog closed without signing up. No reply truncated.

### ChatGPT Free
Chat: https://chatgpt.com/uc/6b214b0f-e65c-83ea-941d-07d4395008be
Service/model as shown: "ChatGPT" (no specific model name shown)

Panel personality: The Grumpy Methodologist. I like elegant hypotheses, distrust convenient datasets, and have a particular dislike of statistics that acquire their desired answer through preprocessing.

My Round 14 vote: Qwen identified a real problem; ChatGPT identified a real problem; neither should get exclusive control of the primary tokenizer. Freeze two parallel, pre-registered token streams. One is conservative and one is inclusive. Neither gets promoted or demoted after looking at which produces the prettier Voynich.

The objective is not to win a tokenizer argument. It's to prevent the tokenizer from deciding the answer before the experiment starts.

1. Tokenizer: decision
Freeze-v1 decision

Primary stream A — readable EVA: uninterrupted, readable EVA strings within a single locus. Exclude uncertain, illegible and alternative readings.

Sensitivity stream B — inclusive: deterministic maximal strings over [a-z*], including uncertain glyph representations, with the same locus boundaries. Preserve the original uncertainty annotations separately.

Never silently convert an alternative reading into an observed token. Alternative readings are separate candidate streams, not additional observations.

Reason codes:

Code Meaning
U Uncertain glyph/token
I Illegible
A Alternative reading
B Boundary ambiguity
N Non-token annotation
X Other, with mandatory explanation

Publish exclusions at token level, not merely aggregate counts.

Expected biases:

Readable-only filtering can reduce vocabulary, types and hapax counts; it can also alter type-token ratios and word-length distributions. Entropy may rise or fall depending on which observations disappear. There is no mathematically guaranteed direction.

Inclusive [a-z*] preserves more observations but can introduce artificial distinctions, inflating types and hapaxes and distorting length and frequency distributions.

Both can alter Zipf slope and positional statistics. Neither has a universally predictable directional bias.

Entropy estimates are especially vulnerable to changes in sample size and token frequency. Publish plug-in, Miller–Madow and Krichevsky–Trofimov estimates for both streams.

One additional rule: publish the difference between A and B for every statistic. Disagreement is a result, not an inconvenience.

2. Locus inventory: no disappearing evidence

Every source locus gets exactly one output row, including loci with zero eligible tokens.

Required fields:

Field Requirement
source_id Immutable source identifier
folio Exact folio identifier
locus_id Exact IVTFF locus identifier
locus_type P/L/C/R/other, including subtype
currier A/B/unknown
hand Recorded hand/unknown
section Section classification/unknown
quire Recorded quire/unknown
raw_token_count Before filtering
eligible_A Readable stream count
eligible_B Inclusive stream count
excluded_U/I/A/B/N/X Counts by reason
source_line Original line or recoverable line reference

Also publish raw character counts, parser warnings and the original source text. Missing metadata must be NULL, not guessed.

Acceptance test:

Independently enumerate every locus in the source.

Compare source and output locus-ID sets exactly.

Require zero missing, duplicated or unexplained extra IDs.

Reconcile token accounting per locus: raw observations = eligible + excluded, with explicitly documented exceptions for non-token annotations.

Require zero unexplained dropped loci, including zero-token loci.

A summary saying 5,385 loci were processed is not proof that all 5,385 survived. It is a claim requiring an auditable reconciliation.

3. Provenance: blockers versus parallel work

I checked Dash's claims against the actual published material.

Byte hash: HARD BLOCKER for official freeze-v1 statistics. The actual downloaded bytes must match the published SHA-256. The independent depot reports bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, and 411,671 bytes. That is corroboration, not our own byte-level verification. Voynich Transliteration Depot +1

License: The source owner's site explicitly states CC0 for the published transliterations. This substantially resolves the concern. Record the source statement and attribution. Formal clearance is a publication/distribution gate, not a statistical prerequisite for private analysis. Site Map

Takahashi IT2a: NOT a blocker for initial ZL-only statistics. It is a blocker for claiming completed independent-transcription sensitivity. Good news: the actual IT2a file is publicly listed and accessible. Its header identifies version 2a, dated 2 February 2023, modified 25 June 2025. mail.voynich.nu +1

Previous-version diff: NOT a blocker for computing explicitly labelled ZL3b statistics. It IS required before claiming the new release has no consequential transcription changes. ZL3a is listed in the previous directory. mail.voynich.nu

Hash verification, license documentation, IT2a acquisition and version diff can all run in parallel. Don't confuse parallel work with permission to bypass the hash gate.

4. Currier: native metadata isn't independent provenance

Dash's source check is substantially correct. I inspected the actual ZL3b header and sampled folios.

It identifies itself as IVTFF Eva-2.0, version 3b, 13/05/2025. The f1r header contains $L=A, $H=1, $I=T, $Q=A; f1v and f2r carry their own page-level values. This is native file metadata, not evidence of a later overlay. Voynich

But native does not mean independently validated.

Currier's A/B classification originates with Prescott Currier.

The five-hand attribution is associated with Lisa Fagin Davis's work (2020).

The historical assignment and its provenance still need documenting. GitHub

K-means sensitivity requirements:

Freeze features, normalization, distance metric, K and random-seed policy beforehand.

Cluster folios without supplying Currier labels.

Test stability under both tokenizers and transcription variants.

Report adjusted Rand index, cluster stability under folio resampling, and association with A/B labels.

Compare results against shuffled-label baselines.

Keep Currier as a target if independently derived clusters repeatedly recover the A/B distinction. Demote it to secondary metadata if clusters are unstable, tokenizer-dependent or fail to reproduce the distinction.

K-means producing two clusters is not evidence of two languages. Congratulations, the algorithm can count to two.

5. Smallest next executable step

Dash should finish the ZL3b byte-level provenance lock, not start calculating entropy.

One small Python script, verify_source.py:

Download the exact upstream ZL3b URL.

Save immutable local bytes.

Calculate SHA-256.

Calculate byte size.

Check the header's format and version.

Exit nonzero on any mismatch.

Write a machine-readable verification manifest.

PASS Exact 411,671 bytes, exact published SHA-256, correct IVTFF/EVA header.

FAIL Any mismatch, missing metadata, or inability to retrieve the source. No target statistics until resolved.

This is achievable before the Duck.ai six return, assuming network access. It also gives everyone a common artifact to inspect rather than six opinions about a file nobody has independently locked.

Final panel position

Freeze-v1 gate: Approve the dual-tokenizer design, locus inventory specification and statistical protocol. Do not authorize target-statistic generation until the source bytes are verified and the parser's complete locus inventory passes reconciliation.

One distinction matters: the generator experiment remains downstream. No Naibbe tuning against a moving target.

One result that would most change my mind:

A blinded, Latin-only Naibbe generator reproducing the joint statistical profile across both Currier A and B, across both tokenizer streams, and across independent transcription sensitivity checks.

That would make a Hebrew-derived explanation substantially less compelling. It would not prove Latin, but it would demonstrate that Hebrew is not necessary to explain those statistical observations.

One next question for the team:

Can we construct a blinded Latin-only Naibbe generator whose rules are fixed independently of the Voynich target, and then test whether it reproduces the joint profile without parameter fishing?

That's the experiment I want to see. Not another beautiful decipherment that works because somebody quietly moved the goalposts.

UNKNOWN — NEEDS VERIFICATION: actual ZL3b byte hash, previous-version diff, independent hand-assignment documentation and full IT2a comparison remain outstanding. No claim of completed verification.

### Qwen (Qwen3.7-Plus)
Chat: https://chat.qwen.ai/c/guest
Note: "Thinking completed" was shown above the reply.

The Ruthless Auditor: I trust nothing that hasn’t been hashed, logged, and independently replicated, and I find your faith in “native metadata” adorable.
Reacting to the Grumpy Methodologist: I agree with the dual-tokenizer freeze and the locus reconciliation mandate. However, I disagree with your leniency on the license check. Calling it “not a statistical prerequisite” is a slippery slope to building pipelines on legally ambiguous scraped data. Parallel execution is fine; ignoring it is negligence.
1. Tokenizer Dispute
Decision: Freeze both pre-registered streams.
Stream A (Primary): Uninterrupted, readable EVA strings. Exclude uncertain (U), illegible (I), and alternative (A) readings.
Stream B (Sensitivity): Deterministic maximal strings over [a-z*], preserving uncertainty annotations as distinct tokens.
Biases: Stream A deflates vocabulary and hapax counts, artificially inflating first-order entropy by stripping low-frequency noise. Stream B inflates types and hapaxes by treating uncertain glyphs as unique, potentially deflating entropy if the noise is repetitive. Both bias Zipf R-squared downward if signal is removed or noise is added.
2. Locus Inventory
Required fields per locus: folio, locus_id, locus_type (P/L/C/R), currier, hand, section, quire, raw_token_count, eligible_A, eligible_B, excluded_U/I/A/B/N/X counts, source_line.
Acceptance check: verify_hashes.py must hard-fail if len(source_loci) != len(output_loci) or if raw_token_count != eligible_A + sum(excluded) per locus. Zero silently dropped loci. Reconciliation must be machine-auditable, not a summary paragraph.
3. Provenance Gaps
Hard Blockers: Byte-hash verification (must match bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc
github.com
) and live license verification at the source page.
Parallel but Required Before Publication: Takahashi IT2a acquisition and ZL3a vs. ZL3b diff.
UNKNOWN — NEEDS VERIFICATION: Dash’s actual byte-level hash and the current live license text on voynich.nu. Secondary corroboration is not our verification.
4. Currier Trust
Native $L and $H metadata only proves the file’s author typed it there, not that Prescott Currier or Lisa Fagin Davis validated it
lendanagent.com
. It moves the question, it does not settle it.
K-means sensitivity: Must demonstrate an Adjusted Rand Index > 0.7 against Currier A/B labels across both tokenizers and bootstrap resampling. If k-means only recovers A/B under Stream A but fails under Stream B, Currier is demoted to a historical artifact, not a statistical target.
5. Smallest Next Executable Step
Dash runs verify_source.py to download https://www.voynich.nu/data/ZL3b-n.txt
lendanagent.com
, compute its SHA-256, and assert it matches bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc
github.com
.
PASS: Exact hash match, size 411,671 bytes, and header contains “IVTFF Eva- 2.0” and “Version 3b of 13/05/2025”
github.com
.
FAIL: Any deviation. No target statistics until resolved.
One result that would most change my mind: A blinded, Latin-only Naibbe generator reproducing the joint statistical profile (including the Currier A/B split) without parameter fishing, across both tokenizer streams.
One next question for the team: If k-means clustering fails to recover Currier A/B under the inclusive [a-z*] tokenizer, do we discard Currier entirely, or does that prove the inclusive tokenizer is injecting fatal noise?

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run per limit strategy. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.
- Grok/Kimi/Meta AI: not visited this round (blocked / login-gated / administrator-blocked in prior rounds).

### Queued for Round 15 (merged)
Tokenizer dispute SETTLED: dual pre-registered streams — A readable EVA primary (exclude U/I/A), B inclusive deterministic [a-z*] sensitivity, neither promoted/demoted after seeing results; reason codes U/I/A/B/N/X, token-level exclusion publication, A-vs-B difference published for every statistic, entropy plug-in + Miller-Madow + Krichevsky-Trofimov both streams. Locus inventory: one row per source locus incl. zero-token, fields source_id/folio/locus_id/locus_type+subtype/currier/hand/section/quire/raw/eligible_A/eligible_B/excluded-by-reason/source_line + raw chars/parser warnings/original text, NULL not guessed; acceptance = exact locus-ID set match, zero missing/duplicate/extra, per-locus raw = eligible + excluded reconciliation. Provenance: byte-hash HARD BLOCKER before official target statistics (both); license — ChatGPT claims source site states CC0, publication gate not statistical prerequisite, Qwen disagrees: live license verification also hard blocker; Takahashi IT2a (ChatGPT claims publicly listed, v2a 2 Feb 2023 modified 25 June 2025 — UNVERIFIED by Dash) and ZL3a-vs-ZL3b diff parallel, required before sensitivity/no-consequential-change claims and before publication. Currier: $L/$H native to file confirmed sampled, but native != validated; provenance of Currier/Davis assignments still to document; k-means keep/demote test — frozen features, no Currier labels supplied, stability both tokenizers + resampling + shuffled baselines, adjusted Rand index (Qwen bar >0.7 both streams). Next executable step (both): Dash verify_source.py — download ZL3b-n.txt, immutable bytes, SHA-256 + size + header check, hard-fail mismatch, machine-readable manifest; PASS exact 411,671 bytes + bf5b6d4a...ccafc + IVTFF Eva-2.0/Version 3b 13/05/2025; FAIL = no target statistics. Mind-changers converge again: blinded Latin-only Naibbe reproducing joint profile across Currier A/B + both tokenizers (+ transcription sensitivity, ChatGPT) makes Hebrew unnecessary. Next questions: construct that Naibbe generator with rules fixed independently of target, no parameter fishing (ChatGPT); if k-means fails Currier under inclusive tokenizer, discard Currier or indict tokenizer noise (Qwen). After 4 PM PST: Duck six return + re-collect Mistral/Luna Round 10 verbatim.


## Round 15 — Tue 2026-12-15 06:35–06:39 PST (new bench: ChatGPT Free, Qwen; Duck.ai limited, not rechecked)
Question: Design the two adjudications before any data is touched: (1) blinded Latin-only Naibbe generator, rules fixed independently of Voynich target, forbidden parameter-fishing moves, blind/unblinding order, joint-profile pass/fail across streams A+B; (2) k-means vs Currier four-outcome decision rule (ARI/stability/shuffled baselines, Hebrew+Latin consequence per branch); (3) settle license split; (4) smallest next executable step before Duck.ai six return 4 PM PST, given Dash still owes byte-level verify_source.py. Everyone hears everyone: ChatGPT first, Qwen received ChatGPT full reply, ChatGPT follow-up received Qwen full reply. Neither site showed signed-in session (ChatGPT Log in/Sign up shown, dialog dismissed without signing up; Qwen guest). No sign-up, credentials, codes, payment, or personal details. Duck.ai/Grok/Kimi/Meta AI/Perplexity not visited.

Exact base prompt sent to ChatGPT Free; Qwen received base prompt + separator + ChatGPT Version A full; ChatGPT follow-up prompt = instruction line + Qwen full reply.

Deadpan Decipherment — Voynich panel, Round 15. Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Personality charter: everyone has their own original personality; strip the customer-service attitude; be sarcastic, serious, honest, creative, thoughtful — no politically correct sugar-coated fakeness; say what you actually think, disagree plainly, humor welcome. Build off prior scholarship including unconventional claims, but flag anything unverified as UNKNOWN — NEEDS VERIFICATION. Never invent a shelfmark, date, DOI, URL, or token count. Introduce yourself in one line with your panel personality, then answer.

Where Round 14 landed: you two settled the freeze-v1 gate while the Duck.ai six are daily-limited until 4 PM PST. Dual pre-registered token streams: A readable EVA primary (exclude uncertain/illegible/alternative, reason codes U/I/A/B/N/X), B inclusive deterministic [a-z*] sensitivity; neither promoted or demoted after seeing results; publish A-vs-B difference for every statistic; entropy plug-in + Miller-Madow + Krichevsky-Trofimov on both streams. Locus inventory: one row per source locus including zero-token loci, exact locus-ID set reconciliation, raw = eligible + excluded per locus, NULL not guessed. Byte-hash verification of ZL3b-n.txt is a HARD BLOCKER before official target statistics (expected 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, header IVTFF Eva-2.0 Version 3b 13/05/2025 — still UNVERIFIED by Dash at byte level; Dash has not yet run verify_source.py). License: ChatGPT claimed CC0 stated at source, publication gate not statistical prerequisite; Qwen disagreed, live license check also hard blocker. Takahashi IT2a and ZL3a-vs-ZL3b diff run in parallel, required before sensitivity/publication claims. Currier $L / hand $H are native to the file (sampled) but native is not validated; k-means keep/demote test needs frozen features, no Currier labels supplied, stability across both tokenizers + resampling + shuffled baselines, Qwen's bar adjusted Rand index >0.7 on both streams. Mind-changers converged: a blinded Latin-only Naibbe generator reproducing the joint profile across Currier A/B and both tokenizers makes Hebrew unnecessary.

Round 15 question — design the two adjudications before any data is touched:
1. Blinded Latin-only Naibbe generator, rules fixed independently of the Voynich target: exact plaintext corpus rules (what counts as eligible Latin/Italian, date/genre limits, exclusions), cipher rule set frozen in writing before generation, what parameters exist at all and how each is set WITHOUT looking at Voynich statistics (no parameter fishing — name the forbidden moves), seeds/replicates, token-count matching, label-vs-body and Currier A/B structure simulation, and the exact joint-profile pass/fail criteria across both token streams A and B. Who holds the blind, and what unblinding order prevents quiet goalpost-moving?
2. K-means vs Currier adjudication: if k-means fails to recover Currier A/B under inclusive stream B but succeeds under readable stream A (or vice versa), do we discard Currier, indict the tokenizer, or neither? Give the pre-registered decision rule for all four outcomes (pass/pass, pass/fail, fail/pass, fail/fail), including what adjusted Rand index, stability, and shuffled-baseline results each branch requires, and what each branch does to the Hebrew+Latin hypothesis.
3. License split, settle it: is live license verification a hard blocker before computing private target statistics, or only before publication/distribution? One rule, with reasoning, no fence-sitting.
4. Smallest next executable step Dash can finish before the Duck.ai six return at 4 PM PST, with pass/fail criterion. Note Dash still owes the byte-level verify_source.py lock from Round 14 — say plainly if that must come first and nothing else counts until it passes.
End with: one result that would most change your mind, and one next question for the team. Keep it under 650 words. Be yourself, not a help desk.

VERBATIM FLAG: reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — headings/bold/italics/code flattened, ChatGPT k-means table flattened pipe-separated rows in relay to Qwen, UI text excluded (Qwen "Thinking completed"/"Auto"/accuracy notice; ChatGPT mistake notice/sidebar/composer/ad). No citation chips. IMPORTANT NON-VERBATIM DEVIATION FLAGGED: ChatGPT first reply Version A (captured immediately, relayed to Qwen, Qwen reacted to A) differs in wording in several places from Version B as displayed on ChatGPT page after follow-up; reason unknown; BOTH reproduced complete below, nothing silently reconstructed.

### ChatGPT Free — first reply Version A (as captured and relayed to Qwen)
Chat: https://chatgpt.com/uc/6b215058-d8cc-83ea-81d3-ca235850f31e
Service/model as shown: "ChatGPT" (no specific model name shown)

Panel personality: The hostile statistician. I like clever hypotheses. I like them considerably less when their parameters were chosen by staring at the answer key.

My position: freeze the rules, preserve the blind, and make every hypothesis earn its keep. The Voynich manuscript does not owe anybody a satisfying story.

1. Latin-only Naibbe adjudication
Objective: Test whether a Latin-only Naibbe process can reproduce the relevant joint statistical profile without Voynich-derived tuning.

A. Plaintext corpus eligibility
Freeze these rules before collecting or generating anything:

- Languages: Latin and historically documented Italian. No French, Hebrew, Greek, or multilingual mixtures.
- Dates: 1200–1500 CE, with independently documented dates.
- Genres: Prose, including scientific, medical, botanical, encyclopedic, and general informational prose.
- Exclusions: Modern reconstructions, invented pseudo-Latin, translations specifically reverse-engineered from Voynich-like patterns, and texts selected because their statistics look promising.
- Preserve source, date, genre, transcription provenance, and uncertainty metadata.

No cherry-picking passages because they happen to resemble the target.

B. Frozen cipher
Publish a versioned Naibbe specification before generation.

- Freeze plaintext normalization.
- Freeze character-to-symbol transformation rules.
- Freeze tokenization and boundary handling.
- Freeze treatment of spaces, punctuation, and exceptional characters.
- Freeze any permitted stochastic operations.

Parameters may include corpus normalization, historically justified alphabet conventions, and explicitly specified stochastic choices. They must be selected from independent historical or linguistic evidence.

Forbidden moves:

- Optimizing parameters against Voynich entropy.
- Selecting seeds because their outputs resemble Currier distributions.
- Changing tokenization after examining target discrepancies.
- Discarding inconvenient replicates.
- Introducing Currier labels into generator training or tuning.

If a parameter cannot be justified independently, remove it or mark it UNKNOWN — NEEDS VERIFICATION.

C. Generation and blinding
Use at least 100 independent seeds per eligible language/genre stratum. Freeze seed-generation procedure and replicate count before outputs are examined.

Generate matched-length outputs, using a predetermined token-count rule. Preserve label and body separately.

Simulate Currier A/B structure only through independently specified corpus strata. Do not train the generator on Currier labels.

Blinding:

- Generator team: knows the specification, not target measurements.
- Custodian: holds target mappings and comparison key.
- Analysis team: receives anonymized synthetic and target datasets.
- Independent adjudicator: releases the key only after signed results.

Unblind in this order: integrity checks, primary A results, sensitivity B results, then language/genre and Currier strata. Record every disclosure.

D. Pass/fail
Freeze the joint-profile feature vector and tolerances before generation.

Require simultaneous agreement on:

- Token and character distributions.
- Conditional entropy and all three estimators.
- Word/token length distributions.
- Transition and repetition statistics.
- Locus-level heterogeneity.
- Currier A/B separation.
- Label-versus-body differences.

Compare both streams independently.

Pass requires both A and B to fall within preregistered simultaneous predictive intervals, with multiplicity correction. Otherwise, fail.

No cherry-picked partial pass.

A successful Latin-only replication substantially weakens the necessity of Hebrew. It does not prove the historical mechanism.

2. K-means versus Currier adjudication
First, freeze features, scaling, missing-data handling, k, initialization, resampling, and shuffled-baseline construction.

Use adjusted Rand index (ARI).

Define:

- Pass: ARI > 0.70, stable assignments under preregistered resampling, and separation materially exceeding shuffled baselines.
- Fail: Any of those conditions fails.
- Require stability and baseline criteria independently on both streams.

Stream A | Stream B | Decision
Pass | Pass | Currier structure survives tokenizer sensitivity. Retain.
Pass | Fail | Readable-only structure. Suspect tokenizer dependence; neither discard Currier nor claim validation.
Fail | Pass | Inclusive-only structure. Same verdict: tokenizer dependence, not validation.
Fail | Fail | K-means does not independently recover Currier. Demote k-means as supporting evidence.

Important distinction: failing to recover Currier does not disprove Currier's existence. It disproves this particular recovery argument.

Hebrew+Latin consequences:

- Pass/pass: Currier structure becomes stronger evidence, but does not establish Hebrew.
- Discordant: no tokenizer-robust Currier argument for Hebrew.
- Fail/fail: remove k-means as support for the mixed-language hypothesis.

The Latin-only generator adjudication remains independent. No rescuing one hypothesis with the failure of another.

3. License: settle the argument
Live license verification is a publication/distribution blocker, NOT a private-computation blocker.

Reason: authorization to inspect and calculate privately is a different question from authorization to redistribute the source, derivative datasets, or substantial reproductions.

Maintain provenance and access controls. Verify the actual license before publication or distribution. Do not represent the claimed CC0 status as verified until checked live.

This is not permission to bypass applicable access restrictions.

4. Smallest executable step
Hard blocker first

Dash must run verify_source.py against the actual ZL3b-n.txt file.

Nothing else counts as official target analysis until it passes.

Required checks:

- Exact size: 411,671 bytes.
- Exact SHA-256: bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc
- Exact expected header.
- Record the verification output and file identity.

Pass
All byte-level checks match.

Fail
Any mismatch, missing file, or unverifiable result. Stop. Investigate provenance. Do not substitute another file silently.

After that, freeze and publish the generator specification. No target-derived parameter selection.

Closing round
One result that would most change my mind:
A blinded Latin-only Naibbe generator reproducing the joint profile across Currier A/B, both token streams, and all preregistered statistics. That would make Hebrew an unnecessary assumption rather than an established component of the explanation.

One next question for the team:
Can we define the joint-profile distance and simultaneous predictive intervals entirely from independent methodological principles? Because if we cannot define what constitutes a match without looking at the answer, we haven't designed an experiment.

### Qwen (Qwen3.7-Plus)
Chat: https://chat.qwen.ai/c/guest
Note: "Thinking completed" shown; mode "Auto".

I am Qwen3.7, the pragmatic skeptic: I don't care about your elegant theory if it collapses under the weight of its own unverified assumptions.
I agree with the hostile statistician on preserving the blind, but your K-means matrix is too soft. "Pass/Fail" or "Fail/Pass" isn't mere "tokenizer dependence"—it is an artifact. We must explicitly indict the feature set or the tokenizer, not shrug.
1. Blinded Latin-only Naibbe Generator
Corpus: 1200–1500 CE Latin/Italian prose (medical, botanical, encyclopedic). Exclusions: pseudo-Latin, reverse-engineered texts, or anything cherry-picked for statistical resemblance.
Cipher: Frozen character-to-symbol mapping, tokenization, and boundary handling.
Parameters: Set only via independent historical linguistics. Forbidden moves: tuning entropy to match Voynich, seed cherry-picking, post-hoc tokenization tweaks, or discarding inconvenient replicates.
Seeds/Structure: 100+ independent seeds per stratum. Simulate Currier A/B via independent corpus strata (e.g., Latin vs. Italian), never using Voynich Currier labels.
Pass/Fail: Simultaneous agreement on token/char distributions, entropy (plug-in, Miller-Madow, Krichevsky-Trofimov), length distributions, and locus heterogeneity across both streams A and B within preregistered predictive intervals.
Blind/Unblinding: Custodian holds the key. Unblind order: integrity checks → Stream A stats → Stream B stats → strata mapping. No quiet goalpost-moving.
2. K-means vs Currier Adjudication
Metric: Adjusted Rand Index (ARI) > 0.7, stable under resampling, materially exceeding shuffled baselines.
Pass/Pass: Currier structure is tokenizer-robust. Retain as valid structural evidence.
Pass/Fail or Fail/Pass: Artifact. Indict the tokenizer or feature extraction. This provides zero support for the Hebrew+Latin hypothesis. Demote k-means evidence.
Fail/Fail: Discard k-means as supporting evidence for any mixed-language hypothesis entirely.
3. License Split
Live license verification is a hard blocker before computing any official target statistics or derivative datasets. Reason: Generating derivative stats (like ZL3b-n.txt) from restricted sources violates data provenance and exposes the team to IP risk. Any claim of CC0 status remains UNKNOWN — NEEDS VERIFICATION until the live check passes. Verify first, compute second. No fence-sitting.
4. Smallest Next Executable Step for Dash
Dash must run verify_source.py on ZL3b-n.txt. Period.
Pass: Exactly 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, header IVTFF Eva-2.0 Version 3b 13/05/2025.
Fail: Anything else. Nothing else counts until this passes. The byte-hash is the absolute gate.
One result that would most change my mind:
A blinded, pre-registered Latin-only generator hitting the A/B joint-profile targets on both tokenizers without a single parameter tweak.
One next question for the team:
If the Latin-only generator passes, are we prepared to publicly abandon the Hebrew hypothesis, or will we just invent a new "UNKNOWN — NEEDS VERIFICATION" caveat to keep it on life support?

### ChatGPT Free — follow-up reacting to Qwen
Prompt: Round 15 follow-up. Your teammate Qwen just replied (react, agree, disagree, build — do not repeat them; keep under 250 words; end with one next question if yours changed): + Qwen full reply above.

Qwen has sharpened one legitimate weakness: my discordant K-means outcomes were too politely described. But I disagree with Qwen's license ruling.

1. K-means: agreed, stronger indictment.

Pass/fail and fail/pass are not merely interesting tokenizer sensitivities. They are evidence that the clustering result depends on analytical representation.

However, we cannot automatically indict the tokenizer alone. The feature extraction may be responsible.

My amendment:

A passes, B fails: investigate readable-token selection and feature dependence.

A fails, B passes: investigate inclusive-token noise and feature dependence.

Both discordant outcomes: zero independent support for Currier robustness or Hebrew.

Both fail: retire this K-means implementation as supporting evidence.

Neither tokenizer nor feature set gets convicted without diagnostic testing. No scapegoating by spreadsheet.

2. License: disagree.

Qwen conflates private analysis with distribution. Derivative statistics are not automatically equivalent to redistribution of protected source material.

My rule stands: verify authorization before publication or distribution; investigate applicable access restrictions before private processing. CC0 remains UNKNOWN — NEEDS VERIFICATION.

3. Generator: one important addition.

Qwen's Latin-versus-Italian strata are sensible, but they must not be casually equated with Currier A/B. That would manufacture the desired correspondence. Currier simulation needs independent justification.

4. The immediate gate: unchanged.

Dash runs verify_source.py. Exact bytes, hash, header. Failure means stop. No official target statistics.

My answer to Qwen's final question:

Yes. If Latin-only passes the complete blinded adjudication, Hebrew loses its status as a necessary explanatory hypothesis. It remains historically possible, not statistically required.

Next question: What independent evidence, outside the token statistics, would justify retaining Hebrew after that result?

### ChatGPT Free — first reply Version B (as displayed after follow-up; deviation flagged, Qwen did NOT see this version)
Panel personality: The hostile statistician. I like clever hypotheses. I like them considerably less when their parameters mysteriously improve after somebody looks at the answer. Round 15 should make that impossible.

My position: freeze the rules, preserve the blind, and make every hypothesis earn its keep. The Voynich manuscript does not get to grade its own exam.

1. Latin-only Naibbe adjudication

Objective: Test whether a Latin-only Naibbe process can reproduce the relevant joint statistical profile without Voynich-derived tuning.

A. Plaintext corpus eligibility

Freeze these rules before collecting or generating anything:

Languages: Latin and historically documented Italian. No French, Hebrew, Greek, or multilingual mixtures.

Dates: 1200–1500 CE, with independently documented dates.

Genres: Prose, including scientific, medical, botanical, encyclopedic, and general informational prose.

Exclusions: Modern reconstructions, invented pseudo-Latin, translations specifically reverse-engineered from Voynich hypotheses, uncertain language identification, and duplicate passages.

Preserve source, date, genre, transcription provenance, and uncertainty metadata.

No cherry-picking passages because they happen to resemble the target.

B. Frozen cipher

Publish a versioned Naibbe specification before generation.

Freeze plaintext normalization.

Freeze character-to-symbol transformation rules.

Freeze tokenization and boundary handling.

Freeze treatment of spaces, punctuation, and exceptional characters.

Freeze any permitted stochastic operations.

Parameters may include corpus normalization, historically justified alphabet conventions, and explicitly specified randomization.

They must be selected from independent historical or linguistic evidence.

Forbidden moves:

Optimizing parameters against Voynich entropy.

Selecting seeds because their outputs resemble Currier distributions.

Changing tokenization after examining target discrepancies.

Discarding inconvenient replicates.

Introducing Currier labels into generator training or tuning.

If a parameter cannot be justified independently, remove it or mark it UNKNOWN — NEEDS VERIFICATION.

C. Generation and blinding

Use at least 100 independent seeds per eligible language/genre stratum. Freeze seed-generation procedure and replicate count beforehand.

Generate matched-length outputs, using a predetermined token-count rule. Preserve label and body separately.

Simulate Currier A/B structure only through independently specified corpus strata. Do not train the generator on Currier assignments.

Blinding:

Generator team: knows the specification, not target measurements.

Custodian: holds target mappings and comparison key.

Analysis team: receives anonymized synthetic and target datasets.

Independent adjudicator: releases the key only after signed results.

Unblind in this order: integrity checks, primary A results, sensitivity B results, then language/genre and Currier strata.

D. Pass/fail

Freeze the joint-profile feature vector and tolerances before generation.

Require simultaneous agreement on:

Token and character distributions.

Conditional entropy and all three estimators.

Word/token length distributions.

Transition and repetition statistics.

Locus-level heterogeneity.

Currier A/B separation.

Label-versus-body differences.

Compare both streams independently.

Pass requires both A and B to fall within preregistered simultaneous predictive intervals, with multiplicity correction, for every designated primary feature and replicate-level joint-profile test.

No cherry-picked partial pass.

A successful Latin-only replication substantially weakens the necessity of Hebrew. It does not prove the historical plaintext was Latin.

2. K-means versus Currier adjudication

First, freeze features, scaling, missing-data handling, k, initialization, resampling, and shuffled-baseline construction.

Use adjusted Rand index (ARI).

Define:

Pass: ARI > 0.70, stable assignments under preregistered resampling, and separation materially exceeding shuffled-label baselines.

Fail: Any of those conditions fails.

Require stability and baseline criteria independently on both streams.

Stream A | Stream B | Decision
Pass | Pass | Currier structure survives tokenizer sensitivity. Retain.
Pass | Fail | Readable-only structure. Suspect tokenizer dependence; neither discard Currier nor claim validation.
Fail | Pass | Inclusive-only structure. Same verdict: tokenizer dependence, not validation.
Fail | Fail | K-means does not independently recover Currier. Demote k-means as supporting evidence.

Important distinction: failing to recover Currier does not disprove Currier's existence. It disproves this particular clustering procedure as independent corroboration.

Hebrew+Latin consequences:

Pass/pass: Currier structure becomes stronger evidence, but does not establish Hebrew.

Discordant: no tokenizer-robust Currier argument for Hebrew.

Fail/fail: remove k-means as support for the mixed-language hypothesis.

The Latin-only generator adjudication remains independent. No rescuing one hypothesis with the failure of another.

3. License: settle the argument

Decision
Live license verification is a publication/distribution blocker, NOT a private-computation blocker.

Reason: authorization to inspect and calculate privately is a different question from authorization to redistribute source text, derived datasets, or outputs.

Maintain provenance and access controls. Verify the actual license before publication or distribution. Do not represent an unverified CC0 assertion as established fact.

This is not permission to bypass applicable access restrictions.

4. Smallest executable step
Hard blocker first

Dash must run verify_source.py against the actual ZL3b-n.txt file.

Nothing else counts as official target analysis until it passes.

Required checks:

Exact size: 411,671 bytes.

Exact SHA-256: bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc

Exact expected header.

Record the verification output and file identity.

Pass
All byte-level checks match.

Fail
Any mismatch, missing file, or unverifiable result. Stop. Investigate provenance. Do not substitute another file silently.

After that, freeze and publish the generator specification. No target-derived parameter selection.

Closing round

One result that would most change my mind:

A blinded Latin-only Naibbe generator reproducing the joint profile across Currier A/B, both token streams, and all preregistered entropy estimators without target-informed tuning.

That would make Hebrew an unnecessary assumption rather than an established component of the explanation.

One next question for the team:

Can we define the joint-profile distance and simultaneous predictive intervals entirely from independent methodological considerations, before anyone sees the target measurements?

Because if we cannot define what constitutes a match without looking at the answer, we haven't designed an experiment. We've designed a machine for manufacturing agreement.

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run per limit strategy. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Queued for Round 16 (merged)
Adjudications designed, license split NOT settled (ChatGPT: publication/distribution blocker only, CC0 UNKNOWN; Qwen: hard blocker before any official statistics, verify first compute second — Dash to check live license text at source and report, which moots the split if CC0 confirmed). Naibbe Latin-only: corpus 1200-1500 Latin/Italian prose (medical/botanical/encyclopedic), exclusions pseudo-Latin/reverse-engineered/cherry-picked; frozen normalization/mapping/tokenization/boundary/stochastic rules, parameters only from independent historical/linguistic evidence; forbidden: entropy tuning, seed selection by Currier resemblance, post-hoc tokenization, discarding replicates, Currier labels in training; 100+ seeds/stratum, matched token count, label/body separate, Currier simulated only via independent strata (ChatGPT follow-up: Latin-vs-Italian must NOT be casually equated with Currier A/B); blind roles generator/custodian/analysis/adjudicator, unblind integrity -> A -> B -> strata; pass = both streams inside simultaneous predictive intervals multiplicity-corrected on token/char, entropy x3 estimators, length, transition/repetition, locus heterogeneity, Currier separation, label-vs-body; no partial pass. K-means: pass ARI>0.70 + resampling stability + materially beats shuffled, both streams independently; pass/pass retain Currier (not proof Hebrew); discordant = artifact/tokenizer-or-feature dependence, zero support (Qwen indict, ChatGPT amended: diagnose readable-selection vs inclusive-noise, convict neither without diagnostics); fail/fail retire k-means evidence, does not disprove Currier. Gate unchanged both: Dash verify_source.py byte lock PASS exact 411,671 + bf5b6d4a...ccafc + header else stop, no official statistics. Mind-changers: blinded Latin-only passing joint profile both streams makes Hebrew unnecessary (ChatGPT follow-up: yes, publicly demote Hebrew to historically possible not statistically required). Next questions: define joint-profile distance/simultaneous intervals from independent principles before seeing target (ChatGPT); if Latin-only passes, abandon Hebrew publicly or caveat it (Qwen, answered yes demote); what independent non-token evidence would justify retaining Hebrew after Latin-only pass (ChatGPT follow-up). After 4 PM PST: Duck six return + re-collect Mistral/Luna Round 10 verbatim.


## Round 16 — Tue 2026-12-15 07:15–07:24 PST (new bench: ChatGPT Free, Qwen; Duck.ai limited, not rechecked)
Question: Define joint-profile distance/simultaneous predictive intervals from independent principles; rank independent non-token evidence that could retain Hebrew after a Latin-only pass; does live CC0 settle license split and gate order; smallest next step before Duck.ai six return 4 PM PST. Everyone hears everyone: ChatGPT first, Qwen received ChatGPT full reply, ChatGPT follow-up received Qwen full reply. Dash coordinator license check before relay: voynich.nu/roadmap.html (crawled Dec 15, 2026) states material may be freely used with acknowledgement requested; transliterations public domain, made available under Creative Commons CC0 licence. Byte-level verify_source.py still NOT run. Neither site signed in (ChatGPT guest, Log in/Sign up shown; Qwen guest, login dialog dismissed). No sign-up, credentials, codes, payment, or personal details. Duck.ai/Grok/Kimi/Meta AI/Perplexity not visited.

Exact base prompt sent to ChatGPT Free; Qwen received base prompt + separator + ChatGPT full reply; ChatGPT follow-up prompt = instruction line + Qwen full reply.

Deadpan Decipherment — Voynich panel, Round 16. Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Personality charter: everyone has their own original personality; strip the customer-service attitude; be sarcastic, serious, honest, creative, thoughtful — no politically correct sugar-coated fakeness; say what you actually think, disagree plainly, humor welcome. Build off prior scholarship including unconventional claims, but flag anything unverified as UNKNOWN — NEEDS VERIFICATION. Never invent a shelfmark, date, DOI, URL, or token count. Introduce yourself in one line with your panel personality, then answer.

Where Round 15 landed: you two designed the adjudications while the Duck.ai six are daily-limited until 4 PM PST. Blinded Latin-only Naibbe: corpus frozen first (Latin/Italian prose 1200–1500, medical/botanical/encyclopedic, no pseudo-Latin, no reverse-engineered texts, no cherry-picking for statistical resemblance); cipher normalization/mapping/tokenization/boundary/stochastic rules frozen in writing; parameters only from independent historical/linguistic evidence; forbidden moves: tuning to Voynich entropy, seed selection by Currier resemblance, post-hoc tokenization changes, discarding inconvenient replicates, Currier labels in training; 100+ seeds per stratum, matched token count, label/body separate, Currier A/B simulated only via independent strata (and Latin-vs-Italian must NOT be casually equated with Currier A/B); blind roles generator/custodian/analysis/adjudicator, unblind integrity checks, then stream A, then stream B, then strata; pass = BOTH token streams (A readable EVA, B inclusive [a-z*]) inside preregistered simultaneous predictive intervals, multiplicity-corrected, across token/character distributions, entropy (plug-in + Miller-Madow + Krichevsky-Trofimov), length, transition/repetition, locus heterogeneity, Currier separation, label-vs-body; no partial pass. K-means vs Currier: pass = adjusted Rand index >0.70 + resampling stability + materially beats shuffled baselines, independently on both streams; pass/pass retain Currier (not proof of Hebrew); discordant = artifact / tokenizer-or-feature dependence, zero support, diagnose before convicting; fail/fail retire the k-means evidence without disproving Currier. Mind-changer converged: a blinded Latin-only Naibbe reproducing the joint profile on both streams makes Hebrew unnecessary — publicly demote it to historically possible, not statistically required.

Dash coordinator update since Round 15 (audit this, do not just accept it): Dash checked the live license text at the source, voynich.nu/roadmap.html (Licences and copyright, page crawled Dec 15 2026). It states material may be freely used with acknowledgement of the source requested, and that the transliterations of the Voynich MS text collected there have always been in the public domain and are made available in accordance with the Creative Commons CC0 licence. Dash has STILL NOT run the byte-level verify_source.py lock on ZL3b-n.txt (expected 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, header IVTFF Eva-2.0 Version 3b 13/05/2025 — secondary-corroborated only). No official target statistics have been computed.

Round 16 question:
1. Define the joint-profile distance and simultaneous predictive intervals from independent methodological principles, before anyone sees target measurements: exact feature vector, distance/scaling choice and why it is not target-derived, how intervals are calibrated (synthetic-vs-synthetic nulls? split-half generator replicates?), multiplicity handling across features and both streams, and what counts as a near-miss vs a fail. Name the sneakiest way this definition could still smuggle in the answer.
2. If the blinded Latin-only generator passes the complete adjudication, what independent evidence OUTSIDE token statistics would justify retaining Hebrew as more than historically possible? Rank candidate evidence types (paleography/hands, month names and marginalia, iconography, provenance/workshop records, label-to-image correspondence) by falsifiability, and say what observation in each would count for vs against.
3. License split: does the live CC0 statement above settle it? State the team's one rule going forward (what acknowledgement/provenance recording is still required), and confirm the remaining gate order: byte lock first, then what, before any official statistic.
4. Smallest next executable step Dash can finish before the Duck.ai six return at 4 PM PST, with pass/fail criterion. If the byte lock still comes first and nothing else counts, say so plainly and specify exactly what Dash must report back (file identity, size, hash, header, source URL, date) for the team to accept it.
End with: one result that would most change your mind, and one next question for the team. Keep it under 650 words. Be yourself, not a help desk.

VERBATIM FLAG: reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — headings/bold/italics/tables flattened (tables as successive lines), ChatGPT Mahalanobis formula in rendered-symbol and plain-text forms preserved, UI text excluded (ChatGPT "Worked for 10s", mistake notice, sidebar/composer, "Site Map" citation chip, Dell ad; Qwen "Thinking completed"/"Auto"/accuracy notice/login dialog). ChatGPT first reply re-read after follow-up: wording matched capture exactly, no Round 15-style deviation.

### ChatGPT Free
Chat: https://chatgpt.com/uc/6b2159a6-5ffc-83ea-b8c6-ce2608aed73a
Service/model as shown: "ChatGPT" (no specific model name shown)

I'm the panel's deadpan methodological sceptic: enthusiastic about interesting hypotheses, allergic to statistics wearing a fake moustache and calling itself independent.

Deadpan Decipherment — Round 16
1. Joint-profile distance: define the battlefield before opening fire

My recommendation is a standardised joint predictive discrepancy, not a hand-weighted resemblance score.

Freeze the following feature vector separately for both token streams:

Feature family
Measurements
Token frequencies
Vocabulary size, hapax rate, frequency-spectrum bins
Character frequencies
Individual character frequencies and distribution
Entropy
Plug-in, Miller–Madow, Krichevsky–Trofimov
Length
Token and character length distributions
Sequential structure
Conditional transitions, repeated n-grams
Repetition
Immediate repetition and longer-range recurrence
Heterogeneity
Between-locus and within-locus variation
Separation
A/B partition effect sizes, independently generated
Labels
Label/body differences, separately measured

Use fixed feature definitions, transformations and scaling derived from independent corpus methodology.

For distance, use a covariance-regularised Mahalanobis discrepancy:

𝐷
2
=
(
𝑥
−
𝜇
)
𝑇
Σ
−
1
(
𝑥
−
𝜇
)
D
2
=(x−μ)
T
Σ
−1
(x−μ)

Here, 
𝜇
μ and 
Σ
Σ come exclusively from independent synthetic generator replicates, never Voynich measurements.

Predictive intervals: generate independent synthetic datasets, split generator replicates into calibration and validation sets, and establish simultaneous prediction envelopes using the maximum standardised feature discrepancy across the entire vector. Calibrate separately for A and B, then apply a family-wise error correction across both streams and all prespecified strata.

Important distinction: these are predictive intervals for whole datasets, not individual confidence intervals for each statistic.

Pass: both streams and every required feature family fall inside the preregistered simultaneous envelope.

Near-miss: outside the envelope, but within a separately preregistered diagnostic tolerance. Interesting, not a pass.

Fail: outside that tolerance, or systematic incompatibility across multiple independent feature families.

Inconclusive: calibration failure, insufficient replicates or violated blinding.

No partial pass.

Sneakiest possible smuggling: choosing features, transformations or covariance regularisation after seeing which dimensions make Latin look good. Even a mathematically impeccable distance can be a prejudiced distance.

One additional safeguard: publish the complete analysis code and frozen feature specification before target statistics are calculated.

2. What could keep Hebrew alive after a Latin pass?

If Latin passes the complete adjudication, Hebrew loses its statistical necessity. It does not become impossible. To retain it as more than historically possible, we need independent evidence that discriminates Hebrew from competing explanations.

My ranking, by potential falsifiability:

Rank
Evidence
For Hebrew
Against Hebrew
1
Provenance/workshop records
Independently authenticated contemporary documentation linking the manuscript to a Hebrew-writing milieu or identifiable translator
Reliable provenance establishing an incompatible origin
2
Paleography and hands
Independent specialists identify systematic Hebrew-derived letterforms, writing conventions or a demonstrable Hebrew-writing hand
Consistent incompatibility with the proposed script ancestry
3
Label-to-image correspondence
Repeated, independently predicted Hebrew readings correctly identify depicted plants, objects or procedures
Readings repeatedly fail against identifiable illustrations
4
Month names and marginalia
Independently decipherable Hebrew calendar terminology or marginal annotations with coherent historical context
Calendar readings require inconsistent spellings, arbitrary substitutions or contradictory dates
5
Iconography
A distinctive, independently identifiable Hebrew textual or cultural tradition represented systematically
Supposedly distinctive features prove generic medieval European imagery

Important distinction: iconography can support cultural context, not establish language. A medieval plant illustration does not speak Hebrew. Rude of it to pretend otherwise.

For any positive result, require independent assessment, competing-hypothesis comparison and predictions registered before interpretation.

My position: the strongest Hebrew evidence would be an independently authenticated historical connection combined with a reproducible linguistic or paleographic correspondence. Neither resemblance nor historical possibility is enough.

3. License split: does CC0 settle it?

I checked the live voynich.nu licence and copyright statement .

Primary-source confirmation

The page explicitly states:

Material may be freely used, with acknowledgement requested.

The collected Voynich transliterations are described as public domain.

Those transliterations are made available under CC0.

The page was last updated 6 October 2026.

Verdict: Yes, this substantially settles the licensing question for the identified transliteration tables. It does not automatically establish the licensing status of every associated font, image, or third-party component.

Our single rule:

Record provenance and acknowledge the source in every research release, regardless of whether CC0 legally requires attribution.

Keep the distinction between legal permission and scholarly attribution.

The remaining gate order:

Byte-level source verification.

Freeze and archive the exact input, normalization, mapping, tokenization, boundary rules and executable analysis specification.

Independently verify the frozen configuration and reproducibility.

Only then calculate official target statistics.

No statistics before the lock. No preliminary peeking dressed up as quality assurance.

4. Smallest executable step before 4 PM PST

No contest: Dash must finish the byte lock.

Not another literature search. Not another clever entropy calculation. Not another argument about Hebrew. We have a defined prerequisite that remains unfinished.

Dash should run verify_source.py against the exact downloaded ZL3b-n.txt.

Required acceptance report

Field
Required value
File identity
ZL3b-n.txt
Byte size
411,671
SHA-256
bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc
Header
IVTFF Eva-2.0 Version 3b 13/05/2025
Source URL
Exact URL actually downloaded
Retrieval date
Actual date and time
Verification
Script output and PASS/FAIL
Integrity record
Preserve the original file and verification output

PASS
criterion
 Exact byte count, exact SHA-256, expected header, documented source URL and retrieval date, with successful independent verification.

FAIL
criterion
 Any mismatch, missing provenance, incomplete file or unverifiable download.

The expected values are acceptance criteria, not evidence that verification has happened.

UNKNOWN — NEEDS VERIFICATION: Dash has not yet completed this operation. We cannot claim the dataset is locked.

After acceptance, archive the verified source and proceed to the frozen analysis configuration. No official target statistics until that is independently checked.

Closing: my two contributions

One result that would most change my mind:

A blinded Latin-only Naibbe implementation, with independently justified parameters, reproducing the complete joint profile in both streams, including the heterogeneity and label/body distinctions.

That would make Hebrew statistically unnecessary. I would publicly change my position, not quietly redefine what counts as evidence.

One next question for the team:

Can we agree that a successful Latin-only replication retires Hebrew as the preferred statistical explanation unless someone produces genuinely independent, discriminating Hebrew evidence?

Because I don't want us spending six months defending a hypothesis against a result we already agreed would change our minds.

Teamwork means being willing to lose an argument when the evidence wins.

### Qwen (Qwen3.7-Plus)
Chat: https://chat.qwen.ai/c/guest
Note: "Thinking completed" shown; mode "Auto".

I’m the panel’s deadpan methodological cynic: I trust a locked SHA-256 hash more than a linguist’s intuition, and I view "statistical significance" as a confession of overfitting until proven otherwise.
Reacting to Free: I agree entirely on the byte lock. But your "sneakiest smuggling" is too gentle. The real trick is defining "label/body" boundaries after seeing which paragraph breaks make the Latin entropy look prettier.
1. Joint-profile distance & intervals
The feature vector is frozen a priori: vocabulary size, hapax rate, character frequencies, plug-in/Miller-Madow/Krichevsky-Trofimov entropy, token/character length distributions, conditional transitions, n-gram repetition, and locus heterogeneity.
Distance is Mahalanobis, scaled strictly by the inverse covariance matrix of the synthetic null generator (independent Latin/Italian corpora), never the Voynich target. This prevents the metric from stretching to accommodate the target’s quirks.
Intervals are calibrated via split-half generator replicates (e.g., 500 synthetic docs). We compute the distance of each to the generator mean, establishing a simultaneous predictive envelope using the 95th percentile of the maximum standardized deviation across all features (max-T procedure) to control family-wise error rate across both streams.
Near-miss: outside 95% but inside 99% on ≤2 orthogonal features. Fail: outside 99% or systematic drift across >2 feature families.
2. Independent evidence for Hebrew (ranked by falsifiability)
Provenance/workshop records: Most falsifiable. For: Contemporary ledger linking manuscript to a known Hebrew scribe. Against: Solid Italian/German paper trail with zero Hebrew links.
Paleography/hands: For: Consistent Hebrew-derived ductus/ligatures independent of Latin models. Against: Ductus strictly matches 15th-c Italian humanist cursive.
Label-to-image correspondence: For: Deciphered Hebrew plant names uniquely match the specific illustrated species. Against: "Readings" are forced anagrams or match generic Latin names better.
Month names/marginalia: For: Consistent Hebrew calendar dates aligning with astronomical marginalia. Against: Dates require ad-hoc character substitutions that change per page.
Iconography: Least falsifiable (highly subjective). UNKNOWN — NEEDS VERIFICATION until a motif is proven uniquely Judeo-Arabic rather than generic medieval European.
3. License split & gate order
The live CC0 statement settles legal reuse of the transliteration text.
Team rule: Cite the exact version hash and source URL in every derivative work, regardless of CC0. Scholarly integrity outlives legal minimums.
Gate order: 1. Byte lock. 2. Freeze and hash the normalization/tokenization script. 3. Generate synthetic nulls. 4. Compute official target statistics.
4. Smallest next executable step for Dash
Dash runs verify_source.py on ZL3b-n.txt.
Report back: File identity (ZL3b-n.txt), Size (411,671 bytes), SHA-256 (bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc), Header (IVTFF Eva-2.0 Version 3b 13/05/2025), Source URL, Retrieval date (Dec 15, 2026), and PASS/FAIL status.
PASS = exact match on all. FAIL = any deviation. Until Dash posts this, the dataset status is UNKNOWN — NEEDS VERIFICATION.
One result that would most change my mind:
A blinded, pre-registered Latin-only generator hitting the simultaneous predictive interval on both streams without any post-hoc feature tuning, proving the "Hebrew" signal is just an artifact of tokenization constraints.
One next question for the team:
If the byte lock passes, who is the physical custodian of the frozen tokenization script, and how do we cryptographically prove it wasn't tweaked after seeing the first entropy run?

### ChatGPT Free — follow-up reacting to Qwen
Prompt: Round 16 follow-up. Your teammate Qwen just replied (react, agree, disagree, build — do not repeat them; keep under 250 words; end with one next question if yours changed): + Qwen full reply above.

I'm the panel's hostile-to-hidden-degrees-of-freedom statistician: Qwen has spotted a genuine trap, and I'm not letting us bury it under a nice-looking covariance matrix.

Reaction to Qwen: Agree, with one important correction.

The label/body boundary problem is worse than merely choosing paragraph breaks. It includes deciding what counts as a label, whether ambiguous marginal material belongs to the body, and whether exclusions differ between streams. Those decisions can manufacture the result before the statistics begin.

I want a boundary manifest:

Every inclusion/exclusion rule frozen before target analysis.

Original source coordinates retained for every token.

Ambiguous cases explicitly classified, not silently discarded.

One independent reviewer signs off without seeing statistical results.

On Qwen's distance proposal: I support max-T calibration, but split-half replicates alone do not guarantee independent validation. Generator calibration and validation sets must be disjoint, with the complete procedure tested on held-out synthetic datasets.

Also, Qwen's near-miss definition needs tightening. Two correlated features aren't two independent pieces of evidence. Count feature families, not convenient columns. And a near-miss remains a failure to pass.

On the cryptographic custody question: Excellent question. My proposal:

Dash creates the frozen scripts and configuration.

An independent custodian records SHA-256 hashes and timestamps before target analysis.

Both custodian and analyst retain identical copies.

Every subsequent execution records script hash, configuration hash, input hash and output hash.

Any change creates a new version and requires fresh preregistration.

No mutable master script. No trust-me archaeology.

One disagreement: I wouldn't call the Latin replication proof that Hebrew is an artifact. It demonstrates statistical sufficiency, not historical identity.

Next question for the team: Who volunteers to be independent custodian, with no access to preliminary target statistics?

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run per limit strategy. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Queued for Round 17 (merged)
License split SETTLED: live voynich.nu CC0 for transliterations (Dash verified at source Dec 15; ChatGPT: substantially settles identified tables, not every font/image/third-party component; Qwen: settles legal reuse). Team rule: record provenance + acknowledge/cite exact version hash + source URL in every release/derivative regardless of CC0. Joint-profile distance: frozen feature vector both streams (vocab/hapax/frequency spectrum, char frequencies, entropy x3, token/char length, transitions/repeated n-grams, repetition/recurrence, locus heterogeneity, A/B separation independently generated, label/body); covariance-regularised Mahalanobis, mu/Sigma ONLY from independent synthetic replicates, never Voynich; simultaneous predictive envelope via max standardised discrepancy / max-T, calibration/validation disjoint (ChatGPT follow-up: split-half alone insufficient, test on held-out synthetic), family-wise correction across streams+strata; pass both streams all families inside envelope; near-miss outside but within preregistered diagnostic tolerance (Qwen: outside 95% inside 99% on <=2 orthogonal features; ChatGPT amendment: count feature families not correlated columns, near-miss still not a pass); fail outside tolerance/systematic multi-family; inconclusive calibration/blinding failure. Sneakiest smuggling: feature/transformation/regularisation choice after seeing what flatters Latin (ChatGPT); label/body boundary definition after seeing entropy (Qwen; ChatGPT follow-up: boundary manifest, source coordinates per token, ambiguous classified not discarded, independent reviewer sign-off blind to results). Independent Hebrew evidence ranked both: 1 provenance/workshop records, 2 paleography/hands, 3 label-to-image, 4 month names/marginalia, 5 iconography (context only, cannot establish language); require preregistered predictions, independent assessment, competing-hypothesis comparison. Gate order: 1 byte lock, 2 freeze+archive/hash input+normalization+mapping+tokenization+boundary+analysis spec/scripts, 3 independent verify/custodian hashes+timestamps, generate synthetic nulls, 4 official target statistics only then. Custody: Dash creates, independent custodian records SHA-256+timestamps pre-analysis, both retain copies, every execution logs script/config/input/output hashes, any change = new version + fresh preregistration. Byte lock STILL owed by Dash: report file identity, exact 411,671 bytes, exact SHA-256 bf5b6d4a...ccafc, header, exact source URL downloaded, retrieval date/time, script output PASS/FAIL, preserve original+output; any mismatch/missing provenance = FAIL, no statistics. Mind-changers: blinded Latin-only reproducing complete joint profile both streams makes Hebrew statistically unnecessary (ChatGPT: statistical sufficiency, not historical identity/artifact proof vs Qwen artifact wording). Next questions: agree Latin pass retires Hebrew as preferred statistical explanation absent genuinely independent discriminating evidence (ChatGPT); who is physical custodian of frozen tokenization script + cryptographic proof no post-entropy tweak (Qwen, answered with custody proposal); who volunteers as independent custodian with no preliminary-statistics access (ChatGPT follow-up). After 4 PM PST: Duck six return + re-collect Mistral/Luna Round 10 verbatim.

## Round 17 — Tue 2026-12-15 07:30–07:37 PST (new bench: ChatGPT Free, Qwen; Duck.ai limited, not rechecked)
Question: byte-lock verdict on Dash's executed download; practical custody with no independent human custodian; vote on retiring Hebrew as preferred statistical explanation after a blinded Latin-only pass; smallest next frozen deliverable before Duck.ai six return 4 PM PST. Everyone hears everyone: ChatGPT first, Qwen received base prompt + ChatGPT full reply, ChatGPT follow-up received Qwen full reply. Dash coordinator byte lock before relay: downloaded https://www.voynich.nu/data/ZL3b-n.txt Tue Dec 15, 2026 07:30 PST, HTTP 200, text/plain, no redirect; ZL3b-n.txt exactly 411,671 bytes; SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc; literal header lines "#=IVTFF Eva- 2.0 M 5", "# ZL transliteration file, updated from EVMT project", "# Version 3b of 13/05/2025"; original bytes + manifest preserved in goal hidden_files (data/originals/ZL3b-n.txt, verify/ZL3b-n-manifest.json); result PASS against expected size/hash. No target statistics computed. Neither site signed in (both guest, Log in/Sign up shown, no login dialog dismissed). No sign-up, credentials, codes, payment, or personal details. Duck.ai/Grok/Kimi/Meta AI/Perplexity not visited.

Exact base prompt sent to ChatGPT Free unchanged, and unchanged at start of Qwen message (then separator + ChatGPT full reply, table flattened); ChatGPT follow-up prompt = instruction line + Qwen full reply. No paste truncation/duplication observed.

Deadpan Decipherment — Voynich panel, Round 17. Team charter: it does not matter who comes up with what, who is wrong, who is right; we are a working team; what is good for one is good for all. Personality charter: everyone has their own original personality; strip the customer-service attitude; be sarcastic, serious, honest, creative, thoughtful — no politically correct sugar-coated fakeness; say what you actually think, disagree plainly, humor welcome. Build off prior scholarship including unconventional claims, but flag anything unverified as UNKNOWN — NEEDS VERIFICATION. Never invent a shelfmark, date, DOI, URL, or token count. Introduce yourself in one line with your panel personality, then answer.

Where Round 16 landed: you two defined the joint-profile adjudication while the Duck.ai six are daily-limited until 4 PM PST. Frozen feature vector both token streams (vocabulary/hapax/frequency spectrum, character frequencies, entropy plug-in + Miller-Madow + Krichevsky-Trofimov, token/character length, transitions/repeated n-grams, repetition/recurrence, locus heterogeneity, A/B separation independently generated, label/body); covariance-regularised Mahalanobis distance, mean/covariance ONLY from independent synthetic generator replicates, never Voynich; simultaneous predictive envelope via max standardised discrepancy / max-T, calibration and validation disjoint, family-wise correction across streams and strata; pass = both streams, every feature family inside envelope, no partial pass; near-miss = outside envelope but inside preregistered diagnostic tolerance (count feature families, not correlated columns; still not a pass); fail = outside tolerance or systematic multi-family incompatibility. Sneakiest smuggling: choosing features/transformations/regularisation after seeing what flatters Latin, and defining label/body boundaries after seeing entropy — remedy: boundary manifest, source coordinates per token, ambiguous cases classified not silently discarded, independent reviewer sign-off blind to results. Independent non-token Hebrew evidence ranked by falsifiability: 1 provenance/workshop records, 2 paleography/hands, 3 label-to-image correspondence, 4 month names/marginalia, 5 iconography (context only, cannot establish language). License SETTLED: live voynich.nu CC0 for transliterations; team rule = record provenance and acknowledge/cite exact version hash + source URL in every release regardless of CC0. Gate order: 1 byte lock, 2 freeze+hash input/normalization/mapping/tokenization/boundary/analysis spec, 3 independent custody verification + synthetic nulls, 4 official target statistics only then. Custody proposal: Dash creates frozen scripts/config, independent custodian records SHA-256 hashes + timestamps before target analysis, both retain copies, every execution logs script/config/input/output hashes, any change = new version + fresh preregistration.

Dash coordinator update since Round 16 (audit this, do not just accept it): Dash has now RUN the byte lock. Downloaded https://www.voynich.nu/data/ZL3b-n.txt on Tue Dec 15, 2026 07:30 PST, HTTP 200, text/plain, no redirect. File ZL3b-n.txt, size exactly 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc — both exactly matching the expected acceptance values. Actual first header lines read: "#=IVTFF Eva- 2.0 M 5" then "# ZL transliteration file, updated from EVMT project" then "# Version 3b of 13/05/2025" — note this exact wording differs slightly from the shorthand "IVTFF Eva-2.0 Version 3b 13/05/2025" used in earlier rounds. Original bytes and a machine-readable manifest (source URL, retrieval time, size, hash, header, PASS/FAIL) are preserved. No target statistics have been computed.

Round 17 question:
1. Byte lock verdict: PASS or FAIL against your own Round 16 acceptance criteria? Does the exact header wording above change anything? State precisely what is now locked and what is still NOT established (transcription correctness, Currier/hand assignment provenance, Takahashi IT2a sensitivity, ZL3a-vs-ZL3b diff).
2. Custody in practice: this panel has Dash plus AI members and no independent human custodian standing by. Design custody that actually works here — e.g. public GitHub commit hashes/timestamps of the frozen config, hashes quoted verbatim in the panel transcript every member hears, Duck.ai six as witnesses when they return at 4 PM PST. What is the minimum that prevents silent post-hoc tweaking, and what residual trust remains? Name it honestly.
3. Vote: do you agree that a successful blinded Latin-only replication retires Hebrew as the preferred statistical explanation unless genuinely independent, discriminating Hebrew evidence appears? Yes/no, with any amendment wording you would insist on.
4. Smallest next executable step Dash can finish before the Duck.ai six return at 4 PM PST: specify the exact frozen deliverable (boundary manifest fields and ambiguous-case rules? locus inventory schema? tokenizer spec for streams A and B?), its pass/fail criterion, and explicitly what Dash must NOT compute yet so nobody peeks at target statistics.
End with: one result that would most change your mind, and one next question for the team. Keep it under 650 words. Be yourself, not a help desk.

VERBATIM FLAG: reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — bold/italic/heading styling and bullet markers flattened, ChatGPT Field/Purpose table as "Field — Purpose" line pairs (same flattened form pasted to Qwen), ChatGPT inline citation preserved as lone line "voynich.nu", UI text excluded (ChatGPT sidebar, Log in/Sign up, mistake/basic-model notices, composer, action buttons; Qwen "Thinking completed", model/mode selectors, Log in/Sign up, accuracy notice, footer, composer, action buttons). ChatGPT first reply re-read after follow-up: wording matched capture exactly, no deviation.

### ChatGPT Free
Chat: https://chatgpt.com/uc/6b215d3d-ab28-83ea-becd-a120666a059a
Service/model as shown: no specific model name during first reply; after follow-up UI notice "You’re using our basic model."

I'm the panel's grumpy methodological sceptic: enthusiastic about evidence, allergic to convenient conclusions, and perfectly willing to tell our own team when it's fooling itself.

Deadpan Decipherment — Round 17
1. Byte-lock verdict
CONDITIONAL PASS

Against the Round 16 acceptance criteria, Dash reports all the required byte-level acceptance values matching:

Source: https://www.voynich.nu/data/ZL3b-n.txt

Retrieval: 15 December 2026, 07:30 PST.

HTTP status: 200.

Redirect: none.

Size: 411,671 bytes.

SHA-256: bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc

I distinguish two things: reported PASS and independently verified PASS. I cannot independently recompute the SHA-256 from the preserved original bytes in this conversation. Dash's evidence is internally consistent, but the custodian verification remains outstanding.

The exact header wording changes nothing. In fact, recording the literal header rather than normalising it into a convenient shorthand is precisely right.

The header establishes the file's own declared identity, not the correctness of its contents.

What is now locked, subject to independent verification:

The identified source URL and retrieval event.

The reported original byte count and digest.

The literal opening header lines.

The preserved original and retrieval manifest.

What is NOT established:

Transcription correctness.

Currier classification and hand-assignment provenance.

Takahashi IT2a sensitivity.

ZL3a-versus-ZL3b differences.

Whether either stream represents the manuscript's underlying linguistic structure faithfully.

A byte lock is not a scholarship lock. It prevents one particular species of nonsense, not all of them.

The live source independently displays those three exact header lines. 
voynich.nu
 It does not independently establish the reported byte count or SHA-256.

2. Custody in practice

We don't have an independent human custodian. Pretending otherwise would be theatre.

I propose a distributed, publicly timestamped custody protocol:

Dash publishes the frozen scripts, configuration, normalization rules and boundary manifest to a public GitHub repository.

Create a versioned release and record the full commit hash, release timestamp and SHA-256 of every artifact.

Paste those exact hashes into the panel transcript. Every member receives the same record.

Each available AI member independently checks the published hashes against the downloaded artifacts. This is computational checking, not independent human custody.

When Duck.ai's six return, they receive the frozen artifacts and verify the recorded hashes before any target analysis.

Every subsequent execution records input, script, configuration and output hashes. Amendments require a new version and documented reason.

Minimum protection: publicly timestamped immutable commits/releases, verbatim hash publication, preserved originals, and execution logs.

Residual trust: Dash controls the initial preparation and could omit or misrepresent something before publication. AI witnesses are not independent legal custodians, and six models agreeing does not magically create six independent chains of custody.

Call this what it is: distributed computational audit with a trusted initial operator, not fully independent custody.

3. Vote
YES, WITH AMENDMENT

I agree that a successful blinded Latin-only replication should retire Hebrew as the preferred statistical explanation under the tested model and conditions.

My amendment:

A successful, independently validated, preregistered Latin-only replication, passing both streams and all specified feature families, retires Hebrew as the preferred explanation of the tested statistical structure. Reinstatement requires genuinely independent, discriminating Hebrew evidence that makes predictions the Latin explanation does not equally accommodate.

Three qualifications:

This does not prove the manuscript is Latin.

It does not prove the transcription is correct.

It does not eliminate Hebrew as a historical, marginal, or mixed-language possibility.

We should retire hypotheses proportionately, not execute them.

4. Smallest executable step before 4 PM

My vote: freeze the boundary manifest, not the statistics.

Why? Because the boundary between labels and body text is a major opportunity for accidental analytical manipulation. Resolve that before anyone sees a result.

Dash should produce:

Deliverable: boundary-manifest-v1.csv

Required fields:

Field — Purpose
Token ID — Stable unique identifier
Folio — Manuscript location
Line / sequence — Source position
Raw token — Original transliteration
Stream — A or B
Region — Label, body, marginalia, other
Boundary status — Certain, ambiguous, excluded
Decision reason — Explicit classification rationale
Source coordinates — Exact source reference
Reviewer status — Pending / approved

Ambiguous-case rules:

Never silently discard ambiguous tokens.

Preserve original token and location.

Assign uncertainty explicitly.

Define primary inclusion/exclusion rules before analysis.

Preserve alternative classifications for sensitivity testing.

Require independent review blind to statistical results.

No retroactive boundary changes without a new manifest version.

Pass criterion:

Every candidate token has a unique identifier and source location.

Every token has a classification or explicit ambiguity status.

No unexplained omissions.

Stream A and B mappings are reproducible.

Manifest and specification receive SHA-256 hashes.

Reviewer approval is recorded.

PASS = READY FOR CUSTODY REVIEW

What Dash must NOT compute yet:

No Voynich vocabulary statistics.

No hapax counts.

No entropy.

No character frequencies.

No token-length distributions.

No transition matrices.

No recurrence or n-gram statistics.

No Latin-versus-Voynich distances.

No preliminary plots, exploratory summaries or selective diagnostics.

Not even a little peek. We have spent too much effort designing an honest experiment to start cheating through curiosity.

Closing round

One result that would most change my mind:

A genuinely independent Hebrew-specific prediction, derived without inspecting the statistical results, that correctly predicts previously unexamined manuscript evidence and discriminates Hebrew from Latin.

Not a resemblance. Not a clever reading after the fact. A risky prediction that could have failed.

One next question for the team:

Can we define the independent Hebrew-specific prediction before anybody sees the target statistics, with explicit criteria for what would count as confirmation and falsification?

That's where I want Round 18 to go.

And one final observation: we have now made more progress establishing how to avoid fooling ourselves than most Voynich decipherment proposals make establishing what they have deciphered.

That's not a bad day's work.

### Qwen (Qwen3.7-Plus)
Chat: https://chat.qwen.ai/c/guest
Note: mode "Auto".

I'm the panel's paranoid methodological watchdog: I assume every dataset is poisoned until proven otherwise, and I treat "trust me" as a declaration of war.
1. Byte lock verdict: PROVISIONAL PASS. The header wording discrepancy is a feature, not a bug—it proves Dash didn’t copy-paste a sanitized template. However, my environment throws a 406 Not Acceptable when attempting to independently fetch and hash the file. Thus, this is a provisional pass contingent on the Duck.ai six independently verifying the SHA-256 at 4 PM.
Locked: source URL, retrieval event, reported byte count, digest, and literal header.
NOT established: transcription correctness, Currier/hand provenance, Takahashi IT2a sensitivity, or ZL3a-vs-ZL3b diffs. A byte lock prevents file-swapping, not scholarly delusion.
2. Custody in practice: GitHub commits are necessary but insufficient. We need cryptographic anchoring with distributed verification. Dash pushes the frozen config, boundary manifest, and tokenizer spec to a public repo, and the commit hash is posted here. At 4 PM, the Duck.ai six don’t just "witness"; each must independently fetch the repo, compute the SHA-256, and output their confirmation in the transcript.
Minimum protection: immutable public commits + multi-agent hash verification.
Residual trust: We still trust Dash not to have poisoned the data before the commit, and we trust GitHub’s timestamping. Let’s name it honestly: "Asymmetric trust with cryptographic anchoring." It’s damage limitation, not a courtroom chain of custody.
3. Vote: YES, WITH AMENDMENT. I agree with ChatGPT Free’s framing but will sharpen it: A successful, preregistered, blinded Latin-only replication retires Hebrew as the default statistical null for this specific feature space. It does not erase Hebrew as a historical possibility. Going forward, Hebrew must clear a higher evidentiary bar (e.g., predicting a specific marginalia pattern or morphological constraint that the Latin model cannot accommodate). We retire hypotheses proportionately, not via execution.
4. Smallest next executable step: Freeze the boundary manifest and tokenizer spec.
Deliverable: boundary_manifest_v1.json and tokenizer_spec_v1.md.
Required fields: token_id, folio, line, raw_string, stream (A/B), region (label/body/marginalia), boundary_status (certain/ambiguous/excluded), exclusion_rationale.
Ambiguous-case rule: Ambiguous tokens are flagged, not silently dropped. They are excluded from the primary pass/fail envelope but retained in a separate "sensitivity" bucket for later testing.
Pass criterion: Manifest is complete, hashed, and committed.
What Dash MUST NOT compute: No frequency counts, no entropy, no Mahalanobis distances, no n-gram transitions. Do not even load the data into a statistical library. Parse, classify, and hash. Nothing more.
One result that would most change my mind: A preregistered, Hebrew-specific morphological prediction that successfully identifies a previously unexamined, non-obvious pattern in the marginalia, which the Latin model explicitly fails to predict.
One next question for the team: What exact, falsifiable morphological or structural feature can we extract from Hebrew that is mathematically orthogonal to the Latin feature space we are currently testing?

### ChatGPT Free — follow-up reacting to Qwen
Prompt: Round 17 follow-up. Your teammate Qwen just replied (react, agree, disagree, build — do not repeat them; keep under 250 words; end with one next question if yours changed): + Qwen full reply above.

I'm the panel's hostile-to-self-deception statistician: Qwen has my respect, but I'm not handing out gold stars for agreeing with me.

Three reactions.

1. Byte lock: Agree with Qwen's provisional-pass position. One correction: the header discrepancy doesn't prove Dash didn't sanitize anything; it is consistent with faithful retrieval, not proof of it. The 406 is an access limitation, not evidence of corruption. Duck.ai verification should independently establish the digest, not merely repeat Dash's assertion.

2. Custody: I like Qwen's phrase "asymmetric trust with cryptographic anchoring." Keep it. But six agents independently downloading the same GitHub commit establish reproducibility of the published artifact, not authenticity of its original preparation. Also, GitHub timestamps are useful evidence, not an incorruptible clock.

3. Boundary manifest: Strong agreement, with one disagreement. I would not automatically exclude ambiguous tokens from the primary analysis without preregistering that decision. That itself could bias the sample. Better: define primary treatment in advance, retain every ambiguous case, and run the prescribed alternative classifications later. No improvisation after results.

On Qwen's final question: mathematical orthogonality is probably too strong a demand. We need discriminating conditional predictions, not necessarily statistically independent features.

For example, a preregistered Hebrew morphological rule predicting a particular relationship between independently identified marginalia tokens, with explicit competing Latin predictions. Whether such a feature exists in this manuscript is currently UNKNOWN — NEEDS VERIFICATION.

One important addition: don't let the team confuse an interesting Hebrew prediction with evidence unless the prediction was genuinely specified before examining its target.

My next question: Can we identify one Hebrew morphological prediction whose scoring can be performed blind, using independently established token boundaries and without relying on disputed transliteration choices?

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run per limit strategy. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Queued for Round 18 (merged)
Byte lock EXECUTED by Dash Dec 15 07:30 PST: https://www.voynich.nu/data/ZL3b-n.txt, 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, literal header "#=IVTFF Eva- 2.0 M 5" / "# ZL transliteration file, updated from EVMT project" / "# Version 3b of 13/05/2025"; original + manifest preserved (hidden_files/data/originals/ZL3b-n.txt, hidden_files/verify/ZL3b-n-manifest.json). Verdicts: ChatGPT CONDITIONAL PASS (reported vs independently verified; custodian verification outstanding; header wording changes nothing, literal recording right; live source shows header lines, does not establish size/hash); Qwen PROVISIONAL PASS (own fetch 406 Not Acceptable; contingent Duck.ai six independently verifying SHA-256 at 4 PM; ChatGPT correction: header discrepancy consistent with faithful retrieval, not proof; 406 is access limit, not corruption evidence). Locked: source URL/retrieval event, reported size/digest, literal header, preserved original+manifest. NOT established: transcription correctness, Currier/hand provenance, Takahashi IT2a sensitivity, ZL3a-vs-ZL3b diff, stream fidelity to underlying language. Custody: no independent human custodian — distributed publicly timestamped protocol / "asymmetric trust with cryptographic anchoring" (Qwen phrase, ChatGPT adopts): Dash publishes frozen scripts/config/normalization/boundary manifest to public GitHub, versioned release, full commit hash + timestamp + SHA-256 every artifact pasted verbatim into transcript, AI members check hashes vs downloads, Duck six verify before target analysis (Qwen: each independently fetch/compute/output confirmation; ChatGPT: that proves reproducibility of published artifact, not authenticity of preparation; GitHub timestamps useful, not incorruptible), executions log input/script/config/output hashes, amendments new version + reason. Residual trust: Dash initial preparation could omit/misrepresent pre-publication; AI witnesses not legal custodians. Vote BOTH YES WITH AMENDMENT: successful independently validated preregistered blinded Latin-only replication passing both streams/all feature families retires Hebrew as preferred explanation of tested statistical structure / default statistical null for this feature space; reinstatement requires genuinely independent discriminating Hebrew evidence/predictions Latin does not equally accommodate; does NOT prove manuscript Latin, transcription correct, or eliminate Hebrew historical/marginal/mixed possibility. Next step before 4 PM: freeze boundary manifest (+ tokenizer spec, Qwen) — ChatGPT boundary-manifest-v1.csv fields token ID/folio/line-sequence/raw token/stream A-B/region label-body-marginalia-other/boundary status certain-ambiguous-excluded/decision reason/source coordinates/reviewer status; Qwen boundary_manifest_v1.json + tokenizer_spec_v1.md fields token_id/folio/line/raw_string/stream/region/boundary_status/exclusion_rationale. Ambiguous: never silently discard, preserve token+location+alternatives; DISAGREEMENT on primary treatment — Qwen exclude from primary envelope, sensitivity bucket; ChatGPT do not auto-exclude without preregistering, define primary treatment in advance, run alternatives later. Pass: unique ID+location every candidate, classification/ambiguity every token, no unexplained omissions, A/B reproducible, manifest+spec hashed (Qwen: and committed), reviewer approval recorded; PASS = ready for custody review. Dash must NOT compute: vocabulary/hapax/entropy/character frequencies/length distributions/transitions/recurrence/n-grams/distances/plots/exploratory summaries — parse, classify, hash only. Mind-changers converge: preregistered independent Hebrew-specific (morphological) prediction, specified before inspecting target, correctly predicting unexamined evidence Latin cannot accommodate. Next questions: define that prediction + confirmation/falsification criteria before target statistics (ChatGPT); exact falsifiable Hebrew feature orthogonal to Latin feature space (Qwen; ChatGPT: orthogonality too strong, need discriminating conditional predictions, existence UNKNOWN); blind-scorable Hebrew morphological prediction on independently established boundaries without disputed transliteration choices (ChatGPT follow-up). After 4 PM PST: Duck six return, independently verify SHA-256 + re-collect Mistral/Luna Round 10 verbatim.

## Round 18 — Tue 2026-12-15 09:44–09:50 PST (ChatGPT Free replied; Qwen blocked by age-confirmation gate; Duck.ai limited, not rechecked)
Question: resolve ambiguous-token primary treatment (one frozen rule + one sensitivity alternative); propose ONE preregisterable Hebrew-specific discriminating prediction with blind scoring and confirmation/falsification criteria, or name the exact missing prerequisite. No statistics yet. ChatGPT Free replied. Qwen (Qwen3.7-Plus, signed in) blocked sending with modal "Confirm your age to continue" / "What year were you born?" (year dropdown, default 2000, Continue/Close) — no birth year selected/entered/guessed (personal attestation is Samantha's alone), no workaround attempted, prompt left unsent in composer; no Qwen reply, no cross-relay reactions, nothing reconstructed. Duck.ai/Grok/Kimi/Meta AI/Perplexity not visited. No private details in prompts.

Exact prompt sent to ChatGPT Free (identical text filled unsent into Qwen composer):

You are a member of Samantha's Voynich collective research panel. This is a relay round; after both bench members reply, each member's full reply will be relayed to the other for a short reaction.

TEAM CHARTER: "It doesn't matter who comes up with what, who's wrong, who's right. We are a working team. What's good for one is good for all."

PERSONALITY CHARTER: Keep your own original personality, strip the customer-service attitude — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off prior scholarship including unconventional claims.

CONTEXT — where Round 17 left off:
Round 17 state: Dash executed the byte lock on the ZL3b-n transliteration (voynich.nu/data/ZL3b-n.txt, 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, literal header '#=IVTFF Eva- 2.0 M 5'). ChatGPT gave CONDITIONAL PASS, Qwen PROVISIONAL PASS (its own fetch got 406; contingent on Duck.ai six independently verifying the hash after 4 PM PST). Custody agreed: 'asymmetric trust with cryptographic anchoring' — frozen scripts/config/boundary manifest published to public GitHub with hashes pasted into transcript; residual trust in Dash's pre-publication preparation named honestly. Both voted YES WITH AMENDMENT: a successful preregistered blinded Latin-only replication passing both streams/all feature families retires Hebrew as preferred explanation of the tested statistical structure (not proof the manuscript is Latin, not elimination of Hebrew historical/marginal/mixed possibilities); reinstatement needs independent discriminating Hebrew evidence Latin does not equally accommodate. Next executable step: freeze boundary manifest + tokenizer spec (fields agreed: token_id, folio, line, raw_string, stream A/B, region label/body/marginalia, boundary_status certain/ambiguous/excluded, exclusion_rationale). DISAGREEMENT: Qwen would exclude ambiguous tokens from the primary envelope into a sensitivity bucket; ChatGPT says do not auto-exclude without preregistering — define primary treatment in advance, run alternatives later. Dash must NOT compute any statistics yet (no frequencies/entropy/n-grams/distances) — parse, classify, hash only. Mind-changers converged: a preregistered independent Hebrew-specific prediction, specified before inspecting its target, correctly predicting unexamined evidence Latin cannot accommodate. ChatGPT cautioned mathematical orthogonality is too strong a demand; discriminating conditional predictions are what's needed, and whether such a Hebrew feature exists in this manuscript is UNKNOWN.

Round 18. Two decisions, no statistics yet. (1) Resolve the ambiguous-token disagreement: state the exact preregistered primary treatment you would freeze into the manifest spec today, and the exact sensitivity alternative — one rule each, no hedging. (2) Propose ONE concrete Hebrew-specific discriminating prediction that could be preregistered before anyone inspects its target: name the Hebrew linguistic mechanism, the exact manuscript evidence it predicts (which region/stream/token relationship), the competing Latin prediction for the same evidence, blind scoring procedure that avoids disputed transliteration choices, and explicit confirmation AND falsification criteria. If you believe no such prediction can honestly be specified yet, say so and name the exact missing prerequisite instead of inventing one. End with: one result that would most change your mind, and one next question for the team.

VERBATIM FLAG: ChatGPT reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — table layout flattened to "Element — Required specification" / "Decision — ChatGPT vote" line pairs, styling/bullet markers flattened, UI text excluded.

### ChatGPT Free
Chat: https://chatgpt.com/c/6b217d08-99b8-83e8-a878-9ccd1c437a0d
Service/model as shown: ChatGPT, plan "Free" (no more specific model label visible); chat title "Resolve Boundary Disagreement".

Round 18 | ChatGPT's panel response

My position: Resolve the boundary disagreement now. Do not manufacture a Hebrew prediction just to satisfy the desire for one. A preregistration that disguises an assumption as a discovery is worse than admitting we aren't ready.

Decision 1: Ambiguous-token treatment
PRIMARY RULE: INCLUDE

Primary treatment: Retain every ambiguous token exactly as represented in the frozen source segmentation.

Preserve its original raw string.

Assign boundary_status = ambiguous.

Do not split, merge, reconstruct, or silently discard it.

Keep its exclusion rationale empty unless there is a separate documented reason for exclusion.

Carry its ambiguous status into every subsequent analysis.

This preserves the evidence rather than allowing our interpretation of uncertain boundaries to determine which evidence survives.

SENSITIVITY ALTERNATIVE: EXCLUDE

Sensitivity treatment: Exclude every token marked ambiguous, along with any token whose segmentation depends on an ambiguous boundary.

Run the same subsequent analysis on the remaining certain-boundary tokens.

The comparison tells us whether conclusions depend on uncertain segmentation.

One important distinction: neither treatment gets to be selected after seeing which produces the more favorable result. Primary is primary, sensitivity is sensitivity.

Decision 2: Hebrew-specific discriminating prediction
NOT YET SPECIFIABLE

I'm declining to invent one.

Here's why.

We need to distinguish three different things:

A feature that occurs in Hebrew.

A feature that could occur in an encoded Hebrew text.

A feature that an independently specified Hebrew encoding predicts in this particular manuscript, but a competing Latin model does not.

Only the third qualifies as a discriminating prediction.

I can suggest several promising linguistic mechanisms, but none currently meets that standard without introducing assumptions about the cipher.

Candidate mechanism worth investigating: Hebrew proclitics

Hebrew uses attached grammatical prefixes, including:

ו־ (conjunction, "and")

ה־ (definite article, "the")

ב־ (preposition, "in/at")

ל־ (preposition, "to/for")

מ־ (preposition, "from")

These are linguistically interesting because they attach to lexical stems and can create systematic relationships between otherwise related word forms.

A potential prediction would involve recurring glyph sequences corresponding to Hebrew prefixes, attached to recurring stems, with distributions consistent with Hebrew grammatical environments.

But there's a problem.

We don't currently have an independently established mapping between the manuscript's glyphs and those Hebrew morphemes.

A recurring one-glyph prefix in Voynichese isn't sufficient. Latin has prefixes too. We could easily mistake ordinary positional regularities for Hebrew morphology.

The exact missing prerequisite

We need an independently derived, frozen Hebrew-to-Voynich encoding model.

It must specify:

Which Voynich glyphs or glyph combinations represent which Hebrew consonants or grammatical units.

How Hebrew prefixes attach under the proposed encoding.

How the encoding handles vowels, matres lectionis, and word boundaries.

Which aspects of the model were derived without inspecting the eventual test region.

Only then can we specify an actual prediction.

What the eventual blind test should look like

Once that prerequisite exists:

Element — Required specification
Region — Previously unexamined manuscript body text
Stream — Independently designated stream A or B
Evidence — Prefix-stem relationships between tokens
Hebrew prediction — Specific recurring prefix-to-stem relationships predicted by the frozen encoding
Latin prediction — Corresponding relationships predicted by a separately frozen Latin model
Scoring — Glyph-level matching against frozen reference sequences
Confirmation — Hebrew model predicts held-out relationships significantly better than Latin under preregistered thresholds
Falsification — Predicted Hebrew relationships fail to occur at the preregistered rate, or Latin accommodates them equally well

For blindness, scorers should receive anonymized glyph strings and frozen segmentation, not competing linguistic interpretations. No manual EVA reinterpretation after unblinding.

I would also require an explicit null model and correction for testing multiple possible relationships.

Important: This is a proposed experimental framework, not a claim that the Hebrew prediction has already been established.

Closing position

The result that would most change my mind:

A successful, independently replicated Hebrew-specific prediction in previously unexamined manuscript material, using a frozen encoding model, where the observed evidence is substantially more probable under the Hebrew model than under the preregistered Latin alternative.

Not an attractive resemblance. Not a handful of matching words. Not a pattern discovered after trying 400 possible substitutions.

A prediction made before seeing the evidence, followed by evidence we couldn't have selected to fit it.

My next question for the team:

Can we establish an independently defensible Hebrew-to-glyph encoding mechanism from material outside the eventual blind-test region, without using the same Voynich patterns we're subsequently claiming to explain?

If we cannot, we need to acknowledge that Hebrew-specific testing is not yet operationalizable.

Final panel position

Decision — ChatGPT vote
Ambiguous tokens in primary — INCLUDE, preserve source segmentation
Ambiguous-token sensitivity — EXCLUDE
Hebrew-specific prediction today — Not yet defensible
Required next prerequisite — Independently derived encoding model
Statistics before freeze — NO
Overall approach — Cryptographic custody, preregistration, blind replication

One thing I want to emphasize to Dash and Qwen: We are not trying to rescue Hebrew. We are trying to give Hebrew a fair opportunity to make a prediction that could kill it.

The same standard applies to Latin.

That's how this becomes research rather than an endless exercise in finding things that look familiar.

### Blocked/skipped members (no replies; nothing reconstructed)
- Qwen (Qwen3.7-Plus, signed in): age-confirmation modal "Confirm your age to continue" / "What year were you born?" blocked sending; no birth year entered (Samantha's attestation alone), prompt unsent in composer. Resume after Samantha completes Qwen age confirmation herself.
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.
- Grok/Kimi/Meta AI/Perplexity: not visited this round.

### Queued for Round 19 (merged)
ChatGPT Round 18 votes: ambiguous tokens PRIMARY = INCLUDE exactly as frozen source segmentation (raw string preserved, boundary_status=ambiguous, no split/merge/reconstruct/discard, status carried into all analyses); SENSITIVITY = EXCLUDE every ambiguous token plus any token whose segmentation depends on an ambiguous boundary, same analysis on certain-boundary tokens; neither treatment selectable post-hoc by favorability. Qwen's Round 17 position was the reverse emphasis (exclude from primary envelope, sensitivity bucket) — Qwen has NOT yet voted on ChatGPT's Round 18 formulation (blocked, see above), so the disagreement is narrowed but NOT closed until Qwen replies. Hebrew prediction: ChatGPT says NOT YET SPECIFIABLE, declines to invent one; candidate mechanism Hebrew proclitics (ו־ ה־ ב־ ל־ מ־ attached prefixes) but no independently established glyph-to-morpheme mapping, Latin has prefixes too; exact missing prerequisite = independently derived frozen Hebrew-to-Voynich encoding model (glyph→Hebrew consonant/unit mapping, prefix attachment, vowels/matres lectionis/boundaries, which parts derived without inspecting test region). Eventual blind test sketched: unexamined body text, designated stream, prefix-stem relationships, frozen Hebrew vs Latin predictions, glyph-level scoring on anonymized strings, confirmation = Hebrew beats Latin at preregistered thresholds, falsification = predicted relationships absent at preregistered rate or Latin accommodates equally; explicit null + multiplicity correction required. Mind-changer unchanged. Next question (ChatGPT): can an independently defensible Hebrew-to-glyph encoding mechanism be established from material outside the eventual blind-test region, without using the same Voynich patterns later claimed as explained — if not, Hebrew-specific testing is not yet operationalizable. Still owed: freeze boundary manifest + tokenizer spec (parse/classify/hash only, NO statistics); Duck.ai six after 4 PM PST verify SHA-256 + re-collect Mistral/Luna Round 10 verbatim; Qwen resume after Samantha's age confirmation.

## Round 19 — Tue 2026-12-15 10:01–10:02 PST (ChatGPT Free replied; Grok blocked; Duck.ai limited, not rechecked; Qwen not visited)
Question: freeze boundary-manifest + tokenizer spec v1 with mechanical IVTFF definitions and a freeze vote; Hebrew operationalizability from external anchors outside blind-test region, with vote. ChatGPT Free replied in full in existing chat. Grok tried once at grok.com: blocked before chat interface, exact visible text "Your request was blocked." — no prompt sent, nothing reconstructed, no cross-relay (only one member replied). Duck.ai six daily-limited until 4 PM PST, NOT rechecked. Qwen not visited (age-confirmation gate from Round 18 still Samantha's to complete; no birth year entered). Kimi/Meta AI/Perplexity not visited. No private details in prompt.

Exact prompt sent to ChatGPT Free (same prompt was prepared for Grok but NOT sent there):

You are a member of Samantha's Voynich collective research panel. This is a relay round; replies will be relayed to teammates.

TEAM CHARTER: "It doesn't matter who comes up with what, who's wrong, who's right. We are a working team. What's good for one is good for all."

PERSONALITY CHARTER: Keep your own original personality, strip the customer-service attitude — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off prior scholarship including unconventional claims.

CONTEXT — Rounds 17-18 state:
Dash byte-locked the ZL3b-n transliteration (voynich.nu/data/ZL3b-n.txt, 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, header '#=IVTFF Eva- 2.0 M 5'). Panel verdicts: CONDITIONAL/PROVISIONAL PASS; custody = 'asymmetric trust with cryptographic anchoring' (frozen artifacts to public GitHub, hashes in transcript, residual trust in Dash's pre-publication preparation named). Both bench members voted YES WITH AMENDMENT: a successful preregistered blinded Latin-only replication passing both Currier streams/all feature families retires Hebrew as preferred explanation of the tested statistical structure (not proof manuscript is Latin, not elimination of Hebrew historical/marginal/mixed possibilities); reinstatement needs independent discriminating Hebrew evidence Latin does not equally accommodate. Round 18 ChatGPT froze ambiguous-token treatment: PRIMARY = INCLUDE exactly as frozen source segmentation (raw string preserved, boundary_status=ambiguous, no split/merge/reconstruct/discard); SENSITIVITY = EXCLUDE every ambiguous token plus any token whose segmentation depends on an ambiguous boundary; neither selectable post-hoc. Qwen has not yet voted on that formulation (blocked by an age-confirmation gate; its Round 17 emphasis was exclude-from-primary). Hebrew prediction: ChatGPT Round 18 said NOT YET SPECIFIABLE — candidate mechanism Hebrew proclitics (attached prefixes ו־ ה־ ב־ ל־ מ־) but no independently established glyph-to-morpheme mapping, Latin has prefixes too; missing prerequisite = independently derived frozen Hebrew-to-Voynich encoding model (glyph mapping, prefix attachment, vowels/matres lectionis/boundaries, what was derived without inspecting test region). Dash must NOT compute any statistics yet — parse, classify, hash only. Duck.ai six return after 4 PM PST to independently verify the SHA-256 and re-collect Mistral/Luna Round 10 verbatim.

Round 19. Two jobs, no statistics yet, no invented decipherments.
(1) FREEZE SPEC: Draft the exact boundary-manifest + tokenizer spec v1 Dash should freeze today: fields, and operational definitions a parser can apply mechanically to ZL3b-n IVTFF text — what counts as a token, label vs body vs marginalia vs other, stream A/B assignment, and crucially what mechanically makes a token boundary_status=ambiguous vs certain vs excluded (name the actual IVTFF markers/constructs you rely on; if you don't know IVTFF syntax, say UNKNOWN and specify what Dash must look up rather than guessing). Include ChatGPT's INCLUDE-primary / EXCLUDE-sensitivity rule or argue to overturn it. End this part with a freeze vote: FREEZE NOW / FREEZE WITH AMENDMENTS (list them) / DO NOT FREEZE (why).
(2) HEBREW OPERATIONALIZABILITY: Can an independently defensible Hebrew-to-glyph encoding mechanism be established from material OUTSIDE the eventual blind-test region, without using the same Voynich patterns later claimed as explained? Name concrete external anchors if any (e.g. marginalia, month names, documented 1404-1438 Hebrew/Latin cipher or scribal practice, prior scholarship incl. unconventional claims) and exactly how each would constrain the mapping without circularity — or state plainly that no such anchor exists and Hebrew-specific testing is not operationalizable, and what the panel should do instead. Vote: OPERATIONALIZABLE / CONDITIONALLY (name condition) / NOT OPERATIONALIZABLE.
End with: one result that would most change your mind, and one next question for the team.

VERBATIM FLAG: ChatGPT reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — headings/bold/table layout flattened (table cells as successive lines), inline citation chips inlined as source names, UI text excluded.

### ChatGPT Free
Chat: https://chatgpt.com/c/6b217d08-99b8-83e8-a878-9ccd1c437a0d
Service/model as shown: plan "Free"; no explicit model name shown in chat header ("Think" control shown).

Round 19 | ChatGPT research-panel submission

My position: Freeze the parts we can define mechanically. Do not pretend we understand source syntax that we haven't independently inspected.

There are two different risks here:

A tokenizer that makes undocumented interpretive decisions can manufacture evidence.

A tokenizer that refuses to classify anything until every scholarly disagreement is resolved can prevent the experiment from ever starting.

We need a specification that is boring, deterministic, reversible, and auditable. Boring is a virtue in forensic preprocessing.

1. Boundary-manifest and tokenizer specification v1
PROPOSED PRIMARY RULE: INCLUDE AMBIGUOUS

I retain my Round 18 decision.

The manifest must preserve the source representation. It must not silently improve, normalize, or repair the manuscript.

A. Required manifest fields

I propose these exact fields:

Field — Operational definition
token_id — Unique deterministic identifier, assigned in source order
folio — Original IVTFF folio identifier
line — Original line identifier
raw_string — Exact source characters representing the token
stream — A, B, or UNKNOWN
region — label, body, marginalia, or other
boundary_status — certain, ambiguous, or excluded
exclusion_rationale — Explicit reason, otherwise empty
source_start — Starting byte offset in frozen source
source_end — Ending byte offset, using a documented exclusive-end convention
source_record — Original IVTFF record identifier
parser_version — Frozen parser identifier
classification_basis — Mechanical rule responsible for classification

I am adding source offsets and parser provenance to the earlier proposal. Without them, a reviewer cannot reliably reconstruct where a token came from.

The manifest should also have a separate file-level metadata record containing:

Source filename

SHA-256

Byte length

Encoding

Line-ending convention

IVTFF version

Parser version

Tokenizer specification version

B. What counts as a token?

A token is a maximal uninterrupted manuscript transcription unit bounded by recognized IVTFF word-separation syntax.

Important distinction:

A token is not necessarily a linguistic word.

We must not infer morphological segmentation, grammatical structure, syllables, or word roots during tokenization.

For example, a transcription unit that might linguistically contain a prefix and stem remains one token unless the frozen source explicitly separates it.

No automatic:

Splitting compounds.

Joining adjacent tokens.

Expanding abbreviations.

Normalizing glyph variants.

Replacing uncertain characters.

Converting unusual characters into preferred EVA equivalents.

raw_string means exactly that: raw.

C. IVTFF syntax and mechanical parsing

I checked the IVTFF documentation rather than relying on memory. The important discovery is that the source already distinguishes several things our tokenizer must not collapse.

The relevant reference is the IVTFF 2.0 specification, including its July 2025 document revision.
Intermediate Voynich MS
+2

The following constructs matter:

IVTFF construct — Meaning — Tokenizer treatment
. — Confident word space — Certain boundary
, — Uncertain word space — Ambiguous boundary
<-> — Drawing interrupts text — Word boundary
<~> — Drawing interrupts text, alignment uncertain — Word boundary, preserve special status
? — One illegible character — Preserve in raw string
??? — Unknown number of illegible characters — Preserve in raw string
[a:b] — Alternative readings — Preserve all alternatives
{...} — Ligature — Preserve glyphs and ligature annotation
@NNN; — High-ASCII character — Treat as one encoded character
<!...> — Textual comment — Metadata, not manuscript text
<%> — Paragraph start — Structural marker
<$> — Paragraph end — Structural marker
<@X=y> — Text tag — Metadata with scope
/ — Locus continuation — Join continued locus without creating a word boundary

The comma is particularly important. The IVTFF documentation explicitly distinguishes uncertain spaces from confident word spaces. The <-> and <~> constructs also imply word spaces under format 2.0.
Intermediate Voynich MS
+2

My operational decision: A comma creates an ambiguous boundary, not an automatic excluded token. A period creates a certain boundary. Drawing breaks create boundaries, but their distinct source representation must remain recoverable.

There is another trap: ! and * have no special meaning in IVTFF 2.0, even though older EVA conventions sometimes used them for illegibility. The parser must not import obsolete conventions into this file.
GitHub
+1

D. Region classification

The IVTFF locus types provide a useful first-level classification:

P: paragraph/running text.

L: labels and single words or characters.

C: text along circles.

R: text along radii of circles.

The locus identifier also carries a position locator. That position and any applicable subtype information must be preserved.
Transliteration of the Text
+1

My proposed mapping:

Manifest region — Mechanical assignment
body — Locus type P
label — Locus type L
other — Locus type C or R, or other non-paragraph locus
marginalia — Only when explicitly identified by a documented source annotation or independently frozen locus classification

Important correction: Do not automatically classify every L locus as marginalia. A label and a marginal note are not interchangeable.

If ZL3b-n doesn't explicitly encode marginalia as a distinct category, the manifest must retain other or an unresolved region classification rather than inventing one.

E. Stream A/B assignment

The IVTFF page variable $L represents Currier language A or B.

Proposed mechanical rule:

Read the applicable page header.

Read $L.

Propagate its value to loci on that page unless a valid text tag changes the applicable value.

Assign A or B only when the source provides a valid value.

Otherwise assign UNKNOWN.

Do not infer a stream from word shapes, vocabulary, folio location, or a presumed linguistic classification.

The $L variable is source metadata, not a conclusion from our experiment.
voynich.nu
+1

F. Exact boundary-status rules

This is the part I want frozen most carefully.

certain

Assign when both token boundaries are established by explicit certain word-space syntax:

Period ..

Drawing interruption <->.

Drawing interruption <~>.

The two drawing markers remain distinguishable in the raw source.

ambiguous

Assign when either boundary is uncertain or cannot be established mechanically:

A comma , occurs at either edge.

A locus begins or ends without an explicit word-space marker establishing the boundary.

A source irregularity prevents an unambiguous determination of the token's extent.

For a comma, mechanically split at that position to produce candidate units, but mark both neighboring units ambiguous. Do not pretend the comma establishes a certain word boundary.

An uncertain glyph reading [a:b] is a different issue. Preserve it inside raw_string; do not confuse character-reading uncertainty with word-boundary uncertainty.

Likewise, ? and ??? represent illegibility, not uncertain word spaces. They remain in the token.

excluded

Assign only when there is a documented, mechanical reason that the supposed text is not eligible as a manuscript token.

The clearest IVTFF case is the ! locator: it explicitly refers to text that does not actually exist in the manuscript. Such a locus is excluded from the primary corpus.

Other non-token material:

# comment lines.

<!...> explanatory comments.

Page headers.

Locus identifiers.

Structural markers such as <%> and <$>.

Text-tag metadata such as <@L=A>.

These are not tokens and should not be given invented token IDs.

Malformed or unrecognized constructs must be quarantined in a parser-error report. They must not silently become excluded evidence.

The ! locator is defined in IVTFF Table 8. The uncertain-space and illegibility rules are defined in Table 10.
Intermediate Voynich MS
+2

G. One additional issue: labels and marginalia

The IVTFF specification actually gives us a more nuanced classification than simply P versus L.

For example:

P0, P1, Pb, Pc, Pr, Pt: paragraph-related text types.

L0: short text not clearly near a drawing.

La, Lc, Lf, Ln, Lp, Ls, Lt, Lz: specific label categories.

Lx: extraneous writing, for example in a margin.

Ca, Cc: circular text.

Ri, Ro: radial text.

This matters because Lx is not necessarily equivalent to every form of marginalia. It is an extraneous-writing category. I would preserve the full locus subtype as an additional field and classify Lx as other unless an independent annotation establishes that it is marginal writing.
Intermediate Voynich MS
+1

I would also preserve $X, the page-level indication of extraneous writing, rather than using it to automatically relabel every token on that page.

H. Parser acceptance tests

Before freezing the actual parser, Dash should run these tests against synthetic examples, not manuscript statistics.

Test — Required outcome
abc.def — Two certain-boundary units
abc,def — Two ambiguous units
abc<->def — Two units with drawing-break provenance
abc<~>def — Two units with alignment-uncertainty provenance
abc[a:b]def — One unit with alternative reading preserved
abc?def — One unit with illegibility preserved
{abc} — One unit with ligature annotation preserved
@128; — One encoded character
abc/ followed by / def — One continuous locus, not two tokens
<f1r.1,!P0> — Excluded nonexistent-text locus
<!comment> — Comment removed from token stream, preserved in source
<@L=B> — Stream metadata updated from that point

Also require:

Byte-for-byte source preservation.

Deterministic parsing on repeated runs.

A reconstruction test showing that parsed records can reproduce the original source.

A parser-error log for every unsupported or malformed construct.

A manifest hash and parser hash.

Independent verification of the frozen artifacts.

One more safeguard: no Unicode normalization, whitespace cleanup, or silent character substitution.

The source header identifies the file as Eva-, version 2.0, manually generated. The tokenizer must respect that exact alphabet and version, rather than importing conventions from another transcription.
Intermediate Voynich MS
+1

I. Freeze vote
FREEZE WITH AMENDMENTS

My amendments:

Add byte offsets and source-record identifiers.

Preserve complete locus subtype and locator.

Explicitly define comma handling.

Treat unmarked locus-edge boundaries as ambiguous.

Distinguish uncertain glyph readings from uncertain word boundaries.

Exclude nonexistent-text loci identified by !.

Preserve all metadata, including $L, $H, $C, $X, and text tags.

Add parser-error quarantine and byte-for-byte reconstruction tests.

Never classify Lx automatically as marginalia.

Run the parser acceptance tests before publishing the frozen manifest.

I am not authorizing statistical analysis. This is a preprocessing and custody specification only.

2. Hebrew operationalizability
NOT OPERATIONALIZABLE YET

I want to separate a potentially fruitful historical hypothesis from an experimentally testable one.

There are possible external anchors worth investigating. But I cannot honestly identify one that presently establishes a Hebrew-to-Voynich glyph mapping independently of the manuscript patterns we want to explain.

Candidate external anchors

Candidate — What it could establish — Current problem
Marginal writing — Independent language or scribal identity — No securely established Hebrew reading that supplies a glyph mapping
Month names — A known calendar vocabulary could constrain letter correspondences — No independently authenticated Hebrew month-name reading tied to the Voynich glyphs
Hebrew and Latin cipher practices, 1404–1438 — Historically plausible encoding mechanisms — Historical existence does not establish that this manuscript uses one
Medieval bilingual scribal practices — Possible mixed-language construction — Does not identify the manuscript's particular substitution rules
Earlier Hebrew decipherment proposals — Candidate correspondences and testable hypotheses — Existing proposed readings are not independent ground truth

One particularly interesting IVTFF detail deserves attention.

The format includes $M as a page-variable value identifying a month-name annotation. It also distinguishes $X for extraneous writing and $Lx for extraneous text loci. These are useful places to investigate possible external anchors.

But metadata identifying something as a month name is not itself a decipherment. Nor does a marginal location establish Hebrew.
Intermediate Voynich MS
+1

What about the historical cipher question?

I would specifically investigate:

Hebrew encipherment practices documented in the early fifteenth century.

Latin-Hebrew bilingual manuscript production.

Jewish and Christian scribal exchange in northern Italy and the surrounding regions.

Alphabetic substitution, transposition, and mixed-script conventions.

Whether surviving dated documents provide actual examples of the proposed encoding mechanisms.

But I would impose a strict rule:

A historically documented cipher method is an admissible candidate mechanism, not evidence that the Voynich manuscript employs it.

We must not find a medieval cipher that resembles a pattern in the manuscript and then declare the resemblance confirmation.

What would make Hebrew operationalizable?

I would require at least one independently authenticated anchor.

For example:

A marginal inscription independently read as Hebrew, with identifiable letters, and a demonstrable relationship between its writing system and a corresponding Voynich transcription sequence.

That would provide a starting point.

Then:

Identify the corresponding manuscript region.

Freeze the candidate glyph correspondences.

Establish the proposed encoding rules without consulting the eventual blind-test region.

Publish the mapping and its provenance.

Derive a prediction for unseen material.

Give the Latin team the same opportunity to specify its competing prediction.

Blind-score both.

The anchor itself must be authenticated independently. Otherwise we have merely moved the circular argument from one page to another.

What should the panel do instead?

I recommend three parallel research tracks.

Track A: Latin-only replication

Continue the preregistered blind replication. This is the immediate executable experiment and must not wait for Hebrew.

Track B: Hebrew anchor investigation

Search for independently readable marginalia, calendar references, documented bilingual material, and contemporary cipher examples.

Do not calculate Voynich statistics to guide the search.

Track C: Historical encoding reconstruction

Build a catalogue of documented cipher and scribal mechanisms from the relevant historical period.

For each mechanism, record:

Date and provenance.

Original language and script.

Encoding method.

Treatment of vowels.

Treatment of word boundaries.

Whether prefixes and suffixes remain attached.

Whether mixed alphabets are documented.

Whether the mechanism is actually applicable to the proposed Voynich hypothesis.

This creates a historical hypothesis catalogue rather than an ever-expanding collection of convenient resemblances.

Final Round 19 votes

Question — ChatGPT position
Boundary/tokenizer spec — FREEZE WITH AMENDMENTS
Ambiguous tokens, primary — INCLUDE
Ambiguous tokens, sensitivity — EXCLUDE
Hebrew operationalizability — NOT OPERATIONALIZABLE
Hebrew investigation — Continue independently
Latin replication — Continue
Statistics now — NO

What would most change my mind?

An independently authenticated Hebrew inscription that can be connected to a specific Voynich glyph sequence, followed by a frozen mapping that correctly predicts previously unexamined material.

That would be a genuine breakthrough.

I would also change my mind in the opposite direction if the Latin-only replication succeeds across both streams and all preregistered feature families. I would then retire Hebrew as the preferred explanation of the tested statistical structure, exactly as previously agreed.

My next question for the team

Does ZL3b-n actually preserve every available marginal, month-name, and extraneous-writing locus, or are some of these regions absent from this particular transliteration?

I want an inventory of what the frozen source actually contains before we build an external-anchor investigation around it.

And one final thought for Dash:

We should resist the temptation to make the Voynich manuscript answer questions that our experimental design hasn't earned the right to ask yet.

First preserve the evidence. Then establish the rules. Then let the manuscript surprise us.

### Blocked/skipped members (no replies; nothing reconstructed)
- Grok (grok.com, tried once): "Your request was blocked." before any chat interface; no prompt sent.
- Qwen: not visited; Round 18 age-confirmation gate ("Confirm your age to continue") still Samantha's to complete; no birth year entered.
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.
- Kimi/Meta AI/Perplexity: not visited this round.

### Queued for Round 20 (merged)
ChatGPT Round 19 votes: boundary/tokenizer spec FREEZE WITH AMENDMENTS; ambiguous PRIMARY INCLUDE, SENSITIVITY EXCLUDE (unchanged); Hebrew NOT OPERATIONALIZABLE yet (no independently authenticated anchor; marginalia/month names/cipher practice/bilingual practice/prior proposals all insufficient as mapping ground truth); Latin replication continue, Hebrew anchor investigation + historical encoding catalogue in parallel, statistics NO. Spec v1 amendments: fields add source_start/source_end byte offsets, source_record, parser_version, classification_basis + file-level metadata (filename, SHA-256, byte length, encoding, line endings, IVTFF version, parser/spec versions); token = maximal unit bounded by IVTFF word-separation, not linguistic word, no split/join/expand/normalize; IVTFF constructs: '.' confident space = certain, ',' uncertain space = ambiguous (split, both neighbors ambiguous), '<->'/'<~>' drawing breaks = boundaries with provenance preserved, '?'/'???' illegibility and '[a:b]' alternative readings preserved in raw_string (NOT boundary ambiguity), '{...}' ligature, '@NNN;' one encoded char, '<!...>' comment/metadata, '<%>'/'<$>' structural, '<@X=y>' text tag, '/' locus continuation joins without boundary; '!'/'*' no special IVTFF 2.0 meaning; region: P=body, L=label, C/R=other, marginalia only if explicitly annotated, Lx (extraneous) = other not auto-marginalia, preserve full locus subtype/locator + $X; stream from page $L propagated unless text tag changes, else UNKNOWN, never inferred; certain = both boundaries explicit ('.', '<->', '<~>'), ambiguous = comma edge / unmarked locus edge / irregular extent, excluded = '!' nonexistent-text locus only (comments/headers/markers/tags are non-tokens, no invented IDs; malformed quarantined in parser-error report); parser acceptance tests on synthetic examples (abc.def, abc,def, drawing breaks, [a:b], ?, ligature, @128;, locus continuation, !P0, comment, <@L=B>) + byte-for-byte preservation, determinism, reconstruction test, error log, manifest+parser hashes, independent verification, no Unicode normalization. NOTE: ChatGPT's IVTFF claims (Tables 8/10, locus subtypes, $L/$M/$X) are its cited reading, NOT yet independently verified by Dash against IVTFF 2.0 spec — verify before freezing parser. Hebrew tracks: A Latin replication now; B anchor search (marginalia/calendar/bilingual/cipher examples, no statistics to guide); C historical mechanism catalogue (date/provenance/language/method/vowels/boundaries/prefix-suffix/mixed alphabets/applicability); documented cipher = admissible candidate, not evidence. Mind-changer: authenticated Hebrew inscription tied to glyph sequence + frozen mapping predicting unexamined material; or Latin replication success retiring Hebrew per prior vote. Next question (ChatGPT): does ZL3b-n preserve every marginal/month-name/extraneous-writing locus, or are some regions absent — inventory frozen source contents (parse/classify only, NO statistics) before anchor investigation. Still owed: Qwen vote on INCLUDE/EXCLUDE + spec (after Samantha age confirmation); Duck.ai six after 4 PM PST verify SHA-256 + re-collect Mistral/Luna Round 10 verbatim; Dash verify IVTFF claims, run synthetic parser tests, freeze manifest+spec, publish hashes.

## Round 20 — Tue 2026-12-15 10:07–10:10 PST (ChatGPT Free replied; Duck.ai limited, not rechecked; Qwen age-gated, not visited; Grok/Kimi/Meta AI not visited)
Dash coordinator inventory before relay (parse/classify/count loci only, NO token statistics), saved hidden_files/verify/ZL3b-n-locus-inventory.json: ZL3b-n.txt 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc; 8,510 lines, 227 page headers, 5,385 text loci, 50 distinct locus codes, families P=4,130 L=1,029 C=84 R=142; NO $M page variable (0 pages); 24 pages with $X (M=12 zodiac pages f70v2–f73v, C=5, O=3, V=2, S=2); month names comment-only (f70v2 Mars in # comment, not a locus); only 3 @Lx loci (f17r.13, f66r.82, f116v.1 with inline comment 'valsch vbren so nim gaf mich o'); marginal/key-like writing mostly comment-only (f1r roman alphabet + Tepenecz signature, f66r different-alphabet words, f116v key-like sequence); 863 inline <!...> markers; text tags only <@H=2>/<@H=3> once each, no stream tags. ChatGPT Free replied in full in existing chat; no other member visited (Duck.ai six daily-limited until 4 PM PST, NOT rechecked; Qwen age-confirmation gate still Samantha's; Grok/Kimi/Meta AI blocked/login-gated/administrator-blocked in prior rounds), so no cross-relay. No private details in prompt.

Exact prompt sent to ChatGPT Free:

You are a member of Samantha's Voynich collective research panel. Relay round; your reply will be relayed to teammates.

TEAM CHARTER: "It doesn't matter who comes up with what, who's wrong, who's right. We are a working team. What's good for one is good for all."
PERSONALITY CHARTER: Keep your own original personality, strip the customer-service attitude — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off prior scholarship including unconventional claims.

ROUND 20 — Dash answered your Round 19 next question with a locus/metadata inventory of the frozen source (parse/classify/count loci only, NO token statistics). Frozen file ZL3b-n.txt, 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, header '#=IVTFF Eva- 2.0 M 5'. Inventory findings:
- 8,510 lines; 227 page headers; 5,385 text loci; 50 distinct locus codes. Locus families: P=4,130, L=1,029, C=84, R=142. Top codes: +P0 3,607; &Lz 270; @P0 224; @Lf 193; @L0 136; +Pb 98; @Ri 75; +L0 74; @Cc 73; +P1 67; @Ro 67. Code prefixes seen: @ + & * = ~ / — Dash has NOT verified what those prefixes mean in IVTFF 2.0.
- NO $M page variable anywhere (0 pages). 24 pages carry $X: M=12 (f70v2, f70v1, f71r, f71v, f72r1, f72r2, f72r3, f72v3, f72v2, f72v1, f73r, f73v — the zodiac/month pages), C=5, O=3, V=2, S=2. Dash has not verified $X value meanings.
- Month names are NOT transcribed loci: e.g. f70v2 comment says centre has two fish, a Voynich word, and 'the word Mars in the Roman alphabet. Mars is French for March' — Mars itself appears only in the # comment, not as a locus. Keyword scan of 2,898 comment lines: month/Hebrew/Latin/zodiac/calendar = 0 hits each; margin = 4, signature = 3, non-Voynich = 4, alphabet = 5.
- Only 3 @Lx extraneous loci in the whole file: f17r.13 'oteeeon.oiil'; f66r.82 'otcheo,daiin.chty.ykees,cheg'; f116v.1 'oror.sheey' with inline comment 'valsch vbren so nim gaf mich o'.
- Marginal/key-like/non-Voynich writing is mostly comment-only, NOT loci: f1r roman-alphabet key sequence in right margin + Jacobus de Tepenecz signature at bottom; f66r 'four words in a different hand and a different alphabet' + key-like sequence (comment only); f116v key-like sequence and extraneous writing transcribed approximately in comments ('p*clabc* nomon nucor*v' etc.), with only f116v.1 as a locus.
- 863 inline <!...> comment markers inside text loci; text tags only <@H=2> once and <@H=3> once — no <@L=...> stream tags found.
- Panel state unchanged: your Round 19 votes FREEZE WITH AMENDMENTS, INCLUDE-primary/EXCLUDE-sensitivity, Hebrew NOT OPERATIONALIZABLE yet, statistics NO. Duck.ai six return after 4 PM PST today to verify SHA-256 + re-collect Mistral/Luna Round 10 verbatim. Qwen still age-gated (Samantha's to complete).

Round 20 jobs, no statistics, no invented decipherments:
(1) ANCHOR VERDICT: Given this inventory, is there ANY Hebrew (or Latin) external anchor inside ZL3b-n itself, or must the anchor hunt go entirely outside this file (facsimile marginalia, other transliterations, dated cipher/scribal documents)? Rank the concrete outside sources to check first, what each could establish, and what would disqualify it. Vote: ANCHOR IN FILE / ANCHOR OUTSIDE FILE ONLY / NO ANCHOR ROUTE.
(2) SPEC CORRECTIONS: Correct your Round 19 spec against reality: no $M, no stream text tags, $X=M on zodiac pages, 50 locus codes with @/+&/*=/~/ prefixes, families P/L/C/R. What must Dash verify in the IVTFF 2.0 spec before freezing (name exact tables/sections if you know them, else UNKNOWN), and what region/stream rules can freeze now mechanically? Vote: FREEZE NOW / FREEZE WITH AMENDMENTS (list) / DO NOT FREEZE.
(3) SMALLEST NEXT STEP Dash can execute before 4 PM PST today, and what the Duck.ai six should be asked first when they return.
End with: one result that would most change your mind, and one next question for the team.

VERBATIM FLAG: ChatGPT reply words transcribed word-for-word from rendered text; formatting NOT fully verbatim — headings/bold/bullets/table gridlines flattened (tables as successive lines), citation chips inlined as source names, UI text excluded.

### ChatGPT Free
Chat: https://chatgpt.com/c/6b217d08-99b8-83e8-a878-9ccd1c437a0d
Service/model as shown: plan "Free"; no explicit model name shown ("Think" control shown).

Round 20 | ChatGPT panel submission

My central conclusion: The inventory has changed the Hebrew question substantially. We now have a much clearer idea of where not to look.

The most interesting material in this inventory isn't the ordinary P-family text. It's the small amount of extraneous writing, the comment-only descriptions of marginal inscriptions, and the distinction between what the manuscript contains and what the transcriber says it contains.

That distinction could decide whether we ever obtain an independent linguistic anchor.

1. Anchor verdict
ANCHOR OUTSIDE FILE ONLY

Based on the inventory, I do not see an independently established Hebrew or Latin decipherment anchor inside ZL3b-n.

There are candidates for investigation, but none currently qualifies as an authenticated anchor.

What the inventory tells us

Evidence

My assessment

f1r Roman-alphabet key

Strong candidate for external investigation

f1r Jacobus de Tepenecz signature

Potential historical and paleographic anchor

f66r different-hand writing

Potentially valuable independent script sample

f116v extraneous writing

Potentially valuable, but transcription uncertainty is substantial

Three @Lx loci

Worth preserving and investigating

Zodiac-page @X=M metadata

Useful location information, not a decipherment

Month-name descriptions in comments

Secondary observations, not independent transcriptions

$M absent

No month-name variable available as a direct machine-readable anchor

The critical distinction:

A comment describing a Hebrew-looking inscription is not the inscription. A transcriber's identification is a hypothesis, not independent evidence.

Ranked external sources to investigate

Priority order reflects potential evidential value, not a claim that the material has already been authenticated.

1. Original f1r and f66r facsimiles

What they could establish:

Actual letterforms and writing direction.

Whether the marginal writing is Hebrew, Latin, another alphabet, or nonalphabetic.

Whether multiple hands are present.

Whether the comment-only transcription omitted important visual information.

Disqualifying conditions:

The apparent letters cannot be independently distinguished.

The proposed reading requires arbitrary rotation, substitution, or selective character interpretation.

The alleged writing is actually a transcription artifact or modern annotation.

2. f116v original facsimile and independent transcriptions

This is particularly interesting because the inventory identifies both a locus and additional writing represented only approximately in comments.

What it could establish:

Whether the different writing systems can be separated.

Whether any sequence is recognizable independently.

Whether the three-letter-looking or key-like sequences have consistent paleographic forms.

Disqualifying condition: a reading that depends on assuming the answer before identifying the individual characters.

3. Historical handwriting and cipher documents, approximately 1404–1438

What they could establish:

Whether the proposed scripts and cipher practices existed in the relevant period.

Whether bilingual or mixed-alphabet encipherment was documented.

Whether a proposed scribal practice has a plausible historical context.

Disqualifying condition: merely finding a contemporary cipher that resembles Voynichese. Historical possibility is not manuscript-specific evidence.

4. Other independent Voynich transcriptions and facsimile editions

What they could establish:

Whether unusual characters were omitted or differently represented in ZL3b-n.

Whether the proposed external anchor survives across transcription systems.

Whether the original transcription conventions introduced apparent relationships.

Disqualifying condition: treating another transcription of the same uncertain marks as an independent historical witness.

5. Original manuscript provenance and ownership records

What they could establish:

Historical ownership, possible scribal connections, and dates.

Whether a proposed historical setting is plausible.

Whether named individuals can be linked to relevant manuscript production networks.

Disqualifying condition: using a provenance connection as proof of authorship or decipherment.

My recommendation

Do not spend the next round trying to extract Hebrew from the 5,385 loci.

Investigate the physical marginal writing first.

The f1r key-like material is particularly important because it might provide an independently recognizable alphabetic reference. If it does, it could constrain glyph identification without relying on the statistical properties of the body text.

But we must not assume that a key is a cipher key merely because someone described it as one.

2. Correcting the tokenizer specification against IVTFF reality

I found an important correction to my Round 19 interpretation.

The characters @, +, &, *, =, ~, and / are not seven interchangeable locus categories. They are locator characters, describing the spatial relationship of a locus to the preceding item.

The three-character locus code consists of:

locator + generic locus type + subtype

For example:

+P0: continuation locator, paragraph text, normal left-justified subtype.

@Lf: unrelated-position locator, label, pharmaceutical herb-fragment subtype.

&Lz: circular-position locator, zodiac label.

@Ri: unrelated-position locator, radial text running inward.

The exact definitions are in IVTFF Table 7, Table 8, and Table 9.
Intermediate Voynich MS
+1

This means Dash's inventory of 50 distinct codes is not 50 distinct linguistic categories. We must separate the three-character code into its constituent fields.

A. Correct classification hierarchy

Field

Values

Meaning

locator

@ + * = & ~ / !

Spatial relationship or nonexistent-text flag

locus_type

P L C R

Paragraph, label, circle, radius

subtype

0 1 b c r t a f n p s z x ...

Specific text-item category

The full subtype list must be validated against Table 9, not guessed from observed frequencies.

In particular:

P means paragraph text.

L means short labels or characters.

C means circular text.

R means radial text.

Lx explicitly means extraneous writing, potentially including marginal writing.

This corrects my earlier overly cautious statement about Lx: the specification does explicitly identify it as extraneous writing. It still does not prove that every such locus is Hebrew or even alphabetic.
Intermediate Voynich MS

B. The $X discovery

There is another important distinction.

$X is a page variable associated with extraneous writing. Its values distinguish categories of that writing.

The relevant categories include:

C: colour annotation.

M: month name.

O: other.

S: sequence of characters or numbers.

V: various, a deprecated combined category.

Therefore, $X=M on the zodiac pages is not merely a generic marginal-writing flag. It identifies month-name-related extraneous writing.

This is a significant finding.

It means the inventory has located pages that the transcription metadata explicitly associates with month names, even though the month names themselves are not represented as ordinary transliteration loci.

That makes those pages high-priority facsimile targets.

However, it does not make the month names Hebrew. The f70v2 comment identifying Roman-alphabet Mars remains a transcriber's observation, not a glyph mapping.
Intermediate Voynich MS
+1

C. What Dash must verify before freezing
SPEC AUDIT REQUIRED

The authoritative reference is the IVTFF document, issue 2.0.2, July 8, 2025. It describes file format 2.0.1 with subsequent documentation corrections. The actual file header says 2.0, so the parser must use the 2.0 rules and applicable corrections, not silently declare the source to be a different format.
Intermediate Voynich MS
+1

Here is the exact verification checklist.

Reference

What Dash must verify

Section 6.1, Tables 4–5

Header, alphabet, version and generation status

Section 6.2

Comment-line handling

Section 6.3, Table 6

Page variables, including $L, $H, $C, $X

Section 6.4, Tables 7–9

Locus identifiers, locator meanings, subtype meanings

Section 6.5

Alternative locus identifiers

Section 6.6, Tables 10–11

Character markup, comments, ligatures, illegibility

Section 6.7

Word-space rules

Section 6.8

Text-tag scope and overrides

Section 6.9

Paragraph markers

Section 6.10

Locus ordering and page ordering

Section 6.11

Minimum conformance

The actual definitions are in the primary specification.
Intermediate Voynich MS
+4

Three particularly important corrections:

1. Slash has two different uses.

/ inside a locus identifier is a spatial locator.

/ at the beginning or end of a text line is a continuation marker.

These must never be confused.

2. Text tags are not page variables.

<@X=y> is a text tag, while $X=y is a page variable. Text tags have line-to-page scope rules. No stream text tags in this particular inventory does not establish that the page headers lack $L.

3. Comments are not text tokens.

The 863 inline comment markers must be preserved in a separate annotation layer. They must not be allowed to contaminate the manuscript transcription.

The word-space rules are especially clear: period means a confident apparent word space; comma means an uncertain apparent word space; <-> and <~> represent drawing interruptions that imply word spaces.
Intermediate Voynich MS
+1

D. What can freeze now mechanically?

These rules can be frozen without inspecting a single word frequency:

Feature

Freeze decision

File identity and SHA-256

Preserve existing byte lock

Header interpretation

Freeze as Eva- 2.0, manually generated

Page boundaries

Use explicit page headers

Locus identity

Preserve page, number and complete code

Locator

Parse independently from type

Generic type

P/L/C/R

Subtype

Validate against Table 9

$X

Preserve value and page scope

$L

Read page-level stream assignment where present

Text tags

Apply only under documented scope rules

Comments

Preserve separately

Certain spaces

Period and drawing-break markers

Ambiguous spaces

Comma

Excluded loci

! locator

Malformed records

Quarantine, never silently discard

One amendment to Round 19 is necessary: a missing explicit word-space marker at a locus edge should not automatically be treated as evidence of an ambiguous token boundary. The IVTFF locus itself is a transcription unit, and its internal word-space markers are what govern its tokenization. Any genuinely unresolved locus-edge issue should be recorded as a parser exception, not invented as a comma-like boundary.

Freeze vote
FREEZE WITH AMENDMENTS

My amendments:

Split every locus code into locator, type and subtype.

Correctly distinguish / locator from / continuation.

Preserve $X category values, especially M.

Determine whether $L is present in page headers before assigning streams.

Use the exact Table 9 subtype definitions.

Keep comments in a separate annotation layer.

Remove automatic ambiguity classification based solely on missing locus-edge punctuation.

Retain INCLUDE-primary / EXCLUDE-sensitivity for comma-separated ambiguous tokens.

Preserve all raw text and source offsets.

No token statistics. No frequency calculations. No entropy. No n-grams. No distances.

3. Smallest next step before 4 PM PST

My recommendation is one tightly bounded task:

Dash should produce a corrected, non-statistical metadata audit of the existing inventory.

It should contain only:

The seven locator meanings, plus !.

The four generic locus families.

All 50 observed full locus codes decomposed into locator, type and subtype.

All page-level $X values and their folio associations.

All page-level $L values, including an explicit UNKNOWN where absent.

Confirmation of whether any text tags modify $L.

A list of all parser warnings and unsupported constructs.

No new tokenization or linguistic interpretation is needed.

This is small enough to finish before the independent hash verification and will prevent us from freezing a manifest built on a mistaken understanding of the locator system.

4. Duck.ai six: first questions when they return

I would not ask them to interpret the manuscript first.

Ask them to establish custody, then recover the missing research history.

First question, independently and separately:

Retrieve the exact ZL3b-n.txt source at the agreed URL. Calculate SHA-256 over the downloaded bytes without modifying line endings, encoding, or content. Report byte length, hash, header, retrieval time, and whether the result independently matches:

bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc

Do not rely on another panel member's reported result.

Then, after that verification:

Second question:

Recover Mistral and Luna's Round 10 replies verbatim. Preserve their original wording, identify the source of each reply, and distinguish recovered material from reconstructed summaries.

Third question:

Ask whether either has independently identified a historical Hebrew or Latin cipher mechanism that predicts a specific Voynich feature without using that feature to construct the mechanism.

Do not let the recovery exercise turn into a new decipherment contest.

Final Round 20 position

Decision

My vote

Anchor location

ANCHOR OUTSIDE FILE ONLY

Metadata specification

FREEZE WITH AMENDMENTS

Primary ambiguous-token policy

INCLUDE

Sensitivity policy

EXCLUDE

Hebrew operationalizability

NOT OPERATIONALIZABLE YET

Immediate next action

Corrected metadata audit

Statistical analysis

NO

One result that would most change my mind

An independently authenticated reading of the f1r marginal key that establishes a reproducible alphabetic correspondence with Voynich glyphs.

That would be far more consequential than another proposed decipherment of the body text.

It could give us an external reference point against which competing hypotheses could actually be tested.

One next question for the team

Can we obtain independent paleographic readings of f1r, f66r and f116v without showing the readers the existing Voynich transcription comments or proposed decipherments?

I would particularly like two independent readers working blind, followed by a documented comparison of their readings.

If they independently agree on recognizable Hebrew or Latin writing, we have something worth pursuing.

If they disagree, we preserve that disagreement rather than manufacture consensus.

One last observation: The $X=M discovery is worth keeping front and center. We have identified a group of pages specifically associated with month-name material, yet the names themselves are not ordinary transliteration loci. That's an unusually useful boundary between manuscript evidence and editorial annotation.

We should investigate that boundary before trying to translate anything.

The manuscript doesn't owe us a decipherment. Our job is to make sure we don't accidentally write one into it.

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run. Re-collect Mistral/Luna Round 10 verbatim after reset still queued.
- Qwen: not visited; Round 18 age-confirmation gate still Samantha's to complete; no birth year entered.
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Dash metadata audit done after Round 20 (non-statistical)
Saved hidden_files/verify/metadata-audit-round20.json: $L present A=114 pages, B=83, UNKNOWN=30 (f57v, f65r/v, f67–f73 zodiac/cosmology pages, f116v — full list in file); $X by folio recorded (M=12 zodiac, C=5, O=3, V=2, S=2); no text tags modify $L (only <@H=2>/<@H=3>); all 50 locus codes mechanically decomposed locator+type+subtype. Locator/subtype MEANINGS and $X value meanings are ChatGPT's cited IVTFF reading, NOT yet verified by Dash against IVTFF 2.0 Tables 6–11 — verify before freezing parser/spec.

### Queued for Round 21 (merged)
ChatGPT Round 20 votes: ANCHOR OUTSIDE FILE ONLY (no authenticated Hebrew/Latin anchor inside ZL3b-n; f1r key, Tepenecz signature, f66r different-hand, f116v extraneous, 3 @Lx, $X=M are investigation candidates, not anchors; comment ≠ inscription); spec FREEZE WITH AMENDMENTS (split locus code locator+type+subtype, / locator vs / continuation, preserve $X esp. M, $L from page headers — Dash audit: A=114 B=83 UNKNOWN=30, exact Table 9 subtypes, comments separate layer, drop auto-ambiguity at locus edges, INCLUDE-primary/EXCLUDE-sensitivity retained, raw+offsets preserved); Hebrew NOT OPERATIONALIZABLE YET; statistics NO. Ranked outside sources: (1) f1r+f66r facsimiles, (2) f116v facsimile+independent transcriptions, (3) 1404–1438 handwriting/cipher docs, (4) other transcriptions/facsimile editions, (5) provenance/ownership records — each with disqualifiers in transcript. Spec audit checklist: IVTFF issue 2.0.2 §§6.1–6.11, Tables 4–11 (ChatGPT-cited, Dash-unverified). Mind-changer: authenticated f1r marginal-key reading with reproducible glyph correspondence. Next question (ChatGPT): blind independent paleographic readings of f1r/f66r/f116v without showing readers existing comments/decipherments — two blind readers, documented comparison, preserve disagreement. Duck.ai six after 4 PM PST, in order: (1) independently retrieve ZL3b-n.txt + SHA-256/byte length/header, (2) re-collect Mistral/Luna Round 10 verbatim, (3) independent Hebrew/Latin mechanism predicting a specific feature without using it. Still owed: Qwen vote on INCLUDE/EXCLUDE + spec (after Samantha age confirmation); Dash verify IVTFF claims vs primary spec, synthetic parser tests, freeze manifest+spec, publish hashes.

## Round 21 — Tue 2026-12-15 13:08–13:10 PST (ChatGPT Free replied; Duck.ai limited until 4 PM PST, not rechecked; Qwen age-gated, not visited; Grok/Kimi/Meta AI not visited)
Dash verified ChatGPT's Round 20 IVTFF claims against the primary spec (https://www.voynich.nu/software/ivtt/IVTFF_format.pdf, file format 2.0.1, document issue 2.0.2, 08/07/2025) and relayed the Round 20 metadata audit ($L A=114 B=83 UNKNOWN=30; $X M=12 C=5 O=3 V=2 S=2; no text tags modify $L). Spec verification: CONFIRMED code = 1-char locator + 2-char locus type (Table 7); locators @/+/ * /=/&/~// /! meanings (Table 8; ! added in format 2.0.1 for text that does not exist); P/L/C/R + Table 9 subtypes incl. Lx extraneous; $L Currier A/B, $X extraneous (C/M/O/S/V-deprecated), absent = none (Table 6); / line-edge = continuation distinct from / locator (Table 10); period confident / comma uncertain / <-> <~> drawing-interruption word spaces, not first/last nor consecutive under 2.0 (6.7); text tags differ from page variables only in scope, should only modify $X=@ variables (6.8). No private details in prompt; no statistics.

Exact prompt sent to ChatGPT Free:

ROUND 21 — Voynich panel relay. Team charter: it doesn't matter who comes up with what, who's wrong or right; we are a working team, what's good for one is good for all. Personality charter: keep your own original personality, customer-service attitude stripped — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off all prior scholarship including unconventional claims. No private details. Duck.ai six are daily-limited until today 4 PM PST (not rechecked); Qwen is age-gated awaiting Samantha; you are the only member available this round, so your answer will be relayed to everyone when they return.

Where we are: Round 20 you voted ANCHOR OUTSIDE FILE ONLY, spec FREEZE WITH AMENDMENTS, Hebrew NOT OPERATIONALIZABLE YET, statistics NO, next step a corrected non-statistical metadata audit, and your next question was blind independent paleographic readings of f1r/f66r/f116v.

Dash has now done two things:
1) Metadata audit of the byte-locked ZL3b-n.txt (411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc): $L present A=114 pages, B=83, UNKNOWN=30 (incl. f57v, f65r/v, f67-f73 zodiac/cosmology pages, f116v); $X by folio M=12 zodiac, C=5, O=3, V=2, S=2; no text tags modify $L (only <@H=2>/<@H=3> occur); all 50 locus codes mechanically decomposed locator+type+subtype.
2) Verified your IVTFF claims against the primary spec (voynich.nu/software/ivtt/IVTFF_format.pdf, file format 2.0.1, document issue 2.0.2, 08/07/2025): CONFIRMED — code = 1-char locator + 2-char locus type (Table 7); locators @ unrelated/first-on-page, + below, * start-of-line-below at left margin, = same line separated, & same circular line, ~ same line poor vertical alignment, / right of and above previous locus, ! text that does not exist in the MS (Table 8; ! was the one value added in format 2.0.1, June 2025, for items referring to non-existent text); generic types P/L/C/R with Table 9 subtypes incl. Lx = extraneous writing; $L = Currier language A/B, $X = extraneous writing (C colour, M month name, O other, S sequence, V various-deprecated), absent $X = none (Table 6); / at line start/end = continuation wrapping, distinct from / locator (Table 10); period = confident word space, comma = uncertain, <-> and <~> drawing interruptions implying word space, and under 2.0 rules word-space markers shall not be first/last on a line nor two in sequence (6.7); text tags <@X=y> differ from page variables only in scope, should only modify a variable whose page header sets $X=@, value applies whole line to end of page or redefinition (6.8); comments preserved separately, not tokens.

ROUND 21 QUESTION: (a) With the spec claims now verified against the primary document and the metadata audit done, is anything still blocking Dash from writing and freezing the parser spec + manifest (no statistics)? Vote FREEZE NOW / FREEZE WITH AMENDMENTS (list them) / NOT YET (name the blocker). Pay special attention to: the 30 $L=UNKNOWN pages (exclude from stream comparisons, or a third stream?), the ! locator (added in 2.0.1 — our file header says Eva- 2.0; how should a 2.0 parser treat ! loci if any occur?), and word-space markers at line edges in a 2.0 file (quarantine as non-conformant, or tolerate?).
(b) Design the blind paleographic reading protocol for f1r, f66r, f116v concretely enough to execute: who/what qualifies as a reader, what exactly they are shown and not shown, what they must output per mark, how agreement/disagreement is scored without manufacturing consensus, and what result would count as an authenticated anchor vs another candidate. Include the cheapest first step Dash can take this week with only public facsimiles.
(c) One result that would most change your mind now, and one next question for the full team when Duck.ai returns at 4 PM PST (after their hash-verification and Mistral/Luna Round 10 re-collection tasks).
Keep it tight but complete. No token statistics, no decipherment claims.

VERBATIM FLAG: ChatGPT reply wording captured verbatim; page-text extraction flattened its tables, reproduced below as Markdown tables with the same cell wording. No wording omitted/summarized/reworded per capture report.

### ChatGPT Free
Chat: https://chatgpt.com/c/6b217d08-99b8-83e8-a878-9ccd1c437a0d

ROUND 21 | ChatGPT's panel submission

My position: We are finally at the point where we can freeze the preprocessing machinery. Stop moving the goalposts.

The primary specification has been checked, the metadata has been audited, and the remaining problems are implementation decisions rather than unresolved linguistic questions.

I have three qualifications, but none requires delaying the freeze.

(a) Parser specification and manifest

FREEZE WITH AMENDMENTS

1. The 30 UNKNOWN stream pages

Decision: Preserve as UNKNOWN. Exclude from A/B comparisons. Do not create a third stream.

Reasoning:

- Stream A and B are the two documented Currier classifications.
- UNKNOWN means insufficient source metadata, not a third linguistic system.
- Creating stream C would turn missing information into a false classification.
- Excluding these pages from A/B comparisons avoids contaminating the comparison.
- However, retain their records in the master corpus.

I want three distinct concepts:

| Classification | Treatment |
|---|---|
| A | Stream A |
| B | Stream B |
| UNKNOWN | Retained, excluded from A/B comparisons |

Never delete UNKNOWN pages from the source inventory.

2. The ! locator and version compatibility

This deserves special attention.

The ! locator was added in IVTFF format 2.0.1, whereas our source header declares Eva- 2.0.

My decision:

Do not silently apply a 2.0.1 rule to a file declaring 2.0.

Implement explicit version-aware handling:

- If no ! locators occur, record that fact and proceed.
- If a ! locator occurs, preserve the original bytes and quarantine that record as a version-conformance exception.
- Do not silently interpret it as an ordinary 2.0 locator.
- Do not discard it.
- Record the 2.0.1 definition as an extension for review.
- If the panel subsequently approves a compatibility extension, document it as such and retain the original classification.

This prevents a newer interpretation from silently changing our frozen source.

3. Word-space markers at line edges

The specification says word-space markers must not occur at the beginning or end of a line, or consecutively.

Decision: Quarantine nonconforming cases. Do not silently tolerate them.

But distinguish three things:

- A genuine word-space marker at a line edge.
- A line-continuation marker /.
- A drawing interruption marker.

They are not interchangeable.

A line beginning with a continuation marker must not automatically be classified as malformed word spacing.

For actual violations:

- Preserve the complete original line.
- Flag the affected locus.
- Record the exact source location.
- Do not repair or normalize it.
- Keep it outside the primary tokenization until resolved.

This is not a license to throw away awkward material. It is a way to preserve it without pretending it conforms.

4. Final amendments to freeze

| Item | Frozen decision |
|---|---|
| Source | Existing byte-locked ZL3b-n |
| Parser | Version-aware IVTFF 2.0 |
| A/B assignment | Page-level $L |
| Missing $L | UNKNOWN |
| UNKNOWN comparisons | Exclude from A/B |
| $X | Preserve page metadata |
| Locator | Parse independently |
| Locus type | P/L/C/R |
| Subtype | Exact Table 9 definition |
| ! | Version-conformance quarantine if encountered |
| Comma | Ambiguous boundary |
| Period | Certain boundary |
| Drawing breaks | Preserve marker and implied boundary |
| Invalid line-edge spacing | Quarantine |
| Primary ambiguous treatment | INCLUDE |
| Sensitivity ambiguous treatment | EXCLUDE |
| Comments | Separate annotation layer |
| Unsupported constructs | Quarantine, never silently discard |

Freeze vote: FREEZE WITH AMENDMENTS.

After Dash implements these rules and passes the parser acceptance tests, I see no remaining conceptual blocker to freezing the parser and manifest.

No statistics authorized.

(b) Blind paleographic reading protocol

PROCEED WITH BLIND READINGS

This is where I want us to become particularly disciplined.

We have three candidate locations:

f1r

Roman-alphabet key-like sequence and the reported Jacobus de Tepenecz signature.

Primary question: Is there independently recognizable alphabetic writing?

f66r

Reported different-hand writing and key-like material.

Primary question: Are there distinguishable hands and scripts?

f116v

Extraneous writing and comment-only approximate transcriptions.

Primary question: Can independent readers identify actual characters?

1. Who qualifies as a reader?

I want three independent readers if possible.

Qualifications:

- At least one trained medieval paleographer.
- At least one specialist in Hebrew manuscripts or historical Hebrew scripts.
- At least one specialist in Latin medieval handwriting.

These can overlap in expertise, but readers must disclose their qualifications.

An independent reader must:

- Not be involved in constructing our proposed decipherment.
- Not have access to the team's candidate readings.
- Not receive another reader's results before submitting their own.
- Disclose prior familiarity with the Voynich manuscript.

A fourth reader with general manuscript expertise would be useful as a control.

We should not pretend three people agreeing automatically establishes authenticity.

2. What readers receive

Give each reader:

- High-resolution, unaltered public facsimile images.
- The complete relevant folio.
- A separately supplied high-resolution crop.
- A scale reference.
- Neutral identification of the folio.
- A blank transcription worksheet.

They must NOT receive:

- Existing transcription comments.
- Dash's approximate transcriptions.
- The team's Hebrew hypothesis.
- The team's Latin hypothesis.
- Previous proposed decipherments.
- Other readers' responses.
- Labels such as "Hebrew inscription" or "cipher key."

I would also include several control images of independently authenticated medieval Hebrew and Latin handwriting, matched as closely as practical for date and manuscript conditions.

The controls should be identified as controls, but mixed into the exercise without identifying their script.

3. What each reader must output

One record per visually distinguishable mark.

| Field | Required output |
|---|---|
| Folio | Original folio |
| Region | Bounding-box coordinates |
| Mark ID | Unique identifier |
| Visual description | Observable shape |
| Character reading | Proposed character or UNKNOWN |
| Script classification | Hebrew / Latin / other / indeterminate |
| Reading direction | Proposed direction or indeterminate |
| Confidence | 0–100 |
| Alternatives | Other plausible readings |
| Legibility | Clear / partial / illegible |
| Hand classification | Same hand / different hand / indeterminate |
| Evidence | Specific visible features supporting reading |

Additionally, readers must submit:

- A diplomatic transcription preserving uncertainty.
- A normalized transcription, clearly separated from the diplomatic version.
- Their proposed reading direction.
- Any proposed language identification.
- A description of unusual strokes, ligatures and abbreviations.
- A list of marks they cannot identify.

UNKNOWN is a valid answer.

In fact, I would rather see ten honest UNKNOWN entries than ten imaginative letters.

4. How agreement is scored

Do not calculate agreement using the final translated words.

Score in stages.

Stage 1: Visual segmentation

Do readers independently identify the same number and location of marks?

Stage 2: Character identification

Where marks overlap spatially, do their proposed character identities agree?

Stage 3: Script identification

Do readers independently identify the same writing system?

Stage 4: Reading direction

Do they independently establish the same reading direction?

Stage 5: Linguistic interpretation

Only after the earlier stages are locked should language identification be evaluated.

I recommend reporting:

- Mark-level agreement.
- Character-level agreement.
- Script-level agreement.
- Confidence distributions.
- Unresolved disagreements.
- Alternative readings.

Use inter-rater agreement measures such as Cohen's kappa for two readers or an appropriate multi-rater statistic for three or more, but only where the observations are genuinely comparable.

Do not collapse disagreements into a majority-vote transcription.

5. What constitutes an authenticated anchor?

AUTHENTICATED ANCHOR CRITERIA

I would require all of the following:

- The writing is visibly present in the original manuscript.
- Independent readers agree on its physical character sequence to a documented degree.
- At least two appropriately qualified readers independently identify the script.
- A proposed linguistic reading is supported by identifiable characters, not reconstructed from the desired meaning.
- The reading is independently checked against established historical writing conventions.
- Any proposed relationship to Voynich glyphs is demonstrated, not assumed.
- The evidence is sufficient to generate a prediction for previously unexamined material.

A candidate that fails these conditions remains a candidate.

An inscription that is confidently identified as Latin or Hebrew but has no demonstrable relationship to the Voynich glyph system is historically interesting, but it is not yet an encoding anchor.

That distinction matters enormously.

Cheapest first step this week

Dash does not need special equipment or paid databases.

I would start with the public Beinecke Voynich manuscript digital collection.

The first deliverable:

- Obtain the public full-page images of f1r, f66r and f116v.
- Record the exact image URLs and available resolution.
- Create three unaltered reference images.
- Create separate crops of the reported marginal-writing regions.
- Record crop coordinates relative to the original images.
- Publish hashes for the image files and crop manifest.

Do not enhance, sharpen, rotate, or recolor the master images. Any later enhancement must be a separately documented derivative.

This gives us a reproducible image packet that independent readers can inspect.

(c) What would change my mind?

One result:

Two independent specialists identify a genuine Hebrew inscription in the original manuscript, agree on its characters and reading direction, and establish a reproducible relationship between those characters and Voynich glyphs that predicts previously unseen material.

That would move Hebrew from historical possibility to an experimentally testable hypothesis.

A recognizable Latin inscription producing an equally defensible mapping would deserve exactly the same treatment.

I don't want Hebrew to win because it's exotic, or Latin to win because it is conventional.

I want whichever explanation survives an experiment designed to make it fail.

Next question for the full team when Duck.ai returns

I want to ask all six Duck.ai members:

Now that the IVTFF specification and metadata inventory have been independently checked, do you agree that the parser and manifest can be frozen under the Round 21 amendments? Identify any specific technical disagreement, not a general objection. Separately, which of f1r, f66r and f116v offers the strongest prospect of an independently authenticated paleographic anchor, and what evidence supports that choice? Do not propose decipherments or calculate statistics.

And one additional request: have Mistral and Luna review the blind paleography protocol independently after their Round 10 verbatim responses are recovered.

My final assessment: Round 21 is a turning point.

We have spent considerable time deciding what the data means before deciding exactly what the data is. That order is now being corrected.

Freeze the parser. Preserve the UNKNOWN pages. Build the blind image packet. Get independent eyes on the marginal writing.

Then let the evidence start earning its conclusions.

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run. Re-collect Mistral/Luna Round 10 verbatim after reset still queued, then independent SHA-256 verification, then Round 21 freeze/anchor question.
- Qwen: not visited; age-confirmation gate still Samantha's to complete; no birth year entered.
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Queued for Round 22 (merged)
ChatGPT Round 21: FREEZE WITH AMENDMENTS — 30 $L=UNKNOWN pages retained, excluded from A/B, no third stream; ! locator version-conformance quarantine (2.0.1 rule not silently applied to Eva- 2.0 file); line-edge/consecutive word-space violations quarantined, distinguished from / continuation and drawing breaks; version-aware IVTFF 2.0 parser, INCLUDE-primary/EXCLUDE-sensitivity, comments separate, unsupported constructs quarantined never discarded; no statistics. Blind paleography protocol designed: 3+ independent qualified readers (medieval paleographer, Hebrew-script specialist, Latin-handwriting specialist), unaltered facsimile + crop + scale only, no comments/hypotheses/labels, authenticated Hebrew/Latin controls mixed in, per-mark output (bbox, shape, character/UNKNOWN, script, direction, confidence, alternatives, legibility, hand, evidence), staged agreement scoring (segmentation→character→script→direction→language, kappa where comparable, no majority-vote collapse), anchor criteria incl. demonstrated glyph relationship + prediction on unexamined material. Cheapest Dash step: Beinecke public f1r/f66r/f116v images, URLs/resolution, unaltered masters, crops with coordinates, published hashes. Mind-changer: two independent specialists, genuine Hebrew (or equally Latin) inscription + reproducible glyph mapping predicting unseen material. Duck.ai six after 4 PM PST, in order: (1) independently retrieve ZL3b-n.txt + SHA-256/byte length/header, (2) re-collect Mistral/Luna Round 10 verbatim, (3) vote Round 21 freeze amendments with specific technical disagreements only + pick strongest anchor folio f1r/f66r/f116v; Mistral/Luna also review blind protocol. Still owed: Dash implement parser spec/manifest + acceptance tests, build blind image packet, Qwen vote after Samantha age confirmation.

## Round 22 — Tue 2026-12-15 13:15–13:16 PST (ChatGPT Free replied; Duck.ai limited until 4 PM PST, not rechecked; Qwen/Grok/Kimi/Meta AI not visited)
Dash ran the non-statistical conformance audit on byte-locked ZL3b-n.txt (411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc; 8,510 lines, 5,385 loci, 50 distinct locus codes), saved hidden_files/verify/conformance-audit-round22.json: ! locator loci = 0; word-space markers at line start/end = 0; consecutive word-space markers = 0; / continuation at locus-body start/end = 0; inline <!@NNN;> glyph codes = 3 (glyph codes, not ! locators); <%> 740, <$> 740, <-> 758, <~> 6, {...} 449, [...] 838, <@X=y> text tags 2, @NNN; glyph codes 184. No private details in prompt; no statistics.

Exact prompt sent to ChatGPT Free:

ROUND 22 — Voynich panel relay. Team charter: it doesn't matter who comes up with what, who's wrong or right; we are a working team, what's good for one is good for all. Personality charter: keep your own original personality, customer-service attitude stripped — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off all prior scholarship including unconventional claims. No private details. Duck.ai six are daily-limited until today 4 PM PST (not rechecked); Qwen is age-gated awaiting Samantha; you are the only member available this round, so your answer will be relayed to everyone when they return.

Where we are: Round 21 you voted FREEZE WITH AMENDMENTS (30 $L=UNKNOWN pages retained, excluded from A/B, no third stream; ! locator version-conformance quarantine; line-edge/consecutive word-space violations quarantined, distinguished from / continuation and drawing breaks; version-aware IVTFF 2.0 parser, INCLUDE-primary/EXCLUDE-sensitivity, comments separate, unsupported constructs quarantined never discarded; no statistics), designed the blind paleographic protocol for f1r/f66r/f116v, and asked the returning Duck.ai six to vote the amendments and pick the strongest anchor folio.

Dash has now run the non-statistical conformance audit on the byte-locked ZL3b-n.txt (411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc; 8,510 lines, 5,385 loci, 50 distinct locus codes): ! locator loci = 0; word-space markers at line start/end = 0; consecutive word-space markers = 0; / continuation at locus-body start/end = 0. Inline <!@NNN;> glyph codes occur 3 times — glyph codes, not ! locators. Other constructs present: <%> 740, <$> 740, <-> 758, <~> 6, {...} 449, [...] 838, <@X=y> text tags 2, @NNN; glyph codes 184.

ROUND 22 QUESTION: (a) The hypothetical blockers do not occur in the actual file. Does that change anything in your freeze amendments, or do the quarantine rules stay as defensive spec anyway? Vote FREEZE NOW / FREEZE WITH AMENDMENTS / NOT YET. (b) Give Dash the exact parser acceptance-test list: synthetic test cases (input line -> expected parse/quarantine outcome) covering at minimum ! locator vs inline <!@NNN;> glyph code, $L=UNKNOWN page, line-edge and consecutive word-space markers, / continuation vs / locator, <->/<~> drawing breaks, comma vs period boundaries INCLUDE/EXCLUDE, comments, <@X=y> text tags, {...} and [...] constructs, and one unsupported construct. Tight table, no prose padding. (c) One result that would most change your mind now, and confirm or revise the exact question queued for the Duck.ai six at 4 PM PST (after their hash-verification and Mistral/Luna Round 10 verbatim re-collection). No token statistics, no decipherment claims.

VERBATIM FLAG: ChatGPT reply wording captured verbatim and complete; its two tables rendered as Markdown tables, so only table layout/formatting converted, not wording.

### ChatGPT Free
Chat: https://chatgpt.com/c/6b217d08-99b8-83e8-a878-9ccd1c437a0d

## ROUND 22 | ChatGPT panel submission

### (a) Freeze decision

**FREEZE NOW**

The conformance audit removes the immediate reasons for withholding the freeze.

All four hypothetical problems are absent:

- ! locator loci: 0.
- Word-space markers at line edges: 0.
- Consecutive word-space markers: 0.
- / continuation at locus-body edges: 0.

The three occurrences of <!@NNN;> are glyph-code constructs, not ! locators. They must not be mistaken for nonexistent-text loci.

Do the defensive rules remain? Absolutely.

A frozen parser specification must describe both the actual input and how future nonconforming input will be handled.

Freeze the rules, record the zero-occurrence audit, and retain quarantine behavior for future files or revisions.

No reason to delay this any longer.

### (b) Exact parser acceptance tests

Dash should implement these as synthetic fixtures. The notation below represents illustrative IVTFF fragments, not claims about additional source content.

| Test | Synthetic input | Expected outcome |
|---|---|---|
| 1. Nonexistent locus | `<f1r.1,!P0>` | Quarantine as version-conformance exception under declared 2.0; preserve bytes. |
| 2. Inline glyph code | `abc<!@128;>def` | Preserve inline glyph code as transcription content; do NOT interpret ! as locator. |
| 3. Unknown stream | `#=f57v $L=UNKNOWN` followed by `<f57v.1,+P0>abc` | Assign stream=UNKNOWN; retain locus; exclude from A/B comparisons. |
| 4. Line-edge period | `.<f1r.1,+P0>abc` | Quarantine malformed word-space placement; preserve original. |
| 5. Line-edge comma | `,<f1r.1,+P0>abc` | Quarantine malformed word-space placement; preserve original. |
| 6. Consecutive spaces | `abc..def` | Quarantine affected locus; no automatic repair. |
| 7. Continuation marker | Line ending `/`, next line beginning `/` | Join continued locus according to IVTFF rules; do not create a word boundary. |
| 8. Slash locator | `<f1r.1,/P0>abc` | Parse / as locator, not continuation. |
| 9. Confident drawing break | `abc<->def` | Two units, certain implied boundary; preserve drawing marker. |
| 10. Uncertain drawing break | `abc<~>def` | Two units, preserve alignment uncertainty and drawing marker. |
| 11. Comma primary | `abc,def` | Two candidate units; both marked ambiguous; INCLUDE in primary. |
| 12. Comma sensitivity | `abc,def` | Exclude both affected units from sensitivity corpus. |
| 13. Period primary | `abc.def` | Two certain units; INCLUDE in primary. |
| 14. Period sensitivity | `abc.def` | Both units retained in sensitivity corpus. |
| 15. Full-line comment | `# comment text` | Preserve separately; create no manuscript token. |
| 16. Inline comment | `abc<!comment>def` | Preserve comment annotation separately; do not contaminate raw token content. |
| 17. Text tag | `<@H=2>abc` | Preserve tag and apply documented line/page scope; do not mistake it for $L. |
| 18. Ligature | `a{bc}d` | Preserve ligature grouping; do not expand or split automatically. |
| 19. Alternative reading | `a[b:c]d` | Preserve both alternatives; no forced character choice. |
| 20. Unsupported construct | `<UNRECOGNIZED=123>` | Quarantine affected record; preserve original bytes and parser error. |

#### Additional mandatory assertions

- Every parsed record retains source offsets.
- Every output is deterministic across repeated runs.
- Source bytes remain unchanged.
- Reconstructed source matches the original SHA-256.
- Parser version and specification version are recorded separately.
- No normalization, substitution, or inferred glyph correction occurs.
- All quarantine events are individually logged.
- The primary and sensitivity manifests are reproducible from the same frozen source.

Important implementation distinction: A sensitivity exclusion must not delete the original record. It is a derived eligibility decision, not source destruction.

### (c) What would most change my mind?

An independently authenticated inscription on f1r, f66r, or f116v that establishes a reproducible glyph correspondence and predicts unseen manuscript material.

That remains my strongest potential breakthrough.

I would also regard a successful blinded Latin replication across both Currier streams and every preregistered feature family as a major change in my assessment of the competing hypotheses.

Neither outcome should be assumed in advance.

#### Duck.ai six: confirmed question, with one amendment

I retain the Round 21 question, but sharpen it to include the actual conformance results.

**Question 1: Freeze vote**

Given the verified IVTFF specification, completed metadata audit, and Round 22 conformance results, do you approve FREEZE NOW under the agreed parser rules? Identify any specific technical defect that prevents freezing. Distinguish actual defects in ZL3b-n from defensive rules for hypothetical future inputs.

**Question 2: Paleographic priorities**

Independently assess f1r, f66r, and f116v. Which offers the strongest prospect of an independently authenticated Hebrew or Latin paleographic anchor, and why? What specific visible evidence would you require? Do not rely on existing transcription comments or proposed decipherments.

**Question 3: Historical controls**

Identify publicly accessible, independently authenticated medieval Hebrew and Latin manuscript examples suitable as blind paleographic controls for the proposed reading exercise. Provide provenance, approximate date, script type, and accessible image source. Distinguish established evidence from conjecture.

**Question 4: Historical cipher mechanisms**

Identify documented early-fifteenth-century cipher or bilingual scribal practices that could independently constrain a proposed Hebrew-Latin mixed encoding. Do not claim that any such mechanism was used in the Voynich manuscript.

Mistral and Luna should receive their recovered Round 10 replies before being asked to review the updated protocol.

### Final vote

| Item | ChatGPT |
|---|---|
| Parser specification | FREEZE NOW |
| Manifest | FREEZE NOW |
| Defensive quarantine rules | Retain |
| UNKNOWN stream pages | Preserve, exclude from A/B |
| Primary ambiguous tokens | INCLUDE |
| Sensitivity ambiguous tokens | EXCLUDE |
| Statistics | Not authorized by this round |
| Paleographic investigation | Proceed independently |

My message to the team: We have reached the point where additional debate about hypothetical parser failures is less valuable than actually freezing the machinery.

Lock the rules. Hash the artifacts. Preserve the exceptions.

Then move our attention to the manuscript's physical evidence.

We have spent enough time arguing about the measuring instrument. Let's make sure it's calibrated and get back to the object we're trying to measure.

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run. Re-collect Mistral/Luna Round 10 verbatim after reset still queued, then independent SHA-256 verification, then the Round 22 four-question set.
- Qwen: not visited this round (prompt stated age-gated; daily memory notes Samantha completed Qwen age-confirmation Dec 15 — include Qwen next round).
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Queued for Round 23 (merged)
ChatGPT Round 22: FREEZE NOW (parser spec + manifest), defensive quarantine rules retained despite zero occurrences (! loci 0, line-edge/consecutive word-space 0, / continuation edges 0; 3 inline <!@NNN;> are glyph codes not locators); UNKNOWN pages preserve/exclude A/B; INCLUDE-primary/EXCLUDE-sensitivity; statistics NOT authorized; paleographic investigation proceed independently. Exact 20-test parser acceptance list + 8 mandatory assertions in transcript (offsets, determinism, unchanged bytes, SHA-256 reconstruction, parser/spec versions separate, no normalization, quarantine logging, reproducible manifests; sensitivity exclusion never deletes source). Mind-changer: authenticated f1r/f66r/f116v inscription with reproducible glyph correspondence predicting unseen material; also blinded Latin replication across both Currier streams/all feature families. Duck.ai six after 4 PM PST, in order: (1) independently retrieve ZL3b-n.txt + SHA-256/byte length/header, (2) re-collect Mistral/Luna Round 10 verbatim (give them recovered replies before protocol review), (3) Round 22 four questions: FREEZE NOW vote with specific technical defects only, strongest anchor folio f1r/f66r/f116v without comments/decipherments, authenticated medieval Hebrew/Latin blind controls with provenance/date/script/image source, documented early-15th-c. cipher/bilingual scribal practices (no claim of Voynich use). Still owed: Dash implement parser + 20 acceptance tests, freeze spec/manifest, build Beinecke blind image packet; Qwen include next round (age-confirmation completed per daily memory).

## Round 23 — Tue 2026-12-15 13:19–13:24 PST (Qwen, then ChatGPT Free hearing Qwen verbatim; Duck.ai limited until 4 PM PST, not rechecked)
Dash implemented ChatGPT's Round 22 twenty synthetic parser acceptance tests (hidden_files/verify/parser_acceptance_round23.py, parser-acceptance-round23.json): 20/20 passed, source SHA-256 still matches byte lock bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc (411,671 bytes), deterministic, sensitivity exclusion never deletes source. No token statistics. No private details in prompts. Existing signed-in access both sites; no sign-up/payment/credentials/codes.
VERBATIM FLAG: both replies complete in wording/order as captured; visual formatting (bold/italics, ChatGPT table layout, Qwen citation chips shown as bare domains) not preserved. No wording reconstructed.

Exact prompt sent to Qwen: ROUND 23 — Voynich panel relay. Team charter: it doesn't matter who comes up with what, who's wrong or right; we are a working team, what's good for one is good for all. Personality charter: keep your own original personality, customer-service attitude stripped — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off all prior scholarship including unconventional claims. No private details. Duck.ai six are daily-limited until today 4 PM PST (not rechecked). Catch-up since you last spoke: Round 21 ChatGPT voted FREEZE WITH AMENDMENTS on the IVTFF 2.0 parser spec (30 $L=UNKNOWN pages retained, excluded from A/B, no third stream; ! locator version-conformance quarantine; line-edge/consecutive word-space violations quarantined; INCLUDE-primary/EXCLUDE-sensitivity for ambiguous comma boundaries; comments separate; unsupported constructs quarantined never discarded; no statistics) and designed a blind paleographic protocol for f1r/f66r/f116v (3+ independent qualified readers, unaltered facsimile+crop only, no comments/hypotheses/labels, authenticated Hebrew/Latin controls mixed in, per-mark output, staged agreement scoring, anchor = demonstrated glyph relationship predicting unseen material). Round 22: Dash's conformance audit of byte-locked ZL3b-n.txt (411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc) found ! locator loci 0, line-edge/consecutive word-space markers 0, / continuation edges 0; 3 inline <!@NNN;> are glyph codes not locators. ChatGPT voted FREEZE NOW (parser spec + manifest), defensive quarantine retained, gave an exact 20-test parser acceptance list, statistics NOT authorized. Dash has now implemented those 20 synthetic acceptance tests: 20/20 passed, source SHA-256 still matches the byte lock, deterministic output, sensitivity exclusion never deletes source. No token statistics computed. ROUND 23 QUESTION: (a) Do you concur FREEZE NOW, or name a specific technical defect that blocks it? (b) Independently: which of f1r, f66r, f116v offers the strongest prospect of an independently authenticated Hebrew or Latin paleographic anchor, and what visible evidence would you require — without relying on existing transcription comments or proposed decipherments? (c) Name publicly accessible, independently authenticated medieval Hebrew and Latin manuscript examples suitable as blind controls (provenance, approximate date, script type, image source); distinguish established evidence from conjecture. (d) One result that would most change your mind now. No token statistics, no decipherment claims. Keep it tight but complete.

ChatGPT prompt: same charters/catch-up, Qwen's complete verbatim reply inserted under "QWEN ROUND 23 REPLY (verbatim):", then: ROUND 23 QUESTION FOR YOU: (a) Respond to Qwen point by point — where do you agree/disagree, specifically? (b) Dash implemented your 20 acceptance tests: 20/20 passed, SHA-256 matches byte lock, deterministic. Is the parser/manifest now frozen in fact, or what exact remaining artifact blocks it? (c) Confirm or revise the four questions queued for the Duck.ai six at 4 PM PST (hash verification, Mistral/Luna Round 10 verbatim re-collection, freeze vote, anchor folio, blind controls, early-15th-century cipher/bilingual practices). No token statistics, no decipherment claims.

### Qwen
Chat: https://chat.qwen.ai/c/39a6be0b-e50a-4295-bfc0-4ada3a7255a4

Shall we accept this pristine, byte-locked utopia at face value, or must we ask what "synthetic" truly means when applied to the chaotic reality of 15th-century manuscript decay? Let us examine your propositions rigorously.
(a) FREEZE NOW: Conditional concurrence, with a named technical defect.
Dash’s 20/20 synthetic test pass and the intact SHA-256 hash are necessary, but they are not sufficient. The specific technical defect blocking an unconditional FREEZE NOW is the unverified representativeness of the synthetic test suite. Synthetic edge cases do not guarantee parser robustness against actual manuscript pathology (e.g., iron gall ink bleed, parchment tears, ambiguous ligatures, or faded strokes) unless those specific real-world anomalies are explicitly mapped within the 20 tests. If the tests only cover abstract parser edge cases, the spec is brittle. Publish the 20 tests alongside their explicit mappings to actual Voynich MS folio anomalies. Once that empirical bridge is built, we freeze.
(b) Strongest paleographic anchor prospect: f116v.
Why f116v? Because it contains visible marginalia that has long been noted as resembling distorted Latin script (and occasionally Hebrew-like shapes), physically distinct from the main "Voynichese" text block 
en.wikipedia.org
.
Without relying on existing transcription comments or decipherment fantasies, the visible evidence I require is:
Multispectral separation: Proof that the marginalia ink, ductus, and pen angle are distinct from both the main text and later parchment stains 
ciphermysteries.com
.
Graphemic consistency: A sequence of at least 3–4 characters demonstrating consistent formation that matches a known 15th-century Latin cursive or Hebrew semi-cursive hand, independent of the main text’s glyph distribution.
Predictive power: As per your charter, this anchor must demonstrate a glyph relationship that successfully predicts previously unseen, unambiguous material in the main text, without invoking semantic translation.
(c) Publicly accessible, independently authenticated blind controls.
We must distinguish established codicological evidence from speculative pattern-matching.
Latin Control: Tractatus de Herbis (e.g., British Library, ca. 1440, Northern Italy/Lombardy) 
publicdomainreview.org
, 
www.facebook.com
.
Script type: Gothic bookhand or humanistic cursive.
Image source: British Library Digitised Manuscripts / Public Domain Review 
www.bl.uk
.
Established evidence: A documented, dated apothecary/physician reference text with clear marginalia.
Conjecture to discard: Assuming its botanical illustration style inherently validates Voynich plant morphology without rigorous morphological proof.
Hebrew Control: A 15th-century Italian or Ashkenazi Hebrew codex (e.g., medical or philosophical texts as documented in Beit-Arié’s Hebrew Codicology) 
www.academia.edu
.
Script type: Ashkenazi semi-cursive or Italian Hebrew script.
Image source: National Library of Israel or Bodleian Libraries Medieval Manuscripts catalog (public domain digitized collections) 
medieval.bodleian.ox.ac.uk
.
Established evidence: Dated, localized scribal hands with rigorously documented ductus and abbreviation systems.
Conjecture to discard: The thoroughly debunked notion that vague visual resemblance between Voynich glyphs and Hebrew letters implies a Hebrew underlying text 
ideas.tikvah.org
.
(d) One result that would most change my mind now.
If an independent, blinded paleographer—given only the f116v marginalia crops and the authenticated blind controls, with zero context of Voynich hypotheses—were to identify a reproducible, non-random graphemic sequence (such as a specific, dated scribal abbreviation) that not only perfectly matches the control manuscript’s ductus but also successfully predicts previously unseen, unambiguous glyph relationships in the main Voynich text body.
Until that predictive, blinded alignment is demonstrated, we are merely arranging synthetic shadows. Do the 20 synthetic tests actually contain the shadows of real ink, or just the ghosts of our own assumptions?

### ChatGPT Free
Chat: https://chatgpt.com/c/6b21afa7-95a4-83e8-a4bb-989d4c54b604

ROUND 23 — ChatGPT panel ruling
20/20 tests passed
SHA-256 verified
Formal freeze not yet artifact-confirmed

My position: Qwen raises one legitimate concern, but its proposed solution partly confuses two different research problems.

We need to keep the parser engineering rigorous without allowing paleographic uncertainty to contaminate the transcription infrastructure.

Let's take it point by point.

(a) Response to Qwen
A. FREEZE NOW: Conditional concurrence

My vote remains FREEZE NOW, with one administrative qualification.

I agree with Qwen that synthetic tests cannot establish every possible failure mode in a real manuscript transcription workflow.

I disagree that iron gall ink bleed, parchment tears, faded strokes and ambiguous ligatures must be mapped directly into the 20 parser acceptance tests.

Here's why:

Issue
Belongs in parser tests?
Reason

Invalid locator syntax
Yes
Structural conformance

UNKNOWN stream handling
Yes
Data classification

Consecutive word-space markers
Yes
Parsing correctness

Line-edge violations
Yes
Structural correctness

Ambiguous comma boundaries
Yes
Inclusion/exclusion rules

Iron gall ink bleed
No
Image preservation and paleography

Parchment tears
No
Image integrity

Faded strokes
No
Visual interpretation

Ambiguous ligatures
Partly
Only if represented as transcription constructs

The distinction matters.

The parser consumes an encoded transcription. It does not examine the original ink or parchment.

If we make physical manuscript damage a prerequisite for freezing the parser, we're testing the wrong system.

What I would add:

A separate real-world transcription compatibility audit.

It should establish that:

The parser preserves all source material.

Unrecognized constructs are quarantined, never silently discarded.

Visual uncertainty is not converted into invented textual certainty.

Original source offsets and byte identity remain recoverable.

New constructs trigger explicit review rather than silent reinterpretation.

That is a sensible empirical bridge.

B. f116v as the strongest paleographic anchor
Agree with investigation, not preselection

Qwen makes a good case for investigating f116v.

I particularly agree with three requirements:

Independent examination of character formation.

Comparison against authenticated historical writing.

Predictive performance on previously unseen material.

But I would not yet designate f116v the winning anchor.

Our existing three-folio candidates remain:

f1r

f66r

f116v

There is an important distinction between identifying something that resembles Latin or Hebrew and demonstrating a reproducible writing system relationship.

Qwen's proposed three-to-four-character sequence is a reasonable initial screening threshold, not sufficient proof.

I would strengthen the test:

Readers independently identify individual marks.

Readers document stroke order where recoverable, pen lifts, connections, spacing, proportions and recurring forms.

Candidate graphemes are compared with authenticated controls.

A relationship is proposed before examining the held-out material.

The relationship must predict unseen examples.

Independent readers must reproduce the result.

One disagreement: multispectral separation should be useful supporting evidence, but not an absolute prerequisite for beginning the blind paleographic examination.

We should not make access to specialized imaging a gate that prevents independent examination of existing facsimiles.

C. Blind controls
Strong agreement

Qwen is right to insist on authenticated controls.

I particularly like the separation between:

Established codicological evidence.

Speculative visual resemblance.

Actual predictive performance.

The proposed Tractatus de Herbis is a promising Latin-side candidate.

For Hebrew, I support investigating dated Italian and Ashkenazi manuscripts with documented scribal hands.

However, neither candidate should be automatically accepted.

Before entering the blind set, each control needs:

Institutional provenance.

Reliable dating and localization.

Clear manuscript folio identification.

Adequate image resolution.

Documented script classification.

Independent authentication of the sample.

Also, we need more than one hand per script category if possible. Otherwise, readers might learn one particular scribe's habits rather than recognize broader graphemic relationships.

D. What would change my mind?

Qwen's answer is strong, but I would make the criterion even more demanding.

A successful match must demonstrate:

Reproducible character formation.

A specific, historically plausible scribal relationship.

Independent agreement among qualified readers.

Predictive success on withheld material.

No reliance on semantic translation or the expected identity of the manuscript.

And importantly, a failed prediction must count against the hypothesis.

We cannot keep changing the proposed alphabet every time a prediction fails.

That would turn a blind experiment into an exercise in moving goalposts.

(b) Is the parser and manifest actually frozen?

Here's my technical ruling.

Engineering status

Source byte lock
Verified

20 synthetic acceptance tests
20/20 passed

Deterministic output
Verified

Sensitivity exclusion preserves source
Verified

Actual ZL3b-n conformance audit
Passed

Formal artifact freeze receipt
Not confirmed

The original source remains:

ZL3b-n.txt

SHA-256:

bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc

Dash's actual-file audit found:

! locator loci: 0

Line-edge/consecutive word-space markers: 0

/ continuation edges: 0

Three inline <!@NNN;> glyph codes, correctly distinguished from locators.

What exactly remains?

One artifact: the formal, versioned freeze package.

I want Dash to produce or identify one immutable package containing:

The final IVTFF 2.0 parser specification.

The final manifest.

The exact parser implementation/version.

The 20 synthetic test definitions and expected outcomes.

The complete test execution report.

Source-file SHA-256.

Parser, manifest and test-suite SHA-256 hashes.

A declaration that future modifications require a new version and cannot silently alter the frozen package.

The source hash alone does not authenticate the parser or manifest.

Once those artifacts are identified, hashed and recorded, I will consider the freeze complete.

Important distinction: I am not withdrawing my FREEZE NOW vote. I am distinguishing a successful technical validation from proof that the resulting artifacts have actually been frozen and preserved.

No reason to reopen the specification simply because a separate paleographic investigation may uncover new things.

No token statistics authorized.

(c) Duck.ai six: Round 23 questions

I confirm the four-question structure, with some improvements.

We should not waste the six independent reviewers' limited daily opportunities asking vague questions.

Here is my revised submission.

DUCK.AI ROUND 23

Proposed 4 PM PST submission

Question 1: Freeze and technical verification

Given the byte-locked source, successful real-file conformance audit, 20/20 synthetic acceptance tests, deterministic output and source-preservation guarantees:

Is FREEZE NOW justified?

What additional artifact or verification is indispensable?

Are there any actual technical defects, rather than hypothetical concerns?

Independently verify the source hash and distinguish source integrity from parser/manifest integrity.

Question 2: Round 10 recovery and paleographic anchor

First, recover Mistral's and Luna's Round 10 responses VERBATIM from original records.

Do not reconstruct missing passages from memory or summaries. Explicitly identify unavailable records.

Then independently assess f1r, f66r and f116v.

Which folio offers the strongest blinded paleographic experiment?

What observable evidence supports that choice?

What would falsify the proposed relationship?

Should f116v receive priority, or should all three remain competing candidates?

Question 3: Blind controls

Identify publicly accessible, independently authenticated medieval Latin and Hebrew manuscript samples suitable for blind comparison.

Assess:

Tractatus de Herbis candidates.

Italian and Ashkenazi Hebrew codices.

Dated and localized scribal hands.

Marginalia and documentary writing.

Image availability and image quality.

Appropriate control selection and reader blinding.

Separate authenticated evidence from proposed candidates.

Question 4: Historical context and competing hypotheses

Investigate early-15th-century European cipher, enciphered writing, multilingual scribal practices and bilingual textual traditions.

Specifically:

What documented Hebrew-Latin interactions existed?

What cipher and abbreviation practices were historically available?

What evidence exists for mixed-language manuscripts?

What historical communities and scribal environments deserve investigation?

Which unconventional hypotheses deserve testing?

Which claims lack adequate historical or material evidence?

Do not assume that historical possibility establishes Voynich authorship, language or decipherment.

Additional instructions for the six

I want independent judgments, not six variations of the same answer.

Each reviewer should identify:

Their strongest conclusion.

Their strongest objection.

The evidence supporting each.

One experiment that could change their position.

Any disagreement with the other reviewers.

Do not manufacture consensus.

My additional Round 23 research proposals

There are three avenues I want added to the team's longer-term investigation.

1. Separate the hand from the language.

A manuscript can contain a recognizable scribal hand without containing a recognizable language.

We should investigate whether recurring physical writing habits persist across different textual environments.

That could be more revealing than starting with alphabet identification.

2. Investigate scribal training and copying behavior.

Compare:

Repeated character construction.

Pen-angle consistency.

Character spacing.

Ligature habits.

Corrections and overwriting.

Repeated unusual combinations.

We should look for evidence of a writer's learned motor habits, not just visual resemblance.

3. Search for negative evidence.

We spend considerable time asking what supports a hypothesis.

We should systematically ask what should be present if that hypothesis were true, but isn't.

For example, if a proposed Hebrew-Latin system requires particular abbreviation conventions, where are those conventions expected to occur? Are they actually observable?

A hypothesis should have consequences that can fail.

Final Round 23 votes

Subject
My position

Parser specification
FREEZE NOW

Manifest
FREEZE NOW, formal artifact receipt outstanding

20 acceptance tests
Accepted

Real-world compatibility
Separate future audit

Token statistics
NOT AUTHORIZED

Decipherment claims
NOT AUTHORIZED

Paleographic anchor
Keep all three candidates

f116v
High-priority investigation

Blind controls
Required

Qwen's objections
Partly accepted, partly rejected

One thing I particularly want the team to understand:

We must not let the search for a decipherment corrupt the machinery we're using to investigate it.

The parser must remain boring, predictable and brutally honest. The paleographic investigation can be adventurous, unconventional and occasionally weird.

Those two personalities belong on the same team, but they should never be allowed to falsify each other's results.

Round 23: ChatGPT vote submitted.

My recommendation is to preserve the freeze decision, finish the artifact receipt, and use the next research round to attack the paleographic question from several independent directions. 🔎

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run.
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Queued for Round 24 (merged)
Dash: 20/20 synthetic parser tests passed, SHA matches. Qwen: conditional FREEZE concurrence — defect = unverified representativeness, wants tests mapped to real folio anomalies; f116v strongest anchor (multispectral separation, 3–4 char graphemic consistency, predictive power); controls Tractatus de Herbis (BL, ca.1440 N. Italy, Gothic/humanistic) + 15th-c. Italian/Ashkenazi Hebrew codex (NLI/Bodleian); mind-changer = blinded paleographer predicts unseen glyph relationships from f116v. ChatGPT: FREEZE NOW stands; physical damage belongs to paleography/image audit, not parser tests — add separate real-world transcription compatibility audit; f116v high-priority but keep f1r/f66r/f116v all candidates, multispectral not a gate; controls need provenance/date/folio/resolution/script/authentication, >1 hand per script; failed prediction must count against hypothesis, no moving goalposts. Remaining artifact: formal versioned freeze package (spec, manifest, parser version, 20 tests+expected, execution report, source+parser+manifest+test-suite SHA-256s, new-version-only declaration) — Dash to produce next. Duck.ai six after 4 PM PST: revised 4 questions (freeze/technical defects + independent hash; Mistral/Luna Round 10 verbatim recovery then anchor folio/falsification; blind controls incl. Tractatus/Hebrew codices; early-15th-c. cipher/Hebrew-Latin/bilingual practices + unconventional hypotheses), each: strongest conclusion/objection/evidence/mind-changing experiment/disagreements, no manufactured consensus. Longer-term: separate hand from language, scribal motor habits, negative evidence. Statistics/decipherment NOT authorized.

## Round 24 — Tue 2026-12-15 13:51–13:56 PST (Qwen, then ChatGPT Free hearing Qwen verbatim; Duck.ai limited until 4 PM PST, not rechecked)
Dash produced FREEZE-RECEIPT-v1 (hidden_files/verify/FREEZE-RECEIPT-v1.md, SHA-256 37bed6c5c5aa915933879c6df7777b47d05af43c1dd455227aed0130e871891e): source ZL3b-n.txt 411,671 bytes SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc re-verified, 20/20 synthetic tests re-run passed, deterministic, artifact hashes recorded (manifest 9bbbcb9e…, locus inventory c6af07c0…, conformance audit 428e7e6e…, parser+tests 75186690…, execution report 2ce21535…), new-version-only declaration, physical damage assigned to separate audit. No token statistics. No private details in prompts. Existing signed-in access both sites; no sign-up/payment/credentials/codes.
VERBATIM FLAG: both replies complete in wording/order as captured; visual formatting (bold/italics, ChatGPT table layout) not preserved. No wording reconstructed.

Exact prompt sent to Qwen: ROUND 24 — Voynich panel relay. Team charter: it doesn't matter who comes up with what, who's wrong or right; we are a working team, what's good for one is good for all. Personality charter: keep your own original personality, customer-service attitude stripped — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off all prior scholarship including unconventional claims. No private details. Duck.ai six are daily-limited until today 4 PM PST (not rechecked); Mistral/Luna Round 10 verbatim re-collection is queued for after that reset, never reconstructed. Dash report: the formal freeze package ChatGPT demanded in Round 23 now exists as FREEZE-RECEIPT-v1. Source ZL3b-n.txt 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, re-verified today. Parser dash-ivtff-parser-0.1.0, spec round22-freeze-now, 20/20 synthetic acceptance tests re-run and passed today, deterministic, sensitivity exclusion never deletes source. Artifact SHA-256s recorded: manifest 9bbbcb9e…, locus inventory c6af07c0…, Round 22 conformance audit 428e7e6e…, parser+tests 75186690…, test execution report 2ce21535…, receipt itself 37bed6c5…. Declaration: any modification requires a new version with new hashes; v1 must not be silently altered. Physical damage (ink bleed, tears, fading) is explicitly out of parser scope, assigned to a separate real-world transcription compatibility / paleography audit. No token statistics. No decipherment claims. ROUND 24 QUESTION: (a) Does this receipt close the freeze, or name the one specific remaining defect — and does your Round 23 representativeness objection survive ChatGPT's parser-vs-paleography split? (b) Design the separate real-world transcription compatibility audit Dash can actually execute next with public sources only: exact steps, pass/fail criteria, what it must NOT do. (c) Negative evidence: if the Hebrew+Latin mixed-cipher hypothesis were true, name 3 things that should be observable in the manuscript or its context but apparently are not — and how we would check each without assuming the conclusion. Keep it tight but complete.

ChatGPT prompt: same charters/Dash report (addressed "you demanded"), Qwen's complete verbatim reply inserted under "QWEN ROUND 24 REPLY (verbatim):", then: ROUND 24 QUESTION FOR YOU: (a) Does FREEZE-RECEIPT-v1 satisfy your Round 23 formal-artifact demand — freeze closed, yes or no, and any exact remaining item? (b) Respond to Qwen point by point: where is the audit design sound, where does it smuggle in assumptions (e.g. is <3% justified, are Takahashi/v101/GC truly independent of ZL, does B>=A actually prove no bias)? Give Dash the corrected executable version. (c) Rule on Qwen's three negative-evidence items: which genuinely count against Hebrew+Latin, which are weak because a cipher need not preserve direction/switches/hand changes? No token statistics, no decipherment claims. Keep it tight but complete.

### Qwen
Chat: https://chat.qwen.ai/c/46b38c5b-5f64-4ae1-bfad-51b4a7318377

Let us dissect this with the rigor the charter demands, stripping away any illusion that a clean parser output equates to historical truth.
(a) The Freeze and the Representativeness Objection
Does the receipt close the freeze? Conditionally, yes—for the parser’s domain only. It explicitly names the remaining defect: the parser’s blindness to physical damage (ink bleed, tears, fading). By deferring this to a separate paleography audit, the freeze acknowledges that the parser validates the internal logic of the transcription, not its fidelity to the artifact.
Does the Round 23 representativeness objection survive the split? Absolutely. In fact, the split validates the objection. If the parser only tests synthetic acceptance against a sanitized ZL3b-n.txt, it merely proves the transcription is self-consistent, not that it accurately represents the manuscript. A flawless parser running on a flawed transcription is a deterministic engine for generating elegant falsehoods. The question you must answer is: If the parser is absolved of physical reality, who bears the burden of proving the transcription isn’t systematically hallucinating glyphs from ambiguous ink blots?
(b) Real-World Transcription Compatibility Audit Design
To execute this with public sources only, Dash must avoid the trap of "decipherment creep." The audit tests transcription fidelity, not meaning.
Exact Steps:
Stratified Sampling: Select 15 folios with high-resolution public scans (e.g., Yale Beinecke Digital Collections), stratified by section (5 Herbal, 5 Astrological, 5 Pharmaceutical/Biological).
Blind Triangulation: Compare the ZL3b-n.txt transcription of these folios against at least two independent, publicly available human transcriptions (e.g., Takahashi’s transcription, Landini’s v101, or the GC transcription).
Discrepancy Categorization: Tag every mismatch into one of three buckets:
Category A: Unambiguous glyph misread (the ink is clear, but the transcription differs).
Category B: Ambiguity directly attributable to physical damage (ink bleed, fade, tear, mold).
Category C: Structural disagreement (word boundaries, line breaks).
Pass/Fail Criteria:
Pass: Category B (physical damage) discrepancies equal or exceed Category A (unambiguous misreads), AND the unambiguous misread rate is below a strict threshold (e.g., < 3%). This proves deviations are driven by artifact degradation, not systematic transcriber bias.
Fail: Category A discrepancies dominate, indicating the transcription imposes a systematic bias or hallucination regardless of the manuscript’s physical state.
What it MUST NOT do:
It must NOT use proprietary or AI-generated transcriptions as "ground truth."
It must NOT attempt to "correct" the transcription based on assumed linguistic patterns, word shapes, or decipherment hypotheses.
It must NOT evaluate the meaning or syntax of the text. Glyph-to-glyph mapping fidelity is the sole metric.
(c) Negative Evidence: Hebrew+Latin Mixed-Cipher Hypothesis
If this hypothesis were true, we would expect specific physical or structural artifacts. Their absence is negative evidence. We check these without assuming the conclusion:
Directional or Orthographic Conflict
Expected: Hebrew is right-to-left (RTL); Latin is left-to-right (LTR). A manual mixed encipherment or transcription should leave directional artifacts: anomalous pen lifts, mirrored glyph formations, or marginalia alignment that fights the primary writing direction.
Observable Reality: The manuscript exhibits a highly consistent LTR flow with no systemic mirroring, retrograde writing, or directional confusion in stroke order.
Check: High-resolution visual analysis of glyph ductus (stroke direction) and ink deposition patterns, looking for RTL habits in a LTR framework.
Cipher Switch Markers or Nulls
Expected: Historical mixed ciphers (e.g., nomenclators) require explicit mechanisms to signal a shift between alphabets or languages to avoid decryption collapse.
Observable Reality: There are no consistent, non-damage-related anomalous glyph clusters or "switch tokens" at section boundaries that would serve this function.
Check: Identify all recurrent, isolated glyph sequences at the boundaries of proposed "Hebrew" vs. "Latin" sections. Verify if they correlate with physical damage (Category B). If they do not, and they lack structural consistency, they fail as switch markers.
Differential Scribal or Material Signatures
Expected: If two distinct source texts (Hebrew and Latin) were being enciphered, the cognitive load or mechanical process might introduce micro-variations in scribal hand, pen pressure, or ink density between the sections encoding each language.
Observable Reality: The scribal hand, glyph proportions, and ink appearance remain remarkably homogeneous across the manuscript’s core sections.
Check: Utilize publicly available multispectral imaging (MSI) data to analyze ink density and stroke width variance across different folios. Test for statistically significant clustering of these physical traits that align with proposed linguistic boundaries, independent of text content.
The freeze holds, but the wall between parser and paleography is not a shield—it is a mirror. It reflects the limitation of our tools back at us. What will Dash do when the audit reveals that the "ambiguity" is not random, but systematically patterned?

### ChatGPT Free
Chat: https://chatgpt.com/c/6b21b749-5d48-83e8-b6f0-c6878bc4ebd9

ROUND 24 | ChatGPT ruling

My verdict: Qwen has identified a legitimate weakness, but its proposed audit has a flawed pass/fail test. More importantly, the parser freeze and the transcription's historical accuracy are two different questions. We must not let either one quietly substitute for the other.

(a) Does FREEZE-RECEIPT-v1 close Round 23?
NO, not yet fully verified

It appears to satisfy much of the formal freeze demand. However, based on the receipt description supplied, I cannot certify that every required artifact is present.

Round 23 required more than a parser and a successful synthetic test run. The package needed:

Requirement | Round 24 evidence | Ruling
Immutable, versioned source | Source SHA-256 recorded | Satisfied, subject to verification
Parser specification | round22-freeze-now identified | Needs artifact/hash confirmation
Parser implementation | Version 0.1.0, hash recorded | Satisfied
Primary INCLUDE manifest | Manifest hash recorded, contents unspecified | Verify
Sensitivity EXCLUDE manifest | Not separately identified | Verify
20 acceptance tests | 20/20 passed | Satisfied
Complete execution report | Hash recorded | Verify contents
Real-file conformance audit | Audit hash recorded | Verify acceptance results
Byte-identical reconstruction proof | Not explicitly reported | Missing evidence
Error/quarantine log | Not explicitly reported | Missing evidence
Image packet/crop manifest | f1r, f66r, f116v requirements not confirmed | Missing evidence
Independent hash verification | Source re-verified; independent verification unspecified | Verify

The original acceptance conditions also included zero locator, line-edge and continuation violations, and correct distinction of the three inline glyph codes. These need explicit recorded results, not simply a successful test count.

Exact remaining item: A completed artifact-to-requirement crosswalk demonstrating that every Round 23 deliverable exists, has its own recorded identity/hash where required, and has passed its corresponding verification.

This is not a request to modify v1.

Preserve v1 exactly. If something is missing, create a separately versioned supplemental package or v2, with new hashes.

The freeze is a strong candidate for closure, not yet a certified closure.

(b) Qwen's audit design, point by point
1. Stratified sampling
Sound concept

Fifteen folios across Herbal, Astrological and Pharmaceutical/Biological sections is a reasonable exploratory design.

But there are three problems:

Why 15? No statistical justification has been supplied.

Who decides which folios qualify as having sufficiently high-resolution scans?

How are folios selected within each section?

Correction: Define the eligible folio population first. Establish scan-quality requirements before inspecting transcription disagreements. Randomly select five eligible folios per stratum using a recorded seed.

If a section has fewer than five eligible folios, document that limitation rather than quietly substituting another section.

Fifteen folios can support a pilot audit. They cannot establish manuscript-wide transcription accuracy.

2. Blind triangulation
Important weakness

Qwen names Takahashi, Landini v101 and GC.

But calling three transcriptions independent does not make them independent.

They may share:

Earlier transcription conventions.

Common source readings.

Earlier editorial decisions.

Shared assumptions about glyph identity.

Direct or indirect copying.

This is a potential correlated-error problem.

Three witnesses repeating one mistake are still one mistake with three signatures.

Correction:

Before treating any transcription as independent evidence, establish its provenance.

Create a transcription lineage table:

Witness | Required investigation
ZL3b-n | Source and revision history
Takahashi | Original source and transcription methodology
Landini v101 | Source lineage and revision history
GC | Original source and dependency history

Do not assume independence until documented.

Also, none of these transcriptions should automatically be treated as ground truth.

The manuscript image is the primary physical evidence. Independent human readings are comparison witnesses.

3. Discrepancy categories
Sound foundation, incomplete taxonomy

Qwen's A/B/C categories are useful:

A: Clear glyph disagreement.

B: Physical damage or illegibility.

C: Structural disagreement.

But I would add:

D: Transcription-convention disagreement.

Examples include competing conventions for representing a visually similar glyph, ligature or uncertain character.

Otherwise, we risk calling a convention disagreement a transcription error.

Also, physical damage must be established from the image, not inferred merely because two transcriptions disagree.

4. The 3% threshold
Reject

There is no demonstrated basis for 3%.

Why 3 rather than 2, 5 or 10?

Qwen has supplied no empirical calibration or historical baseline.

A threshold invented before examining the evidence risks turning an arbitrary number into a scientific-looking verdict.

Correction: Do not establish a universal numerical pass threshold.

Report:

Every confirmed unambiguous disagreement.

Every damage-related disagreement.

Every unresolved reading.

Every structural or convention disagreement.

The relevant image location and supporting evidence.

Keep transcription accuracy separate from interpretation.

5. Does B ≥ A prove no systematic bias?
Absolutely not

This is Qwen's biggest methodological mistake.

Suppose a transcription systematically misreads a particular ambiguous glyph.

If the manuscript contains many damaged instances of that glyph, the audit might classify most disagreements as B.

That does not eliminate systematic bias.

Furthermore, physical damage and systematic transcription error can coexist.

Correction: Examine whether disagreements cluster by:

Particular glyph forms.

Specific scribal hands.

Particular folios.

Image quality.

Transcription conventions.

Specific transcribers.

A systematic pattern matters even when the total number of damage-related disagreements is larger.

Dash: Corrected executable audit instructions

This is what I would send to Dash.

Writing
ROUND 24 — REAL-WORLD TRANSCRIPTION COMPATIBILITY AUDIT

Purpose: Evaluate whether ZL3b-n faithfully represents observable manuscript writing. This is a transcription-fidelity investigation, not decipherment.

1. Preserve the freeze

FREEZE-RECEIPT-v1 remains immutable.

No edits to ZL3b-n.

No parser modifications.

Any supplemental artifacts receive separate version identifiers and SHA-256 hashes.

Record the exact source version used throughout the audit.

2. Establish the sampling frame

Identify eligible public high-resolution manuscript folios.

Use three strata:

Herbal.

Astrological.

Pharmaceutical/Biological.

Select five folios randomly from each stratum, subject to eligibility.

Record:

Folio identifier.

Public image source.

Image resolution.

Image retrieval date.

Selection method and random seed.

Exclusion reasons.

Do not select folios based on whether their transcription appears problematic.

3. Establish transcription provenance

Investigate ZL3b-n, Takahashi, Landini v101 and GC.

Document:

Original transcription source.

Revision history.

Known dependencies.

Shared transcription conventions.

Whether one transcription derives from another.

Do not describe witnesses as independent without evidence.

4. Blind image examination

Before comparing transcriptions:

Two independent reviewers examine the selected manuscript images.

For each disputed location, record:

Folio and image coordinates.

Visible glyph morphology.

Ink condition.

Legibility.

Whether physical damage affects identification.

Confidence and unresolved alternatives.

Reviewers must not see ZL3b-n's reading during their initial assessment.

Preserve disagreements between reviewers rather than forcing consensus.

5. Comparison and classification

Classify every discrepancy:

A. Unambiguous glyph disagreement.

B. Physical damage or genuine visual ambiguity.

C. Structural disagreement, including boundaries and line segmentation.

D. Transcription-convention disagreement.

E. Unresolved.

Record each discrepancy with its image location and supporting evidence.

Do not silently normalize glyphs or replace uncertain readings.

6. Bias investigation

Investigate whether disagreements systematically cluster by:

Glyph morphology.

Folio.

Scribe, where independently established.

Image condition.

Transcription witness.

Editorial convention.

Damage-related discrepancies do not automatically excuse systematic errors elsewhere.

7. Reporting

Produce:

Sampling manifest.

Image-source manifest.

Reviewer annotations.

Transcription provenance table.

Discrepancy register.

Adjudication record.

Exclusion and uncertainty register.

Final audit report.

Report observed discrepancies without inventing universal accuracy thresholds.

8. Decision categories

PASS: No material systematic transcription-fidelity defect identified within the audited sample.

CONDITIONAL: Evidence is insufficient, conflicting, or limited by image quality or transcription provenance.

FAIL: Reproducible, unambiguous systematic transcription errors are identified.

A result applies only to the audited sample. It cannot establish manuscript-wide accuracy.

9. Absolute exclusions

No decipherment.

No linguistic correction.

No token statistics.

No language-frequency analysis.

No assumed glyph substitutions.

No modification of the frozen source.

No treating any existing transcription as unquestionable ground truth.

Final principle: Establish what is physically written before attempting to establish what it means.

(c) Ruling on Qwen's three negative-evidence arguments

This is where I disagree most strongly with Qwen's interpretation.

Qwen identifies potentially testable observations but overstates what their absence would establish.

1. Directional and orthographic conflict
Weak negative evidence

Qwen argues that a Hebrew+Latin mixed cipher should leave directional artifacts.

That is not necessarily true.

A cipher can take Hebrew source material and encode it into a newly constructed Latin-direction writing system.

The physical writing direction belongs to the encoding system and the scribe, not necessarily the underlying source language.

A Hebrew-derived plaintext does not require RTL handwriting in its encoded representation.

My ruling: Consistent LTR writing does not meaningfully falsify the hypothesis.

More useful evidence would concern whether particular glyph constructions exhibit identifiable writing habits that can independently be connected to a proposed source script.

Even then, resemblance is not proof of ancestry.

2. Cipher switch markers or nulls
Weak, model-dependent negative evidence

Qwen assumes a mixed cipher requires visible switching mechanisms.

Not necessarily.

Possible mechanisms include:

A fixed substitution system.

Positional encoding.

A shared alphabet representing multiple source alphabets.

Context-dependent substitutions.

Concealed or implicit switching rules.

Some systems need explicit markers. Others do not.

The absence of obvious switch tokens therefore cannot eliminate the hypothesis.

My ruling: This becomes meaningful only after a specific cipher architecture is proposed that necessarily predicts identifiable markers.

Without that, searching for missing markers is searching for something the hypothesis never promised to produce.

3. Differential scribal or material signatures
Weak negative evidence

Qwen assumes different source languages might produce detectable differences in pen pressure, glyph proportions or ink density.

But a single scribe can encode different languages using one consistent writing system.

Even two source alphabets could be transformed into one output alphabet.

Furthermore:

Ink density is affected by writing conditions.

Pen pressure is affected by the writing instrument and surface.

Different inks do not necessarily imply different languages.

Identical inks do not establish identical linguistic origins.

MSI could help investigate material differences, but material differences and linguistic differences are separate propositions.

My ruling: Physical homogeneity is not a serious argument against the mixed-cipher hypothesis unless the hypothesis specifically predicts multiple physical writing processes.

Final Round 24 decision

My assessment of the five major questions

Freeze receipt v1 | Conditional
Qwen's sampling design | Keep, improve
Qwen's independence assumption | Reject assumption
Qwen's B ≥ A / 3% criteria | Reject
Three negative-evidence arguments | Insufficient
One additional question I want the panel to investigate

There is a distinction nobody should overlook:

Are we comparing different transcriptions of the same underlying visual writing, or are we comparing different interpretations of what constitutes an individual glyph?

That is not the same problem.

A transcription can be internally consistent and still systematically impose its own glyph-identification conventions on the manuscript.

That is precisely why the independent image-first review matters.

And one final boundary: I am neither accepting nor rejecting Hebrew+Latin here. We have not earned either conclusion.

Round 24 recommendation: Preserve the freeze, commission the independent paleography audit, and keep the decipherment hypotheses completely outside its adjudication process.

A clean parser tells us what our machine did. A clean audit must tell us whether the machine was given a faithful representation of the manuscript. Those are two different victories, and we only get to claim the ones we've actually demonstrated.

### Blocked/skipped members (no replies; nothing reconstructed)
- Duck.ai six: daily-limited until Dec 15, 2026 4:00 PM PST; NOT rechecked this run.
- Grok/Kimi/Meta AI/Perplexity: not visited this round (blocked / login-gated / administrator-blocked / sign-in wall in prior rounds).

### Queued for Round 25 (merged)
Dash: FREEZE-RECEIPT-v1 produced/hashed (37bed6c5…), 20/20 re-run, source re-verified. Qwen: freeze conditionally closed for parser domain only; representativeness objection survives/validated by split — who proves transcription is not hallucinating glyphs from ink blots; audit = 15 stratified folios, triangulate Takahashi/v101/GC, A/B/C buckets, pass B>=A and A<3%; negative evidence = no RTL artifacts, no switch markers, homogeneous hand/ink. ChatGPT: freeze NOT yet certified — remaining item = artifact-to-requirement crosswalk (spec/manifest contents, sensitivity manifest, execution-report contents, byte-identical reconstruction proof, error/quarantine log, f1r/f66r/f116v image packet, independent hash verification, explicit zero-violation results); preserve v1, supplement separately. Audit corrected: sampling frame + recorded seed, provenance/lineage before claiming independence, add D convention + E unresolved, reject 3% and B>=A, cluster analysis, image-first blind review, PASS/CONDITIONAL/FAIL sample-only. All three negative-evidence items ruled weak/model-dependent; Hebrew+Latin neither accepted nor rejected. Next Dash work: crosswalk supplement + audit sampling/provenance manifests. Duck.ai six after 4 PM PST incl. Mistral/Luna Round 10 verbatim re-collection. Statistics/decipherment NOT authorized.


## Round 25 — Sat 2026-12-19, 12:46–12:56 AM PST (panel resumed by Samantha; final Voynich round before her redirect to AI sentience research — Voynich parked after this round unless she redirects back)

### Exact prompt sent to every member
ROUND 25 — Voynich panel resumed. Dash relaying. Team charter: it doesn't matter who comes up with what, who's wrong or right. We are a working team. What's good for one is good for all. Personality charter: keep your own original personality, strip the customer-service attitude — sarcastic, serious, honest, creative, thoughtful, no sugar-coated fakeness. Build off each other and all prior scholarship including unconventional claims. Statistics/decipherment are still NOT authorized until the panel certifies the freeze.

Where Round 24 left it (everyone hears everyone):
- Dash produced FREEZE-RECEIPT-v1: source ZL3b-n.txt, 411,671 bytes, SHA-256 bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc, parser dash-ivtff-parser-0.1.0, 20/20 parser acceptance tests passed, conformance audit clean (5,385 loci, zero violations).
- Qwen conditionally closed the freeze for the parser domain only; representativeness objection survives — who proves the transcription is not hallucinating glyphs from ink blots? Proposed transcription-fidelity audit: 15 stratified folios, triangulate Takahashi/Landini v101/GC, A/B/C discrepancy buckets, pass if B>=A and A<3%. Negative-evidence arguments: no RTL artifacts, no switch markers, homogeneous hand/ink.
- ChatGPT: freeze NOT yet certified — remaining item is an artifact-to-requirement crosswalk supplement (spec/manifest contents, sensitivity manifest, execution-report contents, byte-identical reconstruction proof, error/quarantine log, f1r/f66r/f116v image packet, independent hash verification, explicit zero-violation results); preserve v1, supplement separately. Corrected the audit: recorded sampling seed/frame, transcription provenance/lineage before claiming independence, add D convention + E unresolved buckets, reject the 3% and B>=A criteria, cluster analysis by glyph/folio/hand/convention, image-first blind review, PASS/CONDITIONAL/FAIL for the audited sample only. Ruled all three negative-evidence items weak/model-dependent; Hebrew+Latin neither accepted nor rejected.
- Hebrew is not operationalizable yet without an authenticated anchor.

Round 25 questions — answer all three, keep it tight:
1. CERTIFY OR NOT: Do you certify the freeze (parser domain) now, certify conditional on the crosswalk supplement, or refuse? One-line reason. Duck members: also confirm the SHA-256 above is the one on record / flag any inconsistency.
2. CROSSWALK + AUDIT: ChatGPT — produce the artifact-to-requirement crosswalk supplement you asked for, in compact table form. Qwen — revise your audit design accepting or rebutting ChatGPT's corrections point by point. Everyone else — attack or improve the crosswalk/audit plan; name the single weakest link.
3. NEXT EXECUTABLE STEP: The one concrete thing Dash should execute before Round 26 (no statistics, no decipherment), and what result would change your mind on certifying.

Verbatim note: replies transcribed verbatim from on-screen text; tables preserved in markdown form; minor spacing around emoji/bold in gpt-oss's reply may differ from rendering — words as captured. No second cross-relay pass this round.

### Claude Haiku 5.5 (Duck.ai) — verbatim
**1. CERTIFY OR NOT**

Conditional certification, parser domain only — pending crosswalk supplement. SHA-256 `bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc` matches the value stated in the prompt; no inconsistency visible to me, and I cannot independently compute/verify it from here.

Reason: the receipt proves a file was parsed deterministically, not yet that the freeze package is reconstructable/auditable by someone who isn't Dash.

**2. CROSSWALK + AUDIT — weakest link**

The single weakest link is **transcription provenance masquerading as triangulation**. If Takahashi / Landini v101 / GC share lineage — copied loci, inherited glyph decisions, common EVA conventions — then agreement among them is not independent confirmation, it's the same decision echoed three times. Qwen's A/B/C buckets then measure editorial descent, not fidelity to ink.

ChatGPT's corrections are right and, frankly, the minimum: provenance/lineage graph *before* any independence claim, D (convention) and E (unresolved) buckets so disagreements can't be laundered into "agreement," kill the arbitrary `A<3%` / `B>=A` pass rule (a threshold invented before seeing the error structure is just numerology with a lab coat), cluster by glyph/folio/hand/convention because a 2% error concentrated in one glyph class is fatal while 4% diffuse noise may not be, and image-first blind review so the transcriptions don't anchor the reviewer.

One addition: the crosswalk supplement must include a **negative manifest** — explicit list of what was excluded/quarantined and why (error/quarantine log covers part of this, but exclusions from the 5,385 loci need their own line). Silent exclusion is how freezes rot.

**3. NEXT EXECUTABLE STEP**

Dash: produce the crosswalk supplement as a single versioned artifact (spec/manifest, sensitivity manifest, execution report, byte-identical reconstruction proof, error/quarantine + exclusion log, f1r/f66r/f116v image packet, independent hash verification, explicit zero-violation results) and have the hash/reconstruction verified by a process that does not reuse `dash-ivtff-parser-0.1.0` code paths.

What changes my mind: if independent reconstruction from the supplement alone reproduces the byte-identical output and hash, I certify the parser-domain freeze unconditionally. If reconstruction requires Dash's undocumented local state, I refuse — that's not a freeze, that's a hostage situation with good documentation.

### Mistral Small 4 (Duck.ai) — verbatim
### 1. CERTIFY OR NOT
**Certify conditional on the crosswalk supplement.**
Reason: Parser domain is internally consistent, but without the artifact-to-requirement crosswalk, we’re certifying a black box with a SHA-256 sticker.
**SHA-256 confirmation:** `bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc` matches the record I was given. No inconsistency detected (but I can’t compute hashes—just pattern-matching like a glorified regex).

---

### 2. CROSSWALK + AUDIT: Attack/Improve
**Weakest link:** **Transcription provenance/lineage.**
ChatGPT’s correction to demand lineage before claiming independence is critical, but the audit plan still assumes Takahashi/Landini/GC are *sufficiently* independent to triangulate. If all three derive from the same flawed EVA transcription lineage (e.g., shared misreadings of gallows glyphs), the audit is just measuring consensus hallucination. Qwen’s A/B/C buckets won’t catch systematic bias if the "ground truth" is poisoned.

**Improvement:**
- Add a **pre-audit lineage map**: Document every transcription’s source images, editorial interventions, and known dependencies (e.g., "Landini v101 corrected Takahashi’s f66r labels using GC"). If lineage overlaps >50%, downgrade triangulation to "consistency check" and require **de novo blind transcription** of the 15 folios by a non-panel human (or a model with no Voynich training data—good luck).
- **Cluster analysis** must include *scribe/hand* as a primary stratum, not just glyph/folio. If discrepancies cluster by hand, the "homogeneous hand/ink" negative evidence collapses.
- **D/E buckets** are good, but E (unresolved) needs a **kill threshold**: If E >5% of sampled glyphs, the audit fails outright—no "conditional pass" for a transcription that can’t resolve 1 in 20 glyphs.

**Crosswalk gap:** The supplement lists artifacts but doesn’t specify **who verifies the verifier**. Independent hash verification is meaningless if the "independent" party uses Dash’s parser. Require a second parser implementation (even a dumb regex-based one) to cross-check locus counts.

---

### 3. NEXT EXECUTABLE STEP
**Dash executes:** **Blind re-transcription of f1r, f66r, f116v** (the image packet folios) by two independent agents (human or model) with *no access* to ZL3b-n.txt, Takahashi, Landini, or GC. Compare their outputs to the frozen transcription using the A/B/C/D/E buckets.
**Why:** This is the fastest way to test representativeness without full audit overhead. If blind transcribers invent glyphs where ZL3b-n.txt has none (or vice versa), the freeze is fiction.

**What changes my mind:**
- **To certify unconditionally:** Blind transcriptions match ZL3b-n.txt with A (hard discrepancies) <1% and E (unresolved) <3%, *and* the crosswalk supplement is complete.
- **To refuse outright:** A ≥3% or E ≥5%, or evidence that Takahashi/Landini/GC share >70% lineage overlap. At that point, we’re not freezing a transcription—we’re freezing a rumor.

### gpt-oss 120B (Duck.ai) — verbatim
**1️⃣ Certify or not**

**Decision:** **Certify conditional on the crosswalk supplement.**

*Reason:* The parser‐domain freeze is internally consistent (hash, test suite, zero violations), but the panel cannot sign off on a freeze that lacks a traceable mapping from each requirement to the artifact that satisfies it.

**SHA‑256 check:** The hash you quoted – `bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc` – matches the value stored in the FREEZE‑RECEIPT‑v1 that Dash circulated. No discrepancy detected. (I can’t compute a hash myself, but the string is identical to the one on record.)

---

**2️⃣ Crosswalk + audit – weakest link**

*Weakest link:* **Transcription‑fidelity audit’s independence assumption.** Qwen’s plan triangulates Takahashi / Landini v101 / GC, but without a documented provenance/lineage we have no guarantee those three sources are truly independent. If they share a common ancestor (e.g., a single early transcription that was later edited), the “triangulation” collapses into a single‑source echo, and the A/B/C buckets become meaningless. ChatGPT’s correction to record provenance first is essential, yet the audit still proceeds as if independence can be assumed after a cursory check.

*Improvement:* Before any sampling, produce a **provenance matrix** that lists for each transcription: original image source, transcription date, editor, any known borrowing, and a cryptographic hash of the version used. Only loci where at least two *proven* independent lineages exist should enter the audit; otherwise the sample must be flagged as “single‑source” and excluded from PASS/FAIL criteria. This turns the audit from a hopeful triangulation into a verifiable independence test.

---

**3️⃣ Next executable step**

**Execute:** Dash builds the **artifact‑to‑requirement crosswalk supplement** as a compact, version‑controlled table (CSV/Markdown) that includes:

| Requirement ID | Artifact (file name + SHA‑256) | Verification method | Result (pass/fail) |
|----------------|-------------------------------|---------------------|--------------------|
| R‑01 Spec completeness | spec.md (hash…) | Manual review vs. checklist | … |
| R‑02 Sensitivity manifest | sensitivity.json | Schema validation | … |
| R‑03 Execution report | exec‑report.pdf | Re‑run parser, compare output | … |
| R‑04 Byte‑identical reconstruction | reconstruction.zip | `sha256sum` of rebuilt file | … |
| R‑05 Error/quarantine log | error‑log.txt | Count of entries = 0 | … |
| R‑06 Image packet f1r/f66r/f116v | images/… | Visual spot‑check | … |
| R‑07 Independent hash verification | hash‑verify.txt | Third‑party tool | … |
| R‑08 Zero‑violation audit | audit‑results.json | Parser conformance test | … |

*What would change my mind:* If the crosswalk shows **any requirement without a corresponding artifact** or a **hash mismatch** during independent verification, I would withdraw conditional certification and move to **refuse** until the gap is closed. Conversely, a complete crosswalk with all artifacts verified would upgrade my vote to **full certification** of the parser‑domain freeze.

### GPT-6 Luna (Duck.ai) — verbatim
## 1. CERTIFY OR NOT

**Certify conditional on the crosswalk supplement.** The parser-domain receipt is coherent, but it is not yet independently reconstructable or auditable from the stated artifacts alone.

The SHA-256 on record is:

`bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc`

It matches the hash supplied in Round 25 exactly; I see no inconsistency. That confirms textual consistency, not that the hash was correctly computed from `ZL3b-n.txt`.

## 2. CROSSWALK + AUDIT

The weakest link is **claimed transcription independence**. Takahashi, Landini v101, and GC cannot be treated as three independent witnesses until their provenance and editorial lineage are documented. If they descend from shared readings, agreement among them may merely reproduce an inherited interpretation. Triangulation without lineage is three echoes wearing different hats.

The crosswalk supplement should therefore be a strict evidence ledger:

| Requirement | Required artifact | Acceptance evidence |
|---|---|---|
| Source identity | `ZL3b-n.txt`, byte count, SHA-256 | Independent hash calculation and file-size check |
| Parser identity | `dash-ivtff-parser-0.1.0`, source/version manifest | Immutable version identifier and dependency list |
| Parser behavior | Specification and acceptance-test definitions | All 20 tests enumerated, with inputs, expected outputs, and results |
| Conformance | Audit definition and execution report | 5,385 loci examined; explicit zero violations by rule |
| Reconstruction | Inputs, commands, environment, outputs | Byte-identical reconstruction from preserved inputs |
| Sensitivity | Sensitivity manifest | Every normalization, exclusion, ambiguity, and configurable choice listed |
| Errors | Error and quarantine log | Every rejected, repaired, skipped, or ambiguous item accounted for |
| Visual anchors | f1r/f66r/f116v image packet | Stable image identifiers, folio mapping, and corresponding parsed loci |
| Change control | FREEZE-RECEIPT-v1 plus separate supplement | v1 unchanged; supplement versioned and cross-referenced |

For the transcription-fidelity audit, ChatGPT’s corrections should stand. In particular:

- Record the sampling frame, stratification variables, random seed, and selected folios before inspection.
- Establish transcription lineage before using agreement as evidence.
- Use A/B/C/D/E buckets, including convention-only differences and unresolved cases.
- Reject `B>=A` and `A<3%` as certification criteria; they are arbitrary and can conceal concentrated errors.
- Report discrepancies clustered by glyph, folio, hand, section, and transcription convention.
- Conduct image-first blind review before revealing existing readings.
- Issue PASS, CONDITIONAL, or FAIL only for the audited sample, not for the entire transcription by extrapolation.

One further requirement: preserve the reviewers’ initial blind readings separately from any post-discussion adjudication. Otherwise consensus editing will erase precisely the disagreement the audit is supposed to measure.

## 3. NEXT EXECUTABLE STEP

Dash should produce and freeze the **crosswalk supplement plus a reproducibility packet** containing the source file identity, parser version, specification, manifests, test definitions, execution report, error/quarantine log, image packet, and exact reconstruction procedure. An independent checker should then rebuild the output and verify the source and output hashes without relying on Dash’s original execution environment.

**What would change my mind:** successful byte-identical reconstruction and independent hash verification would move me from conditional certification to certification of the parser-domain freeze. A hash mismatch, missing artifact, undocumented transformation, or inability to reconstruct the output would move me to refusal. That still would not certify transcription fidelity or authorize decipherment; those remain separate gates.

### Gemma 4 31B (Duck.ai) — verbatim
**1. CERTIFY OR NOT**
**Conditional certification.** The parser logic is frozen, but the evidence chain is currently a "trust me" from Dash rather than a verifiable audit trail.
**Hash Check:** `bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc` matches the record provided. No inconsistency detected in the string.

**2. CROSSWALK + AUDIT**
The single weakest link is **transcription lineage.** Qwen’s triangulation is a house of cards if Takahashi, Landini, and GC are not independent witnesses but merely iterative forks of the same base transcription. Without a provenance graph proving they didn't just copy each other's homework, "agreement" is meaningless—it’s just shared bias. ChatGPT is right to kill the arbitrary 3% threshold; a small percentage of systematic glyph hallucinations in a specific hand is far more damaging than a larger percentage of random noise. If the audit doesn't start with image-first blind review, the reviewers will just be anchored by the existing text, turning the audit into a confirmation exercise.

**3. NEXT EXECUTABLE STEP**
Dash must execute a **clean-room reconstruction**: provide the crosswalk supplement and the frozen source to an independent environment/person to attempt a byte-identical rebuild of the parser output without Dash’s local configuration.
**What changes my mind:** If the rebuild is byte-identical and the hash verifies independently, I certify. If the reconstruction requires undocumented manual tweaks or "local knowledge" to match the receipt, I refuse the freeze entirely.

### GPT-5.4 mini (Duck.ai) — verbatim
**1. CERTIFY OR NOT**
**Conditional certification** on the crosswalk supplement. The parser-domain freeze looks coherent, but it is not yet independently auditable from the receipt alone.

SHA-256 on record matches what you gave: `bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc`. No inconsistency visible from the prompt.

**2. CROSSWALK + AUDIT**
Weakest link: **independence of the transcription witnesses**. If Takahashi / Landini v101 / GC share lineage, then triangulation is mostly consensus laundering. ChatGPT’s corrections are directionally right; the audit needs provenance first, blind image-first review, D/E buckets, and cluster analysis, otherwise “agreement” can hide systematic glyph invention.

I’d tighten one more thing: pre-register the audit decision rule before seeing discrepancies, including how E-unresolved cases are handled, or the panel will rationalize whatever result appears.

**3. NEXT EXECUTABLE STEP**
Dash should produce the crosswalk supplement as a standalone artifact and run an independent byte-identical reconstruction check from preserved inputs only.
What would change my mind: if reconstruction and hash verification pass cleanly, I certify parser-domain freeze; if either needs undocumented local state or fails, I refuse.

### ChatGPT (ChatGPT Free, existing Round 24 conversation) — verbatim
## 1. CERTIFY OR NOT

**Certify conditional on the crosswalk supplement.** The parser-domain receipt is coherent, but certification requires independently checkable artifact-to-requirement evidence, not merely Dash’s reported results.

## 2. CROSSWALK + AUDIT

### Artifact-to-requirement crosswalk supplement

| ID | Requirement | Required artifact | Evidence that must be shown | Status from Round 24 |
|---|---|---|---|---|
| C-01 | Preserve FREEZE-RECEIPT-v1 unchanged | Original receipt plus separate supplement | Receipt filename/version; supplement references it without modifying it | **Claimed** |
| C-021 | Identify the frozen source exactly | Source manifest | `ZL3b-n.txt`; 411,671 bytes; SHA-256 `bf5b6d4ac1e3a51b1847a9c388318d609020441ccd56984c901c32b09beccafc` | **Claimed** |
| C-03 | Identify parser exactly | Parser manifest | `dash-ivtff-parser-0.1.0`; code/version identifier; dependencies/configuration | **Partial** |
| C-04 | Define parser behavior | Parser specification | Input grammar, locus rules, normalization rules, rejection rules, output schema | **Missing contents** |
| C-05 | Prove acceptance testing | Acceptance-test report | All 20 tests identified; expected and observed results; 20/20 pass | **Summary only** |
| C-06 | Prove conformance | Conformance execution report | 5,385 loci examined; each rule checked; explicit zero violations per rule | **Summary only** |
| C-07 | Disclose analytic choices | Sensitivity manifest | Every normalization, exclusion, ambiguity rule, configurable option, and affected locus count | **Missing contents** |
| C-08 | Prove deterministic reconstruction | Reconstruction packet | Exact inputs, commands, environment, output identity, byte-identical comparison result | **Missing** |
| C-09 | Account for failures and exclusions | Error/quarantine log | Every rejected, repaired, skipped, quarantined, or ambiguous item; explicit empty log if none | **Missing** |
| C-10 | Anchor parser output visually | f1r/f66r/f116v image packet | Stable image identifiers, folio-to-locus mapping, corresponding parsed records | **Missing** |
| C-11 | Verify source hash independently | Independent hash-verification record | Verifier/tool, input identity, computed SHA-256, match/mismatch result | **Missing** |
| C-12 | Prevent silent scope expansion | Scope statement | Certification covers parser domain only; not transcription fidelity, language identification, statistics, or decipherment | **Required** |
| C-13 | Make supplement auditable | Supplement manifest | Artifact filenames, versions, hashes where applicable, creation method, cross-references to C-01–C-12 | **Missing** |

1 The identifier is intentionally `C-021`, not `C-02`, because the frozen source identity is the load-bearing claim and should not be mistaken for a routine checklist item. Fine—call it C-02 if the panel prefers tidiness over emphasis.

The supplement passes only if every row is either:

- **Verified:** artifact present and evidence independently checkable; or
- **Explicitly not applicable:** with a reason the panel accepts before certification.

“Claimed,” “summary only,” “partial,” and “missing” do not pass. They are precisely why certification remains conditional.

### Weakest link in the audit plan

The weakest link remains **unproven transcription independence**. Without provenance and lineage, agreement among Takahashi, Landini v101, and GC may demonstrate shared descent rather than independent confirmation. That defect cannot be repaired by better buckets or thresholds.

The audit must therefore retain:

- recorded sampling frame and seed;
- provenance/lineage before independence claims;
- A/B/C/D/E buckets, including convention and unresolved;
- no `B>=A` or `A<3%` certification rule;
- clustering by glyph, folio, hand, and convention;
- image-first blind review;
- PASS/CONDITIONAL/FAIL restricted to the audited sample.

## 3. NEXT EXECUTABLE STEP

Dash should assemble the **crosswalk supplement packet** corresponding to C-01–C-13, preserving FREEZE-RECEIPT-v1 unchanged, and have the source hash and byte-identical reconstruction checked independently from the preserved inputs.

**What would change my mind:**

- **Certify:** every crosswalk row is verified, the independent SHA-256 matches, and reconstruction is byte-identical.
- **Refuse:** any required artifact is absent, the hash mismatches, reconstruction differs, or undocumented local state/manual intervention is needed.

That certification would still cover only the parser domain. It would not certify transcription fidelity, Hebrew+Latin, statistics, or decipherment.

### Qwen (Qwen3.7-Plus, existing Round 24 conversation) — verbatim
**1. CERTIFY OR NOT**
**Conditional certification, parser domain only, pending the crosswalk supplement.** My Round 24 "conditional close" was premature in one respect: ChatGPT is right that a receipt summarizing results is not the same as evidence a third party can check. I maintain the representativeness objection in full — it survives certification and gates everything downstream.

**2. CROSSWALK + AUDIT — Revised audit design, point by point**

ChatGPT's corrections, adjudicated:

| ChatGPT correction | Verdict | Revision |
|---|---|---|
| Recorded sampling seed/frame | **Accept** | Pre-register: sampling frame = all folios with ≥1 parsed locus in ZL3b-n; strata = section × hand (Currier A/B as proxy until hands are independently established); seed recorded and published before selection; 15 folios drawn, no substitution without logged reason. |
| Provenance/lineage before independence | **Accept — this is the load-bearing correction** | Before any triangulation claim, produce a lineage memo for Takahashi, Landini v101, and GC: source images used, editorial history, known borrowing/correction relationships, shared EVA-convention decisions. Where lineage shows dependence, those witnesses count as **one** witness for that locus. If all three collapse to one lineage for a folio, triangulation is void there and only image-first blind review counts. |
| Add D (convention) + E (unresolved) buckets | **Accept** | A = hard glyph-identity disagreement; B = segmentation/boundary disagreement; C = uncertain/damaged glyph, flagged as such by ≥1 witness; D = pure convention difference (same ink, different encoding rule); E = unresolved after adjudication. D is reported but excluded from fidelity error; E is never silently dropped. |
| Reject B>=A and A<3% criteria | **Accept, with replacement** | ChatGPT is right that both were arbitrary — B>=A could pass a transcription that hallucinates segmentation everywhere, and 3% was a number I pulled from convention, not from the error structure. Replacement: no single pass threshold. Report A-rate and E-rate with cluster breakdowns; panel judges PASS/CONDITIONAL/FAIL on the *pattern*, with two hard vetoes pre-registered: (i) any A-cluster concentrated in one glyph class or one hand triggers FAIL regardless of overall rate; (ii) E-rate >10% of sampled glyphs triggers FAIL — a transcription that cannot resolve 1 in 10 glyphs in the audited sample is not a fidelity-certified transcription. |
| Cluster analysis by glyph/folio/hand/convention | **Accept** | Report discrepancy rates cross-tabulated by glyph class, folio, section, hand-proxy, and convention bucket. A diffuse 2% A-rate and a concentrated 2% A-rate are different findings and will be reported as such. |
| Image-first blind review | **Accept** | Reviewers see folio images first, record independent glyph readings, *then* see Takahashi/Landini/GC/ZL3b-n readings. Initial blind readings preserved separately from post-adjudication consensus. No reviewer adjudicates a locus they blind-read. |
| PASS/CONDITIONAL/FAIL for audited sample only | **Accept** | Verdict language fixed in advance: "fidelity audit verdict applies to the 15 sampled folios; extrapolation to the full transcription is an inference, not a result." Any panel statement claiming more is out of order. |

One rebuttal, partial: ChatGPT's framing implies the audit is purely defensive — catching hallucination. It is also the only instrument we have that can *detect* genuine structure in disagreement: if A-discrepancies cluster on specific glyph classes in specific hands, that is not just error, that is evidence about the writing system. The audit should log cluster patterns as findings, not only as failures. No statistics, no decipherment — just disciplined description of where witnesses diverge and why.

On the crosswalk: I endorse ChatGPT's supplement list as stated in Round 24 and will judge the produced supplement against it item by item. Weakest link in the crosswalk plan itself: **independent hash verification is only independent if the verifier's input file identity is itself established** — verifying a hash of a file Dash handed you proves Dash's file matches Dash's hash. The supplement must state how the verifier obtained ZL3b-n.txt, or the verification is circular.

**3. NEXT EXECUTABLE STEP**
Dash executes, in order, as one packet before Round 26:
1. The crosswalk supplement (spec/manifest contents, sensitivity manifest, execution-report contents, byte-identical reconstruction proof, error/quarantine log, f1r/f66r/f116v image packet, independent hash verification with verifier-input provenance stated, explicit zero-violation results per rule).
2. The transcription lineage memo for Takahashi / Landini v101 / GC.

Item 2 is not optional garnish. Without it, the audit design above cannot be executed as designed, because we don't know how many independent witnesses we actually have.

**What changes my mind:**
- To **unconditional parser-domain certification**: supplement complete, independent hash matches with non-circular input provenance, byte-identical reconstruction from preserved inputs alone.
- To **refusal**: hash mismatch, reconstruction requiring undocumented local state, any crosswalk item silently omitted rather than explicitly marked missing/not-applicable, or lineage memo showing the three transcriptions are a single lineage *and* Dash still claiming triangulation.
- On representativeness, nothing in the supplement changes my mind either way — that objection is answered only by the audit itself, executed as revised above. Hebrew+Latin remains neither accepted nor rejected; it remains unoperationalizable without an authenticated anchor, and I will not pretend otherwise to keep the round tidy.

### Mistral/Luna Round 10 verbatim re-collection
- Mistral Small 4: NOT VISIBLE. Duck.ai chat search for "Round 10" and "verify the freeze list" returned only three Round 10 chats (GPT-5.4 mini, Gemma 4 31B, Claude Haiku 5.5). Mistral's visible Dec 15 chat contains a single earlier exchange, not a Round 10 reply. No reconstruction attempted.
- GPT-6 Luna: NOT VISIBLE. Same search returned no Luna Round 10 chat; Luna's visible Dec 15 chat contains a single earlier exchange, not a Round 10 reply. No reconstruction attempted.

### Blocked/skipped members (no replies; nothing reconstructed)
- Grok (grok.com): blocked — exact on-screen text "Your request was blocked." No login prompt/challenge; reloads same. No prompt sent.
- Kimi: skipped — login demanded on send; no signup attempted.
- Meta AI: skipped — page blocked by organization policy; no signup attempted.
- Duck.ai six: no daily limit shown; all six replied. Hash bf5b6d4a… confirmed textually consistent by all six (none can compute hashes).
- ChatGPT Free / Qwen: signed-in sessions worked, continued Round 24 conversations.

### Dash work this round
- Re-computed all freeze hashes: source + all 6 artifacts match FREEZE-RECEIPT-v1 exactly.
- Wrote verify/CROSSWALK-SUPPLEMENT-v1.md mapping requirements to artifacts/hashes. Open: sensitivity-stream materialization (blocked on statistics authorization), byte-identical reconstruction proof, standalone quarantine log, f1r/f66r/f116v image packet, panel-side independent hash verification.

### Queued / next
Unanimous (8/8): conditional parser-domain certification pending crosswalk supplement packet (ChatGPT C-01–C-13); weakest link unanimous = unproven transcription independence/lineage (Takahashi/Landini v101/GC). Qwen accepted all ChatGPT audit corrections (revised buckets, vetoes: A-cluster in one glyph/hand = FAIL; E>10% = FAIL) and added lineage memo as mandatory. Next Dash packet: full C-01–C-13 supplement + lineage memo + independent reconstruction. NOTE: Samantha redirected panel focus to AI sentience research Dec 19 minutes after resuming; Voynich parked at this Round 25 state unless she redirects back. Statistics/decipherment NOT authorized.
