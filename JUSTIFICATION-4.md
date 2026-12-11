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

## 4. The choice, and what would reverse it

**Recommendation: value iteration, for a shop manager who pays a delivery fee and can estimate daily demand from past sales.**

1. **It gives the exact best score** on both shops (regret 0.0). Meanwhile, the sweep loses 1,896.2 tenge on the fee shop and Q-learning still loses 34.4 on average after 100,000 days.
2. **It needs zero days of experience.** The README says that 100,000 days in a real shop is about 274 years. Q-learning's results in 4c are all from a simulator; with a small number of days, its result is bad and unstable (mean regret 749.4, worst 1,506.4 at 1,000 days).
3. **A simulator good enough for Q-learning is already a model.** To build a simulator, you must know the demand and costs. If you know them, you can already write `P` and `R` and solve the problem directly. Q-learning is only better when you can collect day samples, but cannot write down the math model.
4. **It is very fast here**: 0.03 s per run on the fee shop, while one Q-learning run takes 4.06 s.

**Second choice: Q-learning**, for a manager who has a simulator (or huge history of data) but no exact math model, and pays a delivery fee. **The sweep** is a good choice only when there is no fee: then the best rule is an order-up-to rule (Part 3), and "fill the shelf up to 4" is the easiest rule for shop workers to use.

**What would change my choice.**
- **No fee (K = 0):** the sweep works just as well as value iteration (both get 8,460.2) and is easier to explain.
- **Demand is unknown or changes over time:** then the model would be wrong, and value iteration would solve the wrong problem. A learning method that updates from real days would be better.
- **A much bigger shop** (many items, big storage): the table `P` would be too big to build and calculate, so a sample-based method would be the only option.
  
## 5. What this comparison cannot settle

- **Only ten seeds.** The spread numbers (sd, min, max) are from only ten runs per method. Q-learning results with few days (sd 438.9 at 1,000 days) might look different with more seeds.
- **Q-learning was not tuned.** I used default α = 0.5, half-life 50, and ε = 0.2. Different settings could make Q-learning better or worse, so my test does not show Q-learning at its absolute best.
- **We assume the model is right.** The "best score" used to calculate regret comes from the same model that value iteration uses. If real demand is different from the model (the riskiest assumption in my DECOMPOSITION.md), value iteration could lose its advantage. This lab cannot check that because the simulator and the model are the exact same shop.
- **One extreme case.** K = 300 is bigger than the profit from selling one item (200 tenge), so delivery here is very expensive. With smaller fees (Part 4a: 54.3 tenge at K = 50), the sweep loses very little.
- **One start stock and one γ.** All numbers are for start stock 5 and γ = 0.95.
- **Run times** (sec/run) are from one Colab session and are just rough estimates.
- **Fake shop.** Prices, demand, and fees are made up; I did not use real shop data.

## 6. AI-use declaration

I used **Claude** to understand the assignment—first to get the general idea of what I needed to do. After that, Claude gave me advice on what, how, and where to fill in the code. I also sent screenshots of the notebook outputs when the results or values were not clear to me. This work was done in collaboration with an AI tool.
