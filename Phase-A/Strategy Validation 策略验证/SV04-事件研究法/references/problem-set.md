# SV04-lite Problem Set Skeleton

> Local exercises. External event data, timestamp rules, and tool APIs remain `source_validated_at: pending`.

## Problems

### 1. Date triage

- related_lessons: L1
- task: Given event occurrence, effective, announcement, and trading dates, choose t=0 and explain why.
- expected_output: A date decision note with explicit look-ahead risk if the wrong date is used.
- enters_assessment: yes
- source_validated_at: pending

### 2. Window design

- related_lessons: L1
- task: Design an estimation window, gap, and event window for one event type.
- expected_output: Window table plus reasons for excluding overlapping or insufficient-history events.
- enters_assessment: yes
- source_validated_at: pending

### 3. Market model and AR

- related_lessons: L2, L3
- task: Fit normal returns on the estimation window and compute AR/CAR on the event window.
- expected_output: Per-event AR table, CAR value, and average CAR curve for the event type.
- enters_assessment: yes
- source_validated_at: pending

### 4. SV02 significance handoff

- related_lessons: L4
- task: Test whether the cross-sectional CAR sample differs from zero and run the SV02 checklist.
- expected_output: p-value, CI/effect-size note, sample-size warning, multiple-testing warning, final verdict.
- enters_assessment: yes
- source_validated_at: pending
