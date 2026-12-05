# JUSTIFICATION: which route, and why

## 1. What was held identical

I wrote bellman_backup, epsilon_greedy and q_update [edit: say honestly which parts you wrote yourself and which you got help with]. The supplied code did the rest. Both checks passed: check_bellman_backup said all three tests passed and check_q_learning said all tests passed. These checks only test small cases, so they do not prove that the routes work on the whole shop. The full runs help with that: value iteration and the sweep gave the same optimum on the lecture shop.

The same for all three routes: the shop (the lecture shop in Part 3, the shop with fee K = 100 in Part 4), gamma = 0.95, the exact scoring rule, and the same ten seeds (0 to 9). What was not the same is the number of days. In Part 3 the sweep used 33,000 days, Q-learning 100,000 days and value iteration 0 days. In 4c the budgets were equal, but the sweep needs at least 2 episodes, so it used 2,200 days at budgets 1,000 and 3,000, and 9,900, 29,700 and 99,000 days at the other budgets.

## 2. Why each route behaves as it does

**Order-up-to sweep.** It only checks rules of the form "order up to S". It can only be as good as the best rule in that family. At fee 0 the optimal policy is "order up to 4 when stock <= 3", which is in the family, so the sweep got regret 0.0. With fee K = 100 the optimal policy is "order up to 5 when stock <= 2", which is not in the family, so the sweep stayed at regret 352.1 whatever the number of days (352.1 at 30,000 and at 100,000 days). It stops being useful when the best policy has another shape.

**Value iteration.** It repeats the Bellman backup. The backup moves the values closer to one fixed answer each time, so the values stop changing and the policy is exactly optimal. I expected it to settle and it did: 386 sweeps on the lecture shop, 25,146 backups at K = 100, in about 0.02 seconds. It stops applying when there is no table of transitions and rewards, because it cannot run without it.

**Q-learning.** It is the same kind of backup, but done on one sampled day at a time instead of over the whole table. It should get closer to the optimum with more days, if every (state, order) pair is visited often and the step size gets smaller. I expected regret to fall with days. It did from 1,000 to 30,000 days (844.1 to 81.1 at K = 100), but not from 30,000 to 100,000 (81.1 to 81.8). It stops being useful when days are expensive: with few days (1,000) it was worse than the sweep.

## 3. What was measured

All numbers come from my notebook. Scoring rule: exact expected discounted return in the endless shop, gamma = 0.95, start stock 5. Seeds 0 to 9. Q-learning: step size alpha / (1 + n / 50) with alpha = 0.5 and epsilon = 0.2 [edit: say if you changed these; the notebook shows the defaults]. Regret is the optimum minus the route's score.

Lecture shop, optimum 8,460.2 tenge: sweep regret 0.0 (33,000 days), value iteration regret 0.0 (0 days, 25,476 backups, 0.02 s), Q-learning mean regret 39.2, sd 41.5 (score min 8,341.5, max 8,460.2; 100,000 days, 4.43 s per run).

Fee K = 100, optimum 7,123.3 tenge: sweep regret 352.1 (picked level 4 in every seed, sd 0.0), value iteration regret 0.0, Q-learning mean regret 81.8, sd 86.7 (score min 6,827.3, max 7,123.3; 100,000 days, 4.46 s per run).

I chose K = 100 from the table in 4a [edit: change this if your reason was different]. At K = 0 the sweep already finds the optimum, at K = 50 its regret is only 54.3, and at K = 100 it is 352.1, so it clearly loses. Larger fees make the sweep lose even more (983.3 at K = 200, 2,864.5 at K = 400), but they also make the optimum smaller (4,568.7 at K = 400).

I compared regret and not score because the scores are big numbers that change with the fee, and regret says in tenge how far a route is from the best possible. I used the same seeds for every route so that a difference between routes does not come from different random days.

Q-learning against the sweep with the same days at K = 100 (mean regret): 1,000 days: 844.1 against 370.9; 3,000 days: 330.4 against 370.9; 10,000 days: 136.0 against 370.9; 30,000 days: 81.1 against 352.1; 100,000 days: 81.8 against 352.1.

## 4. The choice, and what would reverse it

If the manager has the table of transitions and rewards, I recommend value iteration. It gave regret 0.0 with 0 days of experience and about 0.02 seconds, at both fees. Nothing else matches that.

If the manager only has days, I would use Q-learning, but only with enough days. With 10,000 days Q-learning had mean regret 136.0 against 370.9 for the sweep. With 3,000 days the means are 330.4 against 370.9, which is close, and with 1,000 days the sweep was better (370.9 against 844.1). A real day costs a day. The README says 100,000 days is about 274 years, so 10,000 days is about 27 years. In a real shop these budgets are not possible, and Q-learning is realistic only with a simulator.

What would change my recommendation: with no delivery fee the sweep matches the optimum (regret 0.0) with 33,000 simulated days and is simpler than Q-learning, so I would choose the sweep. With a table, value iteration. With only a very small number of days, the sweep (at least until about 3,000 days).

## 5. What this comparison cannot settle

I used ten seeds, one lecture shop and one shop with K = 100. In Part 4 I compared all three routes only at K = 100, and 4a compares only the sweep and value iteration at the other fees. I did not change alpha, the half-life or epsilon, so a different Q-learning setting could give different results.

Some differences are smaller than the spread between seeds. At 3,000 days, Q-learning beats the sweep by 40.5 on average (330.4 against 370.9), but its sd is 286.2, so this is not a finding. Between 30,000 and 100,000 days the Q-learning means are 81.1 and 81.8, which is no difference, while the sd rose from 64.5 to 86.7 and the worst seed from 233.2 to 296.0. I did not look at why more days did not help. The ranking at 10,000 days and above (Q-learning better than the sweep) looks more reliable, because the gap (136.0 against 370.9) is bigger than the spread (sd 152.5), but I would not say it is certain. To make it more reliable I would run more seeds, try several step sizes and epsilons, and check other fees. This makes my recommendation in section 4 weaker for Q-learning than for value iteration.

## 6. AI-use declaration

I used Claude (Anthropic) in this assignment for these things:

- It guided me through GitHub and Colab step by step: how to fork the repository, how to edit and commit DECOMPOSITION.md and JUSTIFICATION.md in the web editor, how to run the notebook, and how to download and upload the notebook and results.json.
- It explained the theory in simple words: what the shop, the policy, the state and the reward are, how the three routes work (order-up-to sweep, value iteration, Q-learning), and what regret means.
- It gave me directions for my own thinking, for example what to look at in the tables and what the sections of the templates ask for.
- It wrote first drafts of DECOMPOSITION.md and of this file from the numbers in my own notebook output and results.json.
- It did not write the code of bellman_backup, epsilon_greedy and q_update, and it did not choose the fee K. I chose K = 100 because the fee is realistic: it is half of the 200 tenge margin of one unit.

I read the drafts, changed the wording, and checked that every number is in my notebook output or in results.json. I can explain the ideas behind the three routes myself.
