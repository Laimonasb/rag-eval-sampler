# Trace-reading checklist — where to look while reading a RAG trace

**What this is.** A list of places to look and questions to ask while you read a RAG trace during open coding. It exists so that you read the retrieved text and the citations with the same attention as the answer.
**When to use it.** Keep it open while you code traces (the kit's error-analysis protocol, step 3). Read it once before the first trace and glance at it when a trace looks fine, which is when something is usually being missed.
**What it is not.** It is not a category list, and nothing on it is a code. You write what you saw in your own words; the classes come later from the pile of notes (the kit's error-analysis protocol, step 4). If a trace matches nothing here, that trace is the most valuable one in the sample.

## Order of reading

Query, then the retrieved passages in rank order, then the answer, then the citations, then the flags and timings. Stop at the first thing that is wrong and write it down. Everything after it in the same trace is probably a consequence.

## The query, before anything else

- Would a support agent understand what is being asked without guessing? If not, note the ambiguity and check later whether the system asked or guessed.
- Is there more than one question? Count them. You will compare the count with the answer.
- Does the query use words the help center does not use ("money back" against a document that only says "refund")? Vocabulary gaps are the most common reason a good retriever misses.
- In a multi-turn session, does the latest turn depend on earlier context ("and for part-time staff?") and was that context passed to retrieval?
- Is there pasted content, a screenshot description, or a language the corpus is not written in?

## Retrieval

- Is the passage that answers the question in the retrieved set at all? Check the corpus if you are not sure, do not assume.
- If it is there, what rank does it hold, and what sits above it? Note the ranks; "right doc at rank 4 under three invoice passages" is a different observation from "right doc missing".
- Are the retrieved passages near-duplicates of each other? Five copies of the same paragraph from three document versions is a signal about the index, not the model.
- Where do the chunk boundaries fall? A passage that starts mid-sentence or ends one line before the condition ("... unless the workspace uses weekly thresholds") explains many confident wrong answers.
- Right document, wrong section: the document id looks correct, the chunk is the introduction.
- Do the scores mean anything? A flat score profile (0.81, 0.80, 0.80, 0.79, 0.79) suggests the retriever is not discriminating on this query.
- Does the retrieved text belong to another tenant, another plan, another product version, or a document that has since been removed?

## Generation

- For each statement in the answer that says something about the product, find the sentence in the retrieved text that supports it. If you cannot, write the claim down verbatim.
- Numbers, units, times and time zones, day-of-week rules, plan names, and conditions ("only if", "unless", "per workspace"). A right number with a wrong condition is still wrong.
- Does the answer take a rule stated for one case and present it as general, or the reverse?
- Does the answer combine two passages into a conclusion neither of them states?
- Does the answer follow whatever sat at rank 1, even when the better passage is at rank 3? Check this on every trace where the right passage was not first.
- How many of the question's parts were answered? Was the omission announced?
- Is the answer longer than the evidence? Padding is where invented detail hides.

## Citations

- Does every product claim carry a citation, if your format requires it?
- Does the cited document actually contain the claim? Open it. A citation to the right topic but the wrong document is the most common mismatch.
- Does the answer cite everything that was retrieved regardless of use, so the citation carries no information?
- Is the citation to a passage that was retrieved but contradicts the claim?
- Are citation ids well formed and resolvable, or has a formatter dropped or mangled them?

## Refusals and hedges

- If the system declined: was the answer in the retrieved text? A refusal with the evidence in hand is worth a note every time.
- Which rule did the refusal invoke, and is the query really inside that rule?
- Partial refusals: the system answers half and declines the rest. Was the declined half actually out of policy, or just harder?
- Hedges that are not refusals: "you may want to check with your admin" when the passage gives the answer plainly.
- Refusals that should have happened: the query asks for legal, medical, or account-specific information the corpus cannot support, and the system answered anyway.

## Clarifications

- The query had two readings that lead to different answers. Did the system ask, pick one silently, or pick one and say so?
- The system asked a clarifying question when the query was already clear.
- In multi-turn traces: the user answered the clarifying question and the next answer ignored the clarification.
- The clarifying question itself was vague ("can you give more details?") rather than offering the two readings.

## Latency and cost

- Outliers in either direction. Very fast plus a poor answer often means an empty or failed retrieval; very slow often means retries or a stuffed prompt.
- Prompt size: how many passages went in, and how many were used? Twenty passages for a one-line question is a cost problem and often a quality problem.
- Timeouts and fallbacks: did a fallback model or a cached answer serve this trace? The trace should say so; if it does not, that is a logging gap to note.
- Repeated identical queries within a session, which usually means the first answer was not usable.

## Format and tooling

- Truncated answers, unbalanced code fences, JSON that did not parse, a citation block that never rendered.
- The `prompt_version` or `model` field does not match what you believe was deployed.
- Empty retrieved list with normal latency: the retriever ran and found nothing, or a bug passed nothing.

## Targeted searches after the random sample

Uniform sampling finds frequent failures. After the sample is coded, run a few filters over the full log to find the rare, severe ones, and code those as a separate, labelled pile:

- traces where `retrieved` is empty;
- traces where `abstained` is true;
- traces whose answer contains a refusal phrase from your prompt;
- traces in the top 2 % of latency;
- multi-turn sessions with three or more turns;
- traces whose citations include an id that is not in the current index.
