# progress-dashboard Specification

## Purpose
Present progression output as a phone-friendly HTML dashboard: what to do in the next workout, which lifts are progressing or stuck, focused per-exercise trends and records, and weekly set volume per muscle group.

## Requirements

### Requirement: Next Workout View
The dashboard SHALL open on a Next Workout view grouped by workout name, showing each exercise's last session and its prescription.

#### Scenario: Prescription visible per exercise
- **WHEN** the user opens the dashboard
- **THEN** each exercise in a workout plan shows the prescribed weight and set count, a one-line cue, per-set targets alongside last session's reps and RPE, the target effort, and the next step
- **AND** a status badge appears only for Stalled, Regressing, or Returning exercises

#### Scenario: Upcoming workout predicted
- **WHEN** the dashboard is generated
- **THEN** the workout that followed the most recent one the last time it was done is selected and marked "up next"
- **AND** when the most recent workout has no earlier session in the window, the least recently trained workout is selected

#### Scenario: Ad-hoc workouts left out of the plan
- **WHEN** a workout carries Hevy's default time-of-day name, such as "Morning workout ☀️"
- **THEN** it is not shown as a workout on the Next view and does not count toward the rotation
- **AND** its sets still count toward each exercise's progress

### Requirement: Progress Board
The dashboard SHALL summarize all active exercises on one screen.

#### Scenario: Stalled lifts surfaced first
- **WHEN** the Progress Board is shown
- **THEN** each active exercise has a sparkline, 4- and 12-week % change, and a status chip
- **AND** Stalled and Regressing exercises are listed first
- **AND** exercises not trained in 60 days are collapsed under Archived

### Requirement: Exercise Detail
The dashboard SHALL show focused progress charts for a selected exercise.

#### Scenario: Double progression visible
- **WHEN** reps increase at a fixed weight
- **THEN** a chart of total working reps per session, banded by weight, shows the increase

#### Scenario: Records by rep count
- **WHEN** an exercise detail is opened
- **THEN** it lists the best weight lifted for at least 1, 3, 5, 8, 10, 12, and 15 reps with dates, using least assistance for assisted exercises

### Requirement: Weekly Muscle Group Volume
The dashboard SHALL chart hard sets (excluding warm-ups and drop sets) per week per muscle group against approximate target ranges.

#### Scenario: Unmapped exercise
- **WHEN** an exercise does not match any muscle mapping keyword
- **THEN** its sets are counted under "Other" and the exercise is listed as unmapped
