# BingePlay · Streaming analytics

**Umar Suhail · UNLOX Data Science · Week 4 · January–June 2024**

[Executed notebook](bingeplay_umar.ipynb) · [PDF report](BingePlay_Umar.pdf) · [All 521 churn signals](churn_signals.csv)

BingePlay wants to understand who signs up, what keeps people watching and where subscription value may be slipping. The analysis uses 3,000 users, 4,497 subscriptions, 100 shows, 100,351 viewing sessions and 5,000 ratings.

## Decisions supported by the data

- **Revenue reporting.** Check the service start date before reporting June revenue. The 49 July starts account for ₹13,951 of the difference between the two definitions.
- **Plan fit.** Six higher-tier viewers consumed only Basic content. The 198 others with no sessions need an activation test before any inference about content preferences.
- **Retention.** Compare a reactivation message for the 97 viewers who stopped watching with personalised recommendations for the 424 who reduced their viewing. Measure subsequent watch time against a control group.

## Questions, results and methods

### Foundations

**Q1 · Active revenue.** 2,340 subscriptions generate ₹784,260 per month under the stated status and end-date filter. 49 start in July. Requiring service to have started by 30 June leaves 2,291 subscriptions and ₹770,309 monthly revenue. Use the latter for the June snapshot.

**Q2 · Signup momentum.** May and June tied at 600 signups each. January through June recorded 350, 400, 500, 550, 600 and 600. Growth levelled off in June. The six months sum to all 3,000 registrations.

**Q3 · Device analytics.** 100,349 identified sessions account for 3,009,117 minutes. Mobile leads with 50,172 sessions. Laptop has the highest completion rate at 60.51%. Two anonymous sessions were excluded. Completion rates span just 0.72 percentage points across devices.

| device_type | sessions | minutes_total | avg_minutes | completion_pct |
| --- | --- | --- | --- | --- |
| Mobile | 50172 | 1504355 | 29.98 | 60.24 |
| TV | 27981 | 840595 | 30.04 | 59.98 |
| Laptop | 15105 | 453434 | 30.02 | 60.51 |
| Tablet | 7091 | 210733 | 29.72 | 59.79 |

**Q4 · Rating distribution.** 3,567 of 5,000 ratings were four or five stars (71.34%). Five stars led by just five votes over four stars. Each percentage uses all ratings as its denominator.

| stars | ratings | pct | four_plus_pct |
| --- | --- | --- | --- |
| 1 | 234 | 4.68 | 71.34 |
| 2 | 352 | 7.04 | 71.34 |
| 3 | 847 | 16.94 | 71.34 |
| 4 | 1781 | 35.62 | 71.34 |
| 5 | 1786 | 35.72 | 71.34 |

**Q5 · Originals versus acquired titles.** 30 originals averaged 7.92 on IMDb. The 70 acquired titles averaged 6.63. Originals led by 1.29 points. Average release years were 2020.37 and 2020.73 respectively. The rating gap alone cannot establish a return on production costs.

| source | titles | avg_imdb | avg_year |
| --- | --- | --- | --- |
| Original | 30 | 7.92 | 2020.37 |
| Acquired | 70 | 6.63 | 2020.73 |

### Joins and subqueries

**Q6 · Binge days in Q2.** 414 user-show-days met the threshold. U02956 led with 8. Count at least five sessions of the same show on one date. Watching different shows on the same day cannot satisfy the threshold by itself.

**Q7 · Q1 signups with no viewing.** 226 of 1,250 Q1 signups never watched a session (18.08%). The correlated existence test searches the full viewing history. Anonymous sessions cannot match a registered user. A NOT IN comparison would fail on the two missing IDs.

**Q8 · Premium and Family plan fit.** 6 users watched only Basic titles. Of 204 with no higher-tier viewing, 198 had no sessions at all. Rank active plans that had started by 30 June, then check all past viewing. Offer the six viewers a plan comparison and test onboarding for the other 198.

**Q9 · January upgrades.** 55 January signups started on Basic, upgraded and remained active on 30 June. Their mean time to first upgrade was 64.96 days. Rank subscriptions by start date and ID. Measure from signup to the earliest later Premium or Family plan. Repeat upgrades count only once.

**Q10 · Cliffhanger comebacks.** 4,345 comeback events occurred. S088, Rayalaseema Raga, led with 64. Match a later session of the same show one to seven days after an incomplete date. Count the starting user, show and date once even when there are multiple returns.

### Weekly streaks and retention

**Q11 · Consecutive ISO weeks.** 1,675 users watched in at least four consecutive weeks. U00213 is one of the users with the longest streak of 26 weeks. Deduplicate Monday week starts. Subtract the running row number from the week index. The difference stays constant within a streak and changes after a missed week.

**Q12 · Churn signals.** 521 viewers lost at least half their May minutes in June. Of these, 97 recorded zero June minutes and 424 still watched. Require a positive May baseline and include absent June activity as zero. Test a return campaign for the 97 inactive viewers separately. A viewing decline does not confirm cancellation.

## What the analysis teaches

A count depends on what each row represents. Q6 counts a user, show and day together. Q10 collapses repeated returns to one event. Q11 collapses sessions to distinct weeks before measuring streaks. Q12 keeps inactive June viewers by aggregating both months together.

## Reproduce the analysis

1. Use MySQL 8 and an isolated instance. The original course file bingeplay_setup.sql drops and recreates the bingeplay database. Run it only where it is safe to replace that database.
2. Install the Python dependencies with `python -m pip install jupyterlab pandas "SQLAlchemy>=2" "PyMySQL[rsa]"`.
3. Start `python -m jupyterlab` and open the notebook. Defaults are root on 127.0.0.1 port 3306. Set MYSQL_HOST, MYSQL_PORT and MYSQL_USER before launching if needed. Enter the password at the hidden prompt.
4. Choose **Restart Kernel and Run All**. Each question has one answer cell and one SQL code cell. Q12 prints the entire list. The PDF shows a sample.

## Validation

All 12 notebook queries ran against MySQL 8.0.46. A separate pass over the source rows checked the Q6–Q11 event and cohort counts and matched every Q12 user ID and both monthly totals. Two anonymous sessions were excluded from user-based metrics. The course dataset is distributed separately.

AI assisted with SQL, explanations and validation. The course brief requires individual queries and writeups.
