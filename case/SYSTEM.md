# One-page case diagram

[Group information](../GROUP_INFO.md) · [Engineering analysis](EVIDENCE.md) · [Presentation](../slides/README.md)

**Group [Gxx] · [Case title] · [Flight phase]**

**Question** — [Which cockpit indication is unexpected, and what could explain it?]

Replace the labels in the diagram or substitute a link to your own figure. Keep the diagram, evidence and caption together on one page for W7.

```mermaid
flowchart LR
  A["Input or sensor"] -->|Measured value| B["Avionics computer"]
  B -->|Message| C["Display or other system"]
  C --> D["Observed effect"]
  F["Proposed fault"] -.-> B
  E["Independent observation"] -.-> D
```

| Point on the diagram | Expected value or state | Observed value or state | Evidence |
| --- | --- | --- | --- |
| [Input] | [Include units] | [Include units] | [S1, page or figure] |
| [Output] | [ ] | [ ] | [S2, page or figure] |

**Caption** — [Trace the effect from input to indication. Identify one observation that could distinguish this fault from another explanation.]

**Sources** — [S1: author, document, revision, page and link] · [S2: author, document, revision, page and link]
