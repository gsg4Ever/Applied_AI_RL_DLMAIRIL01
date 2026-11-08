# Draft 8 — verification against Silver et al. (2016)

**Checked source:** Silver, D., et al. (2016), *Mastering the game of Go with deep neural networks and tree search*, *Nature*, 529, 484–489, DOI 10.1038/nature16961. The available 20-page PDF contains main article pages 484–489 followed by Methods and Extended Data Tables 1–11. The extra PDF pages are **not** numbered 490 onward in the journal.

**Result:** Draft 8's central explanation is well supported, but several important details required correction. The accompanying revised document is a **primary-source-checked working draft**, not a cleared final submission.

## Material corrections made

| Draft location | Finding | Direct evidence | Corrected treatment |
|---|---|---|---|
| §3.1 supervised policy | The 57.0% figure can be confused with the network actually used in the match | p. 485, Extended Data Table 3: 192-filter, one-orientation model = 55.4% test; 256-filter, 8-symmetry model = 57.0% | Separate match architecture from best reported accuracy; preserve qualified speed–accuracy explanation |
| §3.1 policy datasets; Tab. 1 | KGS and Tygem are separate corpora | Methods “Policy network: classification”: 29.4 M KGS positions; “Rollout policy”: ≈8 M Tygem positions | Distinguish datasets in prose and table; specify rollout model is linear, not deep |
| §3.2 RL update | Equation 2 represents simplified main-text update; full implementation used a baseline | p. 485 vs. Methods “Policy network: reinforcement learning” | Explain variance-reduction baseline (zero initially, value prediction in second pass), avoiding implication of identical formulas |
| §3.2 Pachi figure | Different experimental Pachi configurations could be conflated | p. 485: 100,000 simulations for direct RL comparison; Extended Data Table 6: 400,000 in five-second tournament | Explicitly distinguish experiments |
| §3.3 value examples | The one-position-per-game dataset involved deliberate diversification | p. 486; Methods “Value network: regression”: SL prefix, random legal move, RL continuation | Correct procedural explanation and qualify causal interpretation of MSE reduction |
| §3.3 efficiency | 15,000× is about value inference vs stronger-policy rollouts, not total AlphaGo speed | p. 486 | Limit the efficiency claim to the reported evaluation comparison |
| §3.4 ablations | “Value-only” still contains tree search | p. 488; Extended Data Tables 7 and 9 | Clarify leaf evaluation and the controlled setting |
| §3.4 hardware | Comparisons involve different hardware/time protocols | pp. 487–488; Methods “Evaluation”; Extended Data Tables 6 and 8 | Separate five-second computer tournament from longer human match |
| Cover | Student name was incorrect | User's correction | Set **Gökhan Sen** |

## Verification boundaries

- The checked 2016 PDF **does directly substantiate** the policy/value/rollout training stages; search P, N, Q statistics; leaf value/rollout mixing; five-second tournament; Fan Hui 5–0; and original hardware configurations.
- The 2016 paper **does not establish** results for AlphaGo Zero in 2017. Sections 4–5, including Zero Elo ratings and architecture comparisons, still depend on *Silver et al. (2017)* and other cited sources, not the newly supplied PDF.
- Rosin (2011) Section 2 still requires direct inspection if retained as its own scholarly citation. The 2016 paper identifies Rosin as reference 48 and describes a PUCT-style method, but that is not direct verification of a specific section in Rosin.
- The Figure 1 insertion point is intentionally retained. Insert the diagram you independently rebuild. The text “Own representation” is appropriate only when it is accurate and the source content is acknowledged.
- The text presently includes a candid AI-assistance statement in Appendix A. Check the separate applicable IU AI policy to decide the required disclosure and permitted scope; changes in file properties are not a substitute.
- Complete the matriculation number, tutor and submission-date fields, and refresh the automatic TOC after replacing the diagram. A longer Chapter 3 has caused the main body to extend to 14 numbered pages in the current PDF; that is still within IU's 12–15-page master's written-assignment rule, but final pagination must be checked after inserting the figure.

## Grade-oriented recommendation

The most valuable improvement from the new primary source is **factual differentiation of architectural configurations, datasets, and experiment designs**. It prevents an assessor from discovering that values valid elsewhere in the paper were presented as though they described the match system or the same comparison. More cosmetic revisions would add less value at this stage.

Before submission: independently verify the revised claims against the indicated original pages, rebuild the figure, verify Zero against its original 2017 paper, resolve IU's AI policy, and perform one final layout/source audit. No grade can responsibly be guaranteed.
