# reference-resolver-agent

[![CI](https://github.com/flam7791/reference-resolver-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/flam7791/reference-resolver-agent/actions/workflows/ci.yml) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE) ![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)

**Matches messy references to the exact published work, and never invents one.**

**The problem.** Matching citations by hand takes skilled hours. String matching breaks on the mess, and an AI model alone will invent a convincing reference.

![22 references: no wrong link, none invented, two sent to a person](docs/img/result.png)

**The result.** Code decides what code can decide, and the model may only choose among records that were really found. Of 22 references, no link was wrong, none was invented and 2 went to a person, for 9 cents.

> Independent project. It uses the public Crossref and OpenAlex services. The sample document describes a fictional organisation.

> **Part of a portfolio.** Implements pattern [P4][aief-p4] (with [P7][aief-p7] for adjudication) of
> the [AI engineering framework][aief], at its *Build* stage. [All repositories][aief-all].

[aief]: https://github.com/flam7791/ai-engineering-framework
[aief-all]: https://github.com/flam7791
[aief-p4]: https://github.com/flam7791/ai-engineering-framework/blob/main/docs/patterns.md#p4-deterministic-first-model-chooses-among-retrieved-candidates
[aief-p7]: https://github.com/flam7791/ai-engineering-framework/blob/main/docs/patterns.md#p7-bounded-judgment-a-typed-decision-from-a-closed-answer-set

## How it works

```mermaid
flowchart TD
    D["Document"] --> S["Find the bibliography,<br/>split into citations"]
    S --> P["Parse fields<br/>(regex, then Claude in batches)"]
    P --> A{"DOI in the<br/>citation?"}
    A -- "yes, and the registered<br/>title agrees" --> L["Linked"]
    A -- "no, or it points<br/>to another work" --> Q["Search Crossref + OpenAlex,<br/>merge, score every candidate"]
    Q -- "score ≥ 0.85 and a clear<br/>lead over the runner-up" --> L
    Q -- "plausible but<br/>ambiguous" --> J["Claude chooses among<br/>numbered candidates, or none"]
    J -- "confident and<br/>corroborated" --> L
    J -- "none of them" --> G["Search agent: reformulated queries,<br/>max 6 steps, retrieved ids only"]
    Q -- "nothing plausible" --> G
    G -- "confident and<br/>corroborated" --> L
    G -- "otherwise" --> R["Human review queue<br/>(best candidates + reasons)"]
    J -- "unsure" --> R
```

Every decision records its **method** (`doi_in_text`, `deterministic`, `llm_adjudication`,
`agent_search`) and a **trace** of each step, so any link can be audited afterwards.

### Guardrails

| Risk | Control |
|---|---|
| The model invents a DOI | It never writes identifiers. Adjudication returns a candidate *number* (a schema enum). The agent may only submit an identifier it retrieved: anything else is rejected and logged. |
| The model is confidently wrong | A model-assisted link also needs a minimum deterministic match score. Otherwise it goes to review. |
| A coin-flip between near-identical records | Automatic links need a clear lead over the runner-up (margin rule). |
| Runaway agent cost | A hard step budget per reference, and a model call only where the scores are ambiguous. Every run reports its token use and cost. |
| A mistyped DOI in the citation | The registered title is checked against the citation before the DOI is trusted. |
| Silent drift in evaluations | Recorded replays must match exactly. A missing recording fails the run instead of changing the result. |
| Load on public infrastructure | Caching, a minimum interval per host, bounded retries, and an optional contact email for the "polite pool". |

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1      macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
pytest                                          # 70 offline tests, no API key needed

# Deterministic steps only: no key, no cost
refresolver run examples/aurora_working_paper.md --no-llm --out out/

# Full pipeline with Claude
export ANTHROPIC_API_KEY=sk-ant-...             # PowerShell: $env:ANTHROPIC_API_KEY="sk-ant-..."
export REFRESOLVER_CONTACT_EMAIL=you@example.org
refresolver run examples/aurora_working_paper.md --out out/
refresolver cite "Autor, D. (2016), Why are there still so many jobs?, JEP"
```

### With a local open-weight model (no key, nothing leaves the machine)

The model steps also run on any OpenAI-compatible endpoint: a local model through
[Ollama](https://ollama.com), vLLM or llama.cpp, or an LLM gateway such as
[governed-llm-gateway](https://github.com/flam7791/governed-llm-gateway).

```bash
ollama pull qwen2.5:7b                           # or llama3.1:8b; any model with tool calling
export REFRESOLVER_PROVIDER=openai_compatible    # PowerShell: $env:REFRESOLVER_PROVIDER="openai_compatible"
export REFRESOLVER_MODEL=qwen2.5:7b
export REFRESOLVER_PRICE_INPUT=0 REFRESOLVER_PRICE_OUTPUT=0
refresolver run examples/aurora_working_paper.md --out out-local/
refresolver eval evals/gold_references.jsonl --cache-dir evals/recordings-local --out evals/results-local
```

Small local models do not always honour a forced tool call. The adapter then accepts a JSON
object from the text reply, and anything else counts as "no decision", which sends the
reference to the review queue rather than linking it: a weaker model lowers automation, not
precision. Compare the three result folders to see the trade-off.

A run writes three files to the output folder:

- `report.md`: a summary table with links;
- `resolutions.json`: everything, including traces and candidate scores;
- `review_queue.csv`: one row per uncertain item, with the suggestion, the alternatives and an
  empty `decision` column for the reviewer.

### Use it from an AI assistant (MCP)

The resolver is also an MCP server with two read-only tools, `resolve_citation` and
`resolve_bibliography`. Claude Desktop configuration, Windows example:

```json
{
  "mcpServers": {
    "reference-resolver": {
      "command": "C:\\path\\to\\reference-resolver-agent\\.venv\\Scripts\\refresolver.exe",
      "args": ["serve"],
      "env": { "ANTHROPIC_API_KEY": "sk-ant-...", "REFRESOLVER_CONTACT_EMAIL": "you@example.org" }
    }
  }
}
```

A skill tells the assistant how to use the tools well: pass citations as written, report
`linked`, `review` and `unresolved` honestly, and never fill a gap with a DOI from memory. Copy
[`skills/reference-resolver`](skills/reference-resolver/SKILL.md) into your assistant's skills
folder (for Claude Code, `~/.claude/skills/`).

## Evaluation

22 citations with known answers: edition traps, a French edition, truncated titles, a mistyped DOI,
and four items that must **not** be linked. CI replays the recorded runs on every push and fails on
any false link.

| | Correct links (precision) | Found (recall) | Wrong links | Sent to a person |
|---|---|---|---|---|
| Rules only, no model | 1.00 | 0.83 | 0 | 4 |
| **with Claude Sonnet 5** | **1.00** | **1.00** | **0** | 2 |
| with Llama 3.1 8B, on a laptop | 1.00 | 1.00 | 0 | 1 |
| with Qwen 2.5 7B, on a laptop | 1.00 | 1.00 | 0 | 2 |

- **A model's confidence is not evidence.** Qwen first linked a web page to an unrelated paper with
  confidence 0.95. A model may now choose among candidates, but not against the evidence: with no
  cited author on the record, the case goes to a person.
- **A weaker model lowered automation, not precision**, because code has to agree before a link is
  made.
- **The first run measured an outage.** One registry rejected every search, another some of them, and
  the numbers still looked plausible, so the evaluation now counts source errors and fails on any.
- **Twenty-two references is a small set**, run once per model.

```bash
refresolver eval evals/gold_references.jsonl --cache-dir evals/recordings --out evals/results
```

Calibration, costs and full tables: [docs/evaluation.md](docs/evaluation.md).

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | none | Enables the model steps. Without it, the deterministic pipeline still runs. |
| `REFRESOLVER_PROVIDER` | `anthropic` | or `openai_compatible` (Ollama, vLLM, llama.cpp, an LLM gateway) |
| `REFRESOLVER_MODEL` | `claude-sonnet-5` | The model or deployment name. Compare models on the gold set. |
| `REFRESOLVER_BASE_URL` | `http://localhost:11434/v1` | OpenAI-compatible endpoint (Ollama by default) |
| `REFRESOLVER_API_KEY` | none | Only if the endpoint needs one (a gateway or cloud); a local model does not |
| `REFRESOLVER_PRICE_INPUT` / `_OUTPUT` | `2.0` / `10.0` | USD per million tokens, for the cost report. |
| `REFRESOLVER_AUTO_ACCEPT` | `0.85` | Deterministic score for a link without the model |
| `REFRESOLVER_MIN_MARGIN` | `0.05` | Required lead over the runner-up |
| `REFRESOLVER_REVIEW_FLOOR` | `0.55` | Below this, a candidate is not worth a reviewer's time |
| `REFRESOLVER_LLM_ACCEPT` | `0.80` | Model confidence required for a model-assisted link |
| `REFRESOLVER_MAX_AGENT_STEPS` | `6` | Hard budget for the search agent, per reference |
| `REFRESOLVER_EXTRACT_BATCH` | `20` | References per extraction call; try `1` for small local models |
| `REFRESOLVER_CONTACT_EMAIL` | none | Identifies you to Crossref and OpenAlex (polite pool) |
| `OPENALEX_API_KEY` | none | Optional OpenAlex key |
| `REFRESOLVER_CACHE_DIR` | `~/.cache/refresolver` | Recorded HTTP and model responses |
| `REFRESOLVER_OFFLINE` | `false` | Replay recordings only |

The thresholds are policy: they trade automation against precision. Change them, re-run the
evaluation, and compare.

## Limitations and roadmap

- [ ] **Translation linking**: given a work, find its official translation in the target
      language (what translators need most). Registry links between language editions are
      sparse, so this needs title translation plus search, measured on its own gold set.
- [ ] **Learning from reviewers**: feed decisions from `review_queue.csv` back into the gold set
      and use them to tune the thresholds, with the calibration tables as the evidence.
- [ ] **More registries**: DataCite (datasets, arXiv), national library catalogues.
- [ ] **Throughput**: concurrent resolution with a shared rate limiter; prompt caching for
      extraction batches.
- [ ] **Native structured outputs** as an alternative to forced tool calls.

## Project layout

```
src/refresolver/
  resolver.py     the pipeline, prompts and guardrails
  scoring.py      deterministic match scoring (title, year, authors)
  sources.py      Crossref and OpenAlex clients, candidate merging
  llm.py          model interface, Anthropic adapter, record/replay, cost meter
  fetch.py        HTTP with cache, politeness, retries, offline replay
  text.py         bibliography detection, splitting, DOIs, normalisation
  evaluation.py   gold-set metrics and calibration tables
  report.py       report.md, resolutions.json, review_queue.csv
  mcp_server.py   MCP tools
  cli.py          run | cite | eval | calibrate | serve
skills/           a SKILL.md for assistants that call the MCP tools
tests/            offline tests with fakes and fixtures, including the real SDK path
evals/            gold set and (after a live run) recordings and results
examples/         a fictional working paper with a mixed-style bibliography
docs/             design decisions
AGENTS.md         commands and invariants for coding agents (CLAUDE.md imports it)
```

## License

MIT. See [LICENSE](LICENSE).
