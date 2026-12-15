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
