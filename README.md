# Omni TAB — Research & Evidence

**Execution continuity, not just another chat.**

Danya Dotan · Founder, Dynamic Bridge  
Research snapshot: 20 December 2026

Omni TAB explores how an individual can move from intention to action with less repeated context entry, while retaining explicit control over what is saved. The research question for this snapshot is deliberately narrow: **does persistent local memory reduce the need to re-enter previously supplied information across sessions, compared with session-only memory?**

![Persistent memory compared with session-only memory: 12 vs 6 counted scripted return interventions, excluding navigation.](figures/return-interventions.svg)

## Main finding: execution validation

In six automated trials (three per condition) across 18 full browser sessions (nine per condition), the persistent-memory condition required **6 rather than 12 counted return interventions**, a 50% reduction in this specific scripted measure. Initial time to first task action was unchanged at a median of approximately 2.45 seconds.

| Metric | Session-only | Persistent local memory |
|---|---:|---:|
| Automated trials | 3 | 3 |
| Browser sessions | 9 | 9 |
| Initial first task action (median, ms) | 2,449.1 | 2,449.1 |
| Return first task action (median, ms) | 2,465.8 | 2,450.7 |
| Return first new step (median, ms) | 3,315.9 | 3,301.0 |
| Return completion (median, ms) | 4,166.9 | 4,156.6 |
| Return primary taps | 6 | 6 |
| Additional return permission taps (tracked separately) | 3 | 3 |
| Correction re-entries | 3 | 0 |
| Note re-entries | 3 | 0 |
| Counted return interventions, excluding navigation | **12** | **6** |
| Checkpoint resumes | 0 | 0 |
| Manual restart completions | 3 | 3 |
| Replayed displayed steps | 6 | 6 |
| Unauthorized automatic replays | 0 | 0 |

The benchmark's counted intervention total is the sum of return primary taps, correction re-entries and note re-entries. Navigation is excluded; additional permission taps are recorded separately and are not included in that total. The reported 50% reduction is therefore not a reduction in all user interactions.

[Download execution-validation aggregate data (CSV)](data/execution-validation-2026-12-20.csv) · [View the comparison figure](figures/return-interventions.svg)

## Methodology

- Controlled, scripted browser tests of the same prototype workflow in two conditions: session-only context and permission-scoped persistent local memory.
- Three automated trials per condition, with nine full browser sessions per condition. Both conditions used synthetic inputs and the same primary interface.
- Measurements were recorded by the test harness: elapsed milliseconds for first action, first new step and completion; counts of return taps, correction and note re-entry, and restart/replay outcomes.
- Timing values are medians over the three trials in each condition. The CSV additionally provides observed minima and maxima. Count values are aggregate observations, not percentages of participants.
- The 50% reduction is calculated as (12 − 6) / 12 × 100.
- No human subjects, real personal information, user telemetry or production activity were used in this evaluation.

## Separate experiment: matched-session memory validation

A different automated experiment evaluated repeated correction and note re-entry over four sessions per condition, including three return sessions.

| Metric | Session-only | Persistent local memory |
|---|---:|---:|
| Correction opportunities | 9 | 9 |
| Recorded note opportunities | 3 | 3 |
| Correction re-entries | 9 | 0 |
| Recorded note re-entries | 3 | 0 |

This experiment avoided nine correction re-entries and three note re-entries. These counts are **not** added to the execution-validation experiment above. It measures synthetic repeated-input behavior, not human time saved or generalization to unfamiliar tasks.

[Download memory-validation aggregate data (CSV)](data/memory-validation-2026-12-20.csv)

## Permission, Undo and resilience validation

The source CI job completed successfully on 20 December 2026.

| Test suite | Reported result |
|---|---:|
| Automated regression cases | 29/29 passed |
| Archive browser cases | 10/10 passed |
| Local-memory browser cases | 12/12 passed |
| Browser security/resilience controls | 12/12 passed |
| Residual-risk probe | 1 documented finding |

Verified behaviors covered by the regression suites include explicit archive consent, rejection of a new archive entry if consent is revoked before completion, hiding retained records when permission is revoked, permission checks on writes, refusal of stale permissions, and exact-target Undo that preserves later user messages. Undo was tested across serialized state and reload. These are specific tested behaviors, not a blanket security guarantee.

The interface retains a single primary action. Archive permission and learning/storage consent are not assumed simply because an action is taken.

## Limitations and interpretation

- This is a small, scripted prototype benchmark, not a human-participant study, clinical trial, or production effectiveness claim.
- The reported intervention reduction is limited to the defined counted interactions for these synthetic scenarios. It does not establish time saved for real people, a reduction in all clicks, or a reduction in AI model calls.
- The near-identical first-action and completion timings do not demonstrate a meaningful speed improvement. No statistical significance or generalization is claimed.
- No checkpoint resumes occurred in either condition in this snapshot. Both completed three manual restarts and replayed six displayed steps; zero unauthorized automatic replays were observed. These data do not establish successful checkpoint recovery.
- Local storage is not equivalent to encrypted storage: the security probe confirmed that persisted plaintext could be read within the same origin. The tested access controls and origin isolation do not eliminate that residual risk. Local-first is not a claim of complete privacy or security.
- Only selected aggregate evidence is published here. The implementation and original CI logs are private. External readers can check calculations and consistency of these public results, but cannot independently reproduce the underlying tests using this repository alone.

## Evidence provenance

Source: successful automated CI evaluation completed 20 December 2026. The aggregate values were checked against the recorded test summary. Raw logs, private CI identifiers, source code and implementation details are intentionally excluded from this public repository.

## About the research

The design direction is to reduce repeated coordination and preserve execution continuity without compromising individual control. The next validation question is whether a person can resume an interrupted task with fewer interactions and without unintended duplicate execution, under explicitly granted permissions.

This repository contains research documentation, aggregate measurements and a chart only. It is not the product or its source-code repository.

**Danya Dotan** · Founder, Dynamic Bridge · [dynamicbridge.io](https://dynamicbridge.io)
