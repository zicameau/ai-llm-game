# AI Game: Project Charter

| | |
|---|---|
| **Course** | CMPE-295A Sec 33, Spring 2027 |
| **Advisor** | Andy Xiao |
| **Team** | Max Sorin, Trevor O'Neil, Danny Lam, Arash |
| **PM** | Trevor O'Neil |
| **Status** | DRAFT v0.1 (2026-12-17) |
| **Repo** | https://github.com/zicameau/ai-llm-game |

> This is the first doc. It defines what we build, who owns what, and how we measure success.
> Every other doc (ERD, TDD, Eval Plan, Mini-GDD) spins out of this one. Items marked **[DECIDE]** need team sign-off.

---

## 1. Pitch

A top-down pixel-art RPG in Unity. Every NPC is voiced by a local LLM running on the player's machine.
NPCs remember the player across sessions. The game database is the source of truth, so NPCs never invent false game state.
The player travels through 5 towns, earning the trust of each town's NPCs to unlock the next, and faces a final boss in Town 5.

## 2. Research Thesis

From the abstract: a lightweight, auditable memory and state-grounding architecture for local single-machine RPGs.
It combines episodic interaction recall with authoritative database facts within tight local compute and memory budgets.

**The game is the test harness. The architecture and its evaluation are the deliverable.**

### Success criteria **[DECIDE numbers]**

| Metric | Target | Measured by |
|---|---|---|
| Time to first token (TTFT) | < 1.0 s (p95) | Latency logger, target hardware |
| Full turn latency (NPC line + 3 options) | < [X] s (p95) | Latency logger |
| Peak VRAM / RAM | < [X] GB / [X] GB | Resource logger |
| State-grounding faithfulness | ≥ 95% of factual claims match DB | Synthetic benchmark + validator |
| Episodic recall accuracy | ≥ [X]% across multi-session timelines | Synthetic benchmark |
| Persona consistency | ≥ [X]/5 rubric score | Rubric grading + playtesters |
| Player preference | Hybrid > baselines, p < 0.05 | Blind playtest A/B |

### Baselines

0. **Scripted (traditional):** a second build of the game with no LLM. NPCs speak fixed, hand-written lines like a classic RPG. No generated options and no free-text input. Same maps, quests, and NPCs as the main build. Used in the human playtest A/B to measure whether LLM-driven NPCs are preferred over traditional ones.
1. **Stateless LLM:** no memory, no DB injection.
2. **Ungrounded full history:** entire transcript stuffed into the prompt.
3. **Ours:** DB slice + hybrid episodic retrieval + output validation.

Baseline 0 is a separate playable build, selected by a build flag that swaps the dialogue orchestrator for a static script provider. It covers player preference and persona metrics only. Grounding and recall metrics do not apply because it has no generated text. Baselines 1-2 run in the headless harness and in playtests.

## 3. Related Research

### 3.1 Academic work

| Work | Key idea | Relevance to us |
|---|---|---|
| Park et al., *Generative Agents: Interactive Simulacra of Human Behavior* (UIST 2023). [arXiv:2304.03442](https://arxiv.org/abs/2304.03442) | Agents keep a memory stream. Retrieval scores each memory by recency, importance, and relevance. Periodic reflection condenses memories into higher-level insights. | Direct basis for our hybrid retrieval (recency + semantic + salience) and periodic summarization. Their setup used a cloud model with no latency budget. We test it locally under one. |
| Packer et al., *MemGPT: Towards LLMs as Operating Systems* (2023). [arXiv:2310.08560](https://arxiv.org/abs/2310.08560) | Tiered memory. The model pages information between a small working context and external storage. | Informs how we size the prompt slice and what stays out of context. |
| Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (NeurIPS 2020). [arXiv:2005.11401](https://arxiv.org/abs/2005.11401) | Ground generation in retrieved documents instead of parametric memory alone. | Our DB slice injection is RAG over authoritative game state rather than documents. |

**Rubric note:** references must be almost all peer-reviewed. Target 15-25 peer-reviewed papers for Workbook 1. The mods in 3.2 count as state-of-the-art systems, not primary references.

**[TODO]** Add work on persona consistency, hallucination and faithfulness evaluation, and grammar-constrained decoding before the final report.

### 3.2 Game mods and products

| Project | Game | How it works | What we take from it |
|---|---|---|---|
| [Mantella](https://leidtier.github.io/MantellaDocs) (Art From The Machine) | Skyrim, Fallout 4 | Speech-to-text, LLM (cloud API by default), text-to-speech. Early memory: the LLM summarizes each conversation on exit and feeds the summary into later prompts. NPCs can take actions (follow, attack, forgive) from conversation. | Closest prior work. Summary-on-exit memory is a natural baseline. Reported issues with stuck or missing responses, especially in group conversations, are the latency problem we target. |
| enRAGE (nicklovin99, Nexus Mods) | Red Dead Redemption 2 | Script-based (ScriptHookRDR2DotNet). Every NPC gets a name, temperament, traits, backstory, and relationships. Grudges escalate. NPCs remember the player and reappear. No public indication of a runtime LLM. AI tools were used to help write the code. | Shows that structured, deterministic NPC memory alone creates strong player engagement. This is our DB layer without the LLM. |
| [Bannerlord.ChatGPT](https://www.nexusmods.com/mountandblade2bannerlord/mods/6514) | Mount & Blade II: Bannerlord | Free-form conversation with villagers, companions, and lords. Supports both the OpenAI API and a local LLM. | Precedent for our local-by-default design with bring-your-own-AI as an option. |
| AI Valley (DualityOfSoul) | Stardew Valley | ChatGPT API extends NPC conversations into long free-form dialogue. | Shows the cozy-RPG fit. Recurring API cost is the drawback that motivates local inference. |

### 3.3 Positioning

| Capability | Scripted RPGs | enRAGE | Mantella | Generative Agents | **Ours** |
|---|---|---|---|---|---|
| Authoritative structured state | Yes | Yes | Partial | No | **Yes** |
| LLM-generated dialogue | No | No | Yes | Yes | **Yes** |
| Scored episodic retrieval | No | No | Summary only | Yes | **Yes** |
| Validation of LLM-proposed state changes | N/A | N/A | Limited | No | **Yes** |
| Runs fully local within a latency budget | Yes | Yes | Optional | No | **Yes** |
| Quantitative grounding and recall evaluation | No | No | No | Partial | **Yes** |

**Gap:** no prior system combines authoritative game state, scored episodic memory, and validated state updates in a local model under a real-time latency budget, with a quantitative evaluation. That gap is our contribution.

**[DECIDE]** Add a Mantella-style summary-only memory as an additional baseline between Baselines 1 and 2.

## 4. Pillars

1. **NPCs remember you.** Every conversation builds on a persistent relationship history.
2. **The database is the truth.** The LLM reads state and proposes changes. Only the validator writes.
3. **Local by default.** The shipped game runs fully offline. Cloud models are an opt-in player choice (stretch), never required.
4. **Choices matter.** Dialogue options shift relationships, and relationships gate progression.

## 5. Anti-Pillars (Out of Scope)

- No multiplayer.
- No automatic cloud API fallback. The game never silently calls a cloud model. Bring-your-own-AI (stretch) is an explicit player setting.
- No free-form world editing by the LLM.
- No voice acting.
- No custom art pipeline. One consistent licensed or free pixel asset pack.

## 6. Scope

### Must ship (MVP vertical slice)

- Town 1, fully playable: map, [4-6] NPCs with soul.md files, 2-3 stateful quests, gate to Town 2.
- Character creation: 4 classes + skill point allocation.
- Fallout-style dialogue loop (see 7.3) with the free-text 4th option.
- SQLite relationship and world state DB.
- Hybrid episodic memory with summarization.
- Headless benchmark harness + LLM baselines 1-2.
- Scripted baseline build (Baseline 0) for Town 1, with fixed dialogue for every NPC.
- Latency, VRAM, and RAM logging.
- CI pipeline with automated tests.

### Stretch (unlocked by milestone)

- Towns 2-4.
- Town 5 + final boss.
- Gifting / inventory-driven dialogue.
- Bring-your-own-AI: player supplies their own API key for a cloud provider (Anthropic Claude, OpenAI, etc.) and selects it in settings. Requires a provider abstraction in the LLM runtime (local, Claude, OpenAI) behind the same JSON contract. Opt-in only. Keys stored locally, never committed or logged. All benchmark and eval numbers stay local-only.

### Cut

- Combat beyond what the boss encounter needs. **[DECIDE]**
- Save slots beyond one. **[DECIDE]**

## 7. Core Gameplay

### 7.1 Story arc **[DECIDE]**

5 towns in sequence. Each town has a gatekeeper condition (relationship thresholds and/or quest flags) that unlocks the next. Final boss in Town 5. Main storyline TBD in the Mini-GDD.

### 7.2 Classes and skills

| Class | Fantasy | Dialogue hook |
|---|---|---|
| Knight | Honor, protection | Intimidate, oath-based options |
| Wizard | Knowledge, arcana | Lore checks, magical insight options |
| Rogue | Cunning, stealth | Deception, bribery options |
| Bard (proposed) | Charisma, performance | Persuasion, flattery, rumor options |

The player starts with a fixed point pool to spend on stats (e.g., Strength, Intellect, Agility, Charisma, Insight) **[DECIDE stat list]**. Stats unlock extra dialogue options and action checks, similar to Fallout and Skyrim.

### 7.3 Dialogue loop

1. Player starts a conversation with an NPC.
2. Orchestrator builds the prompt: soul.md persona + DB slice (relationship, quests, inventory, stats) + retrieved episodic memories.
3. LLM returns structured JSON: NPC line + 3 player options (good / neutral / evil) + proposed state updates.
4. Player picks an option or types a free-text 4th response.
5. Validator checks proposed state updates against DB rules. Valid updates commit. Invalid ones are dropped and logged.
6. Turn is stored as an episodic memory with a salience score.

**[DECIDE]** One combined LLM call per turn (lower latency) vs. two calls (NPC line, then options).

## 8. System Architecture

```
┌─────────────────────┐
│   Unity Client      │  movement, clock, UI, quests, character creation
└─────────┬───────────┘
          │ dialogue request / response (JSON)
┌─────────▼───────────┐
│ Dialogue            │  prompt slice builder, retrieval, validator
│ Orchestrator        │
└──┬────────┬──────┬──┘
   │        │      │
┌──▼───┐ ┌──▼───┐ ┌▼──────────────┐
│SQLite│ │ soul │ │ Episodic      │
│ state│ │ .md  │ │ memory store  │
│  DB  │ │ files│ │ (+embeddings) │
└──────┘ └──────┘ └───────────────┘
          │
┌─────────▼───────────┐
│ Local LLM Runtime   │  quantized model, inference server
└─────────────────────┘
```

Interfaces to define in the TDD:

- Client ↔ Orchestrator request/response contract.
- Prompt slice schema.
- LLM output JSON schema (NPC line, options, state updates).
- State-update validation rules.
- Memory retrieval scoring formula (recency + semantic + salience).

**[DECIDE]** Orchestrator language and process model (C# in Unity vs. separate Python service). LLM runtime (llama.cpp, Ollama, LM Studio, other). Embedding model and vector store (e.g., sqlite-vec).

## 9. Target Hardware

Reference machine (Trevor's desktop):

| Component | Spec |
|---|---|
| OS | Windows 11 Home |
| CPU | Intel Core i9-12900 (16C / 24T) |
| RAM | 128 GB |
| GPU (discrete) | NVIDIA GeForce RTX 3070, 8 GB VRAM |
| GPU (integrated) | Intel UHD Graphics 770 (not used for inference) |

All latency and memory numbers are reported against this machine.

### VRAM budget (8 GB)

| Consumer | Budget |
|---|---|
| LLM weights (7-8B at Q4_K_M, or 3-4B at Q8) | ~4.5-5 GB |
| KV cache (4-8K context) | ~0.5-1 GB |
| Embedding model (small, e.g. ~100-400M params) | ~0.3-0.5 GB, or run on CPU |
| Unity 2D client + Windows desktop | ~0.5-1 GB |
| Headroom | ~0.5 GB |

Implications:

- Ceiling is roughly a 7-8B model at 4-bit. Larger models spill to system RAM and miss the TTFT target.
- Keep prompt slices tight. Context length drives both KV cache size and TTFT.
- The 128 GB of system RAM covers the CPU fallback and the episodic store, not primary inference.

**[DECIDE]** model family and quantization level. Benchmark 2-3 candidates in week 1.

## 10. Ownership

| Stakeholder | Scope | Owner |
|---|---|---|
| 1. Game client & deterministic state loop | Movement, clock, inventory, quests, dialogue UI, character creation | **[TBD]** |
| 2. Relational state DB, ERD & validation | Authoritative tables, prompt slice builder, state-update validator | **[TBD]** |
| 3. Local LLM runtime & hybrid episodic memory | Quantized inference, retrieval scoring, summarization | **[TBD]** |
| 4. Benchmark, baselines, PM, CI/CD & test automation | Synthetic multi-session suite, baselines, latency/VRAM logging, playtest rubric, milestones, CI pipeline | Trevor O'Neil |

### 10.1 Assignments to decide

Team: Arash, Danny Lam, Max Sorin, Trevor O'Neil.

Trevor owns Stakeholder 4 (benchmark, baselines, PM, CI/CD, test automation). Everything else is open:

| Decision | Options | Decided |
|---|---|---|
| Stakeholder 1 owner (Game client) | Arash / Danny / Max | ☐ |
| Stakeholder 2 owner (State DB & validation) | Arash / Danny / Max | ☐ |
| Stakeholder 3 owner (LLM runtime & memory) | Arash / Danny / Max | ☐ |
| Follow-on doc owners (§11) | Any member | ☐ |
| Workbook chapter authors (§12.2) | Any member | ☐ |
| Draft report section authors | Any member | ☐ |

Rule of thumb: each person's design spec, chapters, and docs should line up with their stakeholder area. That keeps the individual specs non-overlapping and makes contributions easy to verify.

### 10.2 RACI (R = Responsible, A = Accountable, C = Consulted, I = Informed)

| Deliverable | Stakeholder 1 | Stakeholder 2 | Stakeholder 3 | Stakeholder 4 |
|---|---|---|---|---|
| Mini-GDD | R/A | C | C | C |
| ERD & data schema | C | R/A | C | I |
| TDD / LLM contract | C | C | R/A | C |
| Eval & benchmark plan | I | C | C | R/A |
| CI/CD pipeline | C | C | C | R/A |
| Milestone schedule | C | C | C | R/A |

## 11. Follow-On Documents

Owners for every doc, chapter, and stakeholder area are **to be decided by the team**. See §10.1.

| Doc | Path | Owner | Due | Feeds |
|---|---|---|---|---|
| Requirements (functional / non-functional, required / optional) | `docs/REQUIREMENTS.md` | **[TBD]** | Jan 7 | WB1 Ch. 2, Requirements rubric |
| Mini-GDD (story, towns, NPCs, classes) | `docs/GDD.md` | **[TBD]** | Jan 7 | WB1 Ch. 2 scope |
| ERD & data schema | `docs/ERD.md` | **[TBD]** | Jan 7 | WB1 Ch. 5, WB2 Ch. 6 |
| TDD / LLM contract | `docs/TDD.md` | **[TBD]** | Jan 7 | WB1 Ch. 5, WB2 Ch. 6 |
| Eval & benchmark plan | `docs/EVAL_PLAN.md` | **[TBD]** | Jan 7 | WB1 Ch. 3-4, WB2 Ch. 7 |
| Responsible AI, privacy & ethics | `docs/RESPONSIBLE_AI.md` | **[TBD]** | Jan 10 | WB1 Ch. 2 |
| Schedule: Gantt + PERT, both semesters | `docs/SCHEDULE.md` + GitHub Projects | **[TBD]** | Jan 10 | WB1 + WB2 Schedule rubric |
| Quick-start / README | `README.md` | **[TBD]** | Feb 4 | WB2 Ch. 6 |
| UML (class + sequence), UI wireframes | `docs/design/` | **[TBD]** | Feb 4 | WB2 Design rubric |
| Test plan (requirement-traced) | `docs/TEST_PLAN.md` | **[TBD]** | Feb 4 | WB2 Test Plan rubric |
| Individual Technical Design Specs | `docs/specs/<name>.md` | **[TBD]** | Feb 11 | Individual Design Spec |
| Contribution log | `docs/CONTRIBUTIONS.md` | **[TBD]** | Ongoing | Author Contribution Matrix, Peer Eval |
| soul.md template | `docs/templates/soul.md` | **[TBD]** | Jan 7 | WB2 Ch. 6 |

## 12. Course Deliverables (CMPE-295A)

The game is built so that every course deliverable falls out of work we are already doing. Charter sections and follow-on docs map directly onto workbook chapters.

### 12.1 Deliverable calendar

| Due | Deliverable | Type | Graded by | Points | Key build requirement |
|---|---|---|---|---|---|
| **Jan 14, 2027** | Workbook 1: Problem Framing, Literature, Data & Architecture (Ch. 1-5 + initial 8-9) | Group | Andy Xiao | 25 | Thin vertical slice (UI to DB) executed. Dev environment on every machine. |
| **Feb 11, 2027** | Workbook 2: System Design, Early Prototype & Baseline Results (Ch. 6-9 + revise 1-5) | Group | Andy Xiao | 30 | Working prototype beyond the slice. Baseline numbers. Handoff-quality test plan. |
| **Feb 11, 2027** | Individual Technical Design Specification | Individual | Dr. Kaikai Liu | 25 | Each member's subsystem has depth: diagrams, pseudocode, schemas, tests, early benchmarks. |
| **Feb 25, 2027** | Draft Project Report: First 2 Chapters | Group | Andy Xiao | 30 | Intro, related work, methodology. Publication quality, IEEE citations. |
| **Feb 25, 2027** | Individual Contribution & Peer Evaluation | Individual | Dr. Kaikai Liu | 15 | Verifiable commits, PRs, and authored chapters per member. |

**[TODO]** Add remaining 295A deliverables (presentations, final 295A report) and the 295B calendar once posted.

### 12.2 Workbook chapter map

| Workbook chapter | Source in this repo | Lead author |
|---|---|---|
| Ch. 1: Problem formulation, literature review, prior-art matrix | Charter §2, §3; expanded literature | **[TBD]** |
| Ch. 2: Justification, scope / non-goals, Responsible AI, S18-5 no-NDA | Charter §1, §4-6; `REQUIREMENTS.md`; `RESPONSIBLE_AI.md` | **[TBD]** |
| Ch. 3: Baselines and target metrics | Charter §2 baselines; `EVAL_PLAN.md` | **[TBD]** |
| Ch. 4: Dataset / benchmark strategy, dependencies, compute, deliverables | `EVAL_PLAN.md`; Charter §9 | **[TBD]** |
| Ch. 5: End-to-end architecture and trade-offs | Charter §8; `TDD.md`; `ERD.md` | **[TBD]** |
| Ch. 6: Algorithm / agent design, API, deployment, quick-start | `TDD.md`; `ERD.md`; `docs/design/`; `README.md` | **[TBD]** |
| Ch. 7: Testbed, eval protocol, baseline results, error analysis | `EVAL_PLAN.md`; harness results | **[TBD]** |
| Ch. 8: Implementation status, risk register | Commit history, screenshots; Charter §14 | **[TBD]** |
| Ch. 9: 295A milestones, 295B roadmap | Charter §13; `SCHEDULE.md` | **[TBD]** |
| Author Contribution Matrix | Charter §10; `CONTRIBUTIONS.md` | **[TBD]** |

### 12.3 Individual Design Specs (no overlap)

Each member writes the spec for their own stakeholder area. The workbook summarizes each subsystem in a paragraph and a diagram. The spec holds the depth. Nothing is copy-pasted between them.

| Member | Subsystem | Spec depth |
|---|---|---|
| Stakeholder 1 **[TBD]** | Game client & dialogue UI | Scene/state machine, dialogue UI flow, client-orchestrator API, scripted-baseline build flag, client tests |
| Stakeholder 2 **[TBD]** | State DB & validation | Full ERD, migration plan, prompt-slice builder algorithm, validation rule set, DB tests |
| Stakeholder 3 **[TBD]** | LLM runtime & episodic memory | Model/quant selection data, retrieval scoring formula, summarization trigger, prompt templates, inference benchmarks |
| Trevor O'Neil | Evaluation & benchmarking harness + CI | Synthetic session generator, baseline harness, metric definitions, grounding checker, statistical test design, CI pipeline |

### 12.4 Rubric-driven requirements

These are pulled from the grading rubrics. Each one is a hard requirement for the team.

**Workbook 1 (Jan 14)**
- **Implementation Plan (all 5 for full marks):** dev environment set up; tools installed for every member; simulation environment (headless harness) available; sample programs run (local LLM + Unity sample); one vertical slice from UI to database executed.
- **Requirements:** categorized as required / optional and functional / non-functional, with little ambiguity.
- **References:** almost all peer-reviewed. Game mods and products go in the prior-art matrix as SOTA systems, not as primary references.
- **State of the art:** cover current research (memory architectures, grounding, small-model inference), not only commercial tools.
- **Dependencies:** list every dependency that could halt the project (Unity license, model license, GPU, asset pack license, LLM runtime).
- **Schedule:** Gantt + PERT with dependencies for both semesters, at least 10 items, each assigned to a member.
- **Architecture:** argue why hybrid grounded memory beats traditional dialogue trees and naive LLM prompting.

**Workbook 2 (Feb 11)**
- **Design:** UML (class + sequence), UI wireframes, and ER diagram, detailed enough to carry 295B.
- **Test plan:** traces every requirement to a test. Detailed enough for a separate test team to execute.
- **Implementation:** features beyond the vertical slice are done (memory, validator, baselines).
- **Schedule:** updated and detailed enough that a new PM could take over.

**Draft Report (Feb 25)**
- IEEE citations. LaTeX research template via Overleaf **[DECIDE]**.
- Written fresh from the workbook. Zero plagiarism (Turnitin).
- Author Contribution Statement at the end.

**Peer Evaluation (Feb 25)**
- Every member commits under their own GitHub account.
- All changes land through PRs with the author's name.
- `CONTRIBUTIONS.md` is updated weekly with modules, PRs, and chapters authored.

## 13. Milestones

### 13.1 CMPE-295A (Spring 2027)

| Dates | Milestone | Exit criteria | Course gate |
|---|---|---|---|
| Dec 17 - Dec 23 | Charter signed off | Owners assigned. [DECIDE] items resolved. | |
| Dec 24 - Jan 3 | Foundations | Every member has Unity + local LLM running. Repo, CI, ERD v1, JSON contract v1. Model shortlist benchmarked on the RTX 3070. Literature collected. | WB1 Implementation Plan items 1-4 |
| Jan 4 - Jan 10 | Thin vertical slice | One NPC, one dialogue turn: Unity UI → orchestrator → LLM → validator → SQLite write. Requirements, Responsible AI, and schedule docs drafted. | WB1 Implementation Plan item 5 |
| Jan 11 - Jan 14 | **Workbook 1 submitted** | Ch. 1-5 + initial 8-9 complete. Reviewed by Andy Xiao. | **WB1 (Jan 14)** |
| Jan 15 - Jan 28 | Headless harness + baselines | CLI runs scripted multi-day sessions. Baselines 0-2 produce numbers. Latency/VRAM logging live. | WB2 Ch. 7 |
| Jan 29 - Feb 4 | Memory + validation v1 | Hybrid retrieval and validator running. UML, wireframes, test plan, README done. | WB2 Ch. 6 |
| Feb 5 - Feb 11 | **Workbook 2 + Design Specs submitted** | Early prototype results and error analysis. Each member's spec complete. | **WB2, Design Spec (Feb 11)** |
| Feb 12 - Feb 25 | **Draft Report + Peer Eval submitted** | Intro, related work, methodology in IEEE format. | **Draft Report, Peer Eval (Feb 25)** |
| Feb 26 - end of 295A | Town 1 vertical slice | Town 1 playable end to end. Full synthetic benchmark vs. baselines. Pilot playtest. | 295A final deliverables **[TBD]** |

### 13.2 CMPE-295B (Fall 2027, coarse)

| Phase | Milestone |
|---|---|
| Early | Human A/B playtest study (pending human-subjects review, see §14) |
| Mid | Stretch content: Towns 2+, bring-your-own-AI |
| Late | Final report, expo demo, results write-up |

## 14. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| TTFT misses target on reference GPU | Core metric fails | Lock model/quant early; benchmark in week 1 |
| 8 GB VRAM shared by LLM, embeddings, and Unity | OOM or spill to RAM | Run embeddings on CPU; cap context; log VRAM every turn |
| Two LLM calls per turn doubles latency | Pacing breaks | Single structured JSON call; stream NPC line first |
| LLM emits invalid JSON | Turn fails | Grammar-constrained decoding; retry with fallback line |
| Free-text input corrupts state | Grounding fails | All updates go through the validator |
| Content scope (5 towns) starves research work | Weak eval | Town 1 first; towns 2-5 are stretch |
| Scripted baseline needs hand-written dialogue for every NPC | Content load on Stakeholder 1 | Limit Baseline 0 to Town 1; reuse quest flow; short line sets per NPC |
| Vertical slice (UI to DB) not done by Jan 14 | Lose WB1 Implementation Plan points | Thinnest possible slice: one NPC, one turn, hardcoded scene |
| Holiday break overlaps Foundations phase | Schedule slip before WB1 | Agree availability now; async standups over break |
| Human playtests require human-subjects (IRB) review | A/B study blocked or delayed | Ask Andy Xiao early; submit to SJSU IRB in 295A if needed |
| References skew to mods and websites | Lose literature and reference points | Peer-reviewed sources first; mods only in the prior-art matrix |
| Uneven commit history | Weak peer-eval evidence | Own GitHub accounts, PR-only workflow, weekly `CONTRIBUTIONS.md` |
| Unity ↔ LLM integration friction | Schedule slip | Headless harness lets Stakeholders 2-4 proceed without the client |

## 15. Open Questions

1. ~~GPU and VRAM on the reference machine?~~ Resolved: RTX 3070, 8 GB.
2. Stakeholder 1-3 owners, doc owners, and chapter authors? (§10.1)
3. One LLM call per turn or two?
4. Orchestrator in C# or a Python sidecar?
5. Main storyline and the 5 town themes?
6. Final stat list for character creation?
7. Is combat in scope for the boss, or is the boss resolved through dialogue?
8. Word template or LaTeX for the draft report?
9. Do human playtests need SJSU IRB approval?
10. Remaining 295A deliverables and end date?

## 16. Sign-Off

| Name | Role | Approved | Date |
|---|---|---|---|
| Max Sorin | [TBD] | ☐ | |
| Trevor O'Neil | PM | ☐ | |
| Danny Lam | [TBD] | ☐ | |
| Arash | [TBD] | ☐ | |
| Andy Xiao | Advisor | ☐ | |
