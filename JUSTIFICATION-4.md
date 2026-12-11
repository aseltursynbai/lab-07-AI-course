# JUSTIFICATION - which approach, and why

**Executive summary.** When a store incurs a delivery charge and can estimate its daily demand from historical sales data, I recommend **value iteration**. On my delivery-fee store (K = 300), it achieves the exact optimal policy with zero days of simulated experience. Conversely, the best order-up-to heuristic forfeits 1,896.2 tenge. When building a demand model is infeasible, yet a simulator is accessible, **Q-learning** serves as the runner-up: given 100,000 simulated days, it closely approaches the optimum (lagging by only 34.4 tenge on average). The **order-up-to sweep** remains viable solely for stores operating without a delivery fee.

All figures reported below stem from my own execution of `lab07_three_routes.ipynb` (saved alongside outputs and in `results.json`). Unless specified otherwise: γ = 0.95, initial inventory is 5, and the same ten random seeds (0–9) were applied. For Q-learning, I retained the standard step-size schedule (α = 0.5 decaying via α / (1 + n / 50), ε = 0.2; left unmodified). "Lecture store" denotes K = 0; "fee store" denotes K = 300 tenge per delivery.

## 1. What was held identical

- **Value iteration.** My `bellman_backup` routine evaluates `Q(s, a) = R(s, a) + γ Σ_s' P(s' | s, a) V(s')` across the entire state-action table simultaneously (`reward + gamma * einsum('ast,t->sa', p_next, v)`). It satisfied all three assertions in `check_bellman_backup`. On the lecture store, it converged in 386 sweeps (25,476 state-action backups, 0 days of experience), attaining a score of 8,460.2 tenge with the policy "order up to 4 whenever stock ≤ 3". This matches the top order-up-to threshold in Part 1 (level 4, 8,460.2), confirming that without a fixed fee, the optimal strategy is indeed an order-up-to policy.
- **Q-learning.** `epsilon_greedy` selects a random action *exclusively from feasible orders* (`mask[s]`) with probability ε; otherwise, it selects the valid order maximizing `Q`. Invalid actions are strictly avoided. `q_update` shifts a single table entry toward `r + γ max_{a'} Q(s', a')`, where the maximum spans only permissible actions. On the final day of a 100-day episode, the update still bootstraps from `s'`, since the 100-day boundary is merely a truncation rather than the true termination of the business. Both functions passed `check_q_learning`. A single trial (seed 0, 100,000 days, lecture store) achieved 0.0 regret and recovered the exact same policy as value iteration.
- **Order-up-to sweep.** Provided in the starter template; it consistently selected level 4 across every seed and both store configurations.
- **Identical conditions.** All three approaches were benchmarked on the identical store, identical γ, identical evaluation metric (`score_policy`, which is deterministic and noise-free), and the same ten seeds (Part 3 and Part 4b).

## 2. Why each approach behaves as it does

- **Value iteration** applies the Bellman optimality operator. Since γ < 1, this operator acts as a *contraction*: each sweep shrinks the maximum error in V by at least a factor of γ = 0.95. Consequently, V converges to the unique optimum V\*, and the greedy policy derived from V\* is globally optimal—which is why its score *defines* the true benchmark here. The drawback is that it requires full access to the transition model (`P` and `R`) and sweeps every state-action pair per iteration. While the 11 × 11 table makes this instantaneous here (0.03 s per trial on the fee store), scaling to large state-action spaces becomes computationally prohibitive.
- **Q-learning** converges to the identical fixed point from *sampled transitions* without requiring the underlying model. Each step replaces the full expectation over s' with a single observed daily transition, introducing variance into individual updates. It converges to Q\* provided every valid state-action pair is visited infinitely often (ensured via ε-greedy exploration) and the learning rates decay appropriately—not too rapidly (Σα = ∞, Σα² < ∞). The schedule α / (1 + n / 50) behaves asymptotically like 1/n, satisfying both Robbins–Monro conditions. A fixed α violates the second condition, explaining why the README notes that constant α *degrades* with additional training days. Furthermore, Q-learning is off-policy: it learns the optimal greedy policy while following an ε-greedy behavior policy.
- **The order-up-to sweep** performs no value estimation whatsoever. Instead, it evaluates a narrow *parametric family* of heuristics (11 rules of the form "replenish up to S") via simulation. When the optimal policy belongs to this family, the sweep locates it; otherwise, increasing the simulation horizon offers no benefit. This reflects structural **bias** (an overly restrictive policy class) rather than variance (insufficient samples). Introducing a delivery fee penalizes frequent daily orders, shifting the optimal strategy to an `(s, S)` threshold policy: "reorder only once stock drops low, then replenish up to S". Such a strategy lies *outside* the order-up-to family.

Ultimately, the three approaches trade **prior model knowledge** for **sample complexity**: value iteration leverages complete model knowledge (`P`, `R`) with zero samples; Q-learning requires zero model knowledge at the cost of extensive sampling; and the sweep combines sampling with a rigid structural assumption about the policy's form.
## 3. What was measured

**Why K = 300.** Part 4a shows that the regret of the best order-up-to rule grows when the fee grows: 0.0, 54.3, 352.1, 983.3, 1,896.2 and 2,864.5 tenge at K = 0, 50, 100, 200, 300, 400. When K = 300, the best policy is "order up to 6 when stock ≤ 1". This is clearly an (s, S) policy and very different from the order-up-to rule. I picked 300 instead of 100 (from template) or 200 (from README) to test the routes when delivery is expensive and the difference between methods is big.

**Lecture shop (K = 0, Part 3).**

| route | score mean | sd | regret mean | env steps | backups | sec/run |
|---|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 0.0 | 33,000 | 0 | 0.62 |
| value iteration | 8,460.2 | 0.0 | 0.0 | 0 | 25,476 | 0.06 |
| Q-learning (100,000 days) | 8,421.0 | 41.5 | 39.2 | 100,000 | 100,000 | 4.29 |

All three methods get (or almost get) the best score. Q-learning's average regret of 39.2 is close to its spread across seeds (sd 41.5, worst seed 8,341.5). So on this shop the routes are almost the same: with no fee, the simple sweep is enough.

**Fee shop (K = 300, Part 4b).**

| route | score mean | sd | regret mean | env steps | backups | sec/run |
|---|---|---|---|---|---|---|
| order-up-to sweep | 3,393.2 | 0.0 | 1,896.2 | 33,000 | 0 | 0.66 |
| value iteration | 5,289.4 | 0.0 | 0.0 | 0 | 24,618 | 0.03 |
| Q-learning (100,000 days) | 5,255.0 | 51.1 | 34.4 | 100,000 | 100,000 | 4.06 |

Here the difference is very clear: the sweep's regret (1,896.2) is much bigger than Q-learning's whole spread (sd 51.1, worst seed scored 5,126.0; in Part 4c its worst regret at 100,000 days is 163.5). The sweep has sd 0.0 because it chooses level 4 on every seed: its error comes from bias, not noise, just like I explained in §2.

**Same number of days (K = 300, Part 4c, regret in tenge, ten seeds).**

| days | Q-learning mean | Q-learning sd | Q-learning max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 749.4 | 438.9 | 1,506.4 | 2,200 | 1,973.0 | 2,434.2 |
| 3,000 | 367.9 | 322.0 | 1,122.5 | 2,200 | 1,973.0 | 2,434.2 |
| 10,000 | 302.5 | 337.0 | 958.3 | 9,900 | 1,919.3 | 2,126.4 |
| 30,000 | 79.2 | 60.1 | 194.8 | 29,700 | 1,896.2 | 1,896.2 |
| 100,000 | 34.4 | 51.1 | 163.5 | 99,000 | 1,896.2 | 1,896.2 |

Q-learning has a lower average regret than the sweep for **every** day budget. Even its worst seed is better than the sweep's average. The sweep stops getting better at 1,896.2 (it finds its best rule, but that rule has the wrong shape). Q-learning gets better when it has more days, but with few days its spread is very big (sd 438.9 at 1,000 days), so we cannot trust one short run.

## 4. The decision, and what would overturn it

**Recommendation: value iteration, for a store manager who incurs a delivery fee and can estimate daily demand from historical sales records.**

1. **It achieves the exact optimal return** across both store setups (regret 0.0). By contrast, the sweep forfeits 1,896.2 tenge on the fee store, while Q-learning still lags by 34.4 tenge on average after 100,000 days.
2. **It requires zero days of live experience.** As noted in the README, 100,000 days in a physical store equals roughly 274 years. All Q-learning benchmarks in 4c rely on a simulator; with limited days, its performance is weak and erratic (mean regret 749.4, worst-case 1,506.4 at 1,000 days).
3. **A simulator accurate enough for Q-learning already constitutes a model.** Constructing a reliable simulator requires knowing the underlying demand and cost structures. Once those are known, you can formulate `P` and `R` directly and solve the problem exactly. Q-learning becomes preferable only when you can observe daily transitions without being able to specify the mathematical model explicitly.
4. **It executes rapidly here**: 0.03 s per trial on the fee store, compared to 4.06 s for a single Q-learning trial.

**Runner-up: Q-learning**, suited for a manager who possesses a simulator (or extensive historical logs) without an explicit mathematical model, while facing a delivery fee. **The sweep** is worthwhile solely when no delivery fee applies: under that condition, the optimal strategy is an order-up-to policy (Part 3), and "replenish the shelf up to 4" is the simplest rule for store staff to follow.

**What would alter my recommendation.**
- **Zero fee (K = 0):** the sweep performs identically to value iteration (both achieve 8,460.2) and is far simpler to communicate.
- **Unknown or non-stationary demand:** the analytical model would be misspecified, causing value iteration to optimize for the wrong environment. An adaptive algorithm that learns directly from observed daily transitions would be preferable.
- **A substantially larger store** (numerous SKUs, high storage capacity): constructing and iterating over the transition matrix `P` would become computationally intractable, leaving sample-based learning as the sole viable route.
  
## 5. Limitations of this comparison

- **Limited to ten seeds.** Variance statistics (sd, min, max) derive from just ten trials per approach. Q-learning outcomes under tight budgets (sd 438.9 at 1,000 days) could shift with a broader sample of seeds.
- **Default Q-learning hyperparameters.** I kept α = 0.5, half-life 50, and ε = 0.2 untuned. Alternative schedules could improve or degrade convergence, meaning these runs do not necessarily reflect Q-learning's peak potential.
- **Assumption of model accuracy.** The "optimal score" used as the baseline for regret is computed from the exact same model supplied to value iteration. Should real-world demand diverge from this model (the primary risk identified in my DECOMPOSITION.md), value iteration would lose its edge. This experiment cannot capture that discrepancy because the simulator and the analytical model represent the identical store.
- **Single high-fee scenario.** K = 300 exceeds the unit profit margin of a single sold item (200 tenge), making deliveries unusually costly. Under lower delivery fees (Part 4a: 54.3 tenge at K = 50), the sweep incurs minimal loss.
- **Fixed initial inventory and discount factor.** All reported metrics assume an initial stock of 5 and γ = 0.95.
- **Execution times** (sec/run) were measured within a single Colab runtime and serve only as approximate indicators.
- **Synthetic environment.** Item prices, demand probabilities, and fees are synthetic rather than drawn from empirical retail data.

## 6. AI-use declaration

I consulted *Claude** to clarify the assignment requirements and plan the structure of the work. Afterward, it provided guidance on organizing and implementing the missing sections, as well as interpreting specific numerical outputs when certain results needed verification. All final code and documentation were reviewed and verified by me.
