# AI in HR Operations Playbook

How I decide where AI helps in HR, payroll and benefits work, and how I test it before anyone relies on it.

Every template here came out of a project I built and tested. Each one links to the repo with the code, the test data and the results.

I designed the tests and the rules. Claude and Claude Code helped me build them.

---

## The short version

HR work is full of decisions that touch someone's pay, health coverage or job. AI is good at reading, sorting and drafting. It should not make those decisions alone.

So every project follows the same 4 habits:

1. **Write the answer key first.** Decide what right looks like before any AI runs.
2. **Beat a simple version.** Compare the AI to keyword rules with no AI. If it can't beat them, don't ship it.
3. **Keep a person on the costly calls.** Red goes to a person. Always.
4. **Report the misses.** Including the ones that show gaps in your own rules.

More in [The 4 habits](method/four-habits.md).

---

## Where AI fits in HR operations

| HR task | What AI does | What a person decides | Tested in |
| --- | --- | --- | --- |
| Shift notes from store managers | Sorts each note Red, Yellow or Green. Drafts replies for Yellow | Anything about pay, hours, punches or safety | [shift-note-agent](https://github.com/miriamfrost-meepmeep/shift-note-agent) |
| Job posts | Flags risky wording and suggests a replacement | Whether to change the post. The checker warns. It never blocks | [job-post-bias-checker](https://github.com/miriamfrost-meepmeep/job-post-bias-checker) |
| Employee leave questions | Answers from official sources, with citations. Says "not in my sources" when it can't | Anything the sources don't cover. Anything that depends on facts it doesn't have | [leave-policy-assistant](https://github.com/miriamfrost-meepmeep/leave-policy-assistant) |
| Finding the right policy passage | Ranks passages by keywords, meaning, or both | Which search to use, based on test results | [leave-search-comparison](https://github.com/miriamfrost-meepmeep/leave-search-comparison) |
| Open enrollment reminders | Drafts each reminder. A second model checks it against the rules | The rules: real deadlines only, no guilt, no fake urgency | [open-enrollment-nudges](https://github.com/miriamfrost-meepmeep/open-enrollment-nudges) |
| Customer feedback | Groups it into draft user stories, rated by harm to employees | What goes into the backlog. Nothing is created until I approve | [backlog-triage-agent](https://github.com/miriamfrost-meepmeep/backlog-triage-agent) |
| Buying an AI hiring tool | Nothing. A person reviews the vendor | Adopt, adopt with conditions, or don't | [AI vendor review checklist](templates/ai-vendor-review.md) |

---

## What's here

**Method**
- [The 4 habits](method/four-habits.md): the rules every project follows, with the result each one produced
- [Red, Yellow, Green](method/red-yellow-green.md): how to decide what AI handles alone, what it drafts, and what only a person decides

**Templates**
- [Answer key](templates/answer-key.md): build the test set before the AI runs
- [AI vendor review](templates/ai-vendor-review.md): 18 questions for an employer buying an AI hiring tool
- ["We cut..." story](templates/we-cut-story.md): turn a project into an interview answer that shows judgment

**Evals**
- [Keyword baseline](evals/keyword-baseline.md): the no-AI version every agent has to beat
- [Reporting results](evals/reporting-results.md): count the costly misses separately, track flips, and report both scores when the key changes

**Prompts**
- [Rules I put in every HR agent](prompts/hr-agent-rules.md): the lines that keep an agent safe, and the ready-to-adapt instructions behind each project

---

## Before you use any of this

- All test data in these projects is made up. Use your own, with your organization's rules on what can go into an AI tool.
- Nothing here is legal advice. Where a template cites a law, check whether it still applies where you are.
- Treat every AI output as a first draft.

---

**Miriam Frost** · Product manager, Chicago
[Portfolio](https://miriamfrost-meepmeep.github.io) · [GitHub](https://github.com/miriamfrost-meepmeep)
