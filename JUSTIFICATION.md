# Justification — which route to run the shop

## 1. Recommendation

I recommend **value iteration** for the manager of a shop like this one that pays a delivery fee and can write down, or estimate from its sales records, the distribution of daily demand. At a fee of K = 200 tenge it reaches the optimum, `6,065.5` tenge, with `0` days of experience and `24,882` backups. The best order-up-to rule scores `5,082.2`, a regret of `983.3` tenge.

For a manager who does **not** know demand but has a simulator or a very long record, I recommend **Q-learning**: with the same fee its mean regret is `46.2` tenge after 30,000 days and `86.2` after 100,000. The **order-up-to sweep** is enough only when there is no delivery fee: on the lecture shop its regret is `0.0`.

## 2. What I measured

All three routes use the same shop, γ = 0.95, the same scoring rule (exact expected discounted return from the starting stock, endless shop) and the same ten seeds.

**Lecture shop (no fee).** Optimum `8,460.2`.

| route | score mean | sd | min | max | regret mean | days | backups |
|---|---|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0 |
| value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 100,000 |

**Fee K = 200.** Optimum `6,065.5`.

| route | score mean | sd | min | max | regret mean | days | backups |
|---|---|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 | 0 |
| value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 | 24,882 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 | 100,000 |

**Equal days, fee K = 200 (regret in tenge, mean / worst of ten seeds).**

| days | Q-learning | sweep (days it really used) |
|---|---|---|
| 1,000 | 641.8 / 1,424.8 | 1,004.2 / 1,192.5 (2,200) |
| 3,000 | 351.4 / 747.6 | 1,004.2 / 1,192.5 (2,200) |
| 10,000 | 204.6 / 687.3 | 1,004.2 / 1,192.5 (9,900) |
| 30,000 | 46.2 / 135.5 | 983.3 / 983.3 (29,700) |
| 100,000 | 86.2 / 373.9 | 983.3 / 983.3 (99,000) |

## 3. Why the numbers look like this

**Value iteration rests on the Bellman optimality equation.** The value of a stock level is the best one-step lookahead, `V(s) = max over a of [R(s, a) + γ · Σ P(s2 | s, a) · V(s2)]`. The operator on the right is a contraction with factor γ in the largest-difference norm, so repeating it from any start (zeros here) converges to one answer, and the greedy policy for that answer is optimal. That is why its score is the ceiling in every table and why it needs no days: it reads the model `P` and `R`. On the lecture shop it needed `386` sweeps.

**The sweep estimates the return of each rule by simulation, but it searches only one family.** Its estimates are noisy (the error of a mean shrinks with the square root of the number of episodes), yet its loss at K = 200 is not noise: all ten seeds picked level 4 (`sd 0.0`), and the exact scores of Part 4a show that level 4 is the best member of the family. The family "order up to S" orders on every morning when the stock is below S, so with a fee it pays 200 tenge even to buy one unit. The optimal rule waits: *order up to 6 when stock <= 2*. The family cannot express that, so more days cannot help: its regret is `983.3` at 30,000 and at 100,000 days.

**Q-learning is a sampled version of the same equation.** After each day it moves `Q(s, a)` towards `r + γ · max Q(s2, ·)`. This converges to the optimal table when every (stock, order) pair is tried again and again and the step sizes shrink in the right way (their sum diverges, the sum of their squares does not). The driver's ε = 0.2 keeps trying every legal order, and the step `alpha / (1 + n / half-life)` decays like `1/n`. When the 100-day episode is cut by the calendar, the update still looks ahead from the stock that day ended with, because the calendar is not the end of the shop (truncation, not termination); with a future worth zero the last day of every episode would teach a wrong value. With a finite number of days the table is still noisy, which shows up as the spread over seeds.

## 4. Why I chose K = 200

Part 4a shows the regret of the best order-up-to rule growing with the fee: `0.0`, `54.3`, `352.1`, `983.3`, `1,896.2`, `2,864.5` for K = 0, 50, 100, 200, 300, 400. I chose 200 because a unit's margin is 200 tenge (500 − 300), so a delivery of a single unit earns nothing, and the loss of the sweep is already large (`983.3`) while the optimal rule has a different shape from order-up-to (*order up to 6 when stock <= 2*). At 100 the loss (`352.1`) is clear but smaller; at 300 and 400 the picture is the same, only more extreme.

## 5. Defence of the choice

**"Q-learning needs no model, so it is the realistic one."** It needs no *model*, but it needs days. In my table it takes 30,000 days to get below `50` tenge of mean regret, which is more than 80 years of real trading; with 1,000 days its worst seed (`1,424.8`) is worse than the sweep's worst (`1,192.5`) and the sd is `355.3`. If a manager really has to learn from real days, the policy will be poor for years. Q-learning is the right tool when days are cheap (a simulator, a large record) or when the model cannot be written down.

**"The sweep is simplest."** At K = 0 it is as good as the optimum (`0.0` regret), so there I would not bother with anything else. But it is not model-free: it needs a simulator, which is already a model of demand. The only route that truly needs nothing but experience is Q-learning.

**"Value iteration is only exact if the model is right."** True; see the limits below. But a manager who has a sales history can estimate demand, and then the cost is `24,882` backups, which is nothing.

## 6. What would reverse the choice

- **No fee (K = 0):** all three reach the same policy; choose the sweep for simplicity.
- **Demand unknown and impossible to estimate:** choose Q-learning, with a simulator or many thousands of days.
- **A bigger problem** (a delivery delay, many products): the stock alone is no longer the state, the table `P` grows too large to write down, and value iteration stops being possible.
- **Very few real days and a manager who fears a bad year:** the spread of Q-learning (`sd 355.3` at 1,000 days) argues for a fixed rule, not for learning.
- **A much larger fee:** it makes value iteration's advantage bigger (regret of the sweep `1,896.2` at 300 and `2,864.5` at 400), not smaller.

## 7. What my comparison cannot settle

- It covers **one shop, one γ and one starting stock**, with invented prices. The scoring rule is an endless discounted shop; the difference between a 100-day and an endless shop for order-up-to-4 was `44.3` tenge, so the horizon matters a little.
- **Ten seeds** give only a rough spread. Q-learning's mean regret was `46.2` at 30,000 days and `86.2` at 100,000, so more days did not help here. I did not test why: it may be noise from ten seeds, or the step size and ε I did not tune. I cannot tell from these tables.
- Q-learning ran with the **default settings** (α = 0.5, half-life 50, ε = 0.2). A different setting could change the equal-days table.
- Only **one fee** (K = 200) was used for all three routes; the other fees compare only the sweep with value iteration.
- Value iteration used the **true** `P` and `R`. I did not test what a wrong demand estimate would cost, so I cannot say how robust it is outside this synthetic shop.
- Demand never changed during a run; I cannot say what happens when it drifts.
- The seconds per run are from one machine and are not a fair measure of cost.

## 8. AI-use declaration

I used Claude (Anthropic's AI assistant) in this assignment. I used it to (1) draft the three functions I had to write (`bellman_backup`, `epsilon_greedy`, `q_update`) and to run the notebook's code outside Colab, so that I could check my own Colab outputs against it; (2) draft `DECOMPOSITION.md` and `JUSTIFICATION.md`, which I then read, checked and edited. I ran the notebook myself in Google Colab, and every number in this file is one that my notebook printed (I compared each against the output and `results.json`). I can explain the principles cited above: the Bellman optimality equation and why value iteration converges (contraction), why the sweep is limited to its family of rules, and why Q-learning needs exploration, decaying steps and the truncation correction. The choice of the fee, the recommendation and the conditions that would reverse it are my own decisions, argued from the tables above.
