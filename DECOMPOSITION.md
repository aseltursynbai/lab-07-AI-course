# DECOMPOSITION — the task in named parts, before any code

**The task I am decomposing:** given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes, and recommend one route in writing.

## 1. The subproblems

I split the task into eight named subproblems. Each has one job.

| # | Subproblem | What it does |
|---|---|---|
| S1 | The shop | Defines one day (stock, order, demand → reward, next stock). It gives a simulator, one day at a time, and the exact model (the transition table `P` and the expected rewards `R`). |
| S2 | The scoring rule | Turns any policy into one number: its exact expected discounted return from the starting stock, in an endless shop. |
| S3 | Route 1: order-up-to sweep | Tries every "order up to S" rule by simulation and keeps the best one. |
| S4 | Route 2: value iteration | Repeats the one-step lookahead (the backup) on `P` and `R` until the values stop moving, then reads off the greedy policy. |
| S5 | Route 3: Q-learning | Lives in the shop for a number of days, updates one table entry per day, and reads off the greedy policy. |
| S6 | The comparison design | Runs S3, S4 and S5 on the same shop, γ and seeds and tabulates score, spread, regret, days and backups. |
| S7 | The changed condition | Adds a delivery fee, finds where the best order-up-to rule loses, reruns S6 there, and gives the sweep and Q-learning the same number of days. |
| S8 | The decision | Turns all tables (saved in `results.json`) into a recommendation, reversal conditions and limits, in `JUSTIFICATION.md`. |

**Overlap and completeness.** A reader can check the set by following the task sentence: "obtain a policy by each of three routes" is S3, S4, S5; "score all three by one rule" is S2 and S6; "see what changes when one condition changes" is S7; "recommend one route in writing" is S8; S1 is what everything else stands on. No two subproblems do the same work: the three routes differ only in what they need (a simulator, the model, or experience), and only S2 turns a policy into a number, so no route scores itself.

**Why not fewer.** A smaller set is possible (for example S2 and S6 could be merged). I kept them apart because the scoring rule must be identical for every route, and the comparison table (S6) can change (more seeds, more rows) without touching the rule. I kept S1's simulator and its exact model together as one subproblem, because both come from the same definition of a day and must agree.

## 2. Inputs, outputs and data flow

**S1, the shop.** In: the shop's parameters (capacity, price, unit cost, holding cost, shortage cost: integers; `demand_probs`: a vector that sums to 1; start stock, horizon, delivery fee `order_fixed_cost`: integers). Out: a simulator (`reset`, `step`: stock `int`, order `int` → reward `float`, next stock `int`); `P` of shape (actions, states, states) and `R` of shape (states, actions); a boolean legality mask of shape (states, actions).

**S2, the scoring rule.** In: a policy table of shape (states, actions) whose rows are probability distributions, the shop, γ below 1. Out: one `float`, the score in tenge.

**S3, the sweep.** In: the simulator, γ, the number of episodes per level, a seed. Out: the chosen level `S`, its policy table, and the number of days it used.

**S4, value iteration.** In: `P`, `R`, the mask, current values `v` of shape (states,), γ, a tolerance. My part is the backup: it returns `q` of shape (states, actions). Out: the greedy policy table and the number of backups.

**S5, Q-learning.** In: a stream of days (state, order, reward, next state), a budget of days, step size, ε. It never sees `P` or `R`. My parts: the ε-greedy choice (returns an order `int` that fits) and the update (changes one entry of `q` in place). Out: the greedy policy table and the number of days.

**S6, the comparison design.** In: the shop, γ, ten seeds, S3-S5. Out: a table with score mean, sd, min, max, regret, days and backups per route.

**S7, the changed condition.** In: a list of fees, a chosen fee K, a list of day budgets. Out: a table of regret against the fee, the S6 table at K, and a table of Q-learning against the sweep at equal days.

**S8, the decision.** In: all tables, saved in `results.json`. Out: `JUSTIFICATION.md`.

**Data flow, in order.**
1. S1 gives the simulator and the model.
2. The simulator goes to S3 and S5; the model goes to S4 only.
3. S3, S4 and S5 each give a policy table.
4. S2 scores each policy table; S6 collects the scores.
5. S7 changes the fee in S1 and goes back to step 1, then compares at equal days.
6. S8 reads the saved tables.

**What each part does when something is wrong.** S1 refuses an order that does not fit on the shelf and a parameter set that is not a proper shop. S2 refuses γ of 1 or more (the endless sum would not exist). S4 stops with an error if `v` has not settled after the sweep limit, or if my backup returns the wrong shape or a non-finite value. S5 never chooses an order that does not fit (the mask removes it), and refuses γ of 1 or more. A policy table that puts weight on an order that does not fit is rejected when it is built. My backup and my choice and update are tested before any comparison is run, on small cases whose answer follows from the rules of the shop.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**
- S1: an order must fit on the shelf; lead time is zero; unmet demand is lost.
- S2, S6: the shop, γ, the scoring rule and the ten seeds must be the same for all three routes; nothing but the route may differ.
- S3: it may use only simulated returns, not the table. S4: it may use `P` and `R`, but no days. S5: it may use only days, never `P` or `R`.
- S5: when the 100-day episode is cut by the calendar, the update still looks ahead (truncation, not termination).
- S7: the fee must be above zero and chosen where the sweep clearly loses; the sweep needs at least two episodes per level, so for small budgets it uses more days than the budget.
- S8: every number quoted must be one the notebook printed.

**Assumptions, and where each matters.**
- Demand is independent from day to day and has the same distribution every day (matters for S1, and for S4, which needs `P` to be right).
- The stock on the shelf is the whole state (matters for S4 and S5; it holds because the lead time is zero).
- An endless discounted shop is a fair stand-in for a 100-day shop (matters for S2).
- Every legal (stock, order) pair gets tried often enough (matters for S5).
- The best policy may be of the form "order up to S" (an assumption of S3 only; S7 tests it).

**Why this split.** It makes the shop (S1) and the scoring rule (S2) shared parts, so that S3, S4 and S5 differ in nothing but the route, and the comparison is fair.

**One alternative split I considered and rejected: split by route.** That would be three self-contained pipelines (sweep, value iteration, Q-learning), each with its own simulation, evaluation and report. I rejected it for two reasons. Each route would then score its policy in its own way (simulated returns for the sweep, exact values for value iteration, a learning curve for Q-learning), so the three numbers could not be compared, and a comparison under one rule is the point of the task. And the shop and its reward would be written three times, so a bug or a changed fee would have to be fixed in three places.

**The one assumption that would hurt most if it were wrong:** that demand has the same distribution every day. Value iteration reads the model, so a wrong demand distribution gives a policy that is optimal for a shop that does not exist; the sweep and Q-learning would at least be measured on the same simulated shop, but they too would learn the wrong thing if the real demand drifts.
