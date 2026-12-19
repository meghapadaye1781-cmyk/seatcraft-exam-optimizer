# SeatCraft · Exam Seating Optimizer

A zero-server, client-side web application that assigns 115+ students across irregular classrooms while respecting physical bench obstacles, accessibility rules, and anti-cheating constraints.

## Tech Stack & Rationale

| Layer | Tool / Technology | Why It Was Chosen |
| :--- | :--- | :--- |
| **Structure & UI** | **HTML5 & CSS3** | Lightweight, zero-dependency foundation that loads instantly on any college computer without installation. |
| **Classroom Grid** | **CSS Grid** | Maps 2D classroom rows and columns cleanly, handles irregular layouts (pillars, broken benches), and renders sharp print layouts. |
| **Core Logic & Optimizer** | **Vanilla JavaScript (ES6+)** | Runs the penalty scoring engine and 5,000-iteration swap-and-improve algorithm directly in browser memory in milliseconds. |
| **Data Storage & I/O** | **JSON, CSV & `localStorage`** | Allows the exam cell to import/export student rosters via CSV, save custom room layouts as JSON, and auto-save progress offline with no database server. |
| **Seating Charts** | **Browser Print (`@media print`)** | Generates clean, one-room-per-page printable seating charts for invigilators without external PDF libraries. |
| **Hosting** | **GitHub Pages** | Free, reliable static hosting that makes the tool accessible via a single URL every exam season. |
