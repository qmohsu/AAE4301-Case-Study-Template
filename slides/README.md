# Presentation plan

[Group information](../GROUP_INFO.md) · [System diagram](../case/SYSTEM.md) · [Engineering analysis](../case/EVIDENCE.md)

[Author and Reviewer](../GROUP_INFO.md#author-and-reviewer-rotation) · E prepares the presentation PR and A reviews it. In a team of four, A prepares it and B reviews it.

**Group [Gxx] · [Case title]**  
**Confirmed presentation slot** — [Date, time and room supplied by the teaching team]

## Presentation structure

**Part 1 · How it works.** Introduce the flight situation, system purpose and operating principle. Walk the audience through the normal architecture and signal flow.

**Part 2 · What failed and how to improve it.** Identify one real event and show the deviation on the same diagram. Explain the sequence, causes, contributing factors and unresolved points. Cite the investigation by report ID and page. Compare the baseline with a change, state the trade-off and describe a test with a decision criterion.

Revisit the [three W6 questions](../GROUP_INFO.md#case-selection). Point to evidence that changed or confirmed your first explanation.

## Rehearsal

Each speaker should defend one claim. For five speakers, allow four minutes each. For four speakers, allow five minutes each. In a four-person team, C covers the sequence and causes, D covers the improvement and its test, and A and B retain the system explanation.

| Speaker · full name | Suggested focus | Slide numbers | Minutes | Question to practise |
| --- | --- | --- | --- | --- |
| A · [Full name] | Purpose and operating principle | [ ] | [ ] | What does this system do for the crew or aircraft? |
| B · [Full name] | Architecture and normal data flow | [ ] | [ ] | How does the input reach the user of the output? |
| C · [Full name] | Real event and failure sequence | [ ] | [ ] | Where did the first documented deviation occur? |
| D · [Full name] | Causes, contributing factors and limits | [ ] | [ ] | Which finding is confirmed and which is your inference? |
| E · [Full name] | Improvement, trade-off and verification | [ ] | [ ] | What test result would make you reconsider? |

Aim for **20 minutes total**, followed by **5 minutes of individual Q&A**. The last **5 minutes** are for marking and changeover.

## Submission record

- [ ] Show the principle and architecture before the event. Separate findings from proposals and label predicted results.
- [ ] Check the slide references against the [source table](../case/EVIDENCE.md#sources).
- [ ] The Author puts one final deck in `slides/` in the private `AAE4301-Gxx` repository and opens a PR. Record the file name and version below in the same PR.
- [ ] The Reviewer opens the deck, checks the changes and merges the PR into `main` by **Tuesday 30 March 2027 at 18:00 HKT** for every group.
- [ ] Check **Merged**, the time and the file in the merged PR. Rehearse and present the exact version submitted.

| File name and version | PR number | Checked by (full name) |
| --- | --- | --- |
| [ ] | [ ] | [ ] |

The last reviewed deck merged by the deadline is the presentation copy. The merged PR records the time and version. An open PR, a draft branch or a link to an editable deck alone is incomplete. If access or review is blocked, contact Martin privately before the deadline.
