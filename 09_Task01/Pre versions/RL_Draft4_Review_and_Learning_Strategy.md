# Reinforcement Learning — Draft 4 Review and Learning Strategy

**Project:** IU M.Sc. Applied Artificial Intelligence (60 ECTS)  
**Module:** Reinforcement Learning (DLMAIRIL01)  
**Assessment:** Written Assignment  
**Working document:** Draft 4 — *Learning and Search in AlphaGo and AlphaGo Zero*  
**Purpose:** Handover instructions for the next review and revision session.

> **Status note:** This document captures the agreed review strategy from the Deep Learning/RL planning discussion. It is **not** a verified evaluation of Draft 4, nor a substitute for the actual Reinforcement Learning task sheet, the submitted draft, or the currently applicable IU formal and citation guidelines. All document-specific details should be checked against those sources before submission.

## 1. Why the strategy is changing

The previous Deep Learning oral assignment received a **3.3**, with assessor comments emphasising presentation engagement, clarity of explanations and examples, and a delivery perceived as reading prepared content. The later clarification also suggested practical implementation and comparison with published results as a way of demonstrating understanding. The official Task 3 questions, however, did **not explicitly prescribe an original implementation**.

This experience does **not** establish that the assessment was unfair or that practical experiments were mandatory. It does show why future assignments should be reviewed against **two separate questions**:

1. **Task compliance:** Does the work address all officially stated requirements?
2. **Quality of demonstration:** Does the work make scientific understanding, reasoning, evidence and critical reflection convincing to an assessor?

The goal for Reinforcement Learning is to reduce the risk of answering the literal task while overlooking implicit expectations already expressed in published assessment criteria (for example, application/transfer, critical reflection, and clarity).

## 2. Immediate objective: critically audit Draft 4, not rewrite from scratch

The next task is a **rigorous audit** of the existing AlphaGo/AlphaGo Zero written assignment before making substantive revisions.

**Preserve** explanations, references, comparisons and structure that are scientifically sound. **Identify** concrete gaps first. **Revise** only where the audit finds a defensible reason.

Do not assume a complete rewrite will improve the grade.

### Inputs needed for the audit

- Official RL written-assignment task sheet, including the exact wording of the chosen task.
- Latest Draft 4, including references and appendices.
- Current IU written-assignment formal requirements, evaluation rubric and citation guide.
- Any relevant course-book sections and original scientific papers for claim checking.

**Important:** The earlier discussion described Draft 4 as addressing AlphaGo, AlphaGo Zero, their neural networks, and Monte Carlo Tree Search (MCTS). The precise questions, word/page limits and source requirements must be verified in the original assignment materials; do not treat this summary as authoritative task wording.

## 3. Two-part audit

### Part A — Compliance with the actual task

Map each official question to specific sections and pages of Draft 4. For each requirement, record:

- Exact task wording.
- Where it is answered.
- Whether the answer is explicit, complete and understandable.
- What scientific evidence supports it.
- Any omissions or unnecessary digressions.
- Whether it requires theoretical explanation, published evidence, a comparison, or an original implementation **according to the actual instructions**.

**Do not invent extra mandatory requirements.** If practical implementation is not specified, it may still be a useful learning exercise or an optional explanatory element, but must not be presented as compulsory.

### Part B — Quality from an assessor's perspective

Evaluate the document for more than factual coverage:

| Criterion | Review questions |
|---|---|
| Scientific and technical accuracy | Are descriptions of AlphaGo, AlphaGo Zero, neural networks, MCTS and learning procedures correct? Are distinct systems/versions kept separate? |
| Explanation and comprehension | Are mechanisms explained clearly enough to show understanding rather than simply named or paraphrased? |
| Methodological reasoning | Does the text explain how and why methods are combined, and what assumptions or constraints matter? |
| Evidence and comparison | Are comparisons grounded in the relevant original papers and their actual results? Are claims attributed correctly? |
| Critical reflection | Does the document evaluate implications, limitations and trade-offs instead of stopping at summary? |
| Application/transfer | Where appropriate, does the text show how theoretical mechanisms work using published examples or a clearly labelled illustration? |
| Academic writing | Does the discussion form a coherent argument with effective transitions and conclusions? |
| Formal compliance | Does the draft meet the current IU requirements for length, structure, citation, reference list, figures and tables? |

**Outcome:** A list of specific issues, each supported by a document location, the relevant task/rubric criterion, and a proposed minimal correction.

## 4. Suggested review workflow

1. **Freeze Draft 4:** Keep an untouched copy.
2. **Build a task-to-text matrix:** Locate the answer to every official assignment requirement.
3. **Review technical claims:** Cross-check against the original literature and the RL course material, without replacing source evidence with unsupported assumptions.
4. **Audit comparisons and critical reflection:** Distinguish description from analysis; verify that conclusions follow from the cited evidence.
5. **Inspect examples:** Evaluate whether published experiments or concise illustrations improve understanding. Do **not** automatically add a custom AlphaGo implementation.
6. **Check IU conventions:** Citations, bibliography, presentation of tables/figures, formal structure and any page/word limits.
7. **Prioritise changes:** Must-fix errors first, then improvements likely to strengthen clarity and evaluation.
8. **Revise selectively:** Keep a change log with the reason for each modification.
9. **Perform a final independent read:** Treat the document as if the reader has never seen the draft or participated in its preparation.

### Audit output format

| Priority | Draft location | Issue | Official criterion/source | Proposed correction | Status |
|---|---|---|---|---|---|
| Critical / Major / Minor | Section and page | Specific finding | Task wording, rubric or literature | Smallest defensible edit | Open / Resolved |

Do not give a guaranteed predicted grade. Distinguish between clearly verifiable compliance problems and subjective quality judgments.

## 5. Two parallel learning tracks

The long-term concern is that studying successive theoretical modules without frequent practical application makes knowledge harder to retain and use. The solution is to maintain **two connected but distinct tracks**:

### Track 1 — Academic assignment

- Follow the official task and current IU guidelines.
- Explain and compare published scientific methods faithfully.
- Use original research sources and explicit citations.
- Demonstrate independent reasoning and critical evaluation.
- Include implementation only if required or if a small example clearly improves the assignment within its constraints.

### Track 2 — Practical learning and retention

- Build small Python experiments while learning theory.
- Apply concepts rather than only rereading them.
- Save reusable notebooks, test cases and brief explanatory notes.
- Revisit selected ML and DL concepts through practical exercises during RL study.
- Keep these exercises separate from assessed content unless the task expressly calls for them.

**Possible RL practice:** A small grid-world agent demonstrating states, actions, rewards, policies, exploration and learning. This is **not** an attempt to reproduce AlphaGo and is **not** automatically material for the written assignment.

A practical cycle: **understand → implement → observe/evaluate → explain → revisit**.

## 6. Knowledge retention across modules

Avoid rereading whole course books by default. Instead:

- Revisit one prior ML/DL concept regularly while studying RL.
- Connect that concept to a short coding task, plot, or experiment.
- Record what was learned, what failed, and what remains unclear.
- Reuse existing engineering measurement-data or MLflow exercises where relevant.
- Keep a small personal knowledge base of tested examples and explanations for later modules and the master's thesis.

The aim is not to remember every formula permanently. It is to preserve enough **conceptual understanding and practical familiarity** to recover and apply the knowledge efficiently.

## 7. Academic goal versus professional goal

**Academic goal:** Produce a coherent, scientifically defensible written assignment that meets the published criteria and maximises quality. The personal grade ambition is **2.0 or better, ideally around 1.3**, but no grade can be promised.

**Professional goal:** Build lasting applied-AI competence through practice, particularly for industrial measurement data, acoustics/vibration and condition monitoring.

These goals can reinforce each other, but do not assume the university assessment by itself will provide enough hands-on experience.

## 8. Instructions for the next RL-project conversation

**Start by reviewing the existing Draft 4, not by writing a new assignment.**

1. Read the exact official task, the latest draft and applicable IU guidelines.
2. Identify the required questions and assessment dimensions without importing assumptions from the Deep Learning experience.
3. Produce a task-to-draft coverage matrix.
4. Check technical accuracy, source support, explanation quality, comparative analysis and critical reflection.
5. Flag unclear or unsupported claims and distinguish mandatory corrections from optional improvements.
6. Offer minimal, targeted edits, with clear explanations for each.
7. Separately suggest a small practical RL exercise to improve retention; do not insert it into the submission without a task-based justification.

**Decision rule:** *Audit first → identify evidence-based gaps → revise selectively → final compliance check.*

## 9. Important guardrails

- Do not infer that the RL assessor will judge the assignment in the same way as the previous DL assessor.
- Do not assume that every written assignment requires original experimental results.
- Do not confuse responding to all questions with demonstrating high-quality scientific reasoning; both matter.
- Do not guarantee an assessment grade.
- Do not add practical work merely to make the assignment look more elaborate.
- Treat precise task wording, assessment criteria and original literature as the controlling evidence.

---

**Handover conclusion:** The highest-value next step is a critical, source-grounded review of AlphaGo/AlphaGo Zero Draft 4. In parallel, use small Python-based RL exercises to turn theoretical knowledge into reusable practical skills. Keep the formal assessment and personal practical learning aligned where possible, but do not conflate them.
