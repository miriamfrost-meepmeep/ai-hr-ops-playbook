# The 4 habits

Every project in this playbook follows these. Each habit is here because it caught something.

---

## 1. Write the answer key first

Before any AI runs, write down the right answer for every test case. Make the hard calls then, while nothing is pushing you toward a score.

**Why it matters:** if you write the key after you see the results, you'll grade toward what the AI did.

**What it caught:**
- **Shift notes.** I made 6 judgment calls before the first run. One: a pay question stays Red even when the worker isn't eligible, because telling someone "no" is still a pay decision.
- **AI vendor review.** I locked an 18-question checklist before reading any vendor's audit, so the audit couldn't shape the questions.

Template: [Answer key](../templates/answer-key.md)

---

## 2. Beat a simple version

Build the dumbest thing that could work. Usually keyword rules, no AI. The agent has to beat it.

**Why it matters:** an agent that scores 90% sounds good. It means nothing until you know what keywords get.

**What it showed:**
- **Shift notes.** Keywords got 19 of 40 right and missed 13 of 19 Red notes. The agent missed 1. Most Red notes had no warning words. "Dana worked 4 pm to 10 pm" only matters once you check the roster.
- **Job posts.** Keywords got 38 of 52 right, but flagged 12 of 14 posts where the wording was fine in context. "Lift 50 lbs" is fine in a warehouse.
- **Leave search.** Keywords beat embeddings, 10 to 8 out of 15. The simple version won. That's a real result too.

Guide: [Keyword baseline](../evals/keyword-baseline.md)

---

## 3. Keep a person on the costly calls

Sort every task by what a mistake costs. Cheap mistakes, the AI can make. Costly ones go to a person.

**Why it matters:** "the AI is 97% accurate" doesn't help the 3% who got the wrong paycheck.

**How it looks in practice:**
- Shift notes: Red means a person only. The agent explains why and changes nothing.
- Job posts: Red warns. It never blocks a post.
- Backlog: the agent drafts stories. It creates nothing until I approve.
- If the agent's answer can't be read, it fails safe to Red.

Guide: [Red, Yellow, Green](red-yellow-green.md)

---

## 4. Report the misses

Show what went wrong, and why. Count the costly misses on their own line.

**Why it matters:** the misses are where you learn. And a hiring manager trusts a result more when the failures are in it.

**What it showed:**
- **Shift notes.** 3 of the 4 misses in run 1 were gaps in my own policy, not the agent. I fixed the policy, not the key.
- **Job posts.** The agent flagged 4 phrases my key had missed. I agreed and revised the key, then reported both scores: 49 of 52 on the original key, 51 of 52 on the revised one.
- **Shift notes, again.** Note 20 was right in run 1 and wrong in run 2. Nothing about it changed. One run isn't proof.

Guide: [Reporting results](../evals/reporting-results.md)
