# SeatCraft · Exam Seating Optimizer — Stage 1 Architecture

## 1. System Overview
SeatCraft is a zero-server, client-side web application hosted on GitHub Pages. It assigns 115+ students across irregular classrooms while respecting physical obstacles (broken benches, pillars), accessibility requirements, and anti-cheating adjacency rules.

## 2. Core Modules & Data Flow
```text
[ CSV Roster ] ──┐
                 ├──► [ 1. State Store ] ──► [ 2. Penalty Scorer ]
[ Room JSON ]  ──┘           ▲                        │
                             │ (Swap & Improve)       ▼
                     [ 3. Auto-Optimizer ] ◄── [ Violation List ]
                             │
                             ▼
             [ 4. UI Grid / Swap Tester / Print View ]
```

* **State & Storage (`src/state.js`):** Holds `rooms` (2D grid matrices), `students` (parsed CSV roster), and `rules` in browser memory, backed up automatically to `localStorage`.
* **Penalty Scoring Engine (`src/scorer.js`):** Scans every occupied bench and returns a total penalty score plus a human-readable list of violations.
* **Optimization Engine (`src/optimizer.js`):** Places accessibility-priority students first, assigns remaining students in round-robin subject order, and runs a 5,000-iteration swap-and-improve loop to minimize penalties.
* **UI & Print View (`src/ui.js`, `style.css`):** Renders the interactive CSS Grid room editor, live seat-swap tester, roll-number search, and `@media print` invigilator sheets.

## 3. Data Structures
* **Bench Cell Object:** `{ row, col, status: "active" | "broken" | "pillar", isAisle: boolean, hasExtraSpace: boolean, studentId: string | null }`
* **Student Object:** `{ rollNo, name, subject, needsGroundFloor: boolean, needsAisle: boolean, needsExtraSpace: boolean }`

## 4. Penalty Weight Hierarchy

| Rule / Violation | Penalty | Type | Rationale |
| :--- | :---: | :---: | :--- |
| Seated on Broken Bench / Pillar | 10,000 | Hard | Physically impossible; invalidates seating plan. |
| Accessibility Requirement Unmet | 5,000 | Hard | Non-negotiable student accommodation rule. |
| Same Subject Side-by-Side | 100 | Soft | Highest direct line-of-sight cheating risk. |
| Consecutive Roll Numbers Adjacent | 60 | Soft | Prevents peer collusion within the same batch. |
| Same Subject Front-to-Back | 40 | Soft | Lower visibility risk than horizontal seating. |

## 5. Fieldwork & Classroom Survey (To Be Updated With College Data)
* **Exam Cell & Invigilator Rules:** [Interviewed the Exam Cell Coordinator and 2 invigilators. Confirmed strict priority rules: (1) students with mobility or medical needs must be assigned to ground-floor or aisle seats, (2) students writing the same subject must not sit side-by-side or on the same bench, (3) consecutive roll numbers must maintain at least a 1-seat gap, and (4) broken benches or pillar-blocked spots must remain unassigned with fast re-assignment support for exam-morning changes.]
* **Mapped Classrooms (3 Rooms — 125 Usable Seats Total):**
  1. **Room 101 (Ground Floor):** 8 rows × 6 columns (48 total slots; 2 broken benches at R3-C4 and R6-C2; 1 structural pillar blocking R4-C5; 45 usable seats including 8 accessible aisle seats).
  2. **Room 204 (First Floor):** 7 rows × 6 columns (42 total slots; 1 broken bench at R5-C3; 1 structural pillar blocking R2-C4; 40 usable seats).
  3. **Room 205 (First Floor):** 7 rows × 6 columns (42 total slots; 2 broken benches at R1-C5 and R6-C1; no pillars; 40 usable seats).
