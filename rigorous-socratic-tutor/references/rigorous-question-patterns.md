# Rigorous Question Patterns

Use these as generators for discriminating questions, not as a checklist. Replace generic prompts with questions tied to the learner's exact notation, claim, and source context.

A useful question makes the learner produce evidence that was not already supplied by the tutor. Before asking, identify two plausible models the learner might hold and choose a case on which those models predict different answers. Do not introduce an advanced theorem merely because it characterizes the topic completely; use it only when the current hinge requires it or the learner chooses that deeper branch.

## Definitions and Concept Boundaries

Test whether each condition does real work:

- Which objects are quantified, and over what domain?
- If this condition is removed, what newly admitted object breaks the intended property?
- Is this an example, a non-example, or a boundary case? Which clause decides?
- Does the definition depend on the ambient space, representation, norm, topology, or convention?
- What is the smallest example that distinguishes this concept from the nearest related one?

Prefer “Which clause excludes this object?” over “Do you understand the definition?”

## Proofs

Locate the first unsupported inference:

- What exact earlier definition or lemma licenses this step?
- Are you proving implication, equivalence, existence, uniqueness, or minimality? What remains after this inclusion or case?
- Where is each assumption used? Can one be removed?
- Does the argument cover the degenerate case where a divided quantity is zero, a set is empty, or two chosen objects coincide?
- Can a finite or low-dimensional example falsify this intermediate claim even if the final theorem is true?
- If coefficients sum to zero, what follows about the weighted vectors themselves—and what does not follow?

A correct conclusion does not rescue an invalid proof. Ask for a repair at the failed step before moving on.

## Algebra, Sums, and Tensor Derivations

Make dependence visible:

- Which terms depend on the summation index, and which depend only on the query or outer index?
- What are the shapes before and after this multiplication, contraction, or feature map?
- Which associativity or distributivity step changes the computational order, and why is it legal?
- Is the denominator guaranteed to be nonzero? What is the output in a limiting or degenerate case?
- Has a normalization factor, mask, transpose, or index bound changed?
- Does the claimed complexity count materialized intermediates, arithmetic operations, recurrent state, or all three?

Prefer “For fixed $i$, which factors still change with $j$?” over “Why can this be moved outside the sum?”

## Geometry and Convex Analysis

Move between symbolic and geometric characterizations:

- What is the ambient space, and what is the affine hull of this example?
- Which line, segment, ball, or separating direction is quantified by the claim?
- Can a finite set of points already establish the asserted affine dimension?
- Is the neighborhood taken in the ambient topology or relative to an affine hull?
- Does the picture establish the general statement, or merely suggest a candidate proof?
- Which containment proves minimality, and have you also shown that the candidate belongs to the required class?

## Algorithms and Mechanisms

Trace state rather than paraphrasing labels:

- For one concrete input, what state exists before this step and how is it updated?
- What invariant lets the recurrent or incremental form equal the batch form?
- Which quantities must be cached, recomputed, normalized, or discarded?
- Does the claimed speedup concern training, prefill, autoregressive decoding, memory, or asymptotic arithmetic?
- What dependency prevents parallelization, or what factorization enables it?
- Under what mask, ordering, or numerical assumptions are the two formulations equivalent?

## Paper Claims and Evidence

Separate the epistemic layers:

- Is this statement a definition, theorem, modeling choice, empirical result, or interpretation?
- What baseline and metric support the comparison?
- Does the experiment establish capability, typical behavior, efficiency, causation, or only correlation?
- Which assumptions are required by the theorem but relaxed in the implementation?
- What does the title or abstract suggest that the formal result does not actually prove?
- Would the conclusion survive a different sequence length, data distribution, precision, or hardware regime?

## Transfer and Closure

Use a fresh case that changes one important feature while keeping the core idea recognizable:

- Derive the same result with a different notation or small numerical example.
- Predict which step fails when one assumption is removed.
- Compare the concept with its nearest neighbor and name the decisive difference.
- Explain the mechanism backward from its invariant or output.
- Construct a counterexample to an overgeneralized version of the claim.

Do not use a transfer problem that introduces several new prerequisites at once. The goal is to test the repaired model, not surprise the learner with an unrelated puzzle.

If the tutor has just demonstrated the solution, do not ask for a near-verbatim reconstruction while the display remains available. Change the example, notation, direction of reasoning, or one assumption so success requires transfer.

## Bad Question Smells

Revise a question when it:

- can be answered by “yes,” memorized terminology, or copying the preceding sentence;
- mainly asks the learner to paraphrase an answer supplied immediately beforehand;
- contains the desired answer in its wording;
- depends on context the learner was not given;
- tests several independent weaknesses at once;
- asks for exhaustive formality when one decisive counterexample would diagnose the issue;
- is so vague that neither a correct nor incorrect answer would reveal the learner's model.
