# Johnathan Stallings

**AI infrastructure engineer — local & multi-model orchestration.**

I build systems that run AI locally and offline, and that make multiple models *disagree productively* instead of converging on the same blind spot. Most of my work is about orchestration, observability, and the engineering judgment around when a model's confident answer should be trusted — and when it shouldn't.

Based in the LA area. Focused on local/offline AI for teams that can't or won't send their data to a hosted API.

---

### What I build

**Hermes — local AI orchestration, "Triad" methodology**
A local-first orchestration system that routes a single problem through multiple models in distinct roles — a fast framer, a divergent critic that sees only the concept (not the raw artifacts), and a deep artifact analyzer with repo access — then synthesizes the results while explicitly crediting where they *diverged*. The design goal is the opposite of consensus: surface the dimension all three models would otherwise miss together. Built around the principle that convergence is weaker evidence than it feels.

**Dreaming Agent — autonomous background analysis**
A cron-driven component that periodically selects under-examined notes from a knowledge vault and generates analysis on them. Refactored from a brittle multi-factor scorer to a structural design: an eligibility gate plus a least-recently-dreamed picker, with lagged reconciliation so completion state is honest rather than optimistic. A case study in *structural fixes beating scoring heuristics*.

**headroom — LLM traffic compression (experiment)**
Ran controlled experiments measuring token/cost savings from compressing tool output before it reaches the model, with invalidation checks that caught cache contamination mid-run. Outcome: a documented *negative* result for the high-volume path and a marginal positive for the low-volume one — shelved with explicit revisit triggers. Knowing when **not** to ship infrastructure is part of the job.

---

### Stack

- **Orchestration / inference:** multi-model routing, Ollama, LM Studio, Nous Portal, MemPalace (knowledge-graph memory)
- **Languages:** Python (conceptual-first), Rust (proxy/perf work)
- **Practice:** controlled experimentation with invalidation checks, per-cycle observability, spec-driven dispatch to coding agents
- **Security:** networking, Linux tooling, OSINT, Kali — CompTIA Security+ (SY0-701) in progress
- **Tooling:** Obsidian, Git, RetroArch & local-inference tinkering off the clock

---

### Currently

- Studying for CompTIA Security+ (SY0-701)
- Resolving a craft-vs-novelty rubric tension in automated quality assessment
- Building out documentation + case studies for the work above

---

**Reach me:** Jastallings76@gmail.com · linkedin.com/in/johnathan-stallings-65ab64229
