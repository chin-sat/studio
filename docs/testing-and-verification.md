# Testing and Verification

Some Good Games aims to develop games with reliable mechanics and reproducible behavior.

Testing should provide evidence rather than simply confirm that a game appears to work.

This document describes our intended testing approach. Individual projects may implement different subsets of these practices.

## 1. Testing Philosophy

We prioritize:

- Correctness of game rules.
- Reliable player interactions.
- Reproducible bugs.
- Regression prevention.
- Independent validation where practical.

Testing methods should match the complexity and risks of the system.

## 2. Puzzle Verification

For original puzzle games, we aim to distinguish several important properties.

### Constraint Validation

Check whether a puzzle and its proposed solution satisfy the game's formal rules.

### Solution Existence

Determine whether at least one valid solution exists.

### Solution Uniqueness

Determine whether exactly one valid solution exists when the puzzle design requires it.

Existence and uniqueness are separate properties and must not be treated as interchangeable.

### Generator Validation

Generated puzzles should be checked independently of the generation process wherever practical.

A generator producing output does not establish that the output is valid.

## 3. Regression Testing

Known working cases should be preserved and retested after significant changes.

Regression testing may cover:

- Puzzle rules.
- Solution validation.
- Level progression.
- Input handling.
- Save and progression systems.
- Rendering and browser compatibility.

## 4. Deterministic Testing

Where randomness or time affects behavior, we aim to control and record relevant inputs.

Possible techniques include:

- Fixed random seeds.
- Recorded simulation inputs.
- Controlled clocks.
- Repeatable test scenarios.

Deterministic simulation testing (DST) is a distinct testing methodology, not a search algorithm.

Its implementation must be evaluated on a project-by-project basis.

## 5. Test Evidence

Meaningful test results should record:

- Project and version.
- Source commit.
- Date of testing.
- Test objective.
- Environment.
- Inputs and configuration.
- Expected result.
- Actual result.
- Pass, fail or blocked status.
- Known limitations.

## 6. Honest Reporting

We distinguish between successful manual testing, automated test results and formal verification.

Passing a limited test suite does not prove the absence of bugs.

Likewise, a successful puzzle solution check does not automatically establish uniqueness or generator correctness.

## Long-Term Objective

Build a repeatable testing process that supports reliable game development, technical review and commercial distribution.
