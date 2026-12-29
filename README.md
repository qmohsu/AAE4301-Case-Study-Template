# AAE4301 · Avionics Systems
## Course team template | 2026/27 Semester 2

> The [original template](https://github.com/qmohsu/AAE4301-Case-Study-Template) is **public**. After W2 confirmation, select **Use this template → Create a new repository** and choose **Private**. Check that your copy is private before adding group information or coursework. Use a fork only for the public registration process.

**Group [Gxx] · [Team name]**

Keep one Group ID and one private copy of this workspace for the Flight Simulator, IC Workshop and Case Study. Add your case title in W6.

### Case study presentation · one system, one documented failure

1. **Explain normal operation.** Choose one avionics system. Explain its purpose and operating principle. Trace an input through its architecture to a display, control response or another system. Show why that output matters in the chosen flight phase.
2. **Investigate a real failure.** Use a published investigation or documented service event involving that system. Trace what went wrong and why. Separate the investigators’ findings from your interpretation. Compare the existing design with an improvement, explain the trade-off and propose a test that could change your recommendation.

Use the same system and event throughout. A hypothetical example can illustrate a principle. Your failure analysis needs a traceable real event.

| Start here | What your team can edit |
| --- | --- |
| [Group information](GROUP_INFO.md) | Group name, members, contributions and links to your work |
| [Flight Simulator](Flight-Simulator/README.md) | Record each member's instrument observation, explanation and limitation |
| [IC Workshop](IC-Workshop/README.md) | Compare AM and FM spectra and recovered speech for the W7 discussion |
| [System diagram](case/SYSTEM.md) | One page showing normal operation and where the real event diverged |
| [Engineering analysis](case/EVIDENCE.md) | Trace causes, compare a change with the baseline and define a verification test |
| [Presentation](slides/README.md) | Coordinate speakers and present the version merged in `slides/` by the deadline |

### Choose a group in W1

Wait for the W1 announcement. Check the [schedule](https://github.com/qmohsu/AAE4301-2026-27/blob/main/GROUP_SCHEDULE.md) and follow the [registration guide](https://github.com/qmohsu/AAE4301-2026-27/blob/main/GROUP_REGISTRATION.md). The leader forks the **course repository**, creates a branch and opens one pull request (PR) for `groups/Gxx.md` by **Fri 15 Jan 2027, 18:00 HKT**. With everyone’s agreement, list each member’s full name as on the course roster once in that public file. Contact Li-Ta or Martin privately before posting if anyone has concerns. Include up to two backups in the PR. Another member reviews the change. The leader replies and revises the same branch. Li-Ta Hsu or Martin (Lead TA) can merge registration PRs after review. Check the private W2 confirmation.

### Rotate the Author and Reviewer

In your private [team PR log](GROUP_INFO.md#author-and-reviewer-rotation), enter two different full names for each activity. One person opens the PR and the other reviews it. Take turns across registration, both labs, case analysis and presentation preparation, in whichever order they occur. After registration, open PRs in your group's private copy. Keep course registration and the original template free of assessed work.

### Set up one private copy per confirmed group in W2

1. Once your group is confirmed, one member selects **Use this template → Create a new repository**. Name the copy `AAE4301-Gxx` with your assigned group code. Select **Private**.
2. Work in the group copy. Invite only your team, Li-Ta Hsu (`qmohsu`) and Martin (`Qian9921`). Send the link privately to either of them. Both staff members handle registration, GitHub support, submission checks, marking and feedback.
3. Replace the placeholders above and in [Group information](GROUP_INFO.md). Match each full name to a GitHub username and link the member’s work. Sign both lab records and the case study with those full names. Keep student IDs, contact details and roster screenshots out of GitHub.
4. Use the linked pages as working notes. For each important decision, point to a source, a calculation or a diagram. Link to licensed sources only where permitted. Upload or link lab evidence only with permission. Keep credentials, identifiable recordings and unrelated personal details out of the repository.

### How to submit

Use the Teaching Plan for confirmed deadlines and assignment instructions. **Submit all coursework on private GitHub.** Canvas holds the plan link and required grades only. Never post grades or individual work in a team repository.

1. **Team work.** Open a pull request (PR) in your private `AAE4301-Gxx` copy. Put each lab record in its own folder, the W7 diagram in `case/` and the final deck in `slides/`. Keep one final deck in that folder.
2. **Review.** Use your own account. Everyone authors at least one PR and reviews at least one teammate’s PR over the semester. Ask a specific question about the evidence, reply and correct the same branch as needed. Follow the [rotation](GROUP_INFO.md#author-and-reviewer-rotation).
3. **Confirm submission.** The assigned Reviewer merges the checked PR into `main` by the deadline. Check the **Merged** status, time and file together. The last reviewed version of that item merged by the cutoff counts. An open PR or a file on a branch is incomplete. Keep the merged PR link as your receipt. If access or review is blocked, contact Li-Ta or Martin privately before the cutoff.

**Assignments 1 and 2 are individual.** Sign your PDF with your full name. Push it to `main` in your own private GitHub repository shared only with Li-Ta and Martin. Send either of them the commit link privately by the deadline in the brief. No team PR is required.

### What to prepare

The proposed split of 5% for the IC Workshop and 25% for the Case Study is subject to confirmation. Check the Teaching Plan for the confirmed assessment breakdown.

| When (Hong Kong time) | Team action |
| --- | --- |
| Your assigned lab · 90 minutes in FJ005 | **Flight Simulator · 10%**. Two groups share the session. Keep your own team's record in its private copy. |
| W5 · Wednesday 17 February, 15:30–18:30 | **IC Workshop · 5%**. Attend with your group in U204A, U204B or U204C. The teaching team will confirm your group’s room. |
| W6 · 24 February | Confirm the system, real event and primary source. Record the [three opening questions](GROUP_INFO.md#case-selection) in your team notes. |
| W7 · 3 March | Discuss the W5 AM/FM evidence. Submit the [one-page case diagram](case/SYSTEM.md) with sources. |
| W8–9 · 10 and 17 March | Review the failure sequence against the investigation. Use the case PR to challenge a causal claim and check the proposed improvement. |
| W10 · 24 March | Check the presentation order. Rehearse how to defend the change, its cost and the result that would change your mind. |
| **Tuesday 30 March 2027, 18:00** | **The Reviewer must merge the final deck into `main` in your private team repository by this time. Present that version.** |

**Case study presentation · 25%**  
Each group has 30 minutes. Plan 20 minutes of speaking time, 5 minutes for individual questions and 5 minutes for marking and changeover. Return to the W6 questions and show what the evidence changed. Every member speaks and defends a decision. Allow 4 minutes each in a team of five or 5 minutes each in a team of four.

Use the presentation slot confirmed by the teaching team. Keep both lab records in this private group copy. Check the Teaching Plan for lab deadlines. W7 is the IC discussion. Repository activity carries no separate marks, and the templates add no extra submission.
