# REA for historical game research

Fork assessment, 16 December 2026 · [REA 7.0.0 source](https://github.com/diegoami/rea/tree/051f4f5f2a6f66ebd53a8729994c55b5d3b1f1a2)

**Keep the existing tools for bounded questions.** A persistent REA session
is most attractive when a researcher needs many related queries against an
already analyzed program. Only RT3 has a game-specific comparison here.
The other recommendations reflect the projects' existing tools and evidence.

## What the RT3 pilot changed

The [RT3 report](https://github.com/diegoami/rt3engine/blob/main/docs/rea-pilot-267.md)
tested two fresh GLM-5.3 Low sessions on the same destination lookup.
Each had 24 calls and 12 minutes. The initial expectation that REA would
reduce total agent effort did not hold for this task.

| Workflow | Wall time | Local CPU | Sampled peak RSS | Calls | Reported prompt + output tokens |
| --- | ---: | ---: | ---: | ---: | ---: |
| Headless scripts on project copy | 85.95 s | 66.67 s | 669 MiB | 8 | 101,965 |
| Persistent REA with fresh import | 169.04 s | 162.60 s | 1,511 MiB | 19 | 568,887 |

Both recovered the signed index, null branch and 51-byte stride. Both
missed the reader and writer. REA's agent also misidentified the records.
The analysis databases differed, so the numbers cannot isolate the effect
of the interface or predict another model's performance.

The repeated cross-reference control tells a different story. A warm REA
query took 5–8 ms against 3.63–3.99 s per headless invocation. First query
after binding took 82 s with a fresh import and 7.11 s on the project copy.
The [independent replication](https://github.com/diegoami/rt3engine/blob/main/docs/rea-pilot-267-replication.md)
used a synthetic target and could not measure agent tokens. It supports
the workflow distinction without independently verifying RT3 mechanics.

## Choosing the workflow

| Project | Where REA could help | Evidence to keep |
| --- | --- | --- |
| [RT3Engine](https://github.com/diegoami/rt3engine/issues/140) | Follow related train record accesses across many functions. | Headless scripts for single questions. Controlled saves and the Windows companion for behavioral checks. |
| [ToTEngine](https://github.com/diegoami/totengine/blob/main/docs/import-phase-boundaries.md) | Follow callers and state dependencies around research accumulation at `0x4a1ebf` or the civ-loop guard at `0x474b62`. | Original executable listings, bounded execution and scenario experiments. |
| [Imperial Conquest 2](https://github.com/diegoami/imperial-conquest-2-research/blob/main/docs/decompilation-plan.md) | Start at recovered Delphi handlers such as `TBattleMap.StartBattle` and trace unresolved formulas. | Delphi metadata, named methods, controlled observations and the bot's turn-by-turn saves. |
| One-Nil and Goal2 | Independently inspect disputed DOS routines, address mappings and references. | Pinned listings, segment maps, annotations and differential tests for the engine ports. |
| [GLSMAC](https://github.com/diegoami/glsmac) | Investigate a specific discrepancy with the original Alpha Centauri executable. | Source and gameplay tests for ordinary development. |
| Isle Wars and Isle Wars Pro | Inspect resident real-mode DOS code where applicable. | The Pro edition's Director and Lingo tooling. |
| OTClient, Forgotten Server, Angband, Borg and original game demos | Limited benefit unless a question depends on a shipped binary. | Source, tests, replay and simulation tools. |

For a shared game-archaeology workflow, keep the target digest, tool versions,
address convention, source of each annotation and unresolved questions with
each finding. Preserve original artifacts privately. A decompiler's output
alone cannot confirm what happens in a running game.

## What this REA version already supports

- [Ghidra setup](../docs/getting-started/installation.md) covers read-only reuse
  of an expanded project via `REA_GHIDRA_PROJECT_PATH` and optional
  `REA_GHIDRA_PROGRAM_NAME`. Check program identity and annotation visibility
  on a private copy. A fresh import may lack the researcher's prior work.
- Fresh imports accept `REA_GHIDRA_SEED_FILE` for function, code and label
  entries. These identify starting points. They do not encode the projects'
  full segment maps, procedure extents or per-segment register assumptions.
- [Native investigation](../docs/guides/native/native-investigation.md) covers
  callers, references, instruction searches and value flow. Follow important
  claims back to instructions, especially around unresolved calls and aliases.
- [DOS support](../docs/providers/ghidra-dos.md) includes MZ loading, explicit
  COM selection and relocation checks. A verified loaded image establishes
  mapping and byte facts. Branch destinations and function boundaries need
  separate checks. Runtime-loaded overlays remain outside the resident image.

## DOS findings worth checking against Ghidra 12.2

[GoalSetup](https://github.com/diegoami/goal2-archaeology/blob/774473eb27aae022c65614cdd22120c56555b670/tools/static/ghidra/GoalSetup.java)
and [OnilSetup](https://github.com/diegoami/onenil-archaeology/blob/99c4dc15320b3a14416ae9c84766ea88eee2046d/tools/static/ghidra/OnilSetup.java)
document two 12.1.4 concerns. The scripts align analysis segments to 64 KiB
boundaries for relative control flow and restore leading bytes reassigned
by the MZ loader. They also adjust relocations, establish register context
and seed routines. Comparing only the final decompilation mixes these effects.

The following are **expected listing coordinates**, calculated from the
projects' recorded near calls. For a three-byte E8 call, keep CS and compute
`(IP + 3 + signed displacement) mod 65536`. A linear 64 KiB crossing and
an IP wrap are distinct conditions. Translate via each run's segment map
before comparing a Ghidra destination. Preserve aliases and unmapped cases.

| Project | Ordinary call | Linear boundary crossing | IP wrap | Historical segment repair |
| --- | --- | --- | --- | --- |
| [Goal2 listing](https://github.com/diegoami/goal2-archaeology/tree/774473eb27aae022c65614cdd22120c56555b670/static/goal-exe/code) | `000E:054B → 045D` | `0791:2581 → A260` | `1771:9810 → 10E7` | [7 bytes at 2138:0000](https://github.com/diegoami/goal2-archaeology/blob/774473eb27aae022c65614cdd22120c56555b670/static/goal-exe/decompiled/README.md) |
| [One-Nil listing](https://github.com/diegoami/onenil-archaeology/tree/99c4dc15320b3a14416ae9c84766ea88eee2046d/static/1-0-exe/code) | `0006:05F3 → 0540` | `0AB9:14EF → 8973` | `0AB9:15ED → B6BD` | [5 bytes at 2316:0000](https://github.com/diegoami/onenil-archaeology/blob/99c4dc15320b3a14416ae9c84766ea88eee2046d/static/1-0-exe/decompiled/README.md) |

These are candidate regression cases. No Ghidra 12.2 DOS run or REA defect
is established here. An import-time block split, a decoder destination,
a missing instruction and a missing function are separate observations.
A discrepancy reproduced in plain Ghidra needs attribution there before
drawing conclusions about REA.
