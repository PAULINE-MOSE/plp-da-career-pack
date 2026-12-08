# Interview Preparation

## Technical questions

### 1. What is a LEFT JOIN?
A LEFT JOIN returns every row from the left table, plus the matching rows from the right table. Where there is no match, the right-hand columns are `NULL`. An INNER JOIN would drop the unmatched rows.

In my capstone I used `users LEFT JOIN transactions` to measure activation by channel. Users who never transacted still counted in the denominator, so activation was 56.2% for Referral and not an inflated 100%. Two traps: use `COUNT(DISTINCT user_id)` because joins repeat rows, and put filters on the right table in the `ON` clause, because a `WHERE` filter on it turns the LEFT JOIN into an INNER JOIN.

### 2. How do you handle missing data?
First I find out how much is missing and why: random, linked to another variable, or missing because of the value itself. Then I choose by impact: drop the rows if few and random; fill with the median for skewed numbers; label categories as "Unknown"; and always keep a flag column so the fill can be undone. I never fill silently.

In my agent-network project 20 of 600 amounts (3.3%) were missing. Dropping them would delete real transactions, and the mean was skewed by outliers, so I filled them with the median by transaction type, added an `amount_imputed` flag, and showed the filled values were only 1.3% of total value.

### 3. Mean versus median?
The mean is the sum divided by the count, and a few extreme values pull it. The median is the middle value and ignores extremes. For skewed data such as money amounts, the median describes a typical case better.

In that same project five payments of KES 250,000 pushed the mean transaction to about KES 4,574 while the median stayed at KES 1,776. I reported the median as the typical payment and flagged the outliers instead of letting them drive the story.

### 4. What does a p-value mean?
A p-value is the probability of seeing a result at least as extreme as ours if the null hypothesis (no real effect) were true. It is **not** the probability that the null is true, and it says nothing about how big or important the effect is.

In my A/B test of a new sign-up screen, p = 0.005, so a 3.3-point conversion gap would be very unlikely by chance and I rejected the null. In my capstone test of another onboarding screen, p = 0.53 meant the gap could easily be chance. That is no evidence of an effect, not proof of no effect, so I reported the confidence interval and the sample size needed (about 2,350 users per group).

### 5. How would you investigate a sudden drop in sales?
1. **Check the data first:** missing days, duplicates, late-loading data or a changed definition. Many "drops" are data problems.
2. **Size and time it:** when did it start, and is it one metric? Split revenue into orders multiplied by average order value.
3. **Segment it:** by branch, product, channel, region and new versus returning customers, to see where the drop is concentrated.
4. **Compare:** with the same period last year (seasonality), promotions, price changes, stock-outs, outages and holidays.
5. **Form hypotheses and test them** with data, then report the most likely cause with my confidence, a recommended action, and what to monitor.

In my capstone, GMV fell 28.7% in June. Segmenting showed the extract had no signups after April while existing users kept churning, so the drop was a lack of new users plus churn, not a data fault.

## Behavioural questions (STAR)

### A. Tell me about a time you found a problem in your data
**Situation.** For a PesaPap growth-analytics project, the Head of Growth needed a KPI scorecard and a rollout decision from a 12,000-transaction extract.
**Task.** I had to give trustworthy numbers without silently using or deleting bad data.
**Action.** I wrote a validation query and found **3,737 transactions (31.1%) dated before the user signed up**, affecting 1,749 users and KES 5.0M of value. I could not tell whether the signup date or the transaction date was wrong, so I excluded those rows through a SQL view, kept them in the database for audit, documented why in the notebook and flagged the source system for a fix.
**Result.** All KPIs used 8,263 valid transactions (2,716 active users, 90.5% activation), and my memo named the issue as a caveat so nobody over-trusted the figures. The reviewer specifically noted the issue was found, quantified and handled.

### B. Tell me about a time you had to deliver a result people might not want
**Situation.** In my capstone, the natural story was "roll out the new onboarding screen".
**Task.** Give an honest recommendation to the Head of Growth based on the test.
**Action.** The chi-square test gave p = 0.53, with groups at 23.8% and 24.7%. Instead of hunting for a favourable cut of the data, I reported it as inconclusive, calculated that about 2,350 users per group were needed, and moved the budget recommendation to results that were solid: Referral users churn 24 points less than Social users (p < 0.001).
**Result.** The executive summary gave three quantified actions, including about +KES 16,600 in fees per 1,000 users acquired through Referral, and clearly separated what we know from what we do not. Reviewers' feedback highlighted my interpretation of the statistics in business terms.
