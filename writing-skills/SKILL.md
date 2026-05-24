---
name: research-paper-writing
description: Improve academic paper writing quality for ML/CV/NLP-style papers with reviewer-facing structure, precise claim-evidence alignment, and section-level argument control. Use when drafting or revising Abstract, Introduction, Related Work, Method, Experiments, Conclusion, figures/tables, or a pre-submission self-review.
---
# Research Paper Writing

Use this skill when the task is not merely grammar polishing, but making a research paper easier to believe.

The central object is the **paper argument**:

$$
\text{task} \rightarrow \text{technical challenge} \rightarrow \text{insight} \rightarrow \text{method} \rightarrow \text{evidence}.
$$

A strong revision makes each arrow explicit. A weak revision improves sentences while leaving the logical burden hidden.

## Operating Stance

- Treat the reader as a skeptical reviewer, not as someone already convinced by the idea.
- Preserve technical precision over rhetorical smoothness. If a claim is unsupported, weaken it, qualify it, or mark the missing evidence.
- Prefer mechanism over praise: explain *why* the method should work, *where* prior methods fail, and *which evidence* isolates the effect.
- Keep terminology stable. Do not alternate between names for the same object unless the distinction is mathematically or experimentally meaningful.
- Make every major noun self-contained before reusing it: task, setting, module, representation, baseline, metric, dataset, and failure mode.
- Use figures, tables, and equations as part of the argument, not as decoration.

## Core Workflow

1. Recover the paper story before editing prose.
   - What task is solved?
   - What failure mode matters?
   - What technical reason causes that failure?
   - What insight or design resolves it?
   - Which results actually support the claim?
2. Load only the relevant section guide from `references/`.
3. Build a compact section outline before drafting.
4. Rewrite paragraph-by-paragraph. Each paragraph should have one role and one message.
5. Reverse-outline the section after drafting:
   - thesis of the section,
   - topic sentence of each paragraph,
   - evidence or mechanism supporting that topic sentence,
   - relation to the paper contribution.
6. Check every major claim, especially in Abstract and Introduction, against available evidence.
7. Run adversarial review with `references/paper-review.md` before finalizing.

## Paragraph Standard

A paragraph is acceptable only if a reader can answer these questions without guessing:

1. **Message:** What is the single claim or function of this paragraph?
2. **Context:** Which task, method, module, or failure mode is this paragraph about?
3. **Mechanism:** Why does the stated limitation, design, or result occur?
4. **Evidence:** Is the claim supported by experiments, derivation, citation, or explicit assumption?
5. **Transition:** Does the next sentence follow by cause, contrast, refinement, consequence, or example?

If the paragraph fails the test, do not merely smooth the language. Split it, move it, define the missing object, or remove the unsupported claim.

## Section Guides

Load only the guide needed for the current edit target:

| Section / task | Reference |
|---|---|
| Abstract | `references/abstract.md` |
| Introduction | `references/introduction.md` |
| Related Work | `references/related-work.md` |
| Method | `references/method.md` |
| Experiments | `references/experiments.md` |
| Conclusion | `references/conclusion.md` |
| Paper review | `references/paper-review.md` |
| Paragraph flow | `references/does-my-writing-flow-source.md` |
| Example bank | `references/examples/index.md` |

## Section-Level Constraints

### Abstract

The abstract must expose the full argument in compressed form:

$$
\text{task} \rightarrow \text{challenge} \rightarrow \text{insight/contribution} \rightarrow \text{advantage} \rightarrow \text{result}.
$$

Do not spend abstract space on implementation detail unless the detail is itself the contribution. Any performance or generality claim must be supported by reported results.

### Introduction

The introduction should create necessity, not merely background.

- Start from the task and target requirement.
- Lead prior work toward the exact failure mode this paper solves.
- State the technical reason for the failure, not only the symptom.
- Introduce the method through the resolving insight.
- End with contributions and evidence that match the actual experiments.

Avoid the pattern "naive baseline -> our simple improvement" unless the paper's contribution is genuinely a minimal correction. That pattern makes the idea look predictable and usually weakens reviewer perception.

### Method

Each module needs three parts:

1. **Motivation:** what problem forces this module to exist?
2. **Design:** what representation, network, objective, or algorithm is used?
3. **Technical advantage:** why should this design improve the target behavior?

Write the forward process in execution order:

$$
\text{input} \rightarrow \text{intermediate representation} \rightarrow \text{module operation} \rightarrow \text{output/use}.
$$

If the method includes an objective, define the variables, optimization target, and expectation distribution explicitly. Distinguish model parameters, latent variables, data distributions, and empirical estimates.

### Experiments

Experiments must answer reviewer objections, not just report scores.

- Main comparison: does the method improve the target metric under fair baselines?
- Ablation: which component causes the improvement?
- Robustness/generalization: does the effect survive across datasets, settings, or failure cases?
- Cost/complexity: what does the method pay in compute, memory, annotation, latency, or tuning?

If a result is marginal, say so and avoid overstating the claim.

## Claim-Evidence Discipline

Every major claim should be representable as:

```text
Claim: <technical or empirical claim>
Evidence: <table/figure/derivation/citation>
Status: supported | needs evidence | too strong
Revision: <keep | qualify | remove | add experiment>
```

Unsupported claims are not "writing issues"; they are paper risks.

## Output Contract

When asked to draft or rewrite a section, return:

1. A compact outline with paragraph roles.
2. Revised paragraphs.
3. A claim-evidence map for the major claims.
4. A short self-review covering clarity, flow, terminology consistency, unsupported claims, and missing evidence.

When the user is still thinking through the paper, do not jump straight to polished prose. First ask for the current thesis, contribution, experimental evidence, or the specific paragraph that feels weak.
