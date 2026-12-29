# Optional slide preparation · system diagram

[Group information](../GROUP_INFO.md) · [Engineering analysis](EVIDENCE.md) · [Presentation](../slides/README.md)

Use this example to sketch the normal signal path and mark the failure on your slides. W7 is for practice. You can leave this file unchanged. The only Case Study submission is your team’s [final deck](../slides/README.md).

**Group [Gxx] · [Case title] · [Flight phase]**

**Operating principle** — [What input does this system use, how does it turn that input into an output, and who or what relies on it?]

**Documented event** — [Aircraft, date, report ID and flight phase]  
**Architecture** — Label the relevant components and interfaces. Trace normal operation first. Mark the earliest documented deviation and its effect. Move the example fault arrow to the affected element. Label unknowns and avoid inventing readings. Cite the source on the slide that uses it.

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
