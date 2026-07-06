# Lab 4 — General Prompt vs. Step-by-Step Instructions (A/B Comparison)
### Unit 04 · Chapter 2: Prompt Engineering Basics — Completed Worked Example

**Scenario (Exam Study Planner):** A student has **5 days** until an exam and can study
**4 hours/day**. They must cover **6 chapters**. They take a **10-min break after every 50 min**
of study. **Chapters 3 and 5 are twice as hard** and need double time. Produce a day-by-day schedule.

> Fill-in-the-blank answers (the actual submission items) are in **bold**.

---

## Lab 4-1 — Understanding the Task

**The 3–4 hidden steps:**
1. **Compute real study time** — subtract breaks from the 20 gross hours
2. **Weight the chapters** — Ch3 & Ch5 = ×2, the rest = ×1
3. **Allocate** the real minutes across chapters by weight
4. **Lay it out** day-by-day with study/break blocks

**Discussion points:**
1. *3–4 logical steps?* → the four above.
2. *Where does it break if given all at once?* → **Step 1**. The AI skips the break subtraction and
   treats all 20 hours as pure study; every later number inherits that error.
3. *Does a step depend on an earlier one?* → Yes. **Step 3 depends on Step 1** (you can't split time
   you haven't correctly calculated) and on Step 2. That dependency is the argument for step-by-step.

**Activity sentence:**
> "To solve this task perfectly, the AI must first **calculate the real study time left after
> subtracting all the breaks**, then **divide that time across the chapters by their difficulty
> weight**, and finally **lay it out into a day-by-day schedule with the break blocks inserted**."

---

## Lab 4-2 — Prompt A (General)

**PROMPT A:**
> "I have an exam in 5 days and can study 4 hours each day. I need to cover 6 chapters, and I take a
> 10-minute break after every 50 minutes of studying. Chapters 3 and 5 are twice as hard as the
> others, so they need double the time. Create a day-by-day study schedule that covers everything."

**OUTPUT A (what it returns):**
> You have 5 × 4 = **20 hours**. Chapters 3 and 5 count double → 8 shares (1+1+2+1+2+1).
> 20 ÷ 8 = **2.5 h per share**.
> Ch1 2.5h · Ch2 2.5h · Ch3 5h · Ch4 2.5h · Ch5 5h · Ch6 2.5h
> - Day 1: Ch1 (2.5h) + Ch2 (1.5h)
> - Day 2: Ch2 (1h) + Ch3 (3h)
> - Day 3: Ch3 (2h) + Ch4 (2h)
> - Day 4: Ch4 (0.5h) + Ch5 (3.5h)
> - Day 5: Ch5 (1.5h) + Ch6 (2.5h)
> *Remember to take breaks!*

**The buried flaw:** it used **20 hours of pure study** and tacked "remember to take breaks!" on at
the end without ever subtracting them. 4 hours of *pure* study a day is impossible under the 50/10
rule — so every allocation is ~20% too big. It *looks* perfect (each day sums to 4h), which is why
it's dangerous.

**Discussion points:**
1. *Prioritization?* → It anchors on the loudest instruction ("make a schedule") and treats softer
   constraints (breaks) as decoration.
2. *Do you know how it got the hours/breaks?* → No — the working is hidden; you only see the grid.
3. *Most-forgotten detail?* → The **10-minute breaks**, and therefore the reduced real study time.

**Activity sentence:**
> "Prompt A produced a result that felt **polished and confident but didn't survive a second look**
> because the AI **Missed** the specific constraint of **the 10-minute breaks — it treated all
> 20 hours as pure study, inflating every chapter by ~20%**."

---

## Lab 4-3 — Prompt B (Step-by-Step)

**PROMPT B:**
> "I have an exam in 5 days and can study 4 hours each day. I need to cover 6 chapters. I take a
> 10-minute break after every 50 minutes of studying. Chapters 3 and 5 are twice as hard, so they
> need double the time.
> **Solve this ONE STEP AT A TIME. Show your work for each step before moving to the next. Do not
> skip ahead.**
> - **Step 1:** Calculate my total REAL study time in minutes after subtracting all breaks. Show the math.
> - **Step 2:** Give each chapter a difficulty weight (normal = 1, hard = 2) and total the weights.
> - **Step 3:** Divide Step 1's minutes by Step 2's total weights to get minutes-per-weight, then
>   assign each chapter its minutes.
> - **Step 4:** Lay the chapters into a 5-day schedule using 50-min study / 10-min break blocks.
> Only after Step 4, give me the final schedule."

**OUTPUT B (what it returns):**
> **Step 1 — Real study time:** 4 h/day = 240 min. One cycle = 50 study + 10 break = 60 min →
> 4 cycles/day → **200 study-min/day**. × 5 days = **1000 min = 16 h 40 m** (breaks = 40 min/day = 200 min total).
> **Step 2 — Weights:** Ch1 1 · Ch2 1 · Ch3 2 · Ch4 1 · Ch5 2 · Ch6 1 → **total 8**.
> **Step 3 — Allocation:** 1000 ÷ 8 = **125 min/weight** → Ch1 125 · Ch2 125 · Ch3 250 · Ch4 125 ·
> Ch5 250 · Ch6 125 (checks out: = 1000 min).
> **Step 4 — Schedule** (200 study-min/day = 4× [50 study / 10 break]):
> - Day 1: Ch1 (125m) → Ch2 (75m)
> - Day 2: Ch2 (50m) → Ch3 (150m)
> - Day 3: Ch3 (100m) → Ch4 (100m)
> - Day 4: Ch4 (25m) → Ch5 (175m)
> - Day 5: Ch5 (75m) → Ch6 (125m)

**Discussion points:**
1. *Ask for steps, not a "plan."* → Done — Step 1 must output a number before anything is divided.
2. *How does finishing Step 1 first cut errors?* → The 1000-min figure is locked before it's ever
   used as a divisor, so Prompt A's mistake can't happen.
3. *How do intermediate steps help you verify?* → You can independently check "125 min/weight" and
   "8 weights" and catch an error before trusting the schedule.

**Activity sentence:**
> "By using Step-by-Step instructions, the AI was able to **subtract the breaks first (16 h 40 m of
> real study) and only then divide by difficulty weight**, which was missing in the general approach
> of Prompt A."

---

## Lab 4-4 — Comparing Results

| | Prompt A (General) | Prompt B (Step-by-Step) |
|---|---|---|
| Real study time used | 20 h (breaks ignored) | 16 h 40 m (correct) |
| Breaks | mentioned, never calculated | subtracted up front |
| Minutes per weight | 150 min (too high) | 125 min (correct) |
| Can you verify the math? | No — hidden | Yes — shown each step |
| Fits a real study day? | No | Yes |

**Discussion points:**
1. *Which followed the constraints with no errors?* → **Prompt B.**
2. *Which let you verify the internal logic?* → **Prompt B** — the arithmetic is on the table.
3. *Which is more consistent if re-run?* → **Prompt B** — a fixed sequence reproduces the same result.

**Activity sentence:**
> "The biggest difference was **whether the breaks were subtracted before the math**. While Prompt A
> felt like a **fast, confident black box**, Prompt B provided a **verifiable, audit-able** solution
> because it forced the AI to **show each calculation before using it in the next step**."

---

## Lab 4-5 — My Own Rule

**Activity sentence:**
> "I will use Prompt A when **the task is simple, low-stakes, or I'm just brainstorming and exact
> numbers don't matter**, and Prompt B when **the task has multi-stage logic, math, or dependent
> steps — or it's a professional-grade deliverable** to ensure my AI outcomes are always
> **accurate, verifiable, and reproducible**."
