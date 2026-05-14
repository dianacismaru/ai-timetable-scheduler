# Artificial Intelligence - Assignment 1 - Timetable Scheduler
**Author:** Cismaru Diana-Iuliana | Group 331CA

---

## Table of Contents
1. [Problem Description](#1-problem-description)
2. [Input Format](#2-input-format)
3. [Project Structure](#3-project-structure)
4. [Approach](#4-approach)
   - [Initial State Generation and Representation](#41-initial-state-generation-and-representation)
   - [Successor State Generation](#42-successor-state-generation)
   - [Constraint Representation](#43-constraint-representation)
   - [Bonus - Break Interval Constraints](#44-bonus---break-interval-constraints)
5. [Results Analysis](#5-results-analysis)
6. [Conclusions](#6-conclusions)

---

## 1. Problem Description

The problem consists of implementing a Python solution for automatically generating a university timetable, taking into account both **hard constraints** (which must never be violated) and **soft constraints** (which should be minimized).

---

## 2. Input Format

Input files are YAML files defining the full scheduling problem. Each file specifies:

- **`Zile` (Days)** - list of working days (e.g. Monday-Friday)
- **`Intervale` (Intervals)** - list of 2-hour time slots (e.g. `(8, 10)`, `(10, 12)`, ...)
- **`Materii` (Subjects)** - each subject mapped to the number of students enrolled
- **`Sali` (Classrooms)** - each classroom with its capacity and the subjects it can host
- **`Profesori` (Teachers)** - each teacher with the subjects they can teach and their constraints

Teacher constraints use a `!` prefix to mark hard restrictions (things they **cannot** do). Entries without `!` are soft preferences.

```yaml
Profesori:
  Andreea Dinu:
    Constrangeri:
    - '!Miercuri'   # hard: cannot teach on Wednesday
    - '!8-10'       # hard: cannot teach in the 8-10 slot
    - Luni          # soft: prefers Monday
    Materii:
    - DS
    - IA
Sali:
  EG324:
    Capacitate: 25
    Materii:
    - MS
    - IA
```

---

## 3. Project Structure

```
hill_climbing_implementation/
├── orar.py              # Entry point: argument parsing, run loop, result output & plotting
├── hill_climbing.py     # State class, hill_climbing(), random_restart_hill_climbing()
├── helper.py            # Constraint checking, subject/teacher info extraction
├── utils.py             # YAML parsing, timetable pretty-printing, constants
├── inputs/              # Input YAML files (one per test case)
└── outputs/             # Output .txt files with per-run statistics and timetables
```

---

## 4. Approach

The solution uses the **Stochastic Hill Climbing** algorithm combined with **Random Restart**.

Each restart generates a new initial state and explores multiple successor states until the maximum number of iterations is reached. If no cost-0 solution is found by then, the restart mechanism repeats until the maximum number of attempts is exhausted. Iterations are capped at **40** and restarts at **70** (`MAX_ITERATIONS`, `MAX_RESTARTS` in `helper.py`).

Before running the algorithm, the input file is parsed and reorganized into 3 constant dictionaries:

1. **`timetable_specs`** - raw parsed YAML content
2. **`teacher_constraints`** - day, interval, and break constraints for each teacher (extracted from `!`-prefixed entries)
3. **`subject_info`** - for each subject: student count, compatible classrooms (with capacity), and eligible teachers. Subjects are sorted in **descending order by number of eligible teachers**, so the most constrained subjects are scheduled first.

### 4.1 Initial State Generation and Representation

A state is an instance of the `State` class with the following members:

- **`timetable`** - 3-level nested dict: `timetable[day][interval][classroom]` → `(teacher, subject)` or `None`
- **`teacher_schedule`** - per-teacher dict tracking how many hours they teach at each `[day][interval]`
- **`breaks_hard_conflicts`** - `True` if any hard constraint is violated, `False` otherwise
- **`soft_conflicts`** - total number of soft constraint violations

The initial state is generated as a **fully populated timetable with no hard violations** (but potentially many soft violations), to make the search more efficient. If the generated timetable has hard conflicts, it is regenerated (up to 1000 attempts).

**Generation process (`generate_timetable`):**
- Subjects are processed in order from `subject_info` (fewest teacher options first)
- While there are still unassigned students for the current subject:
  - A **classroom** is chosen at random from those compatible with the subject
  - A **day and time slot** are chosen at random from the classroom's free slots
  - A list of **candidate teachers** is built: those who can teach the subject and are free at the selected slot
  - Candidates are sorted into 4 tiers: no restrictions on day or slot → restriction on slot only → restriction on day only → restrictions on both
  - The sorted list is scanned for a teacher with **fewer than 7 hours taught** so far (hard constraint)
  - If no valid teacher is found, the solution is flagged as bad and generation restarts
  - Once all selections are made, the slot is filled in both `timetable` and `teacher_schedule`

### 4.2 Successor State Generation

`get_best_neighbors()` generates all valid successor states with cost **at most equal** to the current state's cost. A successor differs from the current state by **swapping the contents of two timetable slots**.

Generation iterates over all pairs of `(day, interval, classroom)` combinations using a half-Cartesian product (to avoid generating both `A↔B` and `B↔A`).

Each candidate swap is validated in `generate_successor()` before being created:
- Both slots are not `None` (or at least one is non-`None` and they differ)
- The classrooms have the same capacity
- Each subject is compatible with its new classroom
- Neither teacher is already busy at their new time slot
- No hard constraints are introduced

States that don't immediately improve the cost are **not excluded** — some require multiple steps to reach an improvement.

The neighbor list is **filtered to only the minimum-cost neighbors**, and one is chosen at random to continue the search.

If two consecutive iterations fail to find a strictly lower cost and the current cost is 1 or 2, an **extra 30 iterations** (`EXTRA_TRIES`) are granted to maximize the chance of reaching cost 0.

### 4.3 Constraint Representation

Constraints are checked in `helper.py`:

**`breaks_hard_constraints(timetable, timetable_specs)`** checks:
- No teacher teaches two subjects in the same time slot
- Each subject is only taught in classrooms that support it
- Each teacher only teaches subjects they are qualified for
- All students enrolled in a subject are covered (sum of classroom capacities ≥ enrolled students)
- No teacher exceeds 7 hours total

Returns `True` immediately on the first violation found (no counting), since the goal is to never have hard violations.

**`check_soft_constraints(timetable, teacher_constraints, teacher_schedule)`** checks:
- For each teacher, for each slot where they teach: whether that day or interval is in their restriction list
- Break constraints (see below)

The teacher schedule is iterated once per teacher per day, minimizing overhead.

### 4.4 Bonus - Break Interval Constraints

Break constraints are parsed from entries like `!Pauza2` (no breaks > 2 hours) and stored in `teacher_constraints[teacher][BREAK]`.

For each teacher per day, their schedule is extracted as a binary list (1 = teaching, 0 = free). The `get_breaks()` function scans this list and returns the lengths (in slots) of all gaps between occupied slots.

Cost interpretation:
- **`BREAK = 0`** (no breaks at all) → cost = number of gaps, regardless of size. E.g. `[1,0,0,1,0,1]` → cost 2
- **`BREAK = 2`** (no gaps > 2 hours = 1 slot) → count gaps of length ≥ 2. E.g. `[1,0,0,1,0,1]` → cost 1
- **`BREAK = 4`** → count gaps of length ≥ 3 slots
- **`BREAK = 6`** → count gaps of exactly 4 slots

---

## 5. Results Analysis

Performance was measured across multiple runs of each test on an **Intel i3-7100, 3.90 GHz, 16 GB RAM** system. Each run outputs a `.txt` file with: whether a final state was reached, number of restarts, total iterations, average iterations per restart, total states created, average states per iteration, minimum soft conflicts, and execution time.

| Test | Runs | Execution Time | Restarts | Iterations | States Created |
|---|---|---|---|---|---|
| `dummy` | 20 | ~instant | 0-few | 2-169 | thousands |
| `orar_mic_exact` | 10 | 3-49 sec | 0-few | 10-192 | tens of thousands |
| `orar_mediu_relaxat` | 10 | 3-10 sec | 0 | < 5 | thousands |
| `orar_mare_relaxat` | 10 | varies | 0-5 | 2-260 | up to hundreds of thousands |
| `orar_constrans_incalcat` | 5 | very large | all 70 | up to 2860 | millions |
| `orar_bonus_exact` | 3 | very large | up to 70 | - | 8M+ |

Performance is visualized with matplotlib across 4 subplots per run set (restarts, iterations, states created, min soft conflicts) plus a separate execution time plot.

**Running the algorithm:**
```bash
# Single run (output saved to outputs-test/)
python3 orar.py hc <filename>

# Multiple runs with statistics plots
python3 orar.py hc <filename> <num_runs>
```

---

## 6. Conclusions

A cost-0 solution was achieved on all solvable test cases. The main trade-offs are:

- **Time** is acceptable on standard tests (under 50 seconds), thanks to optimizations in initial state generation (subject ordering, candidate teacher sorting) and neighbor pruning (half-Cartesian product, early validity checks)
- **Memory** is the main bottleneck — millions of states can be created due to `copy.deepcopy` on each successor. This could be reduced by applying stricter neighbor generation constraints, at the risk of discarding states with high potential

The `orar_constrans_incalcat` test is intentionally unsolvable at cost 0; the best result achieved was cost 2 across all runs.

---

For the complete analysis including performance graphs, see [Hill_Climbing.pdf](Hill_Climbing.pdf).
