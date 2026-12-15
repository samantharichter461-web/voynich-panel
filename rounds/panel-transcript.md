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
