Task

Classify and prioritize content pages into action categories based on performance signals (CTR, position, engagement, and trend behavior).

Version 1 — Naive Prompt

“Analyze this dataset and tell me what pages to improve.”

Output:
Generic summary, no structure, no clear actions.

Note:
No role, no constraints, no output format. Result is vague and not usable for decision-making.

Version 2 — Role Assignment

“You are a data analyst. Analyze this dataset and classify pages that need improvement.”

Output:
Slightly more structured explanation of issues.

Note:
Adding a role improved tone, but output still lacked actionable structure.

Version 3 — Context + Motivation

“You are a data analyst helping a content team prioritize pages. Classify pages based on performance signals into improvement categories.”

Output:
Better alignment with real use case, but still descriptive rather than operational.

Note:
Context improved relevance, but output still not structured enough for direct use.

Version 4 — Few-shot Example

“You are a data analyst. Classify pages into: Optimize CTR, Improve Content, Monitor.
Example: low CTR + high position → Optimize CTR.”

Output:
More consistent classification behavior.

Note:
Few-shot examples improved consistency and reduced ambiguity.

Version 5 — Output Structure

“Return results as a table with: content_id, action, reason_code.”

Output:
Structured output, easier to use in downstream workflow.

Note:
Explicit format constraint significantly improved usability.

Version 6 — Step Decomposition (Final Prompt)

“You are a content intelligence system.
Step 1: analyze avg_position, engagement_rate, CTR proxy signals.
Step 2: assign action (Optimize CTR, Improve Content, Monitor).
Step 3: assign reason_code.
Return only a structured table.”

Output:
Clean, consistent, production-ready decision output.

Note:
Breaking reasoning into steps improved stability and reduced noise.

Cross-Model Comparison
ChatGPT
More structured output
Better formatting consistency
Slightly more conservative classification
Claude
More detailed reasoning
More explanatory output
Slightly less strict formatting control
Conclusion

Both models perform well, but ChatGPT produces cleaner structured outputs while Claude provides more interpretability in explanations.

Final Reusable Prompt Template

You are a data analyst working on content performance data.

Task: classify content pages into action categories based on performance signals.

Steps:

Analyze avg_position, engagement_rate, and CTR-related signals.
Assign one action:
Optimize CTR
Improve Content
Monitor
Assign a reason_code explaining the decision.
Return output as a table with: content_id, action, reason_code.

Rules:

Do not include extra commentary.
Do not explain results unless asked.
Be consistent and deterministic.
