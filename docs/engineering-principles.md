# Engineering Principles

Some Good Games aims to develop original games with reliable, understandable and maintainable systems.

Our engineering approach prioritizes correctness, reproducibility and thoughtful design over unnecessary complexity.

## 1. Correctness Before Complexity

Game mechanics, rules and constraints should be clearly defined before implementation.

We prefer simple, understandable systems over complicated architectures that provide little practical benefit.

## 2. Verification and Validation

Where practical, important game systems should have independent ways to verify their behavior.

For puzzle games, this includes:

- Validating puzzle constraints.
- Checking whether valid solutions exist.
- Checking solution uniqueness when required.
- Validating generated puzzles independently of their generator.
- Testing player-submitted solutions against the actual rules.

A successful validation does not automatically prove uniqueness. Different properties require different checks.

## 3. Reproducible Testing

We aim to make bugs and unexpected behavior reproducible.

Depending on the project, this may involve:

- Fixed random seeds.
- Recorded test inputs.
- Automated regression tests.
- Controlled simulation conditions.
- Consistent test environments.

## 4. Deterministic Simulation Testing

We are interested in deterministic simulation testing (DST), including controlled virtual clocks where appropriate.

DST is a testing approach that allows systems to be exercised under controlled and reproducible simulated conditions.

It is distinct from depth-first search (DFS), which is a search algorithm.

We will only describe DST as implemented in a project when its actual implementation and supporting evidence have been reviewed.

## 5. Iterative Development

We prefer small, measurable improvements over unnecessary rewrites.

Existing working systems should be preserved unless there is a clear technical reason to change them.

Changes should be evaluated against previous behavior and known test cases.

## 6. Honest Engineering Documentation

We distinguish between:

- **Implemented:** Present in the actual source code.
- **Tested:** Exercised under documented conditions.
- **Verified:** Supported by appropriate evidence.
- **Experimental:** Under investigation.
- **Planned:** Not yet implemented.

We do not present intentions as completed engineering achievements.

## 7. Maintainability

Our projects should remain understandable and practical to maintain.

We favor:

- Clear code organization.
- Minimal unnecessary dependencies.
- Documented design decisions.
- Reusable systems where justified.
- Simple deployment and distribution.

## Our Objective

Build original games that are not only enjoyable to play but also technically reliable, testable and maintainable.
