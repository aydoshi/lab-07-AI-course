# DECOMPOSITION: the task in named parts, before any code

The task: for one shop, get an ordering policy in three ways (order-up-to sweep, value iteration, Q-learning), score all three with the same rule, change one condition of the shop, and write which way I would recommend.

## 1. The subproblems

1. **Scoring.** One function that gives a policy a number: its expected discounted return in the endless shop. Every route is judged only by this number.
2. **Order-up-to sweep.** Try different levels S, score each one, keep the best.
3. **Value iteration.** Use the table of transitions and rewards, repeat the backup until the values stop changing, read the best policy from them.
4. **Q-learning.** Learn from days only. Two small parts inside: choosing an order (epsilon-greedy) and updating one Q value.
5. **Comparison.** Run the three routes on the same shop and the same ten seeds, and compare regret, days used, backups and time.
6. **Changing one condition.** Add a delivery fee K, run everything again, and also give the sweep and Q-learning the same number of days.
7. **Recommendation.** Read the tables and write which route to pick and when I would pick another.

Nothing in the task is left without a part: getting the policies is 2, 3, 4, scoring is 1, changing the condition is 6, the written choice is 7. Number 5 connects them. Only part 1 gives scores, only part 3 uses the table, only part 4 learns from days, so the parts do not repeat each other. I kept 1 and 5 separate because 1 is a tool that every route uses and 5 only collects results.

## 2. Inputs, outputs and data flow

- Scoring: gets a policy and the shop settings, gives one number in tenge.
- Sweep: gets the shop and a list of levels S, gives the best S and its score.
- Value iteration: gets the transitions, the rewards and gamma, gives the values V and the best policy.
- Q-learning: gets the shop simulator, a number of days, epsilon and a step size, gives the Q table and its policy.
- Comparison: gets the three policies, scores them, and gives a table with regret, days, backups and seconds.
- Changing the condition: gets the fee K and the day budgets, gives the same table again.
- Recommendation: gets the tables, gives the written text.

The order is: value iteration first, because its result is the best possible and regret is measured against it. Then the sweep and Q-learning give their policies. Then the scoring function turns all policies into numbers. Then the comparison puts them in one table. Then I change the fee and repeat. At the end I write the recommendation. If value iteration does not settle, or a route gives a policy that is not allowed, I report it and do not use that result.

## 3. Constraints, assumptions and the reason for the split

Constraints: every route uses the same shop, the same gamma of 0.95 and the same scoring. Value iteration may use the table, the other two may not. The routes with randomness use the same ten seeds. In part 6 the sweep and Q-learning get the same number of days.

Assumptions: the table I am given describes the shop correctly, the shop does not change over time, and ten seeds are enough to see how much the results vary.

Why this split: the three routes need different things, a simulator, a table, or only days, so they are separate parts. Another split I thought about was three full pipelines, one for each route, each with its own scoring. I did not choose it because then the routes could be scored in different ways and regret would not be comparable. One scoring part fixes this.

The assumption that would hurt most is the table being wrong. Regret is measured against the value iteration result, so a wrong table would make every regret wrong.
