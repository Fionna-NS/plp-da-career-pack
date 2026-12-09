# Interview Preparation

Fionna Sibora | Data Analysis, PLP / 1MILLION DEV COHORTS

Examples come from my capstone, *PesaPap Growth Analytics* (synthetic mobile-money data: 3,000 users, 11,543 clean transactions, KES 15.4M total value).

## Technical questions

### 1. Explain a LEFT JOIN

A LEFT JOIN returns every row from the left table and the matching rows from the right table. Where there is no match, the right-hand columns are NULL. I use it when I must not lose the left-hand rows.

In my capstone, I joined `users` to `transactions` with a LEFT JOIN to calculate value per user by acquisition channel. That kept users who never transacted in the denominator, so value per user was not inflated. An INNER JOIN would have dropped them and made every channel look better than it was.

### 2. How do you handle missing data?

First I find out why it is missing and how much there is. Then I choose based on the column and the question: drop the rows, impute, or flag and keep them.

In my capstone, 250 of 12,120 transaction rows (about 2%) had no amount. Because an amount is money, I dropped those rows rather than filling in an average, which would have invented revenue and hidden the real spread. I logged the count in the cleaning log so the decision is visible. For a non-financial field, such as a missing county, I would more likely keep the row and label it "Unknown". If the missing values followed a pattern, such as one product or channel, I would investigate before dropping anything, because dropping could bias the result.

### 3. Mean versus median

The mean is the sum divided by the count, and it is pulled by extreme values. The median is the middle value and is robust to outliers. I report the median when the data is skewed, and the mean when I need totals, because the mean multiplied by the count gives the total.

Transaction amounts are right-skewed: a few large transactions pull the mean above the median. In my capstone I used a log scale to look at the distribution, and I used the average transaction (KES 1,331) only alongside the total and count. For "what does a typical transaction look like," I would quote the median.

### 4. What does a p-value mean?

A p-value is the probability of seeing a result at least as extreme as the one observed, if there were truly no effect. It is not the probability that the hypothesis is true, and it does not measure the size or importance of an effect.

In my capstone's A/B test, variant B converted 13.3% against 10.9% for A, and a two-proportion z-test gave p = 0.046. That means that if A and B truly converted at the same rate, a gap this large would appear by chance about 4.6% of the time. It was just under the 5% line, and the confidence interval for the lift ran from about 0 to 4.7 points. So I called B promising, not proven, and recommended extending the test before rolling it out.

### 5. How would you investigate a sudden drop in sales?

I work from the data upward, and I check for data problems before I look for business causes.

1. **Confirm it's real.** Check for a broken pipeline, missing days, duplicated or dropped records, or a definition change. Compare against a second source if there is one.
2. **Size and timing.** Which day did it start? Is it a step change or a gradual slide? Compare with the same period last year to rule out seasonality, holidays or pay-day effects.
3. **Break it down.** Split by channel, region, product, customer segment, device and new versus returning customers. A drop concentrated in one segment points to the cause. A uniform drop points to something systemic.
4. **Decompose the metric.** Sales = traffic × conversion × average order value. Find which part moved.
5. **Look for causes.** Price changes, promotions ending, stock-outs, outages, competitor actions, a change in acquisition spend.
6. **Report.** State what is confirmed, what is likely and what is unknown, and recommend a next step, such as a test or a fix.

In my capstone I used the same approach on a smaller scale: when the monthly trend fell after April, I checked the data and found that signups had stopped and activity decays after signup. It was the tail of the last cohorts, not a business collapse, so I restricted the trend to January to June and said so in the limitations.

## Behavioural questions (STAR)

*Both stories below are drafts built from what happened during my capstone. Edit the details so they describe exactly what I did, and fill in the bracketed results.*

### Story 1: Delivering under a tight deadline

**Situation.** I had two days to deliver a full capstone before Demo Day: cleaning, SQL, statistics, a dashboard, an executive summary and a presentation.

**Task.** I needed a complete, reproducible project that I could present and explain, with limited time.

**Action.** I chose a dataset I already knew, my Week 5 PesaPap work, and extended its generator so the data had real patterns and quality problems to find. I wrote a plan that put the demo-critical pieces first (analysis, dashboard, slides, rehearsal) and the polish (README, repo clean-up) after. I built the work in order, from the cleaning function to SQL to the analysis and dashboard, and checked each result before building on it.

**Result.** [Fill in what actually happened: for example, I had the analysis, dashboard and slides ready before the Demo Day slot, and the repo reproducible from a fresh clone.]

### Story 2: Catching a data error before it reached the report

**Situation.** While building my EDA notebook, my charts and segment counts didn't match my SQL results. The notebook showed 12,000 transactions and 2,943 active users, while my cleaned data had 11,543 transactions and 2,910 active users.

**Task.** Find out why the numbers disagreed before using them in a report, because a mismatch would undermine every recommendation.

**Action.** I compared the row counts and date ranges across the notebooks and found that the EDA notebook was reading an old, uncleaned database file from an earlier session. I replaced it with the cleaned database and added a check cell that prints the row count and latest date. Then I re-ran every cell.

**Result.** All three notebooks reconciled to the same totals (11,543 transactions, KES 15,360,691, 2,910 active users), and the dashboard matched them too. I now add a reconciliation check at the top of any analysis that reads from a database.
