# Design Thinking OS (DTOS)

**An operating system for running Design Thinking at organisational scale — stages, gates, SOPs, templates and AI assists in one framework.**

Most organisations "do" design thinking as workshops. DTOS makes it an operating model: every stage has an owner, inputs, outputs, quality gates and the tools and AI agents that accelerate it. Built from running DT as a function across a multi-product B2B SaaS portfolio.

> Author: **Mayank Tiwari** — Head of Research & Design · inventor · author

---

## Stage model

```mermaid
flowchart LR
  S0[0 · Intake & framing] --> S1[1 · Empathise / Discover]
  S1 --> S2[2 · Define / HMW]
  S2 --> S3[3 · Ideate]
  S3 --> S4[4 · Prototype]
  S4 --> S5[5 · Test & validate]
  S5 -->|learn| S2
  S5 --> H[Hand-off to delivery]
```

| Stage | Key output | Gate question | AI assist |
|---|---|---|---|
| 0 · Intake | Problem brief, success metric | Is this worth solving now? | Brief generator |
| 1 · Discover | Secondary research, signals, interviews | Do we understand the user and context? | Synthetic research ([S2V](https://github.com/mayanknext/synthetic-to-validated)), market-research agents |
| 2 · Define | Insights, HMW statements, opportunity map | Is the problem framed in user terms? | Synthesis & clustering |
| 3 · Ideate | Concept set, prioritisation | Do we have divergent options? | Concept expansion |
| 4 · Prototype | Testable artefacts | Can a user react to it? | Rapid UI generation |
| 5 · Test | Evidence, decision | Did we learn enough to decide? | Test-plan & report drafting |

## What's inside (roadmap)

- [ ] `stages/` — entry/exit criteria and RACI per stage
- [ ] `sops/` — standard operating procedures for intake, research, synthesis, hand-off
- [ ] `templates/` — stage 0–5 template kit (FigJam / Miro friendly)
- [ ] `governance/` — gate reviews, backlog grooming, leadership reporting cadence
- [ ] `champions/` — DT Champions programme to scale capability beyond the core team
- [ ] `ai/` — prompt library and agent hooks per stage

## Operating principles

1. **Evidence over opinion** — every decision cites its source.
2. **Gates, not ceremonies** — a stage ends when its question is answered, not when the workshop ends.
3. **AI accelerates, humans decide.**
4. **Scale through people** — champions and SOPs, not a bigger central team.

## Related

[synthetic-to-validated](https://github.com/mayanknext/synthetic-to-validated) · [research-leadership-playbook](https://github.com/mayanknext/research-leadership-playbook) · [mayanktiwari.space](https://mayanktiwari.space)

## License

MIT
