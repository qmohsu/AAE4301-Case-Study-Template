# One-page case diagram · W7

[Group information](../GROUP_INFO.md) · [Engineering analysis](EVIDENCE.md) · [Presentation](../slides/README.md)

Submit this one-page diagram and sources in `case/` in your private team copy for W7. Follow the case [Author and Reviewer rotation](../GROUP_INFO.md#author-and-reviewer-rotation). The Reviewer merges the checked PR into `main` by the deadline in the Teaching Plan. [Check your submission](../README.md#how-to-submit).

After the private merge, the Author posts the **merged PR link** in the **W7 diagram and sources** row on your public [group page](https://github.com/qmohsu/AAE4301-2026-27/blob/main/groups/README.md) via a new PR. Keep the files private. [Example and steps](https://github.com/qmohsu/AAE4301-2026-27/blob/main/SUBMISSIONS.md).

**Group [Gxx] · [Case title] · [Flight phase]**

**Operating principle** — [What input does this system use, how does it turn that input into an output, and who or what relies on it?]

**Documented event** — [Aircraft, date, report ID and flight phase]  
**Architecture** — Label the relevant components and interfaces. Trace normal operation first. Mark the earliest documented deviation and its effect. Move the example fault arrow to the affected element. Label unknowns and avoid inventing readings. Keep the diagram, evidence and caption on one page.

```mermaid
flowchart LR
  A["Input or sensor"] -->|Measured value| B["Avionics computer"]
  B -->|Message| C["Display or other system"]
  C --> D["Crew or aircraft response"]
  F["Reported deviation"] -.-> B
  E["Independent observation"] -.-> D
```

| Point on the diagram | Expected value or state | Event observation | Evidence |
| --- | --- | --- | --- |
| [Input] | [Include units] | [Include units] | [S1, page or figure] |
| [Output] | [ ] | [ ] | [S2, page or figure] |

**Caption** — [Explain normal operation, where the event diverged and how the effect propagated. Identify an independent observation that would help distinguish possible causes.]

**Sources** — [S1 · System reference, version, page or figure and link] · [S2 · Investigation, report ID, page or section and link]
