# Draft 9 — verification against Silver et al. (2017)

**Working document:** `AlphaGo_Task1_Draft9_2017_Verified_Revision.docx`  
**Author listed:** Gökhan Sen  
**Basis:** Draft 8 (already checked against Silver et al., 2016) and the 18-page published Nature PDF of Silver et al. (2017), including Methods and Extended Data.

## Main corrections

1. **Citation locators:** Replaced the obsolete accepted-manuscript page references for Silver et al. (2017) with published journal page references (354–359) or the named Methods sections. Removed the explanatory note in the bibliography that pointed to a separate accepted manuscript. Corrected the source notes for Fig. 1 and both comparative tables. Journal pages do not cover the appended Methods: those are identified by section title instead.
2. **AlphaGo Zero input:** Clarified the 17-plane input as eight board states for each side (16 planes), plus a colour-to-move plane; the paper uses current and seven previous time steps. The exact legal state and transition function are supplied by the game environment (2017 Methods, “Neural network architecture” and “Domain knowledge”).
3. **Two separate Zero experiments:** Distinguished 20-block/three-day/4.9-million-self-play-games from 40-block/40-day/29-million-games (2017 pp. 355–356 and 358). These are not interchangeable.
4. **Network target and training:** Verified the joint outputs (policy, value), the search-visit distribution and terminal game result as supervision, and the combined loss (2017 pp. 354–355). Kept the distinction between network learning and decision-time tree backup.
5. **Search and checkpoint selection:** Clarified 1,600 search simulations per self-play move, and the promotion test using 400 evaluation games and a greater-than-55% win rate (2017 Methods, “Self-play training pipeline”).
6. **Supervised comparator:** Added the 60.4% KGS test accuracy and 54.3% GoKifu professional-game validation accuracy for the human-trained comparator. These are different test domains. The compared supervised experiment also downweights the value-loss term and uses different targets; it is therefore not a perfect one-variable ablation (2017 p. 356, Methods “Supervised learning,” Extended Data Table 1).
7. **Inference-time search:** Preserved the tournament comparison of raw network (3,055 Elo) versus searched agent (5,185 Elo), while distinguishing its meaning from the effect of search during training (2017 p. 358 and Methods “Evaluation”).
8. **Interpretation of ‘without human knowledge’:** Explicitly noted retained game rules, legal moves, scoring, symmetry assumptions and engineered search architecture (2017 Methods, “Domain knowledge”).
9. **Word formatting:** Re-rendered and corrected the table of contents to match the new pages. There are 20 PDF pages overall. The main text starts at printed page 1 and the reference list begins at printed page 16; accordingly the introduction through conclusion occupies printed pages 1–15, the top of IU's master-assignment range.

## Verified headline evidence

- Silver et al. (2017), p. 356: the three-day system defeats AlphaGo Lee 100–0 after 72 hours, in a two-hour control match; AlphaGo Lee had a distributed inference deployment.
- Silver et al. (2017), pp. 356–357, Fig. 4: fixed-data comparison of separate versus dual-head, convolutional versus residual architectures. The authors report gains of more than 600 Elo for the residual design and around 600 further Elo for the joint representation in that experiment. These effects concern **that fixed-data comparison**, not an isolated causal explanation of all performance gains in the historical system progression.
- Silver et al. (2017), p. 358: 40-day system 5,185 Elo; Master 4,858; Lee 3,739; Fan 3,144; raw Zero policy 3,055. Head-to-head Zero vs Master 89–11 with two-hour time controls, distinct from the five-second tournament.
- Silver et al. (2017), Methods “AlphaGo versions”: Fan, Lee, Master and Zero differ along several dimensions; Master shares major Zero algorithms but retains human-data initialisation and feature/rollout components.

## Remaining blockers before submission

1. **Figure 1 is not yet inserted.** The text still includes a clearly marked insertion point for a figure independently drawn and checked by Gökhan Sen. The caption is only appropriate as “Own representation” once that work has actually been done.
2. **Cover details** (matriculation number, tutor if known, submission date) remain placeholders.
3. **IU's separate AI-tool policy has not been provided.** Appendix A is a factual working disclosure of substantial assistance, not a determination that this workflow is permitted. The author must check the current IU rule and independent-work pledge before submission, and independently confirm the final text and references.
4. **Rosin (2011), Section 2**, remains unverified from the full original Rosin publication, as already noted in prior reviews; the Silver papers' citations to Rosin corroborate its bibliographic identity but not every page-specific claim.
5. **Not every external reference** (e.g., Tian, Wang, Sutton & Barto) was re-audited in this 2017 pass. Earlier audits and the author's independent verification remain important.
6. **Page-count headroom:** The current main text reaches 15 pages. Inserting Figure 1 may push material beyond the specified 12–15 pages. Reflow and shorten selectively if necessary.

## Final editorial judgment

The most valuable improvement from adding the 2017 Nature source is stronger experimental interpretation and source precision, not more prose. The central thesis is now supported by a detailed distinction between architecture ablations, training-source comparisons, head-to-head match results, and the marginal effect of search at inference time. The next step should be the user's independent scientific review and completed Figure 1, followed by one final rendered-layout and academic-integrity check. A grade of 1.0–1.7 cannot be guaranteed or inferred from these revisions alone.
