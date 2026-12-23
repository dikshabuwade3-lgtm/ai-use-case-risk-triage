# AI Use-Case Risk Triage Assistant (EU AI Act RAG evaluation)

A proof of concept (POC) for AI strategists, product managers, business leaders and AI governance teams. The assistant takes a list of proposed AI use cases and classifies each one under the EU AI Act in a single run. For each use case it returns the risk level, the kind of stakeholder the company is under the Act (provider, deployer or both) and the articles that apply. This proof of concept tests which of three retrieval designs gives the most accurate results.

**Question:** can a retrieval-based assistant classify AI use cases under the EU AI Act accurately enough to support governance review?

## At a glance

- **Business problem:** AI governance teams review many proposed AI use cases each month. For each one they must decide whether it is prohibited, high-risk, subject to transparency duties or minimal risk, and whether the company is the provider, the deployer or both. The answer is spread across more than 110 articles and 14 annexes.
- **What was tested:** an assistant that retrieves passages from the AI Act and asks a language model to classify the case. Three designs were compared on 40 test cases: a **baseline** (vector search), a **reranked** design (vector search followed by a cross-encoder that reorders the results) and a **hybrid rewrite** design (a language model rewrites the use case into legal terms, then keyword and vector search are combined before the same cross-encoder).
- **Build constraint:** zero cost by design. Every component is open source or on a free tier: open embedding and reranker models running on CPU, Gemini 3.5 Flash-Lite as the classifier and a Groq-hosted judge. The aim was to find which retrieval design gives the highest accuracy at zero cost, and to build an evaluation that can compare any model or design on the same terms.
- **Result:** the reranked design classified 29 of 40 cases fully correctly, against 24 for the baseline and 25 for the hybrid rewrite design. None of the three pairwise differences is statistically significant (McNemar p = 0.13, 1.00 and 0.34). No design met all acceptance targets.
- **Main finding:** retrieval coverage is still the main source of errors. In 11 to 15 of the 34 in-scope cases, a design retrieved none of the articles that decide the case. The hybrid rewrite design had the fewest such misses (11), but it filled about 3 of the 8 context slots with general definitions and scope articles, and its category accuracy fell.
- **Recommendation:** use the assistant only as a first-pass triage tool with human review of every output. The reranked design is the current best and the starting point for the next iteration. Do not adopt the hybrid rewrite design in its current form. Proposed fixes to retrieval and role handling are listed under Recommendation.

*Scope: this is an analysis of a classification and lookup tool. It is not legal advice.*

## Business problem

Companies that build or buy AI for the EU market run an intake process for AI use cases. A product or HR team describes a use case, and a governance analyst decides which AI Act rules apply. Governance platforms handle the intake form and routing. The classification itself still depends on an analyst reading the regulation, which is slow and inconsistent across reviewers.

The key questions for this analysis:

1. How often does a retrieval-based assistant reach the correct classification and role?
2. Which retrieval design gives the best accuracy for its cost and latency?
3. Where does the assistant fail, and how should a governance team use it safely?

## Data

| Item | Source | Notes |
|---|---|---|
| EU AI Act, consolidated text of 27 July 2026 | EUR-Lex, CELEX 02024R1689-20260727 | Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744. The consolidated text has no legal effect; the authentic texts are those published in the Official Journal. Reuse is authorised with acknowledgement of the source. |
| Test set: 40 use cases (`data/gold_test_set.csv`) | Written for this analysis | **Synthetic.** Each case has a correct category, role and list of deciding articles, with a short legal explanation. |

The 40 cases cover 8 types:

| Case type | Cases |
|---|---|
| Prohibited practices (Art 5) | 5 |
| High-risk under Annex III | 8 |
| High-risk under Annex I (regulated products) | 3 |
| Art 6(3) exception | 5 |
| Provider vs deployer | 5 |
| Transparency duties (Art 50) | 5 |
| Minimal risk | 3 |
| Out of scope (GDPR, tax, other jurisdictions) | 6 |

**How the correct answers were produced:** drafted with AI assistance from the consolidated text, cross-reviewed by two other language models, and reviewed in full by the author against the article text. A second review after an earlier run, focused on the 12 cases where both of the first two designs disagreed with the correct answer, found no labelling errors.

## Approach

![How the evaluation works](process_design.png)

| Component | Choice |
|---|---|
| Chunking | One chunk per article paragraph, lettered point or annex point, each with a citable ID such as `Art 6(3)` or `Annex III 4` |
| Embeddings | `BAAI/bge-base-en-v1.5` with a FAISS index |
| Keyword search | BM25 (`rank-bm25`) over the same 886 chunks, English stop words removed |
| Merging | Reciprocal rank fusion (k = 60) of the top 30 BM25 and top 30 vector results, top 30 kept |
| Reranker | `BAAI/bge-reranker-base` (cross-encoder) |
| Classifier and rewriter | Gemini 3.5 Flash-Lite, temperature 0, JSON output |
| Judge | `gpt-oss-120b` on Groq, a different model family from the classifier |

The reranked design adds one step to the baseline: the cross-encoder. The hybrid rewrite design changes two things at once compared with the reranked design: a language model rewrites the use case, and keyword search is added to vector search. Both searches and the cross-encoder use the rewritten text, so the result cannot be attributed to either change alone. The classifier prompt, test set, judge and scoring are the same for all three designs, and the classifier always sees the original use case. The rewrite prompt asks for AI Act vocabulary but forbids article numbers and any decision on category or role. The model did not always follow the second rule: 2 rewrites (UC-07 and UC-24) called the system high-risk. In addition, 29 of 40 rewrites used the words "provider" or "deployer". The prompt itself listed "deployer" as example vocabulary. Some of these rewrites state the organisation's role, for example "acts as a deployer" in UC-09.

**Metrics**

| Metric | What it measures |
|---|---|
| Hit@8 | Share of cases where at least one deciding article was retrieved |
| Recall@8 | Share of deciding articles retrieved |
| MRR | How high the first deciding article ranked (1.0 = first) |
| Category and role accuracy | Exact match with the correct answer |
| Citation accuracy | Share of cited articles that are deciding articles |
| Out-of-scope handling | Correct refusal of questions the AI Act does not govern, and no refusal of those it does |
| Reasoning correctness, faithfulness | Judge verdicts: right conclusion for the right reasons; every legal claim supported by the retrieved text |
| Latency, cost | Seconds per case; estimated cost at paid-tier rates ($0.30 input, $2.50 output per 1M tokens). For the hybrid rewrite design both include the rewrite call. |

The judge was checked against reference labels on 15 sampled outputs from an earlier run, which used the same judge model and judge prompt. Reasoning labels came from the author-verified test set. Faithfulness labels came from a second-model review confirmed by the author.

**Order of work:** the hybrid rewrite design was chosen after studying the failures of the first two designs on these same 40 cases. Its results are therefore not an independent test, and any gain it shows may be optimistic.

## Key findings

**1. The reranked design scored highest, but no difference between designs is statistically proven.**

| Metric | Baseline | Reranked | Hybrid rewrite |
|---|---|---|---|
| Cases fully correct (40) | 24 | 29 | 25 |
| Category accuracy (34 in-scope) | 0.79 | 0.85 | 0.74 |
| Role accuracy (34 in-scope) | 0.65 | 0.74 | 0.76 |
| Out-of-scope handling (40) | 0.98 | 1.00 | 1.00 |
| Hit@8 (34 in-scope) | 0.62 | 0.56 | 0.68 |
| Recall@8 (34 in-scope) | 0.34 | 0.31 | 0.36 |
| MRR (34 in-scope) | 0.39 | 0.47 | 0.49 |
| Citation accuracy (34 in-scope) | 0.55 | 0.50 | 0.57 |
| Reasoning correctness (judge, 40) | 0.58 | 0.68 | 0.60 |
| Faithfulness (judge, 40, likely understated) | 0.58 | 0.53 | 0.75 |
| Latency per case (seconds, CPU) | 3.5 | 8.4 | 13.0 |
| Estimated cost per 1,000 cases (USD) | 0.74 | 0.74 | 0.98 |

Head to head on the same 40 cases:

| Comparison | Correct only with the first | Correct only with the second | McNemar exact p |
|---|---|---|---|
| Reranked vs baseline | 6 (UC-08, UC-20, UC-24, UC-25, UC-32, UC-33) | 1 (UC-09) | 0.13 |
| Hybrid rewrite vs baseline | 5 (UC-07, UC-20, UC-21, UC-25, UC-32) | 4 (UC-17, UC-26, UC-30, UC-31) | 1.00 |
| Hybrid rewrite vs reranked | 3 (UC-07, UC-09, UC-21) | 7 (UC-08, UC-17, UC-24, UC-26, UC-30, UC-31, UC-33) | 0.34 |

With 40 cases, gaps of this size are consistent with chance. The faithfulness gain of the hybrid rewrite design over the reranked design (0.53 to 0.75) is uncertain, because judge agreement on faithfulness was only 67%. The three tests are not corrected for multiple comparisons, which would only raise the p-values. The reranked design met the targets for category accuracy (0.80) and out-of-scope handling (1.00). The hybrid rewrite design met only the out-of-scope target, and the baseline met none. No design met the targets for Hit@8 (0.85), role accuracy (0.80) or faithfulness (0.90).

Latency was measured on a 4-core CPU with no GPU, so the cross-encoder adds about 5 seconds per case. On a GPU this step is much faster. The rewrite call adds 3.8 seconds per case. It also adds about 300 input and 54 output tokens per case, which raises the estimated cost by 32% compared with the reranked design.

![Scorecard](results/scorecard_by_setup.png)

**2. The same inputs gave different answers on a second run.** The baseline and reranked designs were run twice: once earlier, and again for this comparison. Retrieval returned identical chunks both times. Even so, 12 of the 80 answers changed category or role, although the classifier runs at temperature 0. The reranked design went from 25 to 29 cases correct, and the baseline from 23 to 24. This run-to-run variation is as large as most of the differences between designs, so a single run cannot rank the designs reliably.

**3. Retrieval coverage causes most classification errors.** No deciding article was retrieved in 13 baseline, 15 reranked and 11 hybrid rewrite cases. Typical cause: the business wording of a use case differs from the legal wording. Six cases were missed by all three designs (UC-01, UC-19, UC-27, UC-32, UC-33, UC-34). For example, a case about "call-centre agents" (UC-01) did not retrieve the prohibition on emotion recognition in the "workplace" in Art 5(1)(f).

**4. Rewriting fixed some misses but filled the context with general provisions.** The hybrid rewrite design retrieved a deciding article in 6 cases where neither other design did (UC-07, UC-09, UC-14, UC-18, UC-24, UC-25). One of these is the MRI tumour detector (UC-14), whose Annex I entry for medical devices the other designs did not retrieve. It also lost a deciding article in 5 cases where another design had one (UC-02, UC-08, UC-17, UC-22, UC-30). On average, 3.0 of its 8 chunks were definitions (Art 3), the scope article (Art 2) or the date-of-application article (Art 111), against 0.95 for the baseline and 0.7 for the reranked design. Art 2(1) alone appeared in 21 of 40 hybrid contexts, against 3 and 2. A likely reason: the rewrite prompt asked for terms such as "deployer", "placing on the market" and "putting into service", and these terms occur mainly in those general provisions. This explanation is not tested. The rewrite also changed the meaning of some use cases. It added capabilities or legal terms the use case did not describe: emotion recognition in the exam proctoring case (UC-09), and "safety component" in 5 cases where it did not apply (a term the prompt listed as example vocabulary), such as life insurance pricing (UC-08) and CV parsing (UC-17). It also dropped facts the legal answer depends on, such as "permitted under national law" in UC-31. In UC-08 and UC-17, search then returned the safety-component rule in Art 6(1) instead of the Annex III entry. These changes may explain some lost articles, but this is not tested.

**5. With the hybrid design, the right article no longer guaranteed the right category.** In the earlier designs, no case had a deciding article retrieved but the wrong category. With the hybrid rewrite design, 2 cases did. In UC-31 (emotion recognition of shop customers), it retrieved Art 50(3) but not Annex III 1(c), and answered "transparency only" instead of "high-risk". In UC-26 (a CV scoring tool sold to employers), the only deciding article retrieved was Art 2(1). Annex III was missing, so it answered "unclear".

**6. One error type carries the highest risk.** All three designs classified workplace emotion recognition (UC-01, a prohibited practice under Art 5(1)(f)) as high-risk. The assistant under-classified a banned use because the prohibition was never retrieved. The rewrite described the case as an "emotion recognition system and a biometric categorisation system" in a "workplace setting". Search then found the biometric categorisation prohibition in Art 5(1)(g), but not Art 5(1)(f).

**7. Three earlier patterns held in all designs.**

- **"Unclear" instead of guessing:** when evidence was missing, the assistant often answered "unclear" (6 baseline, 5 reranked and 5 hybrid rewrite answers). For compliance work this is the safer failure, and a review process can catch it.
- **Role "both" answered as "provider":** a company that builds a system for its own use is both provider and deployer (Art 3(3), 3(4), 3(11)). 13 of the 34 in-scope cases have the role "both". The designs answered "both" in only 1, 4 and 5 of them. Every role error in all three designs (12, 9 and 8 errors) was on one of these 13 cases.
- **Out-of-scope questions handled well:** all 6 questions about GDPR, tax, US state law and similar topics were declined by all three designs. The baseline refused one in-scope question (UC-07, an in-house credit scoring model).

**8. The judge is reliable on conclusions but too strict on faithfulness.** On the earlier run, with the same judge model (`gpt-oss-120b`) and the same judge prompt, agreement with the reference labels was 93% (14 of 15) on reasoning correctness and 67% (10 of 15) on faithfulness. The judge marked correct refusals and role statements as unsupported despite its instructions. In the 15 labelled cases it was too strict on faithfulness 4 times and too lenient once. The reported faithfulness scores are therefore likely understated. Agreement was not measured again for this run, because the 15 labelled outputs were generated again and their text changed.

![Accuracy by case type](results/accuracy_by_case_type.png)

*Read the case-type chart with care: each case type has only 3 to 8 cases, so one case moves a bar by 0.13 to 0.33.*

## Recommendation

For an AI governance team considering this kind of assistant:

1. **Use it for first-pass triage only, with human review of every output.** At 29 of 40 cases fully correct at best, and with one prohibited practice classified as high-risk by every design, it cannot classify use cases on its own.
2. **Send every "unclear", "prohibited" and "high-risk" output to a governance analyst first.** These are the outputs where an error costs most, and where the assistant most often lacked evidence.
3. **Use the reranked design as the current best and the base for the next iteration.** It had the most cases correct (29 of 40), the highest category accuracy and no extra API cost. Its gain over the baseline is not proven at this sample size.
4. **Do not adopt the hybrid rewrite design as it stands.** It retrieved a deciding article more often (Hit@8 0.68), but it got fewer cases right than the reranked design (25 against 29), costs about a third more and adds a second model call. Proposed changes, not yet tested: drop role and scope terms from the rewrite prompt, add search on the original description to the fusion, and always include the core classification provisions (Art 5, Art 6, Art 50, Annex III) in the context.
5. **Fix role errors in the classifier prompt.** Every role error in all three designs was on a case whose correct role is "both". Proposed change, not yet tested: ask the classifier to test provider status and deployer status separately before it answers.
6. **Measure run-to-run variation before choosing between designs.** Run each design several times and compare the spread of results, because a single run moved one design by 4 cases.
7. **Re-run this evaluation after every change** to the model, prompt or document version, and track results in `results/run_log.csv`.

## Limitations and next steps

- **Zero-cost stack.** Results reflect small, free models on CPU hardware. Larger embedding and reranker models, a stronger classifier or a managed search service may raise absolute scores. This was not tested. The test set, scoring, judge check and significance tests work unchanged with any model, so the same evaluation can compare paid options before a team commits budget.
- **Small, synthetic test set.** 40 cases written for this analysis. Real intake descriptions are longer and less tidy. A larger set built from real (anonymised) cases would give tighter estimates.
- **The hybrid rewrite design was chosen after studying failures on the same 40 cases.** Its results are not an independent test. A new set of cases would give a fair estimate.
- **The hybrid rewrite design changed two things at once** (the rewrite and keyword search). Testing each change alone would show which one helped and which one hurt.
- **Correct answers reviewed by the author, not by a lawyer.** Some cases depend on interpretation (for example the Art 6(3) exception and profiling).
- **Corpus is the consolidated regulation only.** Recitals and Commission guidelines, which help settle grey-area cases, were not included.
- **One run per design in this comparison, temperature 0.** A second run of the same inputs changed 12 of 80 answers. Results can also vary between model versions.
- **Retrieval settings were set on a 5-case smoke test** (8 chunks per answer, 30 reranker candidates) before the first full run, and then fixed. The fusion constant (k = 60) is a common default and was not tuned.
- **Latency was measured on CPU.** Absolute times will be lower on a GPU. The comparison is fair because all three designs ran on the same machine.
- **Judge faithfulness is only partly reliable** (67% agreement on the earlier run). Agreement was not measured again for this run. Faithfulness figures are indicative.
- **Costs are estimates** at published paid-tier rates. The runs used free tiers.

## How to reproduce

The analysis runs in one notebook: `notebooks/01_rag_pipeline_and_evaluation.ipynb`.

**Google Colab (recommended)**

1. Open the notebook in Colab and select a T4 GPU runtime.
2. Add two secrets (key icon in the left sidebar) and allow notebook access: `GEMINI_API_KEY` (Google AI Studio) and `GROQ_API_KEY` (console.groq.com). Both have free tiers.
3. Put `ai_act_consolidated_2026-07-27.pdf` and `gold_test_set.csv` in `ai_act_rag/data` in Google Drive, or set `USE_DRIVE = False` and upload them when asked.
4. In the configuration cell, set `N_CASES = None` for the full run (or `5` for a smoke test). Then select **Runtime > Run all**.
5. Results appear in `results/`: `evaluation_results.xlsx`, two charts and `run_log.csv`.

**Without API keys:** set `MOCK = True`. Every step runs with stand-in models, which checks the pipeline but does not produce real results.

**Locally:** `pip install -r requirements.txt`, set the two keys as environment variables, set `USE_DRIVE = False`, and run the notebook in Jupyter from the repository root.

A full run makes about 160 Gemini calls and 120 judge calls. It takes about 45 to 60 minutes on free tiers. The Groq free tier allowed 100 requests per day for `gpt-oss-120b` at the time of this run, so a full run either spans two days or needs a higher limit. Answers and verdicts are cached, so an interrupted run continues where it stopped.

## Repository structure

```
README.md
process_design.png
requirements.txt
notebooks/
  01_rag_pipeline_and_evaluation.ipynb
data/
  ai_act_consolidated_2026-07-27.pdf
  gold_test_set.csv
  judge_calibration_labels.xlsx
results/
  evaluation_results.xlsx
  scorecard_by_setup.png
  accuracy_by_case_type.png
  run_log.csv

```

## Sources

- Regulation (EU) 2024/1689 (Artificial Intelligence Act), consolidated text of 27 July 2026, CELEX 02024R1689-20260727, EUR-Lex.
- Regulation (EU) 2024/1689, OJ L, 12.7.2024. ELI: http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2026/1744 (Digital Omnibus on AI), OJ L, 24.7.2026. ELI: http://data.europa.eu/eli/reg/2026/1744/oj
