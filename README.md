# AAE4301 · Avionics Systems
## Course team template | 2026/27 Semester 2

> The [original template](https://github.com/qmohsu/AAE4301-Case-Study-Template) is **public**. After W2 confirmation, select **Use this template → Create a new repository** and choose **Private**. Check that your copy is private before adding group information or coursework. Fork only the course repository to register and post links.

**Group [Gxx] · [Team name]**

[**GitHub Group Pages**](https://github.com/qmohsu/AAE4301-2026-27/blob/main/groups/README.md) · [**How to Submit (Google Slides)**](https://docs.google.com/presentation/d/1hij1cGPeFhQFFFmbJKsns1rkVM0XhThsdaKB9WbOcfA/preview)

Keep one Group ID and one private copy of this workspace for the Flight Simulator, IC Workshop and Case Study. Add your case title in W6.

### Case Study presentation · one deck per team

Build your [presentation](slides/README.md) around one avionics system and a real event. Start with its purpose and operating principle. Trace an input through the architecture to a display, control response or another system. Explain why that output matters in the chosen flight phase.

Use the same diagram to show where the event diverged from normal operation. Cite a published investigation or documented service event. Distinguish the investigators’ findings from your interpretation. Compare a change with the current design, explain the trade-off and propose a test that could change your recommendation.

The [diagram example](case/SYSTEM.md) and [evidence prompts](case/EVIDENCE.md) are optional planning aids. Only the final slide deck is due. Present it in your assigned slot.

| Start here | What your team can edit |
| --- | --- |
| [Group information](GROUP_INFO.md) | Group name, members, contributions and links to your work |
| [Flight Simulator](Flight-Simulator/README.md) | Record each member's instrument observation, explanation and limitation |
| [IC Workshop](IC-Workshop/README.md) | Compare AM and FM spectra and recovered speech for the W7 discussion |
| [Case Study presentation](slides/README.md) | One deck per team. Explain how the system works, trace a documented failure, then defend and test an improvement. |

### Choose a group in W1

Wait for the W1 announcement. Check the [schedule](https://github.com/qmohsu/AAE4301-2026-27/blob/main/GROUP_SCHEDULE.md) and follow the [registration guide](https://github.com/qmohsu/AAE4301-2026-27/blob/main/GROUP_REGISTRATION.md). The leader forks the **course repository**, creates a branch, edits the existing `groups/Gxx.md` and opens one registration pull request (PR) by **Fri 15 Jan 2027, 18:00 HKT**. With everyone’s agreement, enter each member’s roster name and GitHub username in the public file. The submission links you add later will also be public. Contact Li-Ta or Martin privately before posting if anyone has concerns. Include up to two backups in the PR. Another member reviews the change. The leader replies and revises the same branch. Li-Ta Hsu or Martin (Lead TA) can merge registration PRs after review. Check the private W2 confirmation.

### Rotate the Author and Reviewer

Your team decides who opens each PR and who reviews it. Each member must be the Author at least once and the Reviewer at least once. Record the two different names in your private [team PR log](GROUP_INFO.md#author-and-reviewer-rotation). Review coursework in your private copy. Use public course PRs for registration and links only. Keep assessed files out of both public repositories.

### Set up one private copy per confirmed group in W2

1. Once your group is confirmed, one member selects **Use this template → Create a new repository**. Name the copy `AAE4301-Gxx` with your assigned group code. Select **Private**.
2. Work in the group copy. Invite only your team, Li-Ta Hsu (`qmohsu`) and Martin (`Qian9921`). Check staff access. The leader opens a public PR to add the team repository URL to the W2 row of your [group page](https://github.com/qmohsu/AAE4301-2026-27/blob/main/groups/README.md). Both staff members handle registration, GitHub support, submission checks, marking and feedback.
3. Replace the placeholders above and in [Group information](GROUP_INFO.md). Match each full name to a GitHub username and link the member’s work. Sign both lab records and the case study with those full names. Keep student IDs, contact details and roster screenshots out of GitHub.
4. Use the linked pages as working notes. For each important decision, point to a source, a calculation or a diagram. Link to licensed sources only where permitted. Upload or link lab evidence only with permission. Keep credentials, identifiable recordings and unrelated personal details out of the repository.

### How to submit

**Work in private. Update your public [group page](https://github.com/qmohsu/AAE4301-2026-27/blob/main/groups/README.md) by PR.** The Teaching Plan sets deadlines. Canvas holds the plan link and grades only. No Microsoft Forms or separate email submission is needed.

| Work | Complete in private | Update in `groups/Gxx.md` |
| --- | --- | --- |
| Individual A1 and A2 | Each student pushes a signed PDF to their own private `main`. Only that student, Li-Ta (`qmohsu`) and Martin (`Qian9921`) should have access. | By the deadline, each student opens a public PR with the exact `/commit/<full SHA>` link in their own A1 or A2 cell. No team review is required. |
| Flight Simulator and IC Workshop | Each group submits its own record in `Flight-Simulator/` or `IC-Workshop/`. | The Author posts the merged private PR URL in the corresponding lab row. |
| [Case Study presentation](slides/README.md) | Submit one final deck per team in `slides/`. Include the architecture, failure analysis, improvement, test and sources in the same deck. | The Author posts one merged private PR link in the Case Study row. |

**Private team review** · The Author opens a PR. The Reviewer checks the evidence and asks a specific question. The Author replies and revises the same branch. The Reviewer checks the response and merges into `main` by the deadline. The last reviewed version merged on time counts. Verify the file, **Merged** status and time. An open private PR is incomplete. Everyone takes both roles at least once.

**Public link update** · After a lab or Case Study merge, the Author immediately opens a new PR in the [course repository](https://github.com/qmohsu/AAE4301-2026-27). Change only the matching link on your confirmed page. Use a title such as `Update G01 Case Study`. Li-Ta or Martin merges public PRs. Their processing time does not affect your deadline. Keep the public PR link and the private version link.

**Privacy** · Names, usernames, URLs and edit history are public. Follow the [link guide](https://github.com/qmohsu/AAE4301-2026-27/blob/main/SUBMISSIONS.md). Never post coursework, student IDs, contact details, grades, invitation links, signed downloads or tokens. Keep individual files out of the team copy. If access, privacy or review is a problem, contact Li-Ta or Martin privately before posting and before the deadline.

### What to prepare

The proposed split of 5% for the IC Workshop and 25% for the Case Study is subject to confirmation. Check the Teaching Plan for the confirmed assessment breakdown.

| When (Hong Kong time) | Team action |
| --- | --- |
| Your assigned lab · 90 minutes in FJ005 | **Flight Simulator · 10%**. Check your [group’s date and time](https://github.com/qmohsu/AAE4301-2026-27/blob/main/GROUP_SCHEDULE.md). Up to two groups may share a session, with a maximum of 10 students. Keep your own team's record in its private copy. |
| W5 · Wednesday 17 February, 15:30–18:30 | **IC Workshop · 5%**. Attend with your group in U204A, U204B or U204C. The teaching team will confirm your group’s room. |
| W6 · 24 February | Confirm the system, real event and primary source. Record the [three opening questions](GROUP_INFO.md#case-selection) in your team notes. |
| W7 · 3 March | Discuss the W5 AM/FM evidence. Sketch the normal signal path on a slide and cite the first reported deviation. No Case Study submission. |
| W8–9 · 10 and 17 March | Discuss the draft slides in class. Check the failure sequence against the investigation and challenge the proposed improvement. No Case Study submission. |
| W10 · 24 March | Check the presentation order. Rehearse how to defend the change, its cost and the result that would change your mind. |
| **Tuesday 30 March 2027, 18:00** | **The Reviewer must merge the final deck into `main` in your private team repository by this time. Present that version.** |

**Case study presentation · 25%**  
Each group has 30 minutes. Plan 20 minutes of speaking time, 5 minutes for individual questions and 5 minutes for marking and changeover. Return to the W6 questions and show what the evidence changed. Every member speaks and defends a decision. Allow 4 minutes each in a team of five or 5 minutes each in a team of four.

Use the presentation slot confirmed by the teaching team. Keep both lab records in this private group copy. Check the Teaching Plan for lab deadlines. W7 is the IC discussion. Repository activity carries no separate marks, and the templates add no extra submission.
