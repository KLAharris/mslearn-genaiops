# Cloud Evaluation Analysis: Trail Guide Agent

## Evaluation Summary

Evaluated: 89 test cases
Time: 2,994 seconds (~50 minutes)
Scoring: GPT-5.1 as an LLM judge (1-5 scale, pass threshold 3)
Eval ID: `eval_f3725d294ff149b18b152f0bdd4486d8`
Run ID: `evalrun_f70e9c73760847639ac95dae43112058`

| Evaluator | Average Score | Pass Rate | Assessment |
|-----------|---------------|-----------|------------|
| Intent Resolution | 4.97 | 100.0% | Excellent intent understanding |
| Relevance | 5.00 | 100.0% | Perfect query-response alignment |
| Groundedness | 4.96 | 98.9% | Strong factual accuracy, one real error |
| **Average** | **4.97** | **99.6%** | **High Quality Overall** |

Errored items: 0 of 89. Total judge token spend: 534,795.

### Score distribution

| Evaluator | 5.0 | 4.0 | 2.0 |
|-----------|-----|-----|-----|
| Intent Resolution | 86 | 3 | — |
| Relevance | 89 | — | — |
| Groundedness | 87 | 1 | 1 |

Only **5 of 267 scores** fell below 5.0, and only one fell below the pass threshold.

## Key Findings

### Strengths

- All three quality dimensions average above 4.95, well clear of the threshold of 3
- Relevance is a perfect 5.00 across all 89 items — the agent never drifts off-topic
- Zero errored items indicates a stable evaluation pipeline and well-formed dataset
- Judge reasoning consistently notes structured, scannable answers (numbered steps, categories)

### Areas for Improvement

- **One factual inversion** in the hiking-time response (detailed below) — a real defect, not a scoring artifact
- Three intent-resolution 4.0s share a pattern: correct answers that omit one plausible sub-case
- Near-ceiling scores limit this dataset's diagnostic power going forward (see Threshold note)

### Failed Evaluations Analysis

**The one below-threshold item — groundedness 2.0**

Query: *"How can I estimate how long a hike will take?"*

The response correctly restated Naismith's Rule, terrain adjustments, break time, descent speed, and buffer time. The judge flagged one specific clause:

> "The only issue is that the fitness adjustment wording is reversed: it says *'fit hikers add 30%, less fit subtract 30%'* which contradicts the idea of adjusting for fitness in a sensible way and is not supported by the context."

This is a **genuine factual error**, not judge over-strictness. The logic is inverted — a fitter hiker completes a route *faster*, so their estimate should decrease, not increase. A hiker following this advice would overestimate their own time and underestimate a slower companion's, which is the wrong direction for trip planning and turnaround decisions.

Notably, the surrounding content was accurate, so the error is easy to miss on a skim. The evaluator caught a single reversed clause inside an otherwise well-grounded answer — a good demonstration of why automated evaluation at scale beats spot-checking.

**Common failure patterns (the 4.0s)**

The four 4.0 scores were all "correct but incomplete," never wrong:

| Query | Evaluator | Judge's note |
|-------|-----------|--------------|
| Best footwear for different hikes | Intent Resolution | "could mention winter/snow conditions explicitly" |
| Prevent/treat altitude headaches | Intent Resolution | "slight wording error on 'shortness of breath'" |
| Prevent/treat altitude headaches | Groundedness | Mostly grounded; minor unsupported detail |
| What to know about hiking solo | Intent Resolution | "brief and not gear- or skill-specific" |

**Query types affected:** items inviting enumeration across categories (footwear *by type*, solo hiking *considerations*). The agent picks a reasonable set and stops; the judge notices an omitted branch. The altitude-headache query is the only one appearing twice — worth a look as the second-weakest response.

**Recommended improvements:**

1. Fix the fitness-adjustment inversion — likely traceable to source content or a prompt example
2. For enumerative queries, prompt the agent to state coverage boundaries ("for winter conditions, see…") so an omission reads as scoped rather than missed
3. Add targeted test cases around numeric adjustments and directional reasoning (faster/slower, add/subtract), where this failure class lives

## Automated Evaluation Benefits

- **Scales** to hundreds of items — 89 items × 3 evaluators = 267 judgments in one run
- **Consistent** scoring criteria across every item, with no rater drift
- **Detailed reasoning** on each score; the groundedness failure was located to a single clause
- **Repeatable** and trackable across prompt versions
- **CI/CD ready** — the same script runs locally and in GitHub Actions

**Observed costs:** ~50 minutes wall-clock and ~535K judge tokens for 89 items, on a `gpt-5.1` deployment at capacity 10. Runtime is capacity-bound, so plan for this in CI rather than expecting fast feedback.

## Recommended Use Cases

| Scenario | Recommended Approach | Rationale |
|----------|---------------------|-----------|
| Testing new prompts (50+ queries) | **Automated** | Scale, speed, consistency |
| Continuous integration testing | **Automated** | Catches regressions like the inverted-fitness error |
| Baseline establishment | **Automated** | Quantifiable metrics at scale |
| Production monitoring (ongoing) | **Automated** | Continuous quality tracking |
| Investigating edge cases | **Manual review** | Judge reasoning needs human interpretation |

## Next Steps

1. Fix the inverted fitness adjustment in the hiking-time response and re-run to confirm groundedness returns to 5.0
2. Review the altitude-headache response, the only query flagged by two evaluators
3. Treat automated evaluation as the quality gate for agent changes
4. **Reconsider the pass threshold.** At 3, this agent passes 99.6% — the gate would not have caught the factual error had it scored 3.0 instead of 2.0. A threshold of 4 flags all 5 imperfect items and gives real signal.
5. Expand the dataset with adversarial cases targeting numeric and directional reasoning, where the one real failure occurred

## Note on Result Retrieval

The evaluation completed successfully, but `evaluate_agent.py` initially reported "No scores returned." The script read per-item scores from `item.evaluator_outputs`, while the SDK returns them under `item.results` (with `name`, `score`, `passed`, `label`, `reason`, `threshold`). Because the lookup was guarded by `hasattr`, the mismatch failed silently and looked like an empty result rather than a parsing bug.

Fixed in `src/evaluators/evaluate_agent.py`; scores above were recovered from the completed run without re-running the evaluation.
