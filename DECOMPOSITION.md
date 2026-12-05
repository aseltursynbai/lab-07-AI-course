# Decomposition — three routes to a better shop

## The task in one paragraph

A one-product shop (shelf capacity 10 units, price 500 tenge, unit cost 300 tenge, holding cost 40 and shortage cost 100 per unit, random daily demand) needs a daily ordering policy: "given the stock on the shelf this morning, how many units do I order?" I must get such a policy in three different ways (an order-up-to sweep, value iteration, Q-learning), compare the three on the same shop under one scoring rule, change one condition (a delivery fee paid on every day with an order), and defend a choice in writing. The shop, the drivers and the scoring are supplied; I write value iteration's backup and Q-learning's choice and update.

## Subproblems

Each subproblem has one job and a clear boundary: what goes in, what comes out, what limits it, and what I assume.

### S1. The shop (dynamics and reward)
- **Inputs:** the shop's parameters (capacity, price, unit cost, holding cost, shortage cost, demand distribution, start stock, horizon, delivery fee `order_fixed_cost`).
- **Outputs:** (a) a simulator that gives one day at a time (stock, order → reward, next stock); (b) the exact model: transition table `P[a, s, s2]` and expected rewards `R[s, a]`.
- **Constraints:** an order must fit on the shelf (`0 .. capacity - stock`); the order arrives before demand (lead time zero); unmet demand is lost.
- **Assumptions:** demand is independent from day to day and has the same distribution every day; prices are synthetic; the stock on the shelf is the whole state.

### S2. The scoring rule
- **Inputs:** a policy table, the shop, the discount factor γ.
- **Outputs:** one number in tenge: the exact expected discounted return of that policy from the starting stock, in an endless shop.
- **Constraints:** γ below 1; the same rule, the same γ and the same shop for every route.
- **Assumptions:** an endless shop with discounting is a fair stand-in for a 100-day shop; because the score is computed exactly, it has no simulation noise, so differences between routes come from the routes, not from the judge.

### S3. Route 1, the order-up-to sweep (uses a simulator only)
- **Inputs:** the simulator, γ, the number of episodes per level, a seed.
- **Outputs:** the best level S found and the policy "order up to S".
- **Constraints:** it sees only noisy simulated returns; the same demand seeds are used for all levels.
- **Assumptions:** a good policy has the form "bring the shelf up to S every morning".

### S4. Route 2, value iteration (uses the model P and R)
- **Inputs:** `P`, `R`, the legality mask, the current values `v`, γ, a stopping tolerance.
- **Outputs:** the greedy policy for the converged values, and the number of backups it needed.
- **Constraints:** orders that do not fit are ignored; stop when no state's value moves by more than the tolerance. My part is the backup: `q[s, a] = R[s, a] + γ · Σ P[a, s, s2] · v[s2]`.
- **Assumptions:** the model is exactly right.

### S5. Route 3, Q-learning (uses days of experience only)
- **Inputs:** a stream of days (state, order, reward, next state), a budget of days, step size, exploration rate ε. It never sees `P` or `R`.
- **Outputs:** the greedy policy of the learned table `Q`.
- **Constraints:** an order that does not fit is never chosen; when the 100-day episode is cut by the calendar, the last update still looks ahead (truncation, not termination). My parts are the ε-greedy choice and the one-step update.
- **Assumptions:** every legal (stock, order) pair gets tried often enough; the step size decays.

### S6. The comparison design
- **Inputs:** the shop, γ = 0.95, ten fixed seeds, the three routes.
- **Outputs:** one table: mean score, spread across seeds (sd, min, max), regret against the optimum, days used, backups.
- **Constraints:** nothing may differ between the routes except the route.
- **Assumptions:** ten seeds are enough to show how far one run can be trusted.

### S7. The changed condition and the equal-days test
- **Inputs:** a list of delivery fees; one chosen fee K > 0; a list of day budgets.
- **Outputs:** (a) regret of the best order-up-to rule against the optimum for each fee; (b) the three routes at my fee; (c) Q-learning against the sweep at the same number of days.
- **Constraints:** K must be one where the sweep clearly loses; the sweep needs at least two episodes per level, so for small budgets it uses more days than the budget (the table says how many).
- **Assumptions:** one fee is enough to show the effect of a fixed ordering cost.

### S8. The decision
- **Inputs:** every table above, written to `results.json`.
- **Outputs:** `JUSTIFICATION.md`: a recommended route for a named kind of manager, the principles behind each route, the conditions that would reverse the choice, and the limits of the comparison.
- **Constraints:** every number I quote must be one my own notebook printed.
- **Assumptions:** the shop manager cares about expected profit, not only about worst cases.

## Data flow

```
        S1 shop parameters ──► S1 simulator ───────────────┬──► S3 sweep ─────────┐
              │                                            └──► S5 Q-learning ────┤
              └──► S1 exact model (P, R) ──► S4 value iteration ───────────────────┤
                                                                                   ▼
                                                     policies ──► S2 scoring rule (same for all)
                                                                                   │
                                      S6 table (score, spread, regret, days) ◄─────┘
                                                                                   │
                      S7 change the fee, give the routes equal days ──► S6 again ──┤
                                                                                   ▼
                                                              results.json ──► S8 JUSTIFICATION.md
```

The simulator is the only thing the sweep and Q-learning touch; the exact model is the only thing value iteration touches; the scoring rule is the only place where policies become numbers.

## How each part is checked
- S4 and S5: the supplied self-checks (`check_bellman_backup`, `check_q_learning`) test my functions on small cases whose answer follows from the rules of the shop.
- S2: by construction, value iteration's score is the optimum, so no route may score above it (regret is never meaningfully negative).
- S6/S7: the same seeds, γ and shop for every row; results saved in `results.json`.

## One alternative split I considered and rejected

**Split by route:** three self-contained pipelines (sweep, value iteration, Q-learning), each with its own simulation, its own evaluation and its own report. I rejected it for two reasons. First, each route would score its policy in its own way (simulated returns for the sweep, exact values for value iteration, a learning curve for Q-learning), so the three numbers would not be comparable, and a comparison under one rule is the point of the task. Second, the shop and its reward would be written three times, so one bug or one changed fee would have to be fixed in three places. The chosen split takes the shop (S1) and the scoring rule (S2) out as shared parts, so that the routes (S3-S5) differ in nothing else.
