# Evaluation: 22 references with known answers

What the [README](../README.md) summarises, in full: the method, calibration, every run and what each one taught.

## Evaluation

`evals/gold_references.jsonl` holds 22 citations with known answers. They cover edition traps,
a French edition, formatting noise, truncated titles, a year off by one, a mistyped DOI, a
DOI-only citation, and four items that must **not** be linked.

```bash
refresolver eval evals/gold_references.jsonl --cache-dir evals/recordings --out evals/results
```

This reports:

- precision of automatic links;
- recall;
- wrong links, and false links on items that have no DOI;
- review rate, and how often the right answer is among the review suggestions;
- model cost per reference.

The live run records every API and model response. After that, the same evaluation replays
offline, identically and for free, and CI runs it as a quality gate: it fails below 0.95
precision or on any false link. Details are in [evals/README.md](../evals/README.md).

Run it with and without `--no-llm` to see what the model steps add, and at what cost.

### Calibration: are the thresholds where the evidence says?

Every evaluation also reports two calibration tables (`refresolver calibrate` computes them
from any saved run): the accuracy of the top candidate per band of deterministic score, and the
accuracy of the model's choices per band of its stated confidence. From the four recorded runs
on the 22 references:

| | Score ≥ 0.95 | 0.85–0.95 | below 0.85 |
|---|---|---|---|
| Top candidate correct, fields parsed by Claude | 13/13 | 4/4 | 0/4 |
| Top candidate correct, heuristic parsing (no model, Llama, Qwen) | 13/13 | 3/4 | 0/4 |

| Model choices | Confidence ≥ 0.90 | 0.80–0.90 | below 0.80 |
|---|---|---|---|
| Claude Sonnet 5 | 5/5 correct | none | none |
| Llama 3.1 8B | 3/3 correct | none | none |
| Qwen 2.5 7B | 3/4 correct | 0/1 correct | none |

- **The auto-link threshold sits at the edge of the evidence.** Below a score of 0.85 the top
  candidate was never the cited work; at 0.85–0.95 with heuristic parsing it was wrong once, and
  the margin rule (a clear lead over the runner-up) is what kept that case from being linked.
- **A model's stated confidence is not evidence on its own.** Qwen's two wrong choices came with
  confidence 0.95 and 0.80, both on citations with no DOI to find; the corroboration rules (score
  floor, a cited author on the candidate) sent both to review. That is why a model-assisted link
  needs code to agree.
- **Five choices per model is not a calibration curve.** The tables show where data is missing
  ("no data") rather than hiding it; reviewers' decisions from `review_queue.csv` are the way to
  grow them (see the roadmap).

### Results (live run, October 2026)

With Claude Sonnet 5 (`claude-sonnet-5`), search agent on. CI replays this run on every push
and fails below 0.95 precision, on any false link, or if any database search failed.

| Metric | Value |
|---|---|
| References | 22 |
| Precision of automatic links | 1.00 |
| Recall (resolvable, linked correctly) | 1.00 |
| Wrong links | 0 |
| False links on unresolvable items | 0 |
| Sent to review | 2 (9%) |
| Review items with the answer among suggestions | 0 |
| Unresolved | 2 |
| Source errors (searches that failed) | 0 |
| Model cost | $0.0851 ($0.00387/ref) |

Deterministic steps only (`--no-llm`), same references:

| Metric | Value |
|---|---|
| References | 22 |
| Precision of automatic links | 1.00 |
| Recall (resolvable, linked correctly) | 0.83 |
| Wrong links | 0 |
| False links on unresolvable items | 0 |
| Sent to review | 4 (18%) |
| Review items with the answer among suggestions | 3 |
| Unresolved | 3 |
| Source errors (searches that failed) | 0 |
| Model cost | $0.0000 ($0.00000/ref) |

What the live runs taught, in order:

- **The first run measured an outage, not the resolver.** Crossref rejected every search
  (the request asked for a field Crossref does not accept), and OpenAlex rejected titles
  containing "?". The resolver carried on with what was left, so the numbers looked plausible.
  The evaluation now counts source errors, and a run with any of them fails the gate.
- **A match without a DOI goes to review, not to a link.** A university-repository copy of an
  OECD manual had been linked instead of the published version.
- **Two scoring bugs, found by the second run.** Names cited as "Wilkinson, M. D." were read with
  an initial as the surname, so the right paper lost its author evidence; and a short title
  found inside a long citation counted as a full match, so a short comment in another journal
  outscored the cited paper. Both are fixed and covered by tests.
- **Compare the two tables** to see what the model adds: it reads messy citations (capitals,
  missing quotes, odd orders) into fields the scoring can use, and adjudicates the close calls.

### With local open-weight models (live runs, October 2026)

Llama 3.1 8B and Qwen 2.5 7B through Ollama (8k context, temperature 0) on a laptop CPU (Intel
Core i7-13620H, 16 GB, integrated graphics), same 22 references. Results in
`evals/results-llama3.1-8b-ctx8k` and `evals/results-qwen2.5-7b-ctx8k`.

| Metric | Claude Sonnet 5 | Llama 3.1 8B, local | Qwen 2.5 7B, local | No model |
|---|---|---|---|---|
| Precision of automatic links | 1.00 | **1.00** | **1.00** (0.95 before the rule below) | 1.00 |
| Recall (resolvable, linked correctly) | 1.00 | **1.00** | **1.00** | 0.83 |
| Wrong or false links | 0 | **0** | **0** (1 before the rule) | 0 |
| Sent to review | 2 (9%) | 1 (5%) | 2 (9%) | 4 (18%) |
| Unresolved | 2 | 3 | 2 | 3 |
| Model cost | $0.0851 | $0.00 | $0.00 | $0.00 |
| Run time | not recorded | about 16 minutes (laptop CPU) | about 16 minutes (laptop CPU) | not recorded |

- **Qwen made the first false link of any run, and the design changed because of it.** For a web
  page with no DOI (`OECD.AI Policy Observatory, Live data on AI`), the registries returned three
  unrelated works sharing words of the title, tied on score, none by a cited author. Qwen picked
  one, a Zenodo record on benchmarking platforms, with confidence 0.95. A model may now choose
  among candidates but not against the evidence: when none of a candidate's authors appears in
  the citation, the case goes to a person (`model_link`, tested with this case). Replayed from
  the recorded answers, the same run gives precision 1.00 and no false link; Claude's and
  Llama's results are unchanged, since none of their model links had that profile.
- **A failed call is now recorded too.** Qwen's first extraction batch timed out and the run
  fell back to heuristic parsing, as designed, but the failure was not in the recording, so the
  run could not be replayed. Failures are now recorded and replayed as failures.
- **The first Llama run scored 0.89 recall, and the cause was the adapter.** Llama returned tool
  arguments in the wrong JSON types (the list of references as a string, "1" for 1, "null" for
  null), so every extraction and most adjudications were discarded. Even then it made **no wrong
  link**: a weaker model lowered automation, not precision, as designed. Arguments are now
  repaired against the tool's schema (`coerce_to_schema`, tested with the recorded shapes), and
  the re-run matched Claude on precision and recall.
- **Where a local model adds value is adjudication and search.** Llama decided three close calls
  among retrieved candidates; Qwen decided one and found two through the search agent. Batch
  extraction still mostly falls back to heuristic parsing (2 of 22 references parsed by either
  model), which this gold set tolerates; harder citation styles would not.
- **One reference per call fixes extraction for a small model, at a price in time.** With
  `REFRESOLVER_EXTRACT_BATCH=1` (0.4), Qwen 2.5 7B parsed all 22 references itself, against 2
  in batches of 20. On this gold set the outcome barely moves, because heuristic parsing was
  already enough here: precision and recall stay at 1.00 with no wrong or false link; one more
  reference goes to review (3 against 2) and one fewer is unresolved (1 against 2). The run took
  44 minutes against about 16. Use it where citations are messier than this set; measure first.
  Results in `evals/results-qwen2.5-7b-ctx8k-batch1`:

  ```bash
  export REFRESOLVER_PROVIDER=openai_compatible REFRESOLVER_MODEL=qwen2.5:7b-ctx8k
  export REFRESOLVER_PRICE_INPUT=0 REFRESOLVER_PRICE_OUTPUT=0 REFRESOLVER_EXTRACT_BATCH=1
  refresolver eval evals/gold_references.jsonl --cache-dir evals/recordings-qwen-batch1 \
    --out evals/results-qwen2.5-7b-ctx8k-batch1
  ```
- **Twenty-two references is a small set**, and these are one run's numbers per model on one
  laptop.
