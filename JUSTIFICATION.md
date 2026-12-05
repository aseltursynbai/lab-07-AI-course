# JUSTIFICATION — which route, and why

Every number below was printed by my notebook (and is in `results.json`). Unless I say otherwise: γ = 0.95, ten seeds (0 to 9), score = exact expected discounted return from start stock 5 in an endless shop, regret = optimum minus score, in tenge. "Lecture shop" means no delivery fee; "fee shop" means a fee of K = 200 tenge per delivery.

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three functions: `bellman_backup` (value iteration's lookahead), `epsilon_greedy` (Q-learning's choice) and `q_update` (its update). The shop, the drivers (`run_value_iteration`, `run_q_learning`, `run_order_up_to_sweep`), the scoring and the comparison were supplied. My checks passed: `check_bellman_backup` (three tests: with `v = 0` the lookahead is the expected reward; with a constant `v` it is that reward plus γ times the constant; and for a lumpy `v` it equals the average over the demand distribution at five (stock, order) pairs) and `check_q_learning` (the best legal order at ε = 0, only legal orders at ε = 1, about 80-90 % greedy at ε = 0.2, and one update that moves `Q(2, 1)` to 18.7 and changes nothing else). They do **not** test that value iteration converges or that Q-learning learns anything: those are shown only by the comparison itself.

**What was the same for all three routes:** the shop, γ = 0.95, the scoring rule (`score_policy`) and the ten seeds (`SEEDS`, in Part 1 of the notebook). **What was not the same:** the days each route used (the sweep 33,000, value iteration 0, Q-learning 100,000 in the main tables), which is part of the comparison and not a flaw, and in the equal-days table the sweep must use at least 2,200 days (two episodes for each of 11 levels).

## 2. Why each route behaves as it does

**Value iteration: the Bellman optimality equation and contraction.** The value of a stock level is the best one-step lookahead, `V(s) = max over a of [R(s, a) + γ · Σ P(s2 | s, a) · V(s2)]`. The operator on the right shrinks the largest difference between two value vectors by a factor γ, so repeating it from any start converges to one answer, and the greedy policy for it is optimal. This predicted that value iteration would be the ceiling, and it was: its regret is `0.0` by definition, no route scored above it, and it needed `386` sweeps and `25,476` backups on the lecture shop and `24,882` backups on the fee shop, with no days at all. **Where it stops applying:** when `P` and `R` are not known or are wrong, or when the state is so big that the table cannot be written down (a delivery delay, many products). Then the optimum it finds belongs to a shop that does not exist, or it cannot run.

**Order-up-to sweep: Monte Carlo estimation inside a family of rules.** It estimates the return of each rule by simulation (the error of a mean falls with the square root of the number of episodes) and keeps the best of a family with one parameter. On the lecture shop the optimal policy is itself in that family ("order up to 4 when stock <= 3"), so the sweep reached the optimum: score `8,460.2`, regret `0.0`, `sd 0.0`. On the fee shop the optimum is "order up to 6 when stock <= 2", which is not in the family (an order-up-to rule orders on every morning when stock is below S, so with a fee it pays 200 tenge even for one unit). All ten seeds picked level 4 and the exact scores of Part 4a show that level 4 is the best member of the family, so its regret of `983.3` is not noise but the price of the family, and more days do not remove it: it stays `983.3` at 30,000 and at 100,000 days. **Where it stops applying:** when the best policy has a waiting threshold (a delivery fee), and whenever you have no simulator.

**Q-learning: a sampled Bellman equation (stochastic approximation).** After each day it moves `Q(s, a)` towards `r + γ · max Q(s2, ·)`. This converges to the optimal table if every (stock, order) pair is tried again and again and the step sizes shrink so that their sum diverges and the sum of their squares does not. The driver gives both: ε = 0.2 keeps trying every legal order, and the step `alpha / (1 + n / half-life)` decays like `1/n`. A calendar cut is truncation, not termination: the update of the last day of an episode still looks ahead, because a shop with a future worth zero would teach wrong values. This led me to expect a policy close to the optimum with a spread across seeds, and that is what I saw: fee shop mean regret `86.2`, sd of the score `108.2`, worst seed `5,691.6` against the optimum `6,065.5`. **Where it stops applying:** when days are not cheap (a real shop's days are real days) or when the table is too large to visit.

## 3. What was measured

**Conditions.** Lecture shop and fee shop (K = 200), ten seeds, γ = 0.95, Q-learning with α = 0.5, half-life 50 and ε = 0.2 (the driver's defaults, not tuned), 100,000 days for Q-learning, 30 episodes per level for the sweep. Anyone can reproduce this from the notebook and `results.json`.

**Lecture shop** (optimum `8,460.2`, ten seeds):

| route | score mean | sd | min | max | regret mean | days | backups |
|---|---|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0 |
| value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 100,000 |

**Fee shop, K = 200** (optimum `6,065.5`, ten seeds):

| route | score mean | sd | min | max | regret mean | days | backups |
|---|---|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 | 0 |
| value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 | 24,882 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 | 100,000 |

**Equal days, fee shop, ten seeds** (regret in tenge, mean / worst of ten):

| days | Q-learning | sweep (days it really used) |
|---|---|---|
| 1,000 | 641.8 / 1,424.8 | 1,004.2 / 1,192.5 (2,200) |
| 3,000 | 351.4 / 747.6 | 1,004.2 / 1,192.5 (2,200) |
| 10,000 | 204.6 / 687.3 | 1,004.2 / 1,192.5 (9,900) |
| 30,000 | 46.2 / 135.5 | 983.3 / 983.3 (29,700) |
| 100,000 | 86.2 / 373.9 | 983.3 / 983.3 (99,000) |

**Why K = 200.** Part 4a (exact scores, lecture shop with a fee) gives the regret of the best order-up-to rule for K = 0, 50, 100, 200, 300, 400: `0.0`, `54.3`, `352.1`, `983.3`, `1,896.2`, `2,864.5`. I chose 200 because a unit's margin is 200 tenge (500 minus 300), so a delivery of a single unit earns nothing; the sweep's loss is already large (`983.3`); and the optimal rule has a different shape from order-up-to. At 100 the loss (`352.1`) is clear but smaller.

**Why regret and not the score.** With a fee the scores can be near or below zero, where a percentage means nothing; regret is measured from the same optimum for every route, in tenge. **Why the same seeds:** so that the routes meet the same demand and differences come from the routes, not from lucky demand.

## 4. The choice, and what would reverse it

**I recommend value iteration** for the manager of a shop like this one, with a delivery fee, who knows the demand distribution or can estimate it from sales records (so who has the table `P`). For that manager a day of experience is a real day, and value iteration needs none: it reached the optimum (`6,065.5`) with `24,882` backups, while the best order-up-to rule lost `983.3` and Q-learning lost `86.2` on average even after 100,000 days.

**Against the alternatives.** Against the sweep it wins by `983.3` tenge at K = 200, and the sweep cannot close the gap by running longer. Against Q-learning it wins by `86.2` on average, and with no spread: Q-learning's score had sd `108.2` and its worst seed lost `373.9`. Q-learning needs 30,000 days to get its mean regret to `46.2`, which is more than 80 years of real trading; with 1,000 days its worst seed (`1,424.8`) was worse than the sweep's worst (`1,192.5`).

**What would reverse the choice.**
- **No fee (K = 0):** all three reach the same policy (regret `0.0`, and Q-learning `39.2`); choose the sweep, the simplest.
- **Demand unknown and impossible to estimate, but days are cheap** (a simulator, or a very large record): choose Q-learning. It is the only route that needs nothing but experience.
- **A bigger problem** (a delivery delay, many products): the table `P` cannot be written down, so value iteration is out.
- **Very few real days and a manager who fears a bad year:** Q-learning's spread (`sd 355.3` at 1,000 days) argues against learning on live days.
- **A larger fee** strengthens the choice: the sweep's regret is `1,896.2` at K = 300 and `2,864.5` at K = 400.

## 5. What this comparison cannot settle

- **One shop, one γ, one starting stock, invented prices.** The scoring rule is an endless discounted shop; for order-up-to-4 the difference from a 100-day shop was `44.3` tenge.
- **Ten seeds** give a rough spread. Some of my differences are smaller than it: Q-learning's regret of `39.2` on the lecture shop is about one sd (`41.5`), and its mean regret of `46.2` at 30,000 days against `86.2` at 100,000 days is smaller than the sd at 100,000 days (`108.2`), so I cannot say that more days made it worse or that it is only noise. I did not test why.
- **Q-learning's settings were not varied** (α = 0.5, half-life 50, ε = 0.2). A different step size or ε could change the equal-days table.
- **Only one fee (K = 200) was run for all three routes**; for the other fees only the sweep against value iteration was measured.
- **Value iteration used the true `P` and `R`.** I did not test what a wrong demand estimate costs, so I do not know how much of its advantage survives in a real shop. Demand never drifted in a run.
- The seconds per run are from one machine and I did not use them.

**What I would run next:** 100 seeds, a few settings of α and ε, value iteration on a deliberately wrong demand distribution, and all three routes at several fees. This tempers my claim in section 4: the ranking of the sweep against the others at K = 200 is solid (the gap is far above any spread), but the ranking of Q-learning against value iteration (`86.2`, spread `108.2`) is not as certain as the ranking against the sweep.

## 6. AI-use declaration

I used Claude (Anthropic's AI assistant) in this assignment. I used it (1) to draft the three functions I had to write (`bellman_backup`, `epsilon_greedy`, `q_update`) and to run the notebook's code outside Colab, so that I could compare my Colab outputs with another run; (2) to draft `DECOMPOSITION.md` and `JUSTIFICATION.md`, which I then read, checked against my notebook's output and edited. I ran the notebook myself in Google Colab, and every number in this file is one that my notebook printed. I can explain the principles cited above: why repeating the Bellman lookahead converges (contraction), why the sweep is limited to its family of rules, and why Q-learning needs exploration, shrinking step sizes and the truncation correction. The choice of the fee, the recommendation and the conditions that would reverse it are my own decisions, argued from the tables above.
