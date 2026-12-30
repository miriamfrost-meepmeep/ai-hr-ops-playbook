# Reporting results

One accuracy number hides the mistakes that matter. Report these instead.

---

## 1. Costly misses on their own line

A missed Red is not the same as an extra Red. Count them apart.

| | Keywords | Agent, run 1 | Agent, run 2 |
| --- | --- | --- | --- |
| Right overall (of 40) | 19 | 36 | 39 |
| Missed Red (costly, of 19) | 13 | 2 | 1 |
| Sent to a person, didn't need one (of 21) | 3 | 1 | 0 |

The last row matters. An agent that sends everything to a person misses zero Reds. It also saves no one any time.

From [shift-note-agent](https://github.com/miriamfrost-meepmeep/shift-note-agent).

---

## 2. Clear cases and edge cases apart

Agents do well on clear cases. Edge cases are where they break, and where a person should stay involved. In shift notes, the agent got 7 of 8 edge cases right. Keywords got 3.

---

## 3. Run it more than once

Same input, same model, different answers. Run each test at least 3 times and track which cases flip.

- **Shift notes, note 20:** "Jay picked up an extra shift Sunday, that puts him at about 24 hours this week." His 4-week average was still 19. Right in run 1, wrong in run 2. Nothing changed.
- **Job post bias checker:** posts 34 and 51 flipped across 3 runs.

A case that flips is a case for a person.

---

## 4. When the AI finds something you missed

Sometimes the agent flags something your key didn't. Go through each one. Agree or disagree, and say why.

If you revise the key, **keep the original and report both scores.** Otherwise it looks like you moved the target.

Job post bias checker: 49 of 52 on the original key. The agent's extra flags showed 4 phrases I had missed, plus a rule: a cap on years of experience works like an age cap. On the revised key: 51 of 52.

---

## 5. Ask what kind of miss it was

| Kind | What to fix | Example |
| --- | --- | --- |
| The agent got it wrong | The prompt or the model | It didn't match "Sam" to the 1099 contractor on the roster |
| The rules had a gap | The policy, not the answer key | A shift swap past 6 pm: schedule change or pay? The policy didn't say |
| The search missed it | Retrieval, not the model | Leave policy assistant: both misses were retrieval |

In shift notes, 3 of 4 misses in run 1 were gaps in my own policy.

---

## 6. Name the limits

Every write-up should say what the test doesn't prove. For example:
- The test data is made up.
- New test cases written after seeing the misses show the fixes work. They don't prove the agent handles surprises.
- 40 cases is a small set.
