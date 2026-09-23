# Research Workflow

Use research as a bounded verification task, not as open-ended link collection. The main agent decides what to research and how the findings affect the lesson; the researcher does not teach the learner or choose the lesson's dependency graph.

## Dispatch and integrate

1. **Bound the question.** State the exact claim or topic, relevant version, date, or geography, and the teaching decision the answer will inform.
2. **Send enough context.** Include the learner's goal and level only where they affect the research. Ask for primary sources, source dates, scope, and caveats.
3. **Dispatch and wait.** Use the host's worker mechanism. Keep the learner-facing thread focused and do not imply research is complete before the result returns.
4. **Check the evidence.** Confirm each finding is supported by its cited source, applies to the requested scope, and distinguishes fact from interpretation or inference.
5. **Integrate relevant findings.** Use evidence to revise the dependency plan or qualify the lesson. Preserve source attribution and uncertainty.
6. **Recover explicitly.** For `partial`, `blocked`, timeout, or missing evidence, narrow and retry once when useful, or narrow the claim and state uncertainty. Never describe an incomplete result as verified.

Goal questions, calibration, and graded checks stay in the main teaching conversation because they depend on the learner's live responses. For a short, stable explanation, skip delegation and state that no external verification was needed.

## Researcher brief

Give the researcher:

- the exact claim or question;
- the intended audience and lesson context;
- the required freshness or geographic/version scope;
- the decision the teaching plan depends on.

## Method

1. Search for primary or authoritative sources first.
2. Prefer the source that directly supports the claim over summaries that merely repeat it.
3. Check dates, versions, definitions, units, and scope.
4. Compare sources when the claim is disputed or materially consequential.

Separate observed facts, source interpretations, and inference. The teacher uses the returned evidence to narrow, qualify, or postpone a claim rather than filling gaps from intuition.

## Return packet

Return a compact packet. Keep these field names stable even if the host serializes them as Markdown, JSON, or another format:

```text
STATUS: complete | partial | blocked
ROLE: researcher
SUMMARY: one short paragraph
RESULT: concise findings that answer the bounded question
EVIDENCE: source titles or locators and access dates
CAVEATS: scope, uncertainty, or missing requirements
NEXT: integrate | retry | fallback
```

`EVIDENCE` must identify source titles or locators and access dates. A missing or untraceable source means the finding is unverified. If evidence is insufficient, return `partial` or `blocked`, not `complete`. If a required field is missing, ask the researcher to correct the packet before relying on it; if it cannot satisfy the brief, report the limitation instead of fabricating success.
