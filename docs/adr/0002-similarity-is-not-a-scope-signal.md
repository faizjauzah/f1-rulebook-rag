# Similarity is not a scope signal

Out-of-scope questions (`weather`, a past champion, Formula 2 budgets) were being answered from weak matches, so a guard was added: refuse with no sources when the best source similarity is below 0.7. Measurement showed the score cannot carry that decision: the in-scope "What is the minimum weight of the car?" scores 0.683 while the out-of-scope "What is the maximum budget allowed for a Formula 2 team?" scores 0.693, and no cut point passes the six demo questions while rejecting the three negatives. The guard was removed; `similarity_threshold` (0.6) still decides whether a clause is shown as a source, and the generator decides scope by reading the excerpts and refusing with one fixed sentence when they do not answer the question.

## Considered Options

- **Lower or raise the threshold.** Rejected: the measured distributions overlap, so every value either refuses in-scope questions or answers out-of-scope ones.
- **Keep a floor and add a strict prompt.** Rejected: the floor still refuses "minimum weight of the car", which the regulations answer directly.
- **A separate LLM check before generating.** Kept as a fallback if the prompt-level refusal proves unreliable; it costs one extra model call per query.

## Consequences

- Out-of-scope questions now pay a full generation (~13 s locally) instead of the 0.1 s refusal, and refusal quality is the local model's, so it must be watched by the negative questions in the eval.
- Refusals return the canonical sentence with no sources; an answer must never be shown next to evidence-free excerpts.
- The eval's positives were all written in regulation vocabulary, which hid the problem; the three natural-phrasing questions (Q34–Q36) exist to keep it visible.
- Any future similarity-based scope guard must supersede this ADR with measurements that show separation.
