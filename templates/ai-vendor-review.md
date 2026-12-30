# AI vendor review: 18 questions

For an employer deciding whether to use an AI hiring tool, like a resume screener. Written for an Illinois employer, but most questions apply anywhere.

The questions were locked before reading any vendor's audit.

---

## Why this exists

Illinois law (HB 3773, in effect since Jan 1, 2026) bans AI that has the effect of discriminating on a protected trait, including age. It requires the employer to give notice. It does not require a bias audit. So the employer has to ask the hard questions itself.

Many vendors publish a bias audit for New York City's Local Law 144. It's a useful starting point. But it only has to cover sex and race/ethnicity, and it was written for NYC, not Illinois.

---

## How to score

- **Green:** answered, and the answer is fine.
- **Yellow:** not answered, or answered with a gap. Becomes a condition with an owner and a date.
- **Red:** answered, and the answer is a problem.

**The decision:**
- Any Red: don't adopt yet.
- No Reds, and every Yellow has an owner and a date: adopt with conditions. Split the Yellows into before launch and after launch.
- All Green: adopt.

---

## The questions

| # | Area | Question | Pass looks like | If it fails | If not answered, ask the vendor |
| --- | --- | --- | --- | --- | --- |
| 1 | The audit | Does it cover the same product and version you'd use? | Names the exact tool | Yellow | Which product and version was audited? |
| 2 | The audit | Is it less than 1 year old? | Dated within 12 months | Yellow | When is the next audit? |
| 3 | The audit | Was it done by an independent auditor? | A named outside firm | Red | Who did the audit? |
| 4 | The data | Real use or test data? | Historical data from real use. If test data, it says why | Yellow | Whose applicants are in the data, and how similar are they to ours? |
| 5 | The data | How many people were assessed, and how many had an unknown sex or race? | Totals shown, unknowns a small share | Yellow | How many unknowns per group? |
| 6 | The data | Were any groups left out for being under 2% of the data? | Every left-out group is named | Yellow | Which groups were left out? |
| 7 | The numbers | Is every sex and race/ethnicity impact ratio at 0.80 or above? | All 0.80 or above | Red | What changed after any ratio under 0.80? |
| 8 | The numbers | Are the combined groups (for example, Black women) at 0.80 or above? | All 0.80 or above | Red | Same as question 7 |
| 9 | The numbers | Are any groups so small the ratio can't be trusted? | Small groups are flagged | Yellow | What are the group sizes behind each ratio? |
| 10 | Not tested | Was age (40 and over) tested? | An age analysis exists | Yellow | Do you have impact ratios by age? |
| 11 | Not tested | Can a candidate with a disability ask for another way to apply? | A clear accommodation path | Red | What does a candidate do if the tool doesn't work for them? |
| 12 | Not tested | Does it use zip code or address? | No | Red | List every input the model uses |
| 13 | Not tested | Does it use other stand-ins: graduation year, employment gaps, names? | No, or they're removed first | Red | Same as question 12 |
| 14 | Running it | Can you write the Illinois notice: what the tool does and what data it uses? | The vendor explains both in plain words | Yellow | Send a plain-language description of inputs and outputs |
| 15 | Running it | Does a person review before anyone is rejected? | The tool ranks or flags. A person decides | Red | Can the tool auto-reject? Can we turn that off? |
| 16 | Running it | Can you check your own results after launch? | The vendor shares pass rates by group | Yellow | Will the contract give us that data every quarter? |
| 17 | Running it | Does it analyze video interviews? | No, or consent is built in | Yellow | Does any part of the product score video? |
| 18 | Running it | Do the vendor's public claims go further than its audit? | Claims match what was tested | Yellow | What supports each claim on your website? |

---

## The calls behind it

1. **A ratio under 0.80 is Red,** unless the group is so small that 1 or 2 people would change the answer. Then it's Yellow, with more data required. The 0.80 line is the federal four-fifths rule of thumb, not a legal bright line.
2. **No age results is Yellow,** and nothing launches until they come back. Missing data isn't proof of bias. An age ratio under 0.80 turns it Red.
3. **Auto-reject by the model's score is Red.** The employer's own yes/no questions, like "Do you have a forklift certification?", are separate.
4. **A self-audit is Red.** A paid outside audit passes question 3. It doesn't settle everything else.
5. **Question 18 is Yellow.** The condition: the employer never repeats claims nobody tested, in its notice or anywhere else.

---

## Example conditions

| Yellow | Owner | Due |
| --- | --- | --- |
| Q10: no age results | Vendor | Before launch |
| Q14: plain description for the Illinois notice | Vendor, then HR | Before launch |
| Q16: quarterly pass rates by group | HR and legal, in the contract | Before signing |
| Q9: small groups not flagged | Vendor | First quarterly report |

---

## Sources

Checked Dec 30, 2026. Illinois's notice rules were proposed in May 2026. Check whether they're final.

- [NYC DCWP: AEDT FAQ](https://www.nyc.gov/assets/dca/downloads/pdf/about/DCWP-AEDT-FAQ.pdf): what a bias audit must include, test data, the 2% rule
- [29 CFR 1607.4: the four-fifths rule](https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XIV/part-1607/subject-group-ECFRdb347e844acdea6/section-1607.4)
- [Ogletree: Illinois HB 3773](https://ogletree.com/insights-resources/blog-posts/illinois-steps-up-ai-regulation-in-employment-key-takeaways-for-employers/): notice required, no bias audit required
- [Taft: what HB 3773 bans](https://www.taftlaw.com/news-events/law-bulletins/new-illinois-law-restricts-use-of-ai-in-employment-practices/)
- [Fisher Phillips: HB 3773 takeaways](https://www.fisherphillips.com/en/news-insights/illinois-employers-using-ai-workplace-purposes-need-provide-notice-quick-takeaways-things-to-prepare.html): zip code as a proxy
- [Crowell: Illinois AI Video Interview Act](https://www.crowell.com/en/insights/client-alerts/artificial-intelligence-in-employment-update-illinois-requires-notice-and-prohibits-discriminatory-impact-in-use-of-ai)

Not legal advice.
