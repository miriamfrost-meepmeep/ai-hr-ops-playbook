# Keyword baseline

Before you trust an agent's score, build the simplest thing that could do the same job. Usually that's a list of keywords, no AI. The agent has to beat it.

---

## How to build one

1. **List the words a person would search for.** For shift notes: "holiday", "overtime", "punch", "injury". For job posts: "young", "recent graduate", "lift".
2. **Map each word to an answer.** "Injury" means Red. "Lift" means Red.
3. **Default everything else to the safest common answer.** In shift notes, no keyword meant Green.
4. **Run it on the same answer key as the agent.** Same cases, same scorer.

It should take an hour, not a day. If it takes longer, it's not a baseline anymore.

---

## Be honest about one thing

If you write the keyword list after you've seen the answer key, it will look better than it really is. You know which words to include.

In the bias checker, I wrote the list after the key. So I reported its catch rate as a best case.

---

## What the baselines showed

| Project | Keywords | Agent | What it taught me |
| --- | --- | --- | --- |
| Shift notes | 19 of 40 right. Missed 13 of 19 Red | 39 of 40 right. Missed 1 Red | Most costly notes had no warning words. You need the roster to see them |
| Job post bias checker | 38 of 52 right. Falsely flagged 12 of 14 context posts | 49 of 52 right on all 3 runs | Keywords can't tell a warehouse from a desk job |
| Leave search | Keywords found the right passage for 10 of 15 questions | Embeddings 8. Both combined 11 | Keywords won alone. The fix was asking "Where do you work?" |

The leave search result matters as much as the others. Sometimes the simple version is the right answer.
