# DECOMPOSITION - the task in named parts, before any code


**The objective:** *For the given store environment, derive an inventory ordering policy via three distinct methods (order-up-to sweep, value iteration, and Q-learning), evaluate all three using a unified metric, analyze how the outcomes shift when a single store parameter is altered, and provide a written recommendation for one approach.*
## 1. The subproblems

(Dimension: Subproblem Identification and Boundaries.)
| # | Subproblem | What it does | Who writes it |
|---|---|---|---|
| S1 | **Shop and scoring rule** | Sets up the shop (stock from 0 to 10, valid orders, customer demand, prices, fee K) as a math model `P`, `R` and as a day-by-day simulator. It evaluates any policy by calculating the exact expected discounted reward starting from stock 5 with γ = 0.95, and also finds the regret. | given |
| S2 | **Order-up-to sweep** | Tests every rule like "always fill the shelf up to level S" in the simulator and picks the best S. | given |
| S3a | **Bellman backup** | Takes a value vector `V` and computes the one-step lookahead `Q(s, a)` using the shop model. | me |
| S3b | **Value-iteration driver** | Repeats S3a, updates `V(s) = max_a Q(s, a)` for valid orders, stops when `V` stops changing, and gives the greedy policy. | given |
| S4a | **ε-greedy choice** | Looks at `Q` and current stock, then picks a random valid order with probability ε, or the best valid order otherwise. | me |
| S4b | **Q-learning update** | Takes one day's experience `(s, a, r, s')` and updates one value `Q(s, a)` closer to `r + γ max Q(s', ·)`. | me |
| S4c | **Q-learning driver** | Simulates the days, resets the shop every 100 days (just cutting the time, not ending the shop), passes the decreasing step size to S4a/S4b, and returns the greedy policy. | given |
| S5 | **Controlled comparison** | Runs S2, S3, and S4 on the same shop, same γ, same scoring rule, and the same 10 random seeds. Makes a table with score, regret, spread (sd, min, max) and cost (env steps, backups, time in seconds). | given, I run it |
| S6 | **Change one condition** | Checks how far the best order-up-to rule is from the optimal result for different delivery fees, picks one fee K > 0, and runs S5 again with this K. | I choose K |
| S7 | **Equal budget of days** | Gives both the sweep and Q-learning the exact same number of days (from 1,000 to 100,000) with fee K and compares their regret. | given, I run it |
| S8 | **Record** | Saves all numbers from S5–S7 into `results.json` and notes if anything is missing. | given |
| S9 | **Decide and justify** | Recommends one method for a specific type of shop manager, based on the numbers from S5–S7 and how each method works. Also explains what could change this decision and what our tests cannot prove. | me (JUSTIFICATION.md) |

Completeness check. Each requirement of the primary objective maps directly to a distinct subproblem: "derive a policy via three approaches" → S2, S3, S4; "score using a single metric" → S1 (applied across all); "compare" → S5; "alter one condition" → S6, S7; "provide a written recommendation" → S9; "store the outputs" → S8. No subproblem is duplicated across multiple entries, and every row serves a specific purpose, ensuring full coverage without omissions.
**Why not fewer parts.** S3a and S3b could be merged into a single "value iteration" module, just as S4a, S4b, and S4c could form one "Q-learning" block. They remain decoupled because they are authored separately and require distinct testing strategies: the components I implement (S3a, S4a, S4b) are standalone functions that can be verified independently (check_bellman_backup, check_q_learning), whereas the driver routines manage iteration loops, counters, and termination criteria. Evaluation (S1) is isolated from the algorithms so that no method scores its own output. Likewise, S6 and S7 are separated because S6 modifies the store mechanics while S7 adjusts the training day budget; merging them would alter two variables simultaneously.



## 2. Inputs, outputs and data flow

(Dimension: Specification of Inputs, Outputs and Data Flow.)

Notation: `nS = 11` stock levels (0..10), `nA = 11` order sizes (0..10), "valid" = the order fits on the shelf.

| # | Inputs | Outputs |
|---|---|---|
| S1 | `ShopParams` (shelf size, price, unit cost, holding and shortage cost, demand probabilities, start stock 5, horizon 100, `order_fixed_cost` K ≥ 0); γ = 0.95 | `p_next` (nA, nS, nS), each row sums to 1; `reward` (nS, nA); `mask` (nS, nA) bool; simulator `step(s, a, rng) → (r, s')`; `score_policy(shop, policy, γ) → float` (tenge); regret = optimum − score |
| S2 | shop, γ, number of episodes, seed | policy (order-up-to S*), the best S*, env steps used |
| S3a | `p_next`, `reward`, `mask`, `v` (nS,), γ | `q` (nS, nA) = `reward + γ · Σ_s' p_next[a, s, s'] · v[s']`; invalid orders are ignored |
| S3b | shop, γ, S3a | policy (nS → order), number of sweeps, number of backups, 0 env steps, score |
| S4a | `q` (nS, nA) with −∞ for invalid orders, state `s`, ε, `mask`, `rng` | one valid order `a` (int) |
| S4b | `q`, `s`, `a`, `r`, `s'`, α, γ, `mask` | nothing; updates `q[s, a]` directly, other values stay the same |
| S4c | shop, γ, number of days, seed, S4a, S4b, α = 0.5, half-life 50, ε = 0.2 | policy, env steps, backups, score |
| S5 | shop, γ, S3a, S4a, S4b, days for Q-learning, ten seeds | table: for each method mean / sd / min / max score, mean regret, env steps, backups, sec/run |
| S6 | list of fees; chosen K | for each fee: optimum, best order-up-to score and level, regret; then the S5 table using fee K |
| S7 | shop with fee K, budgets of days, ten seeds | for each budget: Q-learning regret mean / sd / max, sweep days used and regret mean / max |
| S8 | results from S5–S7 | `results.json` |
| S9 | S5–S7 tables, `results.json` | JUSTIFICATION.md |

**Data flow (in the order it runs).**
S1 shop + scoring ──► P, R, mask ──► S3a ⇄ S3b ──► VI policy ──┐
        │                                                       │
        ├──► simulator ──► S2 sweep ──────────► sweep policy ───┼──► S1 score_policy ──► scores
        │                                                       │          │
        └──► simulator ──► S4c ⇄ S4a, S4b ────► Q policy ───────┘          ▼
                                                      VI score = optimum ──► regret of each route
S5 (fee 0) ──► S6 (fee K) ──► S7 (budgets at K) ──► S8 results.json ──► S9 JUSTIFICATION.md

1. S1 initializes the store environment for a given fee K.
2. Each approach accesses only its permitted information (S3 accesses the mathematical model; S2 and S4 interact solely with the simulator) and outputs a policy.
3. Every policy is evaluated via the *identical* `score_policy` function from S1. The VI score represents the theoretical maximum (optimum); regret = optimum − score.
4. S5 executes this on the baseline store from the lecture (K = 0), S6 executes it using the selected fee K, and S7 evaluates varying day budgets under fee K.
5. S8 records all metrics; S9 generates the final summary relying strictly on those recorded figures.

**Wrong input or unusable result.**
- S3a, S4a, and S4b undergo verification on minimal test cases first; if any check fails, subsequent execution halts.
- S3b: if `V` fails to converge within the maximum sweep limit, the policy is flagged as unconverged and excluded as the optimum.
- If any approach selects an illegal order (exceeding shelf capacity), the policy is invalid and omitted from scoring.
- S4a must never select an action outside `mask[s]`, whether during random exploration or when breaking ties among equal values in `q[s]`.
- If the performance gap between two approaches falls within the random variance across seeds, S9 reports "no clear difference yet" rather than declaring a winner.
- Setting K = 0 in S6 is prohibited, as the store parameters must genuinely change.

## 3. Constraints, assumptions and the reason for the split

(Dimension: Constraints, Assumptions and Justification of the Split.)

**Constraints.**
- All approaches: identical store, identical γ = 0.95, identical evaluation metric (S1), and the same 10 random seeds for stochastic methods. (S2, S3, S4, S5)
- S3 accesses the transition model `P`, `R` without simulating days; S2 and S4 simulate days without accessing `P`, `R`. (This constitutes the core distinction between the approaches.)
- S4a and S4b observe only single-day transitions: `s, a, r, s'`.
- Rely exclusively on `numpy`, finish in Colab within roughly 1 minute, without GPU or external APIs. (all)
- S6: K > 0, selected from our benchmark table with an explicit justification. S7: equal day budgets for both simulation-based approaches; the sweep requires at least 2,200 days to complete.
- Every figure in S9 must originate from my own notebook execution, explicitly stating the store (K), seeds, and day counts used.
**Assumptions.**

| Assumption | Matters for |
|---|---|
| Customer demand each day is independent and always follows the same known probability distribution. | S1, S3 (the math model is exact), S4 (the simulator acts just like the real shop) |
| The shop runs forever; γ = 0.95 means tomorrow's money is worth 95% of today's; stopping at 100 days just cuts the episode short. | S1 scoring, S3b, S4c (still looks ahead on day 100) |
| Starting stock is always 5, and we measure the score from there. | S1, all comparisons |
| Prices, costs, and the delivery fee do not change and are known. | S1, S6 |
| 10 random seeds are enough to see how much the results vary. | S5, S7, S9 |
| The default α, half-life, and ε for Q-learning work okay without extra tuning. | S4c, S7 |
| Simulated days cost nothing, while real-world days are expensive (100,000 days is about 274 years). | S7, S9 |

**Rationale for this decomposition.** Structuring the project this way supports an unbiased comparison: a single unified evaluation rule (S1), isolated modules for each approach determined by *the information accessible to them*, controlled experiments (S5–S7) that vary only one parameter at a time, and finally the written recommendation (S9). The functions I implement are compact and decoupled, allowing each component to be verified individually while ensuring that an error in one approach neither disrupts the others nor alters how scores are computed.

**Rejected alternative: end-to-end pipeline per method.** We could construct three completely standalone pipelines ("sweep: build + run + test", "VI: build + run + test", "Q-learning: build + run + test"), where each evaluates its own performance. I rejected this design because every approach would assess itself via a different metric (sweep via mean simulated reward, Q-learning via internal Q-values, VI via `V`). This would prevent an objective comparison and force us to duplicate the fee-variation and day-budget experiments three times. Relying on one shared evaluator and common test suite maintains fairness and eliminates redundant code.

**Most critical assumption.** Assuming that the exact demand distribution is known and stationary over time. If this premise fails, value iteration will compute the optimal policy for an *inaccurate* store model, and the simulator driving sweep and Q-learning will likewise be misaligned. Consequently, the benchmark labeled as the "optimum" for calculating regret would no longer represent the true best performance in practice.
