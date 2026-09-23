# Teaching Capability Fallbacks

The teach skill names behaviors, not products or tool APIs. A host may provide them through native tools, another agent, scripts, or conversation. Use an available host capability when it preserves the behavior below; otherwise take the stated fallback.

## Learning interaction

- **Goal discovery:** Ask one open question when the learner's outcome, context, depth, or constraints could change the lesson. It has no answer key. For a narrow request, state a reasonable assumption instead.
- **Graded check:** Ask a question with a known answer, or request a prediction, explanation, or application. Without a quiz tool, ask in Markdown and withhold the answer until the learner commits.

Keep these interactions in the main teaching conversation so the learner's answers remain available to the teacher.

## Verification

- **Research fallback:** When external verification is needed but unavailable, narrow the claim, state uncertainty, and avoid using it as an unquestioned foundation. The teach skill defines when a claim needs verification.

## Persistence

**Persist** requested notes as ordinary Markdown. Preserve order, code fences, equations, links, media references, and learner answers. If the host cannot write files, return the Markdown for the learner to save and state that no file was written.
