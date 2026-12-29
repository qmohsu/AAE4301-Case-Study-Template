# Engineering analysis · real failure and improvement

[Group information](../GROUP_INFO.md) · [System diagram](SYSTEM.md) · [Presentation](../slides/README.md)

[Author and Reviewer](../GROUP_INFO.md#author-and-reviewer-rotation) · The Author opens the case PR. The Reviewer checks the evidence for the failure analysis and proposed improvement.

After the private merge, the Author posts the **merged PR link** in the **failure analysis and improvement** row on your public [group page](https://github.com/qmohsu/AAE4301-2026-27/blob/main/groups/README.md) via a new PR. Keep the files private. [Example and steps](https://github.com/qmohsu/AAE4301-2026-27/blob/main/SUBMISSIONS.md).

## 1. Explain the real event

Start with the [normal architecture](SYSTEM.md). Identify the aircraft, configuration, date, flight phase and investigation reference. Use a traceable investigation report or primary technical record. Check that it describes the same system version, or explain differences.

| Step | What happened and why? | Evidence and status |
| --- | --- | --- |
| Expected operation | [What should the system have done?] | [S1, page or figure] |
| First reported deviation | [What did the crew or recorder show?] | [S2, page or event time] |
| Propagation | [Which component or interface carried the effect onward?] | [Source or explicitly labelled inference] |
| Consequence | [What changed for the crew or aircraft?] | [S2, section] |

**Causes and contributors** — [What did the investigators establish? Which conditions contributed? What other explanation remains possible?] Distinguish an observed symptom from its cause. Leave unresolved matters open.

## 2. Recommend an improvement

**Decision** — [Under which flight condition would you keep the baseline or adopt the proposed change?] Name the failure link the change targets. Separate official recommendations, measures already taken and your team's proposal.

## Compare on equal terms

Compare the current design or practice with your proposed improvement under the same conditions. Choose relevant criteria, units and sources.

| Criterion and unit | Baseline | Proposed change | Evidence and limitation |
| --- | --- | --- | --- |
| [Performance] | [ ] | [ ] | [ ] |
| [Failure detection or isolation] | [ ] | [ ] | [ ] |
| [Integration cost or complexity] | [ ] | [ ] | [ ] |

## 3. Test the recommendation

**Verification design** — [Recreate the relevant condition in a simulation, bench test or documented comparison. What will you hold constant, what will you measure, and what result would count as a pass?] Label predicted results clearly. Record only measurements you actually have.

| Step | Working notes |
| --- | --- |
| Initial claim | [Write one prediction from the team, a source or an AI suggestion, if used.] |
| Independent check | [Show a calculation, an observed value or a comparison with a documented baseline. Include units and assumptions.] |
| Result | [Observed result and source, or a prediction and what would refute it] |
| Decision | [Accept, revise or reject the claim. Cite the evidence that changed your judgement.] |
| Remaining uncertainty | [What new observation would change the recommendation?] |

## Sources

| ID | Source, author and version | Page, figure or section | Link or local calculation | Claim supported |
| --- | --- | --- | --- | --- |
| S1 | [System reference] | [ ] | [ ] | [ ] |
| S2 | [Investigator and report ID] | [ ] | [ ] | [ ] |
| S3 | [Additional evidence if needed] | [ ] | [ ] | [ ] |

**Recommendation** — [Choose an option, state what it costs or cannot fix, and identify the member who can defend the evidence.]

## Optional practice · Aircraft Navigation System Selection

For a design review after W10, imagine a team comparing two navigation systems. One has a smaller typical position error and a lower price. The other provides a position more often and refreshes it faster.

> Is the more accurate, cheaper system the better choice for this flight phase?

Name the requirement that matters most, identify the missing evidence and propose a fair comparison. What result would change your choice? This fictional exercise is separate from the documented failure in your presentation. There is no additional submission.
