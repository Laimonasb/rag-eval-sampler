# RAG eval sampler: one checklist, one judge skeleton, five traces

A small, free sample of the working files we use to find out *how* a shipped RAG feature answers wrong, before deciding what to measure. Everything here is original and synthetic: the traces come from "Fjordline Timesheets", a fictional time-tracking product with a fictional help center. No client data, no scraped content.

It is meant to be read in ten minutes and used on your own traces the same afternoon. It is not a library and it has no dependencies.

## What is in here

| File | What it is | When to use it |
|---|---|---|
| `checklist.md` | The trace-reading checklist: what to look at in each trace, in the order the system produced it, and the one question to answer per trace ("what went wrong first, upstream?"). | Before you touch a prompt. Print it, open a trace, work down the list. |
| `judge-skeleton.md` | The layout of a narrow binary LLM judge: one criterion, pass and fail definitions, boundary examples, rationale before label, strict JSON output, prompt-injection guard. | When a failure class from the checklist cannot be checked by code (faithfulness, appropriate refusal). |
| `traces/` | Five synthetic traces in the same JSON shape a harness would write. Each has a `_note` explaining which failure it shows and which check catches it. | To practise the checklist and the judge on known cases before your own. |

The five traces, one failure each:

| Trace | Case | Which check sees it |
|---|---|---|
| `traces/s-001-retrieval-miss.json` | The right document was never retrieved; a similar one was. The answer is faithful to the wrong document. | Retrieval recall against expected document ids. A faithfulness judge passes it. |
| `traces/s-002-unsupported-claim.json` | Retrieval is fine; the answer adds a plausible detail that no passage contains. | Faithfulness judge. Code cannot see it. |
| `traces/s-003-citation-mismatch.json` | The claim is right and supported by a retrieved passage, but the citation points to a different document. | Claim-level check: citation exists, citation does not support. |
| `traces/s-004-unnecessary-refusal.json` | The context answers the question; the assistant refuses anyway. | Refusal-appropriateness judge, plus `abstained` and empty `citations` in the trace. |
| `traces/s-005-correct.json` | A correct, supported, cited answer. | Nothing. It is here so you check passes too. |

## The trace format

Each file is one JSON object. The keys are the ones a harness needs in order to evaluate retrieval and generation separately:

```
case_id, query,
retrieved: [{doc_id, score, rank, text}],   # what went into the prompt, in rank order
answer, citations: [doc_id], abstained,
latency_ms, cost_usd, model, prompt_version, timestamp
```

`_note` is commentary for you and is not part of the format. If your production logs keep the query and the answer but not the retrieved chunks with their ids, that is the first thing to fix: you cannot tell a retrieval failure from a generation failure without them.

## Ten-minute try-out

1. **Check the files parse** (any Python 3, no packages):
   ```
   python3 -c "import json,glob; [json.load(open(f)) for f in sorted(glob.glob('traces/*.json'))]; print('ok')"
   ```
2. **Read `checklist.md` once.** Two minutes.
3. **Work through `traces/s-001` to `s-004` with the checklist, without reading `_note` first.** For each trace write one sentence: the first thing that went wrong, upstream. Then compare with `_note`. Most people put the first trace's failure on the model. It is not on the model.
4. **Run the judge skeleton on one trace by hand.** Paste `judge-skeleton.md` into any chat model, fill the query, the retrieved texts and the answer from `traces/s-002-unsupported-claim.json`, and ask for the JSON verdict. Then do the same with `s-001`. The judge should fail the second trace and pass the first, and the first is still a wrong answer. That gap is why retrieval is measured before generation is judged.
5. **Do the same with three of your own traces.** If you cannot fill in `retrieved` for them, that is your finding for today.

## What this sample does not include

The sampler is the reading and judging layer only. It has no sampling plan, no failure taxonomy, no calibration sheet for comparing a judge with human labels, no retrieval metrics, no golden-set schema, no runnable harness and no release gate. Those are the parts that turn "we read some traces" into a number that can block a release, and they are in the paid kit.

## The kit

The RAG & LLM Eval Starter Kit (Core V1) is the full set of files this sample is taken from: error-analysis protocol and taxonomy, three ready judges with a calibration sheet, retrieval and claim sheets, a standard-library Python harness with a CI regression gate, a 14-day rollout plan, synthetic-trace worksheets and a one-file annotation reviewer, plus a worked example on the same fictional help center.

Details, scope and price: https://auditlab.dev/kit?utm_source=github&utm_medium=sampler&utm_campaign=kit-preorder

The sampler stays free and MIT-licensed whether or not you buy anything.

## License

MIT License

Copyright (c) 2026 Laimonas Breidokas (AuditLab)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

This license covers the sampler only. The kit it is taken from is sold under a separate single-team license.
