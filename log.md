# log.md (newest entries at the top)

## Lessons (weekly review, 2027-01-01, week of 2026-12-28 to 12-31; the next runs read this)

- Week result: account $9,728.40 (Thu 12-24 close, portfolio history) to $9,585.40 (Thu 12-31 close): -$143.00, -1.47%. Down after two up weeks. Daily: -0.20%, +0.19%, -0.21%, -1.25% (12-31: all four held names fell; the PG sale itself was +$13.31; Fri 01-01 holiday). No day near the 3% limit. Since the start: $10,000.00 to $9,585.40, -4.15%.
- Closed trades this week (from Alpaca fills): 1, a time limit exit, not a stop or target.
  - PG 11: paid 171.68 (11-17), sold 172.89 (12-31, market order at 10:08am, day 30): +$13.31, +0.70%. A win, but a small one. It spent 30 trading days without reaching either the stop (165.14) or the target (184.76).
  - Fees: $0.01 CAT + $0.04 REG on the PG sale (posted 01-01 UTC, after the close job). That's why cash is $2,269.53 in Alpaca and not the $2,269.58 the close job logged. Reconciled: $2,269.58 - $0.05 = $2,269.53. **The next jobs should expect $2,269.53.**
- Since the start: 2 of 11 wins (18%). Realized -$543.67, plus the $30 COST dividend. Avg win +5.16% (+9.62% DIS, +0.70% PG), avg loss -5.04% (unchanged).
- Backtest comparison (breakout, closed trades only):
  - 5-year trades.csv: 378 trades, 44.7% wins, avg win +7.99%, avg loss -4.73%. 13.8% of trades end at the time limit, averaging +2.37% (median +1.42%, 79% positive).
  - One-year replay: 83 trades, 38.6% wins, avg win +8.56%, avg loss -4.79%. 12.0% end at the time limit, averaging +0.98% (median +0.68%, 60% positive).
  - PG's +0.70% is a normal time limit result, close to the replay's median. Time limit exits drag down the average win: mixing them with target hits lowers the live "avg win" (now +5.16%), so compare target wins and time limit wins separately from here on.
  - Live 2 of 11 is still well below the backtest, but the gap is narrowing and it is still within the losing streaks the 5-year test already had (see the 12-18 Lessons).
- Fills vs plan:
  - No buys this week, so no new entry fills. Across 15 buys the entries still average about +0.20% above the open.
  - **PG time limit exit: the rule and the backtest sell at the open, but the post-open job sold at 10:08am.** IEX open 173.41, sold 172.89: -0.30% (-$5.72) compared with selling at the open. PG drifted down after the open (1-min bars: 173.41 at 9:30 to 172.9 by 9:32). One trade, and it could just as well have gone the other way, but the wait is a difference from the backtest, not random noise. See Proposed changes.
  - Fill quality on the sale itself was fine: 11 shares in four lots within 3 seconds, all at 172.89.
- Exits held: every open position has its stop (held) and target (new), gtc, same bracket group, checked today in the per-symbol order list: AMZN 255.83 / 303.11, AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, DIS 128.83 / 145.45. Alpaca's gtc legs expire after 90 days (CSCO/AVGO 2027-03-18, AMZN/DIS 2027-03-23). All four time limits come before that, so no action is needed, but a position held longer than ~90 days would lose its exits without warning.
- Open now (12-31 close): AMZN -$10.99, AVGO +$13.41, CSCO +$114.72, DIS -$17.52 = +$99.62 unrealized (was +$255.88 a week ago). 4 of 5 slots, one free for the Mon 01-04 morning run. Cash $2,269.53 covers one 20% position (~$1,917).
- Slots: a full book skipped MCD (12-28 and 12-29), MA and V (12-28) this week. That fits with last week's open question about what the 5-position limit costs. MCD was skipped twice, MA and V are both card payments (and they stopped out together on 12-15), so a sector cap would also have kept only one of MA and V.
- Concentration: AVGO and CSCO (tech hardware) both fell on 12-31 (-1.4% and -2.1% from 12-30); no stops close. Still treat them as one bet.
- Time limit (Alpaca calendar, buy day = day 0): PG was sold on day 30 as counted by every job, and the close, morning and post-open jobs all agreed all week. Next ones: CSCO and AVGO (12-18) day 30 = the open on Wed 2027-02-03. DIS and AMZN (12-23) day 30 = the open on Mon 2027-02-08 (jobs should recount with Alpaca's calendar, 2027 holidays included: 01-18 MLK Day, 02-15 Presidents Day).
- Process: every job ran on schedule, including three holiday runs on 01-01 that correctly did nothing. Positions, orders and cash matched log.md every day. The only gap was the $0.05 in fees posted after the close job. No stray Telegram messages this week. Nothing else looked wrong.

## Proposed changes (weekly review 2027-01-01; the user decides; any change is backtested first; rules.md not edited)

- New: **sell time limit exits at the open, as the rule and backtest already say**, instead of at the 10:08am post-open run. Option: the morning job (before 9:28am) cancels the stop and target of a position on day 30 and places a market-on-open sell (Alpaca time in force "opg"). Reason: the backtest assumes the open price; PG's 38-minute wait cost -0.30%. Risk: between cancelling the exits and the open the position has no stop, which is a short gap before the open. This changes only the execution, not the rule, so the backtest already matches; but look at it first: collect more time limit exits (CSCO/AVGO 02-03, DIS/AMZN 02-08) and compare open vs 10:08am prices before changing the jobs.
- New, record-keeping only: the close job should also check FEE activities for the day (they post to Alpaca after the close, around 8pm New York), so the next morning's cash check isn't off by a few cents.
- Still open, unchanged (one backtest run over trades.csv's 5 years can cover all of these):
  - Size by risk: shares = 1% of the account / (2 x ATR), whole shares, capped at 20% per trade.
  - Sector cap: at most 2 open positions per narrow group (staples, payments, chips/hardware).
  - Add about +0.2% to entry prices in the backtest (fills average +0.20% over the open across 15 buys), and a cost for time limit exits if they stay at 10:08am.
  - How often a full book blocks a breakout, and whether the skipped trades did better or worse (MCD, MA, V skipped this week).
- No change proposed to the entry, stop, target or the 30-day limit. PG's time limit result matched the backtest's typical one.

- Weekly review summary sent with notify.py (Telegram message id 128). Nothing placed, changed or cancelled.

## 2027-01-01 (Fri, 3:37pm New York, market closed): close job

- Not a trading day: Alpaca's calendar has no session on 2027-01-01 (New Year's Day holiday) and the clock shows the market closed. Next open Mon 2027-01-04 9:30am.
- Checked nothing further, changed nothing, sent nothing. Stopped here as the scheduled task says.

## 2027-01-01 (Fri, 10:08am New York, market closed): post-open job

- Not a trading day: Alpaca's calendar has no session on 2027-01-01 (New Year's Day holiday) and the clock shows the market closed. Next open Mon 2027-01-04 9:30am.
- Checked no fills, moved no exits, sold nothing, sent nothing. Stopped here as the scheduled task says.

## 2027-01-01 (Fri, 8:37am New York, market closed): morning job

- Not a trading day: Alpaca's calendar has no session on 2027-01-01 (New Year's Day holiday) and the clock shows the market closed. Next open Mon 2027-01-04 9:30am.
- Placed nothing, ran no scan, nothing waiting for approval, nothing sent. Stopped here as the scheduled task says.
- For the next run: the Mon 01-04 morning job runs as usual. Positions unchanged since the 12-31 close job (4 of 5, one slot free).

## 2026-12-31 (Thu, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: today is a trading day (calendar: open 9:30, close 16:00), market still open at 3:37pm. Next open Mon 2027-01-04 9:30am (01-01 holiday). Account PA35HKRDP (paper), ACTIVE, value $9,587.72, down $118.80 (-1.22%) today from $9,706.52. Cash $2,269.58 (matches log.md). Daily limit (3%) not hit.
- Bought today: nothing. Sold today: PG 11 at 172.89 (time limit, day 30, post-open job, id 56eeef87), +$13.31. That is the only order submitted today; none others since the 12-23 post-open replaces.
- Every remaining position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 269.93 | -$11.62 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 387.985 | +$17.95 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 134.49 | +$117.42 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 132.81 | -$21.86 | 128.83 | 145.45 |

- Unrealized total +$101.89 (prices at 3:37pm, before the close). Positions: 4 of 5, one slot free for the Mon 2027-01-04 morning run.
- Time limit (Alpaca calendar, buy day = day 0): at the next open (Mon 01-04) CSCO and AVGO are on day 9, DIS and AMZN on day 6. None reach 30, nothing for the post-open job to sell on 01-04.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 127).

## 2026-12-31 (Thu, 10:08am New York, market open): post-open job

- Clock: trading day (calendar: open 9:30, close 16:00), market open, closes 4:00pm. Next open Mon 2027-01-04 (01-01 holiday). Account PA35HKRDP (paper), ACTIVE, value $9,643.71 at the start, down $62.81 (-0.65%) today from $9,706.52. Cash $367.79 (matches log.md). Daily limit (3%) not hit.
- Orders placed today by the morning and approve jobs: none. No orders submitted since the 12-23 post-open replaces. Nothing to check or cancel.
- Bought today: nothing, so no exits to move.
- Time limit (Alpaca calendar, buy day = day 0): PG (bought 2026-11-17) is on day 30 at today's open, so it was sold:
  - Cancelled its target (limit 184.76, id c96e2bc1) and stop (165.14, id d9e53127). Both show as canceled in Alpaca (15:08:29 UTC). PG still showed 11 shares, 11 available.
  - Sold 11 PG at the market, time in force day (client id postopen-2026-12-31-PG-timelimit, id 56eeef87). Filled 11 at 172.89 (15:08:43 UTC). Paid 171.68, so +$13.31 (+0.70%).
  - PG is no longer in the positions list. Cash went from $367.79 to $2,269.58 (+$1,901.79 = 11 x 172.89), matches.
- Others: CSCO and AVGO on day 8, DIS and AMZN on day 5. Nothing else to sell.
- Every remaining position still has both exits with Alpaca, gtc, same bracket group (stop held, target new):

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 269.90 | -$11.83 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 391.08 | +$30.33 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 136.39 | +$145.92 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 133.725 | -$9.05 | 128.83 | 145.45 |

- Unrealized total +$155.37. Account after the sale $9,641.20 (-0.67% today), cash $2,269.58. Positions: 4 of 5, one slot free for the Mon 2027-01-04 morning run.
- Looked wrong: nothing. Positions, orders and cash matched log.md before acting.
- Sent the summary with notify.py (Telegram message id 126).

## 2026-12-31 (Thu, 9:21am New York, before the open): approve job

- Stopped at step 1: today's morning entry (8:38am) lists nothing under "Waiting for approval" (CSCO qualified but is already held; 5 of 5 slots taken). Nothing checked on Telegram, nothing placed.

## 2026-12-31 (Thu, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval: the only qualifier is already held, and no slot is free.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. Run started 8:37am, before the 9:25am cutoff. Next trading day after today: Mon 2027-01-04 (01-01 holiday).
- Account PA35HKRDP (paper), ACTIVE, value $9,666.72 (pre-market prices), cash $367.79 (matches log.md). Daily limit: last full trading day (Wed 2026-12-30) -0.21% ($9,727.30 to $9,706.52, portfolio history). Not hit.
- Positions: AMZN 7, AVGO 4, CSCO 15, DIS 14, PG 11 (5 of 5 slots, none free). Matches log.md. Each has its stop (held) and target (new), gtc, same bracket group, checked in the full per-symbol order list: AMZN 255.83 / 303.11, AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, DIS 128.83 / 145.45, PG 165.14 / 184.76. No other open orders, no orders submitted since the 12-23 post-open replaces.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-30, no warnings): 1 of 30 qualifies, CSCO (close 137.38, 55-day high 134.95, 200-day SMA 107.05, 6-mo +18.3%, ATR 4.25). CSCO is already held, so it's skipped. News: no specific reason for the move; no earnings in the next 2 days found in Alpaca news (no earnings calendar checked).
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 30, so the post-open job must sell PG (11 shares) and cancel its stop and target. CSCO and AVGO are on day 8, DIS and AMZN on day 5.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 125).

### For the next run
- No approvals pending; the approve job has nothing to place today.
- Post-open job: sell PG (11 shares) at the open (day 30) and cancel its stop and target. That frees one slot for the Mon 2027-01-04 morning run.

## 2026-12-30 (Wed, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: today is a trading day (calendar: open 9:30, close 16:00), market still open at 3:37pm. Next open Thu 2026-12-31 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,700.15, down $27.15 (-0.28%) today from $9,727.30. Cash $367.79 (matches log.md). Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No orders submitted today (order list since 12-30 is empty); none since the 12-23 post-open replaces.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 271.45 | -$0.98 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 393.65 | +$40.61 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 137.07 | +$156.12 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 134.865 | +$6.91 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 173.95 | +$24.97 | 165.14 | 184.76 |

- Unrealized total +$227.63 (prices at 3:37pm, before the close). Positions: 5 of 5 slots, none free.
- Time limit (Alpaca calendar, buy day = day 0): at the next open (Thu 12-31) PG reaches day 30, so the post-open job must sell PG (11 shares) at the open on 12-31 and cancel its stop and target. CSCO and AVGO will be on day 8, DIS and AMZN on day 5. Calendar confirms 12-31 is a full trading day (open 9:30, close 16:00).
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 124).

## 2026-12-30 (Wed, 10:08am New York, market open): post-open job

- Clock: trading day (calendar: open 9:30, close 16:00), market open, closes 4:00pm. Account PA35HKRDP (paper), ACTIVE, value $9,776.29, up $48.99 (+0.50%) today from $9,727.30. Cash $367.79 (matches log.md). Daily limit (3%) not hit.
- Orders placed today: none (morning and approve jobs placed nothing). No orders submitted since the 12-23 post-open replaces. Nothing to check or cancel.
- Bought today: nothing, so no exits to move. Sold today: nothing.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 29, CSCO and AVGO on day 7, DIS and AMZN on day 4. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31 (calendar confirms 12-31 is a full trading day).
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 273.94 | +$16.45 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 399.095 | +$62.39 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 138.08 | +$171.27 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 135.58 | +$16.92 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 175.02 | +$36.74 | 165.14 | 184.76 |

- Unrealized total +$303.77. Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md. Changed nothing.
- Sent the summary with notify.py (Telegram message id 123).

## 2026-12-30 (Wed, 9:21am New York, before the open): approve job

- Stopped at step 1: today's morning entry (8:38am) lists nothing under "Waiting for approval" (no free slots, 5 of 5 positions). Nothing checked on Telegram, nothing placed.

## 2026-12-30 (Wed, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval: no free slots.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. Run started 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,781.54 (pre-market prices), cash $367.79 (matches log.md). Daily limit: last full trading day (Tue 2026-12-29) +0.19% ($9,708.60 to $9,727.30, portfolio history). Not hit.
- Positions: AMZN 7, AVGO 4, CSCO 15, DIS 14, PG 11 (5 of 5 slots, none free). Matches log.md. Each has its stop (held) and target (new), gtc, same bracket group, checked in the full per-symbol order list: AMZN 255.83 / 303.11, AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, DIS 128.83 / 145.45, PG 165.14 / 184.76. No other open orders, no orders submitted since the 12-23 post-open replaces.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-29, no warnings): 2 of 30 qualify. CSCO is already held, so it's skipped. MCD (close 290.14, 55-day high 287.81, 6-mo +8.9%, ATR 4.56) qualifies, but no slot is free (5-position limit), so it's skipped too. News: no specific reason for either move; no earnings in the next 2 days found in Alpaca news (no earnings calendar checked).
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 29, CSCO and AVGO on day 7, DIS and AMZN on day 4. All under 30, nothing to sell today. PG's day 30 is the open on Thu 2026-12-31 (calendar confirms 12-31 is a full trading day).
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 122).

### For the next run
- No approvals pending; approve job has nothing to place today.
- PG must be sold at the open on Thu 2026-12-31 (day 30) if still held. That frees one slot from the 12-31 morning run's point of view only after the sale; the 12-31 morning job should treat the slot as still taken until PG is actually sold.

## 2026-12-29 (Tue, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: today is a trading day (calendar: open 9:30, close 16:00), market still open at 3:37pm. Next open Wed 2026-12-30 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,736.10, up $27.50 (+0.28%) today from $9,708.60. Cash $367.79 (matches log.md). Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No orders submitted today (order list since 12-29 is empty); none since the 12-23 post-open replaces.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 273.825 | +$15.65 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 399.12 | +$62.49 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 135.235 | +$128.60 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 135.635 | +$17.69 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 175.24 | +$39.16 | 165.14 | 184.76 |

- Unrealized total +$263.58 (prices at 3:37pm, before the close). Positions: 5 of 5 slots, none free.
- Time limit (Alpaca calendar, buy day = day 0): at the next open (Wed 12-30) PG is on day 29, CSCO and AVGO on day 7, DIS and AMZN on day 4. None reach 30, nothing for the post-open job to sell tomorrow. PG's day 30 is the open on Thu 2026-12-31 (calendar confirms 12-30 and 12-31 are trading days).
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 121).

## 2026-12-29 (Tue, 10:08am New York, market open): post-open job

- Clock: trading day (calendar: open 9:30, close 16:00), market open, closes 4:00pm. Account PA35HKRDP (paper), ACTIVE, value $9,730.18, up $21.58 (+0.22%) today from $9,708.60. Cash $367.79 (matches log.md). Daily limit (3%) not hit.
- Orders placed today: none (morning and approve jobs placed nothing). No orders submitted since 12-28 (order list empty); none since the 12-23 post-open replaces. Nothing to check or cancel.
- Bought today: nothing, so no exits to move. Sold today: nothing.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 28, CSCO and AVGO on day 6, DIS and AMZN on day 3. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 273.615 | +$14.18 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 403.76 | +$81.05 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 134.15 | +$112.32 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 135.57 | +$16.78 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 174.71 | +$33.33 | 165.14 | 184.76 |

- Unrealized total +$257.66. Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md. Changed nothing.
- Sent the summary with notify.py (Telegram message id 120).

## 2026-12-29 (Tue, 9:21am New York, before the open): approve job

- Stopped at step 1: today's morning entry (8:38am) lists nothing under "Waiting for approval" (no free slots, 5 of 5 positions). Nothing checked on Telegram, nothing placed.

## 2026-12-29 (Tue, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval: no free slots.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. Run started 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,684.82 (pre-market prices), cash $367.79 (matches log.md). Daily limit: last full trading day (Mon 2026-12-28) -0.20% ($9,728.40 to $9,708.60, portfolio history). Not hit.
- Positions: AMZN 7, AVGO 4, CSCO 15, DIS 14, PG 11 (5 of 5 slots, none free). Matches log.md. Each has its stop (held) and target (new), gtc, same bracket group, checked in the full per-symbol order list: AMZN 255.83 / 303.11, AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, DIS 128.83 / 145.45, PG 165.14 / 184.76. No other open orders, no orders submitted since the 12-23 post-open replaces.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-28, no warnings): 2 of 30 qualify. AVGO is already held, so it's skipped. MCD (close 287.81, 55-day high 287.52, 6-mo +9.2%, ATR 4.66) qualifies, but no slot is free (5-position limit), so it's skipped too. News: no specific reason for either move; no earnings in the next 2 days found in Alpaca news (no earnings calendar checked). AVGO named as affected by the AI chip export bill (12-28 item).
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 28, CSCO and AVGO on day 6, DIS and AMZN on day 3. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 119).

### For the next run
- No approvals pending; approve job has nothing to place today.
- PG must be sold at the open on Thu 2026-12-31 (day 30) if still held.

## 2026-12-28 (Mon, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: today is a trading day (calendar: open 9:30, close 16:00), market still open at 3:37pm. Next open Tue 2026-12-29 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,704.92, down $23.48 (-0.24%) today from $9,728.40. Cash $367.79 (matches log.md). Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No orders submitted today (order list since 12-28 is empty); none since the 12-23 post-open replaces.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 274.19 | +$18.20 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 403.275 | +$79.11 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 131.98 | +$79.77 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 135.18 | +$11.32 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 175.68 | +$44.00 | 165.14 | 184.76 |

- Unrealized total +$232.40 (prices at 3:37pm, before the close). Positions: 5 of 5 slots, none free.
- Time limit (Alpaca calendar, buy day = day 0): at the next open (Tue 12-29) PG is on day 28, CSCO and AVGO on day 6, DIS and AMZN on day 3. None reach 30, nothing for the post-open job to sell. PG's day 30 is the open on Thu 2026-12-31.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 118).

## 2026-12-28 (Mon, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Account PA35HKRDP (paper), ACTIVE, value $9,683.76, down $44.64 (-0.46%) today from $9,728.40. Cash $367.79 (matches log.md). Daily limit (3%) not hit.
- Orders placed today: none (morning and approve jobs placed nothing). No orders submitted since the 12-23 post-open replaces. Nothing to check or cancel.
- Bought today: nothing, so no exits to move. Sold today: nothing.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 27, CSCO and AVGO on day 5, DIS and AMZN on day 2. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 273.245 | +$11.59 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 397.175 | +$54.71 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 132.73 | +$91.02 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 135.0801 | +$9.92 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 175.68 | +$44.00 | 165.14 | 184.76 |

- Unrealized total +$211.24. Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md. Changed nothing.
- Sent the summary with notify.py (Telegram message id 117).

## 2026-12-28 (Mon, 9:21am New York, before the open): approve job

- Stopped at step 1: today's morning entry (8:38am) lists nothing under "Waiting for approval" (no free slots, 5 of 5 positions). Nothing checked on Telegram, nothing placed.

## 2026-12-28 (Mon, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval: no free slots.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. Run started 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,698.74 (pre-market prices), cash $367.79 (matches log.md). Daily limit: last full trading day (Thu 2026-12-24, early close) +0.70% ($9,661.01 to $9,728.40, portfolio history). Not hit.
- Positions: AMZN 7, AVGO 4, CSCO 15, DIS 14, PG 11 (5 of 5 slots, none free). Matches log.md. Each has its stop (held) and target (new), gtc, same bracket group, checked in the full per-symbol order list: AMZN 255.83 / 303.11, AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, DIS 128.83 / 145.45, PG 165.14 / 184.76. No other open orders, no orders submitted since the 12-23 post-open replaces.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-24, no warnings): 5 of 30 qualify. DIS, CSCO and AMZN are already held, so they're skipped. MA (close 685.49, 6-mo +37.8%, ATR 12.15) and V (447.41, +33.6%, ATR 7.69) qualify, but no slot is free (5-position limit), so they're skipped too. News for MA and V: no earnings in the next 2 days mentioned; MA named among companies hit by a wave of cyberattacks (12-19 item).
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 27, CSCO and AVGO on day 5, DIS and AMZN on day 2. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 116).

### For the next run
- No approvals pending; approve job has nothing to place today.
- PG must be sold at the open on Thu 2026-12-31 (day 30) if still held.

## Lessons (weekly review, 2026-12-25, week of 2026-12-21 to 12-24; the next runs read this)

- Week result: account $9,595.96 (Fri 12-18 close, portfolio history) to $9,728.40 (Thu 12-24 close): +$132.44, +1.38%. Second up week in a row. Daily: +0.31%, -0.49%, +0.86%, +0.70% (12-24 early close; Fri 12-25 holiday). No day near the 3% limit. Since the start: $10,000.00 to $9,728.40, -2.72% (was -4.15% a week ago).
- Closed trades this week (from Alpaca fills): none. No stop, target or time limit was hit. Since the start still 1 of 10 wins, realized -$556.98 plus the $30 COST dividend. Fees this week: one $0.01 CAT fee (12-23).
- Bought this week: AMZN 7 @ 271.59 and DIS 14 @ 134.371429 (12-23, approved on Telegram, brackets gtc). Open now, all 5 slots full, cash $367.79:
  - AMZN +$18.34, AVGO +$59.53, CSCO +$98.52, DIS +$26.58, PG +$52.91 = +$255.88 unrealized. All five are in profit. Every position has its stop and target with Alpaca (checked by every job this week; targets gtc in the open order list today).
- Backtest comparison: nothing closed this week, so no new win rate, average win or average loss. The comparison from 12-18 still holds (live 1 of 10 vs backtest 44.7% in trades.csv, 38.6% in the replay; inside streaks the 5-year test already had).
- Fills vs plan (morning plan = last close; backtest buys at the next open; open is the IEX daily bar, approximate):
  - AMZN: planned 272.83, paid 271.59 (-0.45%); IEX open 273.005, so -0.52% below the open. One fill at 9:30:49.
  - DIS: planned 132.15, paid 134.3714 (+1.68%); IEX open 133.285, so +0.81% above the open. Two lots: 4 @ 134.05 at 9:31:02, 10 @ 134.50 at 9:32:23, while the price ran up. Same pattern as CSCO on 12-18: a market order that fills in lots in the first minutes pays more when the stock gaps up and keeps rising.
  - Across 15 buys the fill averages about +0.20% above the open (was +0.21% over 13). Still a small, steady cost vs the backtest.
  - DIS cleared its 55-day high by only $0.01 on the 12-22 close; it then gapped up 0.9% and is +1.4% since. One example, not a pattern.
- Exits: the post-open job moved DIS and AMZN's stop and target to the price paid the same morning, as designed. Nothing sold, so no exit slippage to measure.
- Slots: V qualified on 12-24 (6-mo +33.8%) but was skipped because all 5 slots were full and cash is $367.79. The 5-position limit is now what decides entries. The backtest uses the same limit, so this is expected, not a fault.
- Concentration: book is AMZN and DIS (consumer discretionary / media), AVGO and CSCO (tech hardware), PG (staples). No two names stopped out together this week; AVGO and CSCO both rose. Still watch AVGO/CSCO as one bet.
- Time limit: rules.md now spells out the counting method (Alpaca calendar, buy day = day 0, first open on day 30 or later). All jobs this week used it and agreed. **PG (bought 11-17) is on day 27 at the Mon 12-28 open; sell PG at the open on Thu 2026-12-31 (day 30) if neither exit hits first.** CSCO and AVGO (12-18): day 30 = the open on Wed 2027-02-03. DIS and AMZN (12-23): day 30 = the open on Mon 2027-02-08 (estimate; jobs should recount with Alpaca's calendar).
- Process: every job ran on schedule, including both holiday runs on 12-25, which correctly did nothing. Positions, orders and cash matched log.md every day ($4,150.13 - $1,901.13 - $1,881.20 = $367.80, then -$0.01 CAT fee = $367.79). The approval flow worked (DIS, AMZN on 12-23). One slip: Telegram message id 108 was a stray "--help" text sent while checking notify.py; jobs should not run notify.py just to see its usage. Nothing else looked wrong.

## Proposed changes (weekly review 2026-12-25; the user decides; any change is backtested first; rules.md not edited)

- Time limit wording: done. rules.md already has the counting method proposed on 12-18. Nothing more needed.
- Still open, unchanged (one backtest run over trades.csv's 5 years can cover all three):
  - Size by risk: shares = 1% of the account / (2 x ATR), whole shares, capped at 20% per trade.
  - Sector cap: at most 2 open positions per narrow group (staples, payments, chips/hardware).
  - Add about +0.2% to entry prices in the backtest (fills average +0.20% over the open across 15 buys).
- New, to test only: with all 5 slots full and qualifying stocks skipped (V on 12-24), check in the backtest how often a full book blocks a breakout, and whether those skipped trades did better or worse than the ones held. Reason: it shows whether the 5-position limit costs return or just limits risk. No change proposed until that is tested.
- No change proposed to the entry, stop or target. No closed trades this week to argue either way.

- Weekly review summary sent with notify.py (Telegram message id 115). Nothing placed, changed or cancelled.

## 2026-12-25 (Fri, 10:08am New York, market closed): post-open job

- Not a trading day: Alpaca's calendar has no session on 2026-12-25 (Christmas holiday) and the clock shows the market closed. Next open Mon 2026-12-28 9:30am.
- Checked no fills, moved no exits, sold nothing. Changed nothing, as the scheduled task says.

## 2026-12-25 (Fri, 8:37am New York, market closed): morning job

- Not a trading day: Alpaca's calendar has no session on 2026-12-25 (Christmas holiday) and the clock shows the market closed. Next open Mon 2026-12-28 9:30am.
- Placed nothing, ran no scan, nothing waiting for approval. Stopped here as the scheduled task says.
- For the next run: the Mon 12-28 morning job runs as usual. Positions unchanged since the 12-24 close job (5 of 5 slots).

## 2026-12-24 (Thu, 3:37pm New York, market closed after the 1:00pm early close): close job

- Clock: today was a trading day (early close 1:00pm), market now closed. Next open Mon 2026-12-28 9:30am (Fri 12-25 holiday). Account PA35HKRDP (paper), ACTIVE, value $9,722.79, up $61.78 (+0.64%) today from $9,661.01. Cash $367.79. Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No orders submitted since the 12-23 post-open replaces.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 273.78 | +$15.33 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 396.3703 | +$51.49 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 133.25 | +$98.82 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 136.36 | +$27.84 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 176.843 | +$56.79 | 165.14 | 184.76 |

- Unrealized total +$250.27. Positions: 5 of 5 slots, none free.
- Time limit (Alpaca calendar, buy day = day 0): at the next open (Mon 12-28) PG is on day 27, CSCO and AVGO on day 5, DIS and AMZN on day 2. None reach 30, nothing for the post-open job to sell. PG's day 30 is still the open on Thu 2026-12-31.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 113).

## 2026-12-24 (Thu, 10:08am New York, market open, early close 1:00pm): post-open job

- Clock: trading day, market open, closes 1:00pm (early close). Next open Mon 2026-12-28 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,716.28, up $55.27 (+0.57%) today from $9,661.01. Cash $367.79. Daily limit (3%) not hit.
- Orders placed today: none (morning and approve jobs placed nothing). No orders submitted since the 12-23 post-open replaces. Nothing to check or cancel.
- Bought today: nothing, so no exits to move. Sold today: nothing.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 26, CSCO and AVGO on day 4, DIS and AMZN on day 1. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 273.605 | +$14.11 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 399.56 | +$64.25 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 133.27 | +$99.12 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 136.03 | +$23.22 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 175.595 | +$43.07 | 165.14 | 184.76 |

- Unrealized total +$243.77. Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md. Changed nothing.
- Sent the summary with notify.py (Telegram message id 112).

## 2026-12-24 (Thu, 9:21am New York, before the open): approve job

- Nothing to do: today's morning entry lists nothing under "Waiting for approval" (no free slots). Nothing placed, no Telegram check.

## 2026-12-24 (Thu, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval: no free slots.
- Clock: today is a trading day (calendar: open 9:30, early close 13:00). Market closed, opens 9:30am. Run started 8:37am, before the 9:25am cutoff. Fri 12-25 is a holiday; next trading day Mon 12-28.
- Account PA35HKRDP (paper), ACTIVE, value $9,694.70 (pre-market prices), cash $367.79 (matches the 12-23 close job). Daily limit: last full trading day (Wed 2026-12-23) +0.86% ($9,578.53 to $9,661.01, portfolio history). Not hit.
- Positions: AMZN 7, AVGO 4, CSCO 15, DIS 14, PG 11 (5 of 5 slots, none free). Matches log.md. Each has its stop (held) and target (new), gtc, same bracket group, checked in the nested order list: AMZN 255.83 / 303.11, AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, DIS 128.83 / 145.45, PG 165.14 / 184.76. No other open orders, no orders submitted since the 12-23 post-open replaces.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-23, no warnings): 3 of 30 qualify. DIS (close 134.94, 6-mo +39.8%) and AMZN (273.24, +20.4%) are already held, so they're skipped. V (close 440.76 vs 55-day high 439.72, 200-day avg 360.17, 6-mo +33.8%, ATR 7.76) qualifies, but no slot is free (5-position limit), so it's skipped too.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 26, CSCO and AVGO on day 4, DIS and AMZN on day 1. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 111).

### For the next run
- No approvals pending; approve job has nothing to place today.
- Next trading day is Mon 2026-12-28. PG must be sold at the open on Thu 2026-12-31 (day 30) if still held.

## 2026-12-23 (Wed, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, market open, closes 4:00pm. Next open Thu 2026-12-24 9:30am (early close 1:00pm); Fri 12-25 is a holiday. Account PA35HKRDP (paper), ACTIVE, value $9,663.12, up $84.59 (+0.88%) today from $9,578.53. Cash $367.80. Daily limit (3%) not hit.
- Bought today: DIS 14 @ 134.371429 (fills 4 @ 134.05, 10 @ 134.50) and AMZN 7 @ 271.59, both brackets from the approve job. Sold today: nothing. Account activity today is only those three fills. No orders submitted since the post-open job's replaces.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 272.54 | +$6.65 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 399.775 | +$65.11 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 131.915 | +$78.80 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 134.73 | +$5.02 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 174.89 | +$35.31 | 165.14 | 184.76 |

- Unrealized total +$190.89. Positions: 5 of 5 slots, none free.
- Time limit (Alpaca calendar, buy day = day 0): at tomorrow's open (Thu 12-24) PG is on day 26, CSCO and AVGO on day 4, DIS and AMZN on day 1. None reach 30, nothing for the post-open job to sell. PG's day 30 is still the open on Thu 2026-12-31.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 110).

## 2026-12-23 (Wed, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Thu 2026-12-24 9:30am (early close 1:00pm). Account PA35HKRDP (paper), ACTIVE, value $9,651.40 (up $72.87, +0.76% today from $9,578.53), cash $367.80. Daily limit (3%) not hit.
- Orders placed today (approve job): AMZN bracket 99a059bc-b3aa-48ea-aea1-541600688d5b filled 7 @ 271.59 at 9:30am; DIS bracket 3d44d218-a971-4fa3-a335-ecd9797a4826 filled 14 @ 134.371429 at 9:32am. Cash check: $4,150.13 - $1,901.13 - $1,881.20 = $367.80, matches Alpaca. Nothing to cancel.
- Bought today: moved each one's exits to the price paid with the ATR from the morning entry. Alpaca accepted all four replaces, gtc, same bracket groups:
  - DIS (ATR 2.77, group 32cdf9bb-39c1-408e-aa5e-ab2eba9478d3): stop 134.3714 - 5.54 = 128.83 (was 126.62), new id 9ccecf21-476a-40f7-a437-8cd830db8621 (held); target 134.3714 + 11.08 = 145.45 (was 143.21), new id 9d04bb0a-8fc0-4e7a-a6d4-d63f1b52669d (new).
  - AMZN (ATR 7.88, group 7ca1199f-2d6d-44e9-a655-29891ecc620b): stop 271.59 - 15.76 = 255.83 (was 257.08), new id 42cfd48c-0e51-486c-9038-56ed1ea2a087 (held); target 271.59 + 31.52 = 303.11 (was 304.34), new id 9b23c7eb-f1c6-4b97-844e-bf8dfd56adf1 (new).
- Sold today: nothing. Time limit (Alpaca calendar, buy day = day 0): at today's open PG is on day 25, CSCO and AVGO on day 3, DIS and AMZN on day 0. All under 30. PG's day 30 is the open on Thu 2026-12-31.
- AVGO, CSCO and PG still have both exits with Alpaca, gtc, same bracket groups (checked in the full per-symbol order list: stop held, target new).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AMZN | 7 | 271.59 | 272.00 | +$2.87 | 255.83 | 303.11 |
| AVGO | 4 | 383.4975 | 396.287 | +$51.16 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 132.26 | +$83.97 | 116.98 | 146.02 |
| DIS | 14 | 134.371429 | 134.47 | +$1.38 | 128.83 | 145.45 |
| PG | 11 | 171.68 | 175.27 | +$39.49 | 165.14 | 184.76 |

- Positions: 5 of 5 slots, none free. No new trades until a slot frees up.
- Looked wrong: nothing. Positions, orders and cash match log.md plus today's two fills.
- Sent the summary with notify.py (Telegram message id 109). Message id 108 was a stray "--help" text sent by mistake while checking notify.py's usage; the summary tells the user to ignore it.

## 2026-12-23 (Wed, 9:21am New York, before the open): approve job

- Mode: alert. Newest morning entry is today's, with DIS and AMZN waiting for approval (Telegram message id 105).
- Clock: trading day, market closed, opens 9:30am. Checked at 9:21am.
- `python3 check_approval.py --after-message-id 105` printed APPROVED.
- Rechecked Alpaca: account PA35HKRDP (paper), ACTIVE, value $9,559.73, cash $4,150.13. Positions AVGO 4, CSCO 15, PG 11 (3 of 5, 2 free), as in log.md. Each still has its stop (held) and target (new), gtc, same bracket group: AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, PG 165.14 / 184.76. No other open orders, no orders submitted since 12-22. Daily limit: last full trading day (Tue 2026-12-22) -0.49% in portfolio history, not hit. DIS and AMZN not held, both in stocks.txt. Cost about $3,760, under the cash.
- Placed for the open, buy at the market, bracket, gtc:

| Stock | Shares | Stop (est.) | Target (est.) | ATR(14) | Order id | client_order_id |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 14 | 126.62 | 143.21 | 2.77 | 3d44d218-a971-4fa3-a335-ecd9797a4826 | approve-2026-12-23-DIS |
| AMZN | 7 | 257.08 | 304.34 | 7.88 | 99a059bc-b3aa-48ea-aea1-541600688d5b | approve-2026-12-23-AMZN |

- Both accepted (pending_new), stop and target legs held.
- Sent what was placed with notify.py (Telegram message id 107).
- Looked wrong: nothing.

### For the next run
- Post-open job: check the DIS and AMZN fills and move each stop (2 x ATR) and target (4 x ATR) to the price paid, using the ATR above. Buy day (day 0) is 2026-12-23 for both.
- After the fills there are 5 of 5 positions; no new trades until a slot frees up.

## 2026-12-23 (Wed, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. 2 trades waiting for approval (DIS, AMZN).
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff. Note: Thu 12-24 closes early (1:00pm), Fri 12-25 is a holiday.
- Account PA35HKRDP (paper), ACTIVE, value $9,571.32 (pre-market prices), cash $4,150.13 (matches the 12-22 close job). Daily limit: last full trading day (Tue 2026-12-22) -0.49% ($9,625.45 to $9,578.53, portfolio history). Not hit.
- Positions: AVGO 4, CSCO 15, PG 11 (3 of 5 slots, 2 free). Matches log.md. Open orders: each position has its stop (held) and target (new), gtc, same bracket group, checked in the per-symbol order list: AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, PG 165.14 / 184.76. No other open orders, no orders submitted since 12-22.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-22, no warnings; rerun by the main session, same result): 2 of 30 qualify, DIS (close 132.15 vs 55-day high 132.14, 200-day avg 105.51, 6-mo +32.7%) and AMZN (close 272.83 vs 55-day high 270.87, 200-day avg 250.29, 6-mo +16.5%). Neither held; both fit in the 2 free slots. Cost about $3,760, cash $4,150.13.
- Both in stocks.txt. DIS only just clears its 55-day high (by $0.01), but it qualifies under rules.md.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG (bought 11-17) is on day 25, CSCO and AVGO (bought 12-18) on day 3. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Looked wrong: nothing.
- Sent the trades with notify.py (Telegram message id 105).

### Waiting for approval
Telegram message id: 105
Only counts before the open on Wed 2026-12-23 (9:30am New York). If not approved by then, drop them.
Size is 20% of $9,571.32 = $1,914.26 per trade, whole shares. Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DIS | 14 | 132.15 | $1,850 | 2.77 | 126.62 | 143.21 | +32.7% | No earnings in the next 2 days (Alpaca news only). "Avengers: Doomsday" record $365M opening weekend (12-21). BofA target $135 to $195 (12-15). This morning: Goldman target to $155; Needham items conflict (Buy/$160 vs Neutral). |
| AMZN | 7 | 272.83 | $1,910 | 7.88 | 257.08 | 304.34 | +16.5% | No earnings in the next 2 days (Alpaca news only). No specific reason for the move. 12-21: X-energy/Vistra nuclear deal, ~$5B Blackstone data center deal. This morning: Rosenblatt target $335 to $360. |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 105. Recheck the account, positions and open orders before placing. Only before 9:30am.
- If placed, the post-open job must check the fills and move each stop and target to the price paid, using the ATR above.
- Post-open and close jobs: check the three existing brackets are still with Alpaca. PG time-limit sell is at the open on 2026-12-31 if neither exit hits first.

## 2026-12-22 (Tue, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, market open, closes 4:00pm. Next open Wed 2026-12-23 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,569.80, down $55.65 (-0.58%) today from $9,625.45. Cash $4,150.13. Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No orders submitted today, no account activity today.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AVGO | 4 | 383.4975 | 388.55 | +$20.21 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 129.90 | +$48.57 | 116.98 | 146.02 |
| PG | 11 | 171.68 | 174.27 | +$28.49 | 165.14 | 184.76 |

- Unrealized total +$97.27. Positions: 3 of 5 slots, 2 free.
- Time limit (Alpaca calendar, buy day = day 0): at tomorrow's open (Wed 12-23) PG is on day 25, CSCO and AVGO on day 3. None reach 30, nothing for the post-open job to sell. PG's day 30 is still the open on Thu 2026-12-31.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 104).

## 2026-12-22 (Tue, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Wed 2026-12-23 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,532.66 (down $92.79, -0.96% today from $9,625.45), cash $4,150.13 (matches the morning job). Daily limit (3%) not hit.
- Orders placed today: none (nothing was waiting for approval). No orders submitted since the 12-18 post-open job's replaces. Nothing to check for fills, nothing to cancel.
- Bought today: nothing, so no exits to move.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG (bought 11-17) is on day 24, CSCO and AVGO (bought 12-18) on day 2. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the per-symbol order lists: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AVGO | 4 | 383.4975 | 379.175 | -$17.29 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 129.99 | +$49.92 | 116.98 | 146.02 |
| PG | 11 | 171.68 | 174.18 | +$27.50 | 165.14 | 184.76 |

- Positions: 3 of 5 slots, 2 free. AVGO is -5.2% today (from 399.79), still about 9% above its stop.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 103).

## 2026-12-22 (Tue, 9:21am New York, before the open): approve job

- Stopped at step 1: today's morning entry (8:37am) lists nothing waiting for approval. Nothing checked on Telegram, nothing placed.

## 2026-12-22 (Tue, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,567.35 (pre-market prices), cash $4,150.13 (matches the 12-21 close job). Daily limit: last full trading day (Mon 2026-12-21) +0.31% ($9,595.96 to $9,625.45, portfolio history). Not hit.
- Positions: AVGO 4, CSCO 15, PG 11 (3 of 5 slots, 2 free). Matches log.md. Open orders: each position has its stop (held) and target (new), gtc, same bracket group, checked in the per-symbol order list: AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, PG 165.14 / 184.76. No other open orders, nothing submitted since the 12-18 replaces.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-21, no warnings): 2 of 30 qualify, CSCO (close 131.50) and AVGO (close 399.79). Both already held, so both skipped. No new trades.
- News on the held names (scanner): AVGO, 12-21 report of an agreement to guarantee part of OpenAI's financing for its custom chips; no earnings in the next 2 days for either. AVGO is about -3.9% pre-market (384.10 vs 399.79), still well above its stop 344.78.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG (bought 11-17) is on day 24, CSCO and AVGO (bought 12-18) on day 2. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 102).

### For the next run
- Nothing for jobs/approve.md today: no trades are waiting for approval.
- Post-open and close jobs: check the three brackets are still with Alpaca. PG time-limit sell is at the open on 2026-12-31 if neither exit hits first.

## 2026-12-21 (Mon, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, market open, closes 4:00pm. Next open Tue 2026-12-22 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,616.24, up $20.28 (+0.21%) today from $9,595.96. Cash $4,150.13. Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No orders submitted today. Only account activity since Friday is the $0.01 CAT fee for 12-18's trades (posted 12-19), which explains the $0.01 cash difference the morning job noted.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list: stop held, target new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AVGO | 4 | 383.4975 | 395.12 | +$46.49 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 131.845 | +$77.75 | 116.98 | 146.02 |
| PG | 11 | 171.68 | 173.45 | +$19.47 | 165.14 | 184.76 |

- Unrealized total +$143.71. Positions: 3 of 5 slots, 2 free.
- Time limit (Alpaca calendar, buy day = day 0): at tomorrow's open (Tue 12-22) PG is on day 24, CSCO and AVGO on day 2. None reach 30, nothing for the post-open job to sell. PG's day 30 is still the open on Thu 2026-12-31.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 101).

## 2026-12-21 (Mon, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Tue 2026-12-22 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,576.03 (down 0.21% today from $9,595.96), cash $4,150.13 (matches the morning job). Daily limit (3%) not hit.
- Orders placed today: none (nothing was waiting for approval). No orders submitted since the 12-18 post-open job's replaces. Nothing to check for fills, nothing to cancel.
- Bought today: nothing, so no exits to move.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG (bought 11-17) is on day 23, CSCO and AVGO (bought 12-18) on day 1. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full per-symbol order list). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AVGO | 4 | 383.4975 | 392.29 | +$35.17 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 129.895 | +$48.50 | 116.98 | 146.02 |
| PG | 11 | 171.68 | 173.51 | +$20.13 | 165.14 | 184.76 |

- Positions: 3 of 5 slots, 2 free.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 100).

## 2026-12-21 (Mon, 9:21am New York, before the open): approve job

- Stopped at step 1: today's morning entry (8:37am) lists nothing waiting for approval. Nothing checked on Telegram, nothing placed.

## 2026-12-21 (Mon, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,583.90 (pre-market prices), cash $4,150.13. Daily limit: last full trading day (Fri 2026-12-18) +1.28% ($9,474.96 to $9,595.96, portfolio history). Not hit.
- Positions: AVGO 4, CSCO 15, PG 11 (3 of 5 slots, 2 free). Matches log.md. Open orders: each position has its stop (held) and target (new), gtc, same bracket group, checked in the full per-symbol order list: AVGO 344.78 / 460.94, CSCO 116.98 / 146.02, PG 165.14 / 184.76. No other open orders, and no orders submitted since the post-open job's replaces on 12-18.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-18, no warnings; rerun by the main session, same result): 2 of 30 qualify, CSCO (close 130.97) and AVGO (close 390.33). Both are already held, so both are skipped. No new trades.
- Time limit (Alpaca calendar, buy day = day 0): at today's open PG (bought 11-17) is on day 23, CSCO and AVGO (bought 12-18) on day 1. All under 30, nothing to sell. PG's day 30 is the open on Thu 2026-12-31.
- Looked wrong: nothing. Note: cash is $4,150.13, $0.01 below the $4,150.14 the 12-18 close job logged (likely a small fee posted with the 12-18 balance); not a reason to hold anything, and nothing was placed anyway.
- Sent the summary with notify.py (Telegram message id 99).

### For the next run
- Nothing for jobs/approve.md today: no trades are waiting for approval.
- Post-open and close jobs: check the three brackets are still with Alpaca. PG time-limit sell is at the open on 2026-12-31 if neither exit hits first.

## Lessons (weekly review, 2026-12-18, week of 2026-12-14 to 12-18; the next runs read this)

- Week result: account $9,488.32 (Fri 12-11 close, portfolio history) to $9,584.63 (Alpaca, after Friday's close): +$96.31, +1.02%. First up week since 11-27. Daily: -0.08%, -0.38%, +0.43% (includes the $30 COST special dividend), -0.10%, +1.16%; no day near the 3% limit. Since the start: $10,000.00 to $9,584.63, -4.15%. (Last week's entry used $9,501.92 for Friday; portfolio history settled at $9,488.32, so this week starts from that.)
- Closed trades this week (from Alpaca fills): 3. 1 target, 2 stops. Realized +$66.94. Plus the $30.00 COST dividend and $0.12 fees.
  - **DIS 16: the first win.** Paid 122.24 (11-19), sold 133.9975 avg (12-15, target 133.92, 9:40am): +$188.12, +9.62%.
  - MA 2: paid 674.745 (12-08), sold 647.05 (12-15, stop 647.13, 10:57am): -$55.39, -4.11%.
  - V 4: paid 436.1775 (12-10), sold 419.73 (12-15, stop 419.80, 12:32pm): -$65.79, -3.77%.
- Bought this week: CSCO 15 @ 126.662 and AVGO 4 @ 383.4975 (12-18). Open now: AVGO +$24.16, CSCO +$61.86, PG +$26.07 = +$112.09 unrealized. All three have both exits with Alpaca (stops held, targets gtc).
- Backtest expects (breakout, closed trades, "still open" rows left out): 5-year trades.csv 378 trades, 44.7% wins, avg win +7.99%, avg loss -4.73%. One-year replay 83 trades, 38.6% wins, avg win +8.56%, avg loss -4.79%.
  - This week: 1 of 3 wins (33%), avg win +9.62%, avg loss -3.94%. Close to the backtest's shape.
  - Since the start: 1 of 10 wins (10%). Avg win +9.62% (one trade), avg loss -5.04% (-4.03% without TSLA). Realized -$556.98, plus the $30 dividend.
  - 1 or fewer wins in 10 trades: about 2.2% (at 44.7%) to 3.5% (at 38.6%) by chance. Last week asked whether the backtest itself ever saw a streak like this. It did: the longest losing streak is 10 in both trades.csv and the replay, and 25 of 369 rolling 10-trade windows in trades.csv (6.8%) had 1 win or fewer (5 of 74 in the replay). So the live run is bad but inside what the 5-year test already lived through. No reason yet to touch the entry rule.
  - The DIS win came out at the size the rule expects (4 x ATR target, about +9.6%). The win side works when the target is reached; the question is only how often.
- Fills vs plan (morning plan = last close; backtest buys at the next open; open is the IEX daily bar, approximate):
  - CSCO: planned 125.22, paid 126.662 (+1.15%); IEX open 125.825, so +0.67% above the open. Filled in two lots: 7 @ 126.31 at 9:30:27, 8 @ 126.97 at 9:32:50, while the price ran up.
  - AVGO: planned 389.05, paid 383.4975 (-1.43%); IEX open 385.04, so -0.40% below the open. Filled in three lots between 9:30:59 and 9:33:07.
  - Across 13 buys the fill averages about +0.21% above the open (was +0.22% over 11). Steady, a small cost vs the backtest.
  - Exits: MA 0.08 below its stop, V 0.07 below its stop (both about 0.01-0.02%), DIS 0.08 above its target limit. No exit slippage worth noting this week.
  - The post-open job moved CSCO's and AVGO's stop and target to the price paid the same morning, as designed.
- Concentration: MA and V (both card payments) stopped out 1.5 hours apart on 12-15, together -$121.18. Same pattern as KO and PEP in November: two positions in one narrow group act like one bigger bet. The book now is CSCO (networking), AVGO (chips) and PG (staples). CSCO and AVGO are both tech hardware; watch whether they move together.
- **Time limit: the count was inconsistent and needs one method.** Use the backtest's method (backtest.py line 97: sell at the open when the open's day is 30 or more trading days after the buy day). Count with Alpaca's calendar, the buy day is day 0, and an open counts the day it happens on.
  - PG (bought 11-17): Mon 12-21 open = day 23. **Day 30 = the open on Thu 2026-12-31.** Sell PG at that open if neither exit has hit.
  - CSCO and AVGO (bought 12-18): day 30 = the open on Wed 2027-02-03.
  - The morning and post-open jobs had been running about 2 days ahead (12-18 morning said 24 and post-open said 25; the correct count at the 12-18 open was 22). At that drift PG would have been sold early on 12-29. The close job's 23 for Monday's open is correct.
- Process: every job ran on schedule all week. All brackets were with Alpaca at every check. Fills, cash and positions matched log.md every day, the COST dividend and fees reconciled to the cent. The approval flow worked once (CSCO and AVGO, 12-18) and correctly dropped MCD (12-15, not approved). Nothing looked wrong.

## Proposed changes (weekly review 2026-12-18; the user decides; any change is backtested first; rules.md not edited)

- Write the time limit counting into rules.md so every job counts the same way:
  - Change: "Time limit: sell at the open on the 30th trading day after the buy day (buy day = day 0, Alpaca calendar)."
  - Reason: this matches what backtest.py already does, so no new backtest is needed; it only removes the 2-day drift found this week.
- Still open, unchanged (one backtest run over trades.csv's 5 years can cover all three):
  - Size by risk: shares = 1% of the account / (2 x ATR), whole shares, capped at 20% per trade.
  - Sector cap: at most 2 open positions per narrow group (staples, payments, chips). This week's MA and V stops are a second example.
  - Add about +0.2% to entry prices in the backtest (fills average +0.21% over the open across 13 buys).
- No change proposed to the entry, stop or target. The backtest has seen 10-loss streaks and 1-in-10 stretches before (see Lessons), and the one win came out at the expected size.

- Weekly review summary sent with notify.py (Telegram message id 98). Nothing placed, changed or cancelled.

## 2026-12-18 (Fri, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Mon 2026-12-21 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,591.73 (up 1.23% today from $9,474.96, prices at 3:37pm), cash $4,150.14 (unchanged since the post-open job). Daily limit (3%) not hit.
- Bought today: CSCO 15 @ 126.662 and AVGO 4 @ 383.4975 (approve job brackets, filled at the open). Sold today: nothing. No orders submitted since the post-open job's replaces.
- Every position still has both exits with Alpaca, gtc, same bracket group (checked in the full order list, and per symbol for PG). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AVGO | 4 | 383.4975 | 390.54 | +$28.17 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 130.75 | +$61.32 | 116.98 | 146.02 |
| PG | 11 | 171.68 | 174.37 | +$29.62 | 165.14 | 184.76 |

- Time limit: at Monday's open (2026-12-21), counted from Alpaca's calendar, PG (bought 11-17) will have held 23 trading days (11-17 to 12-18) and CSCO and AVGO (bought 12-18) 1 day. All under 30, so the post-open job has nothing to sell. Note: earlier entries said PG held 24 days at the 12-18 open, but the calendar count gives 22. It is under 30 either way; the weekly review should settle on one way to count.
- Positions: 3 of 5 slots, 2 free.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 97).

## 2026-12-18 (Fri, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Mon 2026-12-21 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,525.36 (up 0.53% today from $9,474.96), cash $4,150.14. Daily limit (3%) not hit.
- Orders placed today (approve job): CSCO bracket fe3a9e0d-454d-4b56-91e2-fd5386d0f63d filled 15 @ 126.662 at 9:32am; AVGO bracket 3f082d79-f5c2-4599-9602-4fd5fe5fee6e filled 4 @ 383.4975 at 9:33am. Cash check: $7,584.06 - $1,899.93 - $1,533.99 = $4,150.14, matches Alpaca. Nothing to cancel.
- Bought today: moved each one's exits to the price paid with the ATR from the morning entry. Alpaca accepted all four replaces, gtc, same bracket groups:
  - CSCO (ATR 4.84, group aba45cc7-df8c-4d25-96f2-6ba2b7ebd044): stop 126.662 - 9.68 = 116.98 (was 115.55), new id 5cf876a5-7d96-4c99-8bf8-7be4b3939d11 (held); target 126.662 + 19.36 = 146.02 (was 144.57), new id acad2c57-02b0-4c4c-9f87-a4a7b4485872 (new).
  - AVGO (ATR 19.36, group 5148fa67-782c-4f4e-85d4-266a9ea730d3): stop 383.4975 - 38.72 = 344.78 (was 350.34), new id 87f09151-827c-4f56-98e2-f352a522e80f (held); target 383.4975 + 77.44 = 460.94 (was 466.47), new id 8efaeefa-f842-4087-8276-2b73cb1a57f7 (new).
- Sold today: nothing. PG still has both exits with Alpaca, gtc, same bracket group (stop 165.14 held, target 184.76 new, checked in the full per-symbol order list).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| AVGO | 4 | 383.4975 | 384.245 | +$2.99 | 344.78 | 460.94 |
| CSCO | 15 | 126.662 | 128.73 | +$31.02 | 116.98 | 146.02 |
| PG | 11 | 171.68 | 173.39 | +$18.81 | 165.14 | 184.76 |

- Time limit: at today's open PG (bought 11-17) had held 25 trading days. Under 30, nothing to sell.
- Positions: 3 of 5 slots, 2 free.
- Looked wrong: nothing. Positions, orders and cash match log.md plus today's two fills.
- Sent the summary with notify.py (Telegram message id 96).

## 2026-12-18 (Fri, 9:21am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 2 trades waiting for approval (Telegram message id 93).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:21am.
- `python3 check_approval.py --after-message-id 93` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $9,476.83, cash $7,584.06 (unchanged). Positions: PG 11 only, matches log.md. Open orders: PG target 184.76 (gtc, new) and PG stop 165.14 (gtc, held), same bracket group; nothing else open, nothing for CSCO or AVGO. Daily limit: last full trading day (Thu 2026-12-17) -0.10% ($9,484.64 to $9,474.96, portfolio history), not hit. 2 new positions makes 3 of 5. About $3,434 total, within cash.
- Placed 2 bracket orders, buy at the market, time in force gtc, for the open (shares, stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| CSCO | 15 | 115.55 | 144.57 | fe3a9e0d-454d-4b56-91e2-fd5386d0f63d | pending_new |
| AVGO | 4 | 350.34 | 466.47 | 3f082d79-f5c2-4599-9602-4fd5fe5fee6e | pending_new |

- Sent the summary with notify.py (Telegram message id 95).
- Looked wrong: nothing.
- For the post-open job: check the fills and move each stop (2 x ATR) and target (4 x ATR) to the price paid, using the ATR in the morning entry (CSCO 4.84, AVGO 19.36).

## 2026-12-18 (Fri, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. 2 trades waiting for approval, sent to Telegram.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,478.92 (pre-market prices), cash $7,584.06 (unchanged since the close job). Daily limit: last full trading day (Thu 2026-12-17) -0.10% ($9,484.64 to $9,474.96, portfolio history). Not hit.
- Positions: PG 11 (1 of 5 slots, 4 free). Matches log.md. Open orders: PG target 184.76 (gtc, new) and PG stop 165.14 (gtc, held), same bracket group (checked in the full per-symbol order list). No other open orders, and no orders submitted since the close job.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-17, no warnings; rerun by the main session, same result): 2 of 30 qualify, CSCO and AVGO. Neither held. 2 trades fit in the 4 free slots, so the six-month ranking did not have to drop any. Cost about $3,434, within cash.
- Time limit: at today's open PG (bought 11-17) has held 24 trading days. Under 30, nothing to sell.
- Looked wrong: nothing.

### Waiting for approval
Telegram message id: 93
Only counts before the open on Fri 2026-12-18 (9:30am New York). If not approved by then, drop them.
Size is 20% of $9,478.92 = $1,895.78 per trade, whole shares. Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CSCO | 15 | 125.22 | $1,878 | 4.84 | 115.55 | 144.57 | +5.6% | No earnings in the next 2 days. Greek cybersecurity authority warns of active exploitation of a critical Cisco Secure Firewall ASA/FTD vulnerability (12/18). Dividend raised 2.47% (12/16). AI research consortium, Richard Sutton named Chief AI Advisor (12/15). |
| AVGO | 4 | 389.05 | $1,556 | 19.36 | 350.34 | 466.47 | -5.1% | No earnings in the next 2 days. Bernstein named it its top chip pick (12/15). SpaceX-Broadcom AI chip report (12/17), denied by Musk. $5M Hyperlight investment (12/16). |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 93. Recheck the account, positions and open orders before placing. Only before 9:30am.
- If placed, the post-open job must check the fills and move each stop and target to the price paid, using the ATR above.
- Notes: PG 172.26 pre-market, 7.12 above its stop 165.14.

## 2026-12-17 (Thu, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Fri 2026-12-18 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,472.65 (down 0.13% today from $9,484.64, prices at 3:37pm), cash $7,584.06 (unchanged since the morning job). Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No orders submitted since yesterday's close job.
- PG, the only position, still has both exits with Alpaca, gtc, same bracket group (stop 165.14 held, target 184.76 new, checked in the full per-symbol order list). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| PG | 11 | 171.68 | 171.69 | +$0.11 | 165.14 | 184.76 |

- Time limit: at tomorrow's open (Fri 2026-12-18) PG (bought 11-17) will have held 24 trading days. Under 30, nothing for the post-open job to sell.
- Positions: 1 of 5 slots, 4 free.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 92).

## 2026-12-17 (Thu, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Fri 2026-12-18 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,466.33 (-0.19% today from $9,484.64), cash $7,584.06 (matches the morning job). Daily limit (3%) not hit.
- Orders placed today by the desk: none (nothing was waiting for approval). No orders submitted since yesterday's close. Nothing to check or cancel.
- Bought today: nothing, so no exits to move. Sold today: nothing.
- PG, the only position, still has both exits with Alpaca, gtc, same bracket group (stop held, target new, checked in the full per-symbol order list). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| PG | 11 | 171.68 | 171.115 | -$6.22 | 165.14 | 184.76 |

- Time limit: at today's open PG (bought 11-17) had held 23 trading days. Under 30, nothing to sell.
- Positions: 1 of 5 slots, 4 free.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 91).

## 2026-12-17 (Thu, 9:21am New York, before the open): approve job

- Mode: alert. The newest morning entry (today, 8:37am) lists nothing waiting for approval, so nothing to check or place. Stopped.

## 2026-12-17 (Thu, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,464.24 (pre-market prices), cash $7,584.06. Cash is $30.00 above the close job's $7,554.06: the COST special dividend ($30 x 1 share, record date 2026-11-24, paid 2026-12-16), checked in account activities. No fills since the close job. Daily limit: last full trading day (Wed 2026-12-16) +0.43% ($9,444.30 to $9,484.64, portfolio history, includes the dividend). Not hit.
- Positions: PG 11 (1 of 5 slots, 4 free). Matches log.md. Open orders: PG target 184.76 (gtc, new) and PG stop 165.14 (gtc, held), same bracket group (checked in the full per-symbol order list). No other open orders, and no orders submitted since the close job.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-16, no warnings; rerun by the main session, same result): 0 of 30 qualify.
- Time limit: at today's open PG (bought 11-17) has held 23 trading days. Under 30, nothing to sell.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 90).

### For the next run
- Nothing waiting for approval; jobs/approve.md has nothing to place today.
- Notes: PG 170.93 pre-market, 5.79 above its stop 165.14.

## 2026-12-16 (Wed, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Thu 2026-12-17 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,458.38 (up 0.15% today from $9,444.30, prices at 3:37pm), cash $7,554.06. Daily limit (3%) not hit.
- Bought today: nothing (nothing was waiting for approval; no buy fills in account activities today).
- Sold today: nothing (no sell fills in account activities today; only yesterday's CAT $0.01 and REG $0.11 fees, already noted by the morning job).
- Cash check: cash $7,554.06 + PG market value $1,904.32 = $9,458.38, matches the account value. Cash unchanged since the morning job.
- Stops and targets: PG, the only position, still has both with Alpaca, gtc, same bracket group (stop 165.14 held, target 184.76 new, checked in the full per-symbol sell order list). No other open orders. Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| PG | 11 | 171.68 | 173.12 | +$15.84 | 165.14 | 184.76 |

- Time limit: at the next open (Thu 12-17) PG (bought 11-17) has held 23 trading days. Under 30, nothing to sell.
- Positions: 1 of 5 slots, 4 free.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 89).

## 2026-12-16 (Wed, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Thu 2026-12-17 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,440.18 (-0.04% today from $9,444.30), cash $7,554.06 (matches the morning job). Daily limit (3%) not hit.
- Orders placed today by the desk: none (nothing was waiting for approval). No orders submitted since yesterday's close. Nothing to check or cancel.
- Bought today: nothing (no fills in account activities today), so no exits to move. Sold today: nothing.
- PG, the only position, still has both exits with Alpaca, gtc, same bracket group (stop held, target new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| PG | 11 | 171.68 | 171.465 | -$2.37 | 165.14 | 184.76 |

- Time limit: at today's open PG (bought 11-17) had held 22 trading days. Under 30, nothing to sell.
- Positions: 1 of 5 slots, 4 free.
- Looked wrong: nothing. Positions, orders and cash match log.md.
- Sent the summary with notify.py (Telegram message id 88).

## 2026-12-16 (Wed, 9:17am New York, before the open): approve job

- Mode: alert. The newest morning entry (today, 8:37am) lists nothing waiting for approval, so nothing to check or place. Stopped.

## 2026-12-16 (Wed, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,438.47 (pre-market prices), cash $7,554.06. Cash is $0.12 below the close job's $7,554.18: the CAT ($0.01) and REG ($0.11) fees for yesterday's DIS, MA and V sells, checked in account activities. Daily limit: last full trading day (Tue 2026-12-15) -0.38% ($9,480.54 to $9,444.30, portfolio history). Not hit.
- Positions: PG 11 (1 of 5 slots, 4 free). Matches log.md. Open orders: PG target 184.76 (gtc, new) and PG stop 165.14 (gtc, held), same bracket group (checked in the full per-symbol sell order list). No other open orders.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-15, no warnings; rerun by the main session, same result): 0 of 30 qualify.
- Time limit: at today's open PG (bought 11-17) has held 22 trading days. Under 30, nothing to sell.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 87).

### For the next run
- Nothing waiting for approval; jobs/approve.md has nothing to place today.
- Notes: PG 171.31 pre-market, 6.17 above its stop 165.14.

## 2026-12-15 (Tue, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Wed 2026-12-16 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,446.46 (down 0.36% today from $9,480.54, prices at 3:37pm), cash $7,554.18. Daily limit (3%) not hit.
- Bought today: nothing (MCD 6 was not approved; no buy fills in account activities today).
- Sold today: 3 exits, all by Alpaca's bracket orders.
  - DIS 16 hit its target at 9:40am: avg $133.9975, paid 122.24, +$188.12 (+9.6%). Already logged by the post-open job.
  - **MA 2 hit its stop** (647.13) at 10:57am: sold 2 at $647.05, paid 674.745, realized -$55.39 (-4.1%). Alpaca cancelled the MA target (729.99) in the same bracket group.
  - **V 4 hit its stop** (419.80) at 12:32pm: sold 4 at $419.73, paid 436.1775, realized -$65.79 (-3.8%). Alpaca cancelled the V target (468.94) in the same bracket group.
  - Realized today: +$188.12 - $55.39 - $65.79 = +$66.94.
- Cash check: $4,581.16 (post-open job) + MA $1,294.10 + V $1,678.92 = $7,554.18, matches the account. Cash + PG market value $1,892.28 = $9,446.46, matches the account value.
- Stops and targets: PG, the only position left, still has both with Alpaca, gtc, same bracket group (stop 165.14 held, target 184.76 new, checked in the full per-symbol sell order list). No MA or V position and no open MA or V orders left. Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| PG | 11 | 171.68 | 172.025 | +$3.80 | 165.14 | 184.76 |

- Time limit: at the next open (Wed 12-16) PG (bought 11-17) has held 22 trading days. Under 30, nothing to sell.
- Positions: 1 of 5 slots, 4 free.
- Looked wrong: nothing. Positions, orders and cash match the fills.
- Sent the summary with notify.py (Telegram message id 86).

## 2026-12-15 (Tue, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Wed 2026-12-16 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,469.48 (-0.12% today from $9,480.54), cash $4,581.16. Daily limit (3%) not hit.
- Orders placed today by the desk: none (MCD 6 was not approved and was dropped). Nothing to check or cancel.
- Bought today: nothing, so no exits to move.
- Sold today: **DIS 16 hit its target.** The take-profit (limit 133.92, gtc) filled at 9:40am, 16 shares at an average of $133.9975 (2 at 133.98, 14 at 134.00). Paid 122.24, realized +$188.12 (+9.6%). Alpaca cancelled the DIS stop (116.40) in the same bracket group. Checked: no DIS position, no open DIS orders. Cash $2,437.20 + $2,143.96 = $4,581.16, matches the account.
- The other 3 positions still have both exits with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list):

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| MA | 2 | 674.745 | 649.04 | -$51.41 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 172.36 | +$7.48 | 165.14 | 184.76 |
| V | 4 | 436.1775 | 423.57 | -$50.43 | 419.80 | 468.94 |

- Time limit: at today's open PG (bought 11-17) had held 21 trading days, MA (12-08) 5, V (12-10) 3. None reaches 30, nothing to sell.
- Positions: 3 of 5 slots, 2 free.
- Looked wrong: nothing. Positions, orders and cash match. Notes: MA 649.04 is 1.91 above its stop 647.13; V 423.57 is 3.77 above its stop 419.80.
- Sent the summary with notify.py (Telegram message id 85).

## 2026-12-15 (Tue, 9:17am New York, before the open): approve job

- Mode: alert. The newest morning entry (today, 8:37am) lists 1 trade waiting for approval: MCD 6 (Telegram message id 83).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:17am.
- `python3 check_approval.py --after-message-id 83` printed NOT APPROVED.
- Placed nothing. MCD 6 is dropped (marked below).
- Sent one line saying so with notify.py (Telegram message id 84).

## 2026-12-15 (Tue, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. 1 trade waiting for approval (MCD).
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,524.18 (pre-market prices), cash $2,437.20 (matches the close job). Daily limit: last full trading day (Mon 2026-12-14) -0.08% ($9,488.32 to $9,480.54, portfolio history). Not hit.
- Positions: DIS 16, MA 2, PG 11, V 4 (4 of 5 slots, 1 free). Matches log.md. Open orders: the 4 bracket targets (DIS 133.92, MA 729.99, PG 184.76, V 468.94), gtc, status new; the 4 stops (DIS 116.40, MA 647.13, PG 165.14, V 419.80), gtc, status held, same bracket groups (checked in the full per-symbol sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-14, no warnings; rerun by the main session, same table): 1 of 30 qualifies: MCD (close 287.52 > 55-day high 284.64, above 200-day avg 272.91, +1.9% 6-mo). Not held, in stocks.txt, takes the 1 free slot.
- Size: 20% of $9,524.18 = $1,904.84, whole shares: MCD 6 shares (about $1,725.12). Cash $2,437.20 covers it.
- News (Alpaca feed): MCD no earnings found in the next 2 days (earnings calendar not checked). Wells Fargo raised its target to $320 from $300 (12-14). Other items minor.
- Time limit: at today's open PG (bought 11-17) has held 21 trading days, DIS (11-19) 19, MA (12-08) 5, V (12-10) 3. None reaches 30, nothing to sell.
- Looked wrong: nothing.

### Waiting for approval (DROPPED, not approved, see the approve job above)
Telegram message id: 83
Only counts before the open on Tue 2026-12-15 (9:30am New York). If not approved by then, drop it.
Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MCD | 6 | 287.52 | $1,725 | 5.22 | 277.07 | 308.41 | +1.9% | No earnings found in the next 2 days. Wells Fargo target raised to $320 (12-14). |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 83. Recheck the account, positions and open orders before placing. Only before 9:30am. Bracket order: buy 6 MCD at the market, gtc, stop 277.07, target 308.41.
- If placed, the post-open job must check the fill and move the stop and target to the price paid, using ATR 5.22.
- Notes: DIS 133.78 pre-market, 0.14 below its target 133.92.

## 2026-12-14 (Mon, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Tue 2026-12-15 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,485.76 (down 0.03% today from $9,488.32, prices at 3:37pm), cash $2,437.20. Daily limit (3%) not hit.
- Bought today: nothing (no fills in account activities today).
- Sold today: nothing.
- Stops and targets: all 4 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 131.94 | +$155.20 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 657.65 | -$34.19 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 173.125 | +$15.90 | 165.14 | 184.76 |
| V | 4 | 436.1775 | 429.46 | -$26.87 | 419.80 | 468.94 |

- Time limit: at the next open (Tue 12-15) PG (bought 11-17) has held 21 trading days, DIS (11-19) 19, MA (12-08) 5, V (12-10) 3. None reaches 30, none to sell.
- Positions: 4 of 5 slots, 1 free.
- Looked wrong: nothing. Positions, orders and cash ($2,437.20) match log.md. Note: MA 657.65 is 10.52 above its stop 647.13.
- Sent the summary with notify.py (Telegram message id 82).

## 2026-12-14 (Mon, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Tue 2026-12-15 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,512.59 (+0.26% today from $9,488.32), cash $2,437.20. Daily limit (3%) not hit.
- Orders placed today by the desk: none (nothing was waiting for approval). Nothing to check or cancel.
- Bought today: nothing, so no exits to move. Sold today: nothing (no filled sell orders today).
- All 4 positions still have both exits with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full order list):

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 132.815 | +$169.20 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 660.44 | -$28.61 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 173.235 | +$17.11 | 165.14 | 184.76 |
| V | 4 | 436.1775 | 430.97 | -$20.83 | 419.80 | 468.94 |

- Time limit: at today's open PG (bought 11-17) had held 20 trading days, the oldest. None reaches 30, nothing to sell.
- Positions: 4 of 5 slots, 1 free.
- Looked wrong: nothing. Positions, orders and cash ($2,437.20) match log.md.
- Sent the summary with notify.py (Telegram message id 81).

## 2026-12-14 (Mon, 9:17am New York, before the open): approve job

- Mode: alert. The newest morning entry (today, 8:37am) lists nothing waiting for approval, so nothing to check or place. Stopped.

## 2026-12-14 (Mon, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,519.00 (pre-market prices), cash $2,437.20. Cash is $0.04 below the close job's $2,437.24: the CAT ($0.01) and REG ($0.03) fees for Friday's COST stop fill, checked in account activities. Daily limit: last full trading day (Fri 2026-12-11) -0.40% ($9,526.87 to $9,488.32, portfolio history). Not hit.
- Positions: DIS 16, MA 2, PG 11, V 4 (4 of 5 slots, 1 free). Matches log.md. Open orders: the 4 bracket targets (DIS 133.92, MA 729.99, PG 184.76, V 468.94), gtc, status new; the 4 stops (DIS 116.40, MA 647.13, PG 165.14, V 419.80), gtc, status held, same bracket groups (checked in the full per-symbol sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-11, no warnings; rerun by the main session, same result): 0 of 30 qualify.
- Time limit: at today's open PG (bought 11-17) has held 20 trading days, DIS (11-19) 18, MA (12-08) 4, V (12-10) 2. None reaches 30, nothing to sell.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 80).

### For the next run
- Nothing waiting for approval; jobs/approve.md has nothing to place today.
- Notes: DIS 132.59 pre-market, 1.33 below its target 133.92. V 431.00 pre-market, 11.20 above its stop 419.80.

## Lessons (weekly review, 2026-12-11, week of 2026-12-07 to 12-11; the next runs read this)

- Week result: account $9,826.30 (Fri 12-04 close, portfolio history) to $9,501.92 (Alpaca, after Friday's close): -$324.38, -3.30%. Worst week so far. Daily: -1.69%, +0.09%, -0.36%, -1.11%, -0.26%; no day near the 3% limit. Since the start: $10,000.00 to $9,501.92, -4.98%. Realized this week -$348.22 (3 closed trades). Unrealized +$126.16 on 4 open positions (DIS +152.00, MA -13.91, PG +15.18, V -27.11).
- Closed trades this week (from Alpaca fills): 3, all stops, 0 wins.
  - TSLA 4: paid 415.58 (12/01), sold 361.1125 avg (12/07, stop 376.60, gapped down at the open): -$217.87, -13.11%.
  - WMT 15: paid 130.69 (11/24), sold 124.6667 avg (12/09, stop 124.71, intraday): -$90.35, -4.61%.
  - COST 1: paid 1095.00 (11/25), sold 1055.00 (12/11, stop 1056.92, intraday): -$40.00, -3.65%.
- Bought this week: MA 2 @ 674.745 (12/08), V 4 @ 436.1775 (12/10).
- Backtest expects (breakout, closed trades): 5-year trades.csv 378 trades, 44.7% wins, avg win +7.99%, avg loss -4.73%. One-year replay 83 trades, 38.6% wins, avg win +8.56%, avg loss -4.79%.
  - This week: 0 of 3 wins, avg loss -7.12% (-4.13% without TSLA).
  - Since the start: 0 of 7 wins (KO, PEP, COST, ABBV, TSLA, WMT, COST), avg loss -5.35% (-4.06% without TSLA), realized -$623.92. Avg win still n/a.
  - Seven losses in a row happens about 1.6% (at 44.7% wins) to 3.3% (at 38.6%) of the time. That is now unusual, not just unlucky. Still only 7 trades, and the losses other than TSLA sit at or below the backtest's average loss, so the stop side behaves as expected. What hasn't shown up is the win side: no target has been hit in 4 weeks. DIS has been within about 0.6-1.9 of its 133.92 target since 12-07 without touching it (closed near 131.74 today).
- Fills vs plan (morning plan = last close; backtest buys at the next open; open is the IEX daily bar, approximate):
  - MA: planned 674.55, paid 674.745 (+0.03%); IEX open 672.21, so +0.38% above the open.
  - V: planned 439.72, paid 436.1775 (-0.81%); IEX open 436.395, so -0.05% vs the open.
  - Across 11 buys the fill averages about +0.22% above the open (was +0.23% over 9). Steady, a small cost vs the backtest.
  - Stop fills: TSLA 15.49 per share below its stop (gap: pre-market already under the stop; the backtest's gap rule sells at the open too, so most of this was expected, but the fill was also about 2.7% under the IEX open 370.97 during a falling first 6 minutes). WMT 0.04 below (no slippage). COST 1.92 below (0.18%), intraday.
  - The post-open job moved MA's and V's stop and target to the price paid the same morning, as designed.
- The loss size is driven by TSLA: its 2 x ATR stop was about 9.4% below entry, so at a flat 20% size it put about $156 at risk to the stop vs $40-120 for the others, and the gap added $62 more. TSLA alone was 63% of this week's realized loss. This is the strongest case so far for the risk-sizing idea below.
- Concentration: staples are down to 1 open position (PG) after WMT and COST stopped out. The book is now DIS (media), PG (staples), MA and V (both card payments). MA and V move together: both fell on 12-10 and 12-11. Two positions in one narrow group, the same pattern as staples in November.
- Time limit: PG (bought 11-17) reaches 30 trading days around 12-30; DIS (11-19) around 1-02. Both will likely exit by the time limit if neither the stop nor the target is hit.
- Process: every job ran on schedule all week. All brackets were with Alpaca at every check (stops held, targets gtc). Fills, cash and positions matched log.md every day, fees reconciled to the cent. The approval flow worked twice (MA 12/08, V 12/10). Nothing looked wrong.

## Proposed changes (weekly review 2026-12-11; the user decides; any change is backtested first; rules.md not edited)

- Size by risk instead of a flat 20% (moved up from "worth a look" on 12-04 to a proposal):
  - Change: shares = (1% of the account) / (2 x ATR), whole shares, capped at 20% of the account per trade.
  - Reason: this week TSLA's wide stop turned one trade into -$218, more than WMT and COST together and about 2.2% of the account. With 1% risk (about $98 then) TSLA would have been 2 shares, not 4, and the loss about -$109. Staples and payments with narrow ATRs would stay near 20% because of the cap.
  - Backtest first over trades.csv's 5 years: return, max drawdown, win rate and the worst single trade, flat 20% vs 1% risk.
- Still open from 11-20 / 11-27: the sector cap (at most 2 open positions per sector) and adding about +0.2% to entry prices in the backtest. With MA and V both held, "sector" should mean something narrow (payments, staples), not just "financials". These three ideas can go into one backtest run.
- No change proposed to the entry, stop or target. Seven straight losses is unusual (about 2-3% odds), so it is worth one check in that same run: how often did the backtest see a 7-loss streak, and what was the deepest drawdown? If the live streak is outside what the 5-year test ever showed, that would be a reason to look harder at the entry rule.

- Weekly review summary sent with notify.py (Telegram message id 79). Nothing placed, changed or cancelled.

## 2026-12-11 (Fri, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Mon 2026-12-14 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,499.71 (down 0.29% today from $9,526.87, prices at 3:37pm), cash $2,437.24. Daily limit (3%) not hit.
- Bought today: nothing (no buy fills in account activities).
- Sold today: COST 1 @ 1055.00 by Alpaca's bracket stop at 9:33am (order 5b0775ca-48f2-473b-8fe8-2661acd969eb), -$40.00, -3.65%. Already logged by the post-open job. No other sell fills.
- Stops and targets: all 4 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 132.16 | +$158.72 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 660.0525 | -$29.39 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 173.68 | +$22.00 | 165.14 | 184.76 |
| V | 4 | 436.1775 | 429.33 | -$27.39 | 419.80 | 468.94 |

- Time limit: at the next open (Mon 12-14) PG (bought 11-17) has held 20 trading days, DIS (11-19) 18, MA (12-08) 4, V (12-10) 2. None reaches 30, none to sell.
- Positions: 4 of 5 slots, 1 free.
- Looked wrong: nothing. Positions, orders and cash match log.md ($2,437.24, unchanged since the COST fill).
- Sent the summary with notify.py (Telegram message id 78).

## 2026-12-11 (Fri, 10:08am New York, market open): post-open job

- Clock: trading day (calendar: open 9:30, close 16:00), market open. Next open Mon 2026-12-14 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,528.13 (+0.01% today from $9,526.87), cash $2,437.24. Daily limit (3%) not hit.
- Orders placed today by the desk: none (nothing was waiting for approval). Nothing to check or cancel.
- Bought today: nothing, so no exits to move.
- Sold today: COST 1 by Alpaca's bracket stop (1056.92) at 9:33am: order 5b0775ca-48f2-473b-8fe8-2661acd969eb, filled 1 @ 1055.00. Paid 1095.00 (11/25): -$40.00, -3.65%. Slippage 1.92 below the stop. Target 1171.16 (fe3dc83b-2953-4e8e-a291-c19aa33e6c3e) cancelled by Alpaca at 9:32am, checked: status canceled. Cash check: $1,382.24 + $1,055.00 = $2,437.24, matches Alpaca.
- The other 4 positions still have both exits with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list):

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 132.6245 | +$166.15 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 663.17 | -$23.15 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 174.22 | +$27.94 | 165.14 | 184.76 |
| V | 4 | 436.1775 | 431.535 | -$18.57 | 419.80 | 468.94 |

- Time limit: at today's open PG (bought 11-17) had held 19 trading days, the oldest. None reaches 30, nothing to sell.
- Positions: 4 of 5 slots, 1 free.
- Looked wrong: nothing. Positions, orders and cash match log.md plus the COST stop fill.
- Sent the summary with notify.py (Telegram message id 77).

## 2026-12-11 (Fri, 9:17am New York, before the open): approve job

- Mode: alert. The newest morning entry (today, 8:37am) lists nothing waiting for approval, so nothing to check or place. Stopped.

## 2026-12-11 (Fri, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,542.57 (pre-market prices), cash $1,382.24. Cash is $0.01 below the close job's $1,382.25: the CAT fee for yesterday's V fills, checked in account activities. Daily limit: last full trading day (Thu 2026-12-10) -1.11% ($9,634.16 to $9,526.87). Not hit.
- Positions: COST 1, DIS 16, MA 2, PG 11, V 4 (5 of 5 slots, none free). Matches log.md. Open orders: the 5 bracket targets (COST 1171.16, DIS 133.92, MA 729.99, PG 184.76, V 468.94), gtc, status new; the 5 stops (COST 1056.92, DIS 116.40, MA 647.13, PG 165.14, V 419.80), gtc, status held, same bracket groups (checked in the full per-symbol sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-10, no warnings; rerun by the main session, same result): 0 of 30 qualify. No free slot in any case.
- Time limit: at today's open PG (bought 11-17) has held 19 trading days, the oldest. None reaches 30, nothing to sell.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 76).

### For the next run
- Nothing waiting for approval; jobs/approve.md has nothing to place today.
- Notes: DIS 132.68 pre-market, 1.24 below its target 133.92. V 430.05 pre-market, 10.25 above its stop 419.80.

## 2026-12-10 (Thu, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Fri 2026-12-11 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,539.20 (down 0.99% today from $9,634.16, prices at 3:37pm), cash $1,382.25. Daily limit (3%) not hit.
- Bought today: V 4 @ 436.1775 avg (2 @ 434.96, 1 @ 436.79, 1 @ 438.00, 9:30-9:33am), order 102f8667-4a2c-4941-b48d-4028d3df35b0. Already logged by the approve and post-open jobs. No other buy fills.
- Sold today: nothing (no sell fills in account activities).
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1072.80 | -$22.20 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 132.805 | +$169.04 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 662.87 | -$23.75 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 174.11 | +$26.73 | 165.14 | 184.76 |
| V | 4 | 436.1775 | 429.58 | -$26.39 | 419.80 | 468.94 |

- Time limit: at the next open (Fri 12-11) PG (bought 11-17) has held 19 trading days, DIS (11-19) 17, COST (11-25) 13, MA (12-08) 3, V (12-10) 1. None reaches 30, none to sell.
- Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md. Notes: DIS 132.805 is 1.12 below its target 133.92. V 429.58 is 9.78 above its stop 419.80.
- Sent the summary with notify.py (Telegram message id 75).

## 2026-12-10 (Thu, 10:07am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Fri 2026-12-11 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,563.09 (down 0.74% today from $9,634.16), cash $1,382.25. Daily limit (3%) not hit.
- Orders placed today: V bracket 102f8667-4a2c-4941-b48d-4028d3df35b0 (approve job). Filled 4 @ 436.1775 at 9:33am. Cash check: $3,126.96 - $1,744.71 = $1,382.25, matches Alpaca. Nothing to cancel.
- Bought today: V 4 @ 436.1775. Moved its exits to the price paid with ATR 8.19 (from the morning entry): stop 436.1775 - 2 x 8.19 = 419.80, target 436.1775 + 4 x 8.19 = 468.94. Alpaca accepted both replaces, same bracket group 7e6a8489-eee1-49c2-9cf5-8fd5457b672f, gtc:
  - Stop 423.35 -> 419.80: new id 89869416-2e7c-4354-a956-9b008eab2e3a (held).
  - Target 472.46 -> 468.94: new id de39b647-120b-47ac-8808-e005c38f2907 (new).
- Sold today: nothing. The other 4 positions still have both exits with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1072.99 | -$22.01 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 132.09 | +$157.60 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 667.79 | -$13.91 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 175.195 | +$38.67 | 165.14 | 184.76 |
| V | 4 | 436.1775 | 432.92 | -$13.03 | 419.80 | 468.94 |

- Time limit: at today's open PG (bought 11-17) had held 18 trading days, the oldest. None reaches 30, nothing to sell.
- Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md plus the V fill.
- Sent the summary with notify.py (Telegram message id 74).

## 2026-12-10 (Thu, 9:17am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 1 trade waiting for approval (V, Telegram message id 71).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:17am.
- `python3 check_approval.py --after-message-id 71` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $9,587.18 (pre-market prices), cash $3,126.96 (same as the morning job). Daily limit: last full trading day (Wed 2026-12-09) -0.36% ($9,669.38 to $9,634.16), not hit. Positions: COST 1, DIS 16, MA 2, PG 11 (4 of 5, matches log.md). V not held, no V orders. Open orders: the 4 bracket targets (new) and 4 stops (held), gtc, same prices and bracket groups as the morning entry (checked in the full per-symbol sell order list). 1 new position makes 5 of 5. About $1,759, within the cash.
- Placed 1 bracket order, buy at the market, time in force gtc, for the open (stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| V | 4 | 423.35 | 472.46 | 102f8667-4a2c-4941-b48d-4028d3df35b0 | pending_new |

- Legs: stop c7707af1-a725-4bab-b1d9-40dd1fcd76fc (held), target 415cdb74-55ba-45d2-98c7-46657ebb329a (held), group 7e6a8489-eee1-49c2-9cf5-8fd5457b672f.
- Sent the summary with notify.py (Telegram message id 73).
- Looked wrong: nothing.
- For the post-open job: check the fill and move the stop (2 x ATR) and target (4 x ATR) to the price paid, using ATR 8.19.

## 2026-12-10 (Thu, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. 1 trade waiting for approval (V).
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,589.91 (pre-market prices), cash $3,126.96. Cash is $0.05 below the close job's $3,127.01: the CAT ($0.01) and REG ($0.04) fees for yesterday's WMT sale, checked in account activities. Daily limit: last full trading day (Wed 2026-12-09) -0.36% ($9,669.38 to $9,634.16). Not hit.
- Positions: COST 1, DIS 16, MA 2, PG 11 (4 of 5 slots, 1 free). Matches log.md. Open orders: the 4 bracket targets (COST 1171.16, DIS 133.92, MA 729.99, PG 184.76), gtc, status new; the 4 stops (COST 1056.92, DIS 116.40, MA 647.13, PG 165.14), gtc, status held, same bracket groups (checked in the full per-symbol sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-09, no warnings; rerun by the main session, same table): 3 of 30 qualify: V (+36.7% 6-mo), DIS (+36.1%), CSCO (+2.3%). DIS skipped (already held). V takes the 1 free slot (biggest 6-month gain). CSCO skipped: no second free slot (close 120.57, ATR 4.43).
- Size: 20% of $9,589.91 = $1,917.98, whole shares: V 4 shares (about $1,758.88). Cash $3,126.96 covers it.
- News (Alpaca feed): V no earnings in the next 2 days, only routine partnership items. The feed not listing earnings is not proof of the earnings calendar.
- Note: the scanner reported a stray non-table line at the end of its scan output. The main session's own run of scan.py printed no such line and scan.py contains no such text; ignored, nothing acted on.
- Looked wrong: nothing.
- Time limit: at today's open PG (bought 11-17) has held 18 trading days, the oldest. None reaches 30.

### Waiting for approval
Telegram message id: 71
Only counts before the open on Thu 2026-12-10 (9:30am New York). If not approved by then, drop it.
Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V | 4 | 439.72 | $1,759 | 8.19 | 423.35 | 472.46 | +36.7% | No earnings in the next 2 days. Routine partnership news (Karta, HopeGoo, Airwallex, AI payments pilot). |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 71. Recheck the account, positions and open orders before placing. Only before 9:30am. Bracket order: buy 4 V at the market, gtc, stop 423.35, target 472.46.
- If placed, the post-open job must check the fill and move the stop and target to the price paid, using ATR 8.19.
- Notes: DIS closed 133.17, 0.75 below its target 133.92.

## 2026-12-09 (Wed, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Thu 2026-12-10 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,613.06 (down 0.58% today from $9,669.38, prices at 3:37pm), cash $3,127.01. Daily limit (3%) not hit.
- Bought today: nothing (no buy fills, no orders submitted by the desk today).
- Sold today: WMT 15 by Alpaca's bracket stop (124.71) at 10:31am, after the post-open job: order 5a68b8db-de98-4087-818a-be5949607385, filled 15 @ 124.6667 avg (1 @ 124.68, 11 @ 124.67, 3 @ 124.65). Paid 130.69 (11/24): -$90.35, -4.61%. Slippage 0.04 per share below the stop (-$0.65). Target 142.65 (8ac30b48-dd0c-47a2-8ccb-4ff4e12dd04f) cancelled by Alpaca at 10:31am, checked: status canceled. Cash check: $1,257.01 + $1,870.00 = $3,127.01, matches Alpaca.
- Stops and targets: the 4 remaining positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1080.70 | -$14.30 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 132.165 | +$158.80 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 675.375 | +$1.26 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 176.36 | +$51.48 | 165.14 | 184.76 |

- Time limit: at the next open (Thu 12-10) PG (bought 11-17) has held 18 trading days, DIS (11-19) 16, COST (11-25) 12, MA (12-08) 2. None reaches 30, none to sell.
- Positions: 4 of 5 slots, 1 free for tomorrow's scan.
- Looked wrong: nothing. Positions, orders and cash match log.md plus the WMT stop fill. Notes: DIS 132.165 is 1.76 below its target 133.92.
- Sent the summary with notify.py (Telegram message id 70).

## 2026-12-09 (Wed, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Thu 2026-12-10 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,650.22 (down 0.20% today from $9,669.38), cash $1,257.01. Daily limit (3%) not hit.
- Orders placed today: none (morning job had no free slot, approve job had nothing to place; no orders submitted since yesterday's close). No fills to check, nothing to cancel.
- Bought today: nothing, so no exits to move. Sold today: nothing.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1080.19 | -$14.82 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 133.29 | +$176.72 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 678.64 | +$7.79 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 176.78 | +$56.10 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 125.24 | -$81.75 | 124.71 | 142.65 |

- Time limit: at today's open PG (bought 11-17) had held 17 trading days, the oldest. None reaches 30, nothing to sell.
- Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md. Notes: WMT 125.24 is 0.53 above its stop 124.71. DIS 133.29 is 0.63 below its target 133.92.
- Sent the summary with notify.py (Telegram message id 69).

## 2026-12-09 (Wed, 9:17am New York, before the open): approve job

- Mode: alert. Today's morning entry lists nothing under "Waiting for approval" (book full, 5 of 5), so nothing to check or place. Stopped.

## 2026-12-09 (Wed, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval: no free slots.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,675.08 (pre-market prices), cash $1,257.01. Cash is $0.01 below the close job's $1,257.02: the CAT fee for yesterday's MA buy, checked in account activities. Daily limit: last full trading day (Tue 2026-12-08) +0.09% ($9,660.55 to $9,669.38). Not hit.
- Positions: COST 1, DIS 16, MA 2, PG 11, WMT 15 (5 of 5 slots, none free). Matches log.md. Open orders: the 5 bracket targets (COST 1171.16, DIS 133.92, MA 729.99, PG 184.76, WMT 142.65), gtc, status new; the 5 stops (COST 1056.92, DIS 116.40, MA 647.13, PG 165.14, WMT 124.71), gtc, status held, same bracket groups (checked in the full per-symbol sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-08, no warnings): 4 of 30 qualify: MA (+37.2% 6-mo), V (+35.1%), DIS (+35.0%), PG (+20.8%). MA, DIS and PG skipped (already held). V skipped: 5 of 5 positions, no free slot (V close 437.47, ATR 8.30, no earnings in the news feed).
- Mode check: the scanner flagged a possible auto/alert conflict in the log. Not a conflict: the newer 2026-11-16 entry switched the mode back to alert, matching rules.md.
- Looked wrong: nothing.
- Time limit: at today's open PG (bought 11-17) has held 17 trading days, the oldest. None reaches 30.
- Sent the summary with notify.py (Telegram message id 68).

### For the next run
- Nothing waiting for approval; jobs/approve.md has nothing to place.
- Notes: DIS closed 133.07, 0.85 below its target 133.92. WMT closed 126.31, 1.60 above its stop 124.71. V qualifies but the book is full; if a slot frees up, it needs to qualify again in a later scan.

## 2026-12-08 (Tue, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Wed 2026-12-09 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,665.26 (up 0.05% today from $9,660.55, prices at 3:37pm), cash $1,257.02. Daily limit (3%) not hit.
- Bought today: MA 2 @ 674.745 avg (1 @ 674.50 at 9:30am, 1 @ 674.99 at 9:32am), order d9cc6445-f7c5-47ce-b809-8b2387b9ce6b. Already logged by the approve and post-open jobs. No other buy fills.
- Sold today: nothing (no sell fills in account activities).
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full sell order list). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1085.38 | -$9.62 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 133.10 | +$173.76 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 677.50 | +$5.51 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 176.91 | +$57.53 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 126.15 | -$68.10 | 124.71 | 142.65 |

- Time limit: at the next open (Wed 12-09) PG (bought 11-17) has held 17 trading days, DIS (11-19) 15, WMT (11-24) 12, COST (11-25) 11, MA (12-08) 1. None reaches 30, none to sell.
- Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md. Notes: DIS 133.10 is 0.82 below its target 133.92. WMT 126.15 is 1.44 above its stop 124.71.
- Sent the summary with notify.py (Telegram message id 67).

## 2026-12-08 (Tue, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Wed 2026-12-09 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,672.23 (up 0.12% today from $9,660.55), cash $1,257.02. Daily limit (3%) not hit.
- Orders placed today: MA 2 bracket (d9cc6445-f7c5-47ce-b809-8b2387b9ce6b), FILLED 2 @ 674.745 at 9:32am. Planned at the last close 674.55 (+0.03%). Cash check: $2,606.51 - $1,349.49 = $1,257.02, matches Alpaca.
- Moved MA's exits to the price paid (ATR 13.81 from the morning entry): stop 674.745 - 27.62 = 647.13 (was 646.94), target 674.745 + 55.24 = 729.99 (was 729.77). Both replaced in place, checked: stop eb162fbe-401c-4305-ba7e-841a51789fda 647.13 held, target deb77990-3e24-4d52-b6e8-a85c230d59ee 729.99 new, gtc, same bracket group; old legs show replaced.
- Sold today: nothing. Stops and targets for the other 4 positions unchanged, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list).

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1089.24 | -$5.77 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 133.30 | +$176.96 | 116.40 | 133.92 |
| MA | 2 | 674.745 | 676.05 | +$2.61 | 647.13 | 729.99 |
| PG | 11 | 171.68 | 177.05 | +$59.07 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 126.24 | -$66.83 | 124.71 | 142.65 |

- Time limit: at today's open PG (bought 11-17) had held 16 trading days, the oldest. None reaches 30, nothing to sell.
- Positions: 5 of 5 slots, none free.
- Looked wrong: nothing. Positions, orders and cash match log.md plus the MA fill. Notes: DIS 133.30 is 0.62 below its target 133.92. WMT 126.24 is 1.53 above its stop 124.71.
- Sent the summary with notify.py (Telegram message id 66).

## 2026-12-08 (Tue, 9:17am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 1 trade waiting for approval (MA, Telegram message id 63).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:17am.
- `python3 check_approval.py --after-message-id 63` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $9,643.56, cash $2,606.51. Positions: COST 1, DIS 16, PG 11, WMT 15 (4 of 5, 1 free), matches log.md; MA not held. Open orders: the 4 bracket targets (COST, DIS, PG, WMT), no MA orders. Daily limit: last full trading day (Mon 2026-12-07) -1.69% ($9,826.30 to $9,660.55), not hit. MA is in stocks.txt. About $1,349, within the cash.
- Placed 1 bracket order, buy at the market, time in force gtc, for the open (stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| MA | 2 | 646.94 | 729.77 | d9cc6445-f7c5-47ce-b809-8b2387b9ce6b | pending_new (stop and target legs held) |

- Sent the summary with notify.py (Telegram message id 65).
- For the post-open job: check the fill and move the stop (2 x ATR) and target (4 x ATR) to the price paid, using ATR 13.81. Book is then 5 of 5.

## 2026-12-08 (Tue, 8:37am New York, before the open): morning job

- Mode: alert. Nothing placed. 1 trade waiting for approval (MA).
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:37am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,643.80 (pre-market prices), cash $2,606.51. Cash is $0.04 below the close job's $2,606.55: the CAT fee ($0.01) and REG fee ($0.03) for yesterday's TSLA sale, checked in account activities. Daily limit: last full trading day (Mon 2026-12-07) -1.69% ($9,826.30 to $9,660.55). Not hit.
- Positions: COST 1, DIS 16, PG 11, WMT 15 (4 of 5 slots, 1 free). Matches log.md. Open orders: the 4 bracket targets (COST 1171.16, DIS 133.92, PG 184.76, WMT 142.65), gtc, status new; the 4 stops (COST 1056.92, DIS 116.40, PG 165.14, WMT 124.71), gtc, status held, same bracket groups (checked in the full per-symbol sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-07, no warnings): 3 of 30 qualify: MA (+39.3% 6-mo), DIS (+35.5%), PG (+23.5%). DIS and PG skipped (already held). MA takes the 1 free slot.
- Size: 20% of $9,643.80 = $1,928.76, whole shares at the last close 674.55 = 2 shares.
- Looked wrong: nothing.

### Waiting for approval
Telegram message id: 63
Only counts before the open on Tue 2026-12-08 (9:30am New York). If not approved by then, drop it.
Stop and target are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MA | 2 | 674.55 | $1,349 | 13.81 | 646.94 | 729.77 | +39.3% | No earnings found in the news (news feed only, not an earnings calendar). TD Cowen raised its target to $781 (12/07); KBW to $780 (12/03). |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 63. Recheck the account, positions and open orders before placing. Only before 9:30am. Place MA 2 as a bracket order (market buy, gtc), stop 646.94, target 729.77.
- If placed, the post-open job must check the fill and move the stop and target to the price paid (2 x and 4 x ATR 13.81).
- MA is a financial (payments), not a consumer staple; the open book stays 3 staples (PG, COST, WMT) + DIS.
- Notes: WMT closed 125.72, 1.01 above its stop 124.71. DIS closed 132.94, 0.98 below its target 133.92.

## 2026-12-07 (Mon, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Tue 2026-12-08 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,656.83 (down 1.72% today from $9,826.30, prices at 3:37pm), cash $2,606.55. Daily limit (3%) not hit.
- Bought today: nothing (no buy fills, no orders submitted since the post-open job).
- Sold today: TSLA 4 by Alpaca's bracket stop at the open (376.60 stop, filled 361.1125 avg: 2 @ 360.76, 1 @ 360.88, 1 @ 362.05), -$217.87, -13.11%. Already logged by the post-open job.
- Stops and targets: the 4 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1097.31 | +$2.31 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 132.75 | +$168.08 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 176.80 | +$56.28 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 125.61 | -$76.14 | 124.71 | 142.65 |

- Time limit: at the next open (Tue 12-08) PG (bought 11-17) has held 16 trading days, DIS (11-19) 14, WMT (11-24) 11, COST (11-25) 10. None reaches 30, none to sell.
- Positions: 4 of 5 slots, 1 free for tomorrow's scan.
- Looked wrong: nothing. Positions, orders and cash match log.md. Notes: WMT 125.61 is 0.90 above its stop 124.71. DIS 132.75 is 1.17 below its target 133.92.
- Sent the summary with notify.py (Telegram message id 62).

## 2026-12-07 (Mon, 10:09am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Tue 2026-12-08 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,679.53 (down 1.49% today from $9,826.30), cash $2,606.55. Daily limit (3%) not hit.
- Orders placed today: none by the desk (nothing was waiting for approval). Nothing to check, cancel or move.
- Sold today (Alpaca's bracket stop, not the desk): TSLA 4, stop 376.60 triggered at the open (target 493.54 cancelled by Alpaca at 9:30:01, checked: status canceled), filled 4 @ 361.1125 avg at 9:36am. Paid 415.58 (12/01): -$217.87, -13.11%. Gap slippage: 15.49 per share below the stop (-$61.95 vs the planned stop loss of -$155.92). Cash checks: $1,162.10 + $1,444.45 = $2,606.55, matches Alpaca.
- Bought today: nothing, so no stops or targets to move.
- Stops and targets: the 4 remaining positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full per-symbol sell order list). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1112.31 | +$17.31 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 131.99 | +$156.00 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 177.23 | +$61.05 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 126.62 | -$61.05 | 124.71 | 142.65 |

- Time limit: at today's open PG (bought 11-17) had held 15 trading days, the oldest. None reaches 30, nothing to sell.
- Positions: 4 of 5 slots, 1 free for tomorrow's scan.
- Looked wrong: nothing. Positions, orders and cash match log.md plus the TSLA stop fill. Notes: WMT 126.62 is 1.91 above its stop. DIS 131.99 is 1.93 below its target.
- Since the start: 0 of 5 closed trades won (KO, PEP, COST, ABBV, TSLA). TSLA is the biggest loss so far and the first with real gap slippage; for the weekly review (sizing by risk proposal from 12-04).
- Sent the summary with notify.py (Telegram message id 61).

## 2026-12-07 (Mon, 9:17am New York, before the open): approve job

- Nothing waiting for approval in today's morning entry (8:38am), so nothing to check and nothing placed. Clock: trading day, market closed, opens 9:30am.

## 2026-12-07 (Mon, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,739.84 (pre-market prices), cash $1,162.10. Daily limit: last full trading day (Fri 2026-12-04) -0.27% ($9,852.85 to $9,826.30). Not hit.
- Positions: COST 1, DIS 16, PG 11, TSLA 4, WMT 15 (5 of 5 slots, none free). Matches log.md. Open orders: the 5 bracket targets (COST 1171.16, DIS 133.92, PG 184.76, TSLA 493.54, WMT 142.65), gtc, status new; the 5 stops (COST 1056.92, DIS 116.40, PG 165.14, TSLA 376.60, WMT 124.71), gtc, status held, same bracket groups (checked in the full sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-04): 3 of 30 qualify: PG (+21.7% 6-mo), COST (+17.3%), MCD (+3.2%, close 284.64, ATR 5.86). PG and COST skipped (already held). MCD skipped: no free slot (5 of 5).
- Looked wrong: nothing in the account. Note: TSLA is 375.21 pre-market (-8.6% from 410.65), BELOW its stop 376.60. The stop is held with Alpaca and will likely trigger at the open (gap risk: the fill may be below 376.60). Scanner news: no single reason found (Jefferies target raise to $435, Austin robotaxi expansion, a California tentative ruling on Fremont factory discrimination).

### For the next run
- approve job: nothing waiting for approval, nothing to check.
- Sent the summary with notify.py (Telegram message id 60).
- post-open job: check whether TSLA's stop filled and at what price; if so, its target leg should be cancelled by Alpaca (check), and one slot is free for tomorrow's scan. MCD qualified today but could not be taken (no free slot); it is not carried over, the next scan decides.

## Lessons (weekly review, 2026-12-04, week of 2026-11-30 to 12-04; the next runs read this)

- Week result: account $9,876.33 (Fri 11-27 close) to $9,828.53 (Alpaca, after Friday's close): -$47.80, -0.48%. Since the start: $10,000.00 to $9,828.53, -1.71%. Realized this week -$85.61 (1 closed trade). Unrealized +$104.44 on 5 open positions (COST +9.00, DIS +122.56, PG +46.20, TSLA -16.32, WMT -57.00).
- Closed trades this week (from Alpaca fills): 1, a stop, 0 wins.
  - ABBV 6: paid 302.85 (11/25), sold 288.58 avg (11/30 11:30am, stop 288.61): -$85.61, -4.71%. ABBV closed at about 284.77 the next day, so the stop cut the loss before a further drop.
- Bought this week: TSLA 4 @ 415.58 avg (12/01, 3 fills 9:31-9:35am).
- Backtest expects (breakout, closed trades): 5-year trades.csv 378 trades, 44.7% wins, avg win +7.99%, avg loss -4.73%. One-year replay 83 trades, 38.6% wins, avg win +8.56%, avg loss -4.79%.
  - This week: 0 of 1 wins, avg loss -4.71% (right at the backtest's average loss). Since the start: 0 of 4 wins (KO, PEP, COST, ABBV), avg loss -4.02%, avg win n/a.
  - Four losses in a row happens about 9-14% of the time at a 39-45% win rate. Unlucky but still not evidence against the rule. The losses stay at or below the backtest's average loss. No win has closed yet; DIS (+6.3%, 129.90 vs target 133.92) is the closest.
- Fills vs plan (morning plan = last close; backtest buys at the next open; open is the IEX daily bar, approximate):
  - TSLA: planned at the last close 413.73, paid 415.58 (+0.45%). IEX open 417.91, so the fill was 0.56% BELOW the open, the first buy this month to fill under the open. Across 9 buys the fill is now about +0.23% above the open on average (was +0.33% over 8). Still a small cost compared with the backtest; keep watching.
  - Stop fill: ABBV 288.58 avg vs stop 288.61 (-0.03), intraday, no gap. No slippage worth noting.
  - The post-open job moved TSLA's stop and target to the price paid (376.60 / 493.54) the same morning, as designed.
- Concentration: 3 of 5 open positions are still consumer staples (PG, COST, WMT). WMT spent the week 1.4-3.5 above its stop. See the sector-cap proposal (11-20), still open.
- Volatility: TSLA's 2 x ATR stop is about 9.4% below entry vs about 4-5% for the others. The 20% size rule doesn't scale by ATR, so TSLA carries about $156 of risk to its stop vs $60-120 for the others. Allowed by rules.md; noted only.
- Full slots: 5 of 5 slots were full from 12/01. TSLA, DIS and PG qualified again on later mornings and were skipped as already held. Working as the rules say.
- Time limit: PG (bought 11-17), the oldest, reaches 30 trading days around 12-30. Nothing near it yet.
- Process: every job ran on schedule all week. All brackets were with Alpaca at every check (stops held, targets gtc). Fills, cash and positions matched log.md every day. The approval flow worked once (TSLA, 12/01).

## Proposed changes (weekly review 2026-12-04; the user decides; any change is backtested first; rules.md not edited)

- No new rule change this week. Four closed trades, all losses, are still too few to judge the rule (about a 1-in-8 run of bad luck at the backtest's win rate).
- Still open from 11-20 and 11-27: the sector cap (at most 2 open positions per sector) and adding about +0.2-0.3% to entry prices in the backtest. Both still need a sector list for the 30 stocks and a run over trades.csv's 5 years before deciding.
- Worth a look in that same backtest (no rule change proposed): sizing by risk (for example the same dollar risk to the stop per trade) instead of a flat 20%, since TSLA's wide ATR makes it about twice the risk of a staples position.

- Weekly review summary sent with notify.py (Telegram message id 59). Nothing placed, changed or cancelled.

## 2026-12-04 (Fri, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Mon 2026-12-07 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,824.96 (down 0.28% today from $9,852.85, prices at 3:37pm), cash $1,162.10. Daily limit (3%) not hit.
- Bought today: nothing (no fills today, no orders submitted today).
- Sold today: nothing.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups, checked with nested orders (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1103.58 | +$8.58 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 129.93 | +$123.04 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 176.16 | +$49.28 | 165.14 | 184.76 |
| TSLA | 4 | 415.58 | 410.16 | -$21.68 | 376.60 | 493.54 |
| WMT | 15 | 130.69 | 126.80 | -$58.35 | 124.71 | 142.65 |

- Time limit: at the next open (Mon 12-07) PG (bought 11-17) has held 15 trading days, DIS (11-19) 13, WMT (11-24) 10, COST (11-25) 9, TSLA (12-01) 4. None reaches 30, none to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Notes: TSLA down 3.44% today, 410.16 is 33.56 above its stop 376.60. WMT 126.80 is 2.09 above its stop 124.71. DIS 129.93 is 3.99 below its target 133.92.
- Sent the summary with notify.py (Telegram message id 58).

## 2026-12-04 (Fri, 10:10am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Mon 2026-12-07 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,887.15 (up 0.35% today from $9,852.85), cash $1,162.10. Daily limit (3%) not hit.
- Orders placed today: none (no orders submitted since the last close; nothing was waiting for approval). Nothing to check, cancel or move.
- Bought today: nothing, so no stops or targets to move.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the nested and per-symbol sell order lists). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1111.43 | +$16.43 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 130.99 | +$140.00 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 177.65 | +$65.67 | 165.14 | 184.76 |
| TSLA | 4 | 415.58 | 410.14 | -$21.76 | 376.60 | 493.54 |
| WMT | 15 | 130.69 | 128.21 | -$37.28 | 124.71 | 142.65 |

- Time limit: at today's open PG (bought 11-17) had held 14 trading days, DIS (11-19) 12, WMT (11-24) 9, COST (11-25) 8, TSLA (12-01) 3. None reaches 30, none to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Notes: TSLA down 3.44% today, 410.14 is 33.54 above its stop 376.60. DIS 130.99 is 2.93 below its target 133.92. WMT 128.21 is 3.50 above its stop 124.71.
- Sent the summary with notify.py (Telegram message id 57).

## 2026-12-04 (Fri, 9:17am New York, before the open): approve job

- Nothing waiting for approval in today's morning entry (5 of 5 slots full), so nothing to check or place. Stopped.

## 2026-12-04 (Fri, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,896.24 (pre-market prices), cash $1,162.10. Daily limit: last full trading day (Thu 2026-12-03) -0.17% ($9,869.47 to $9,852.85). Not hit.
- Positions: COST 1, DIS 16, PG 11, TSLA 4, WMT 15 (5 of 5 slots, none free). Matches log.md. Open orders: the 5 bracket targets (COST 1171.16, DIS 133.92, PG 184.76, TSLA 493.54, WMT 142.65), gtc, status new; the 5 stops (COST 1056.92, DIS 116.40, PG 165.14, TSLA 376.60, WMT 124.71), gtc, status held, same bracket groups (checked in the full sell order list).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-03): 2 of 30 qualify, PG and TSLA. Both skipped (already held). No free slot anyway.
- Time limit: at today's open PG (bought 11-17) has held 14 trading days, DIS (11-19) 12, WMT (11-24) 9, COST (11-25) 8, TSLA (12-01) 3. None to sell.
- Looked wrong: nothing. Notes: WMT pre-market 127.33 is 2.62 above its 124.71 stop. DIS pre-market 131.02 is 2.90 below its 133.92 target.
- Sent the summary with notify.py (Telegram message id 56).

### For the next run
- jobs/approve.md: nothing waiting for approval today.

## 2026-12-03 (Thu, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Fri 2026-12-04 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,849.87 (down 0.20% today from $9,869.47, prices at 3:37pm), cash $1,162.10. Daily limit (3%) not hit.
- Bought today: nothing (no fills today, no orders submitted today).
- Sold today: nothing.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups, checked with nested orders (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1097.32 | +$2.32 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 129.51 | +$116.32 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 174.82 | +$34.54 | 165.14 | 184.76 |
| TSLA | 4 | 415.58 | 426.00 | +$41.68 | 376.60 | 493.54 |
| WMT | 15 | 130.69 | 126.09 | -$69.08 | 124.71 | 142.65 |

- Time limit: at tomorrow's open PG (bought 11-17) has held 14 trading days, DIS (11-19) 12, WMT (11-24) 9, COST (11-25) 8, TSLA (12-01) 3. None reaches 30, none to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Notes: WMT 126.09 is 1.38 above its stop 124.71. DIS 129.51 is 4.41 below its target 133.92.
- Sent the summary with notify.py (Telegram message id 55).

## 2026-12-03 (Thu, 10:09am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Fri 2026-12-04 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,849.19 (down 0.21% today from $9,869.47), cash $1,162.10. Daily limit (3%) not hit.
- Orders placed today: none (no orders submitted since the last close; nothing was waiting for approval). Nothing to check, cancel or move.
- Bought today: nothing, so no stops or targets to move.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the nested orders). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1101.25 | +$6.25 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 130.43 | +$131.04 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 174.13 | +$26.95 | 165.14 | 184.76 |
| TSLA | 4 | 415.58 | 423.78 | +$32.80 | 376.60 | 493.54 |
| WMT | 15 | 130.69 | 125.87 | -$72.34 | 124.71 | 142.65 |

- Time limit: at today's open PG (bought 11-17) had held 13 trading days, DIS (11-19) 11, WMT (11-24) 8, COST (11-25) 7, TSLA (12-01) 2. None reaches 30, none to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Note: WMT 125.87 is 1.16 above its stop 124.71. DIS 130.43 is 3.49 below its target 133.92.
- Sent the summary with notify.py (Telegram message id 54).

## 2026-12-03 (Thu, 9:17am New York, before the open): approve job

- Nothing waiting for approval in today's morning entry (5 of 5 slots full), so nothing to check or place. Stopped.

## 2026-12-03 (Thu, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,789.67 (pre-market prices), cash $1,162.10. Daily limit: last full trading day (Wed 2026-12-02) +0.35% ($9,835.15 to $9,869.47). Not hit.
- Positions: COST 1, DIS 16, PG 11, TSLA 4, WMT 15 (5 of 5 slots, none free). Matches log.md. Open orders: the 5 bracket targets (COST 1171.16, DIS 133.92, PG 184.76, TSLA 493.54, WMT 142.65), gtc, status new; the 5 stops (COST 1056.92, DIS 116.40, PG 165.14, TSLA 376.60, WMT 124.71), gtc, status held, same bracket groups (checked in the nested orders).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-02): 3 of 30 qualify, DIS, PG and TSLA. All skipped (already held). No free slot anyway.
- Time limit: at today's open PG (bought 11-17) has held 13 trading days, DIS (11-19) 11, WMT (11-24) 8, COST (11-25) 7, TSLA (12-01) 2. None to sell.
- Looked wrong: nothing. Notes: WMT pre-market 125.20 is 0.49 above its 124.71 stop. Pre-market the account is 0.81% below yesterday's close ($9,869.47 to $9,789.67), within the 3% limit.
- Sent the summary with notify.py (Telegram message id 53).

### For the next run
- jobs/approve.md: nothing waiting for approval today.

## 2026-12-02 (Wed, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Thu 2026-12-03 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,882.42 (up 0.48% today from $9,835.15, prices at 3:38pm), cash $1,162.10. Daily limit (3%) not hit.
- Bought today: nothing (no fills today, no orders submitted today).
- Sold today: nothing.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups, checked with nested orders (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1089.66 | -$5.34 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 131.51 | +$148.24 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 174.06 | +$26.18 | 165.14 | 184.76 |
| TSLA | 4 | 415.58 | 427.24 | +$46.62 | 376.60 | 493.54 |
| WMT | 15 | 130.69 | 126.87 | -$57.38 | 124.71 | 142.65 |

- Time limit: at tomorrow's open PG (bought 11-17) has held 13 trading days, DIS (11-19) 11, WMT (11-24) 8, COST (11-25) 7, TSLA (12-01) 2. None reaches 30, none to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Notes: DIS 131.51 is 2.41 below its target 133.92. WMT 126.87 is 2.16 above its stop 124.71.
- Sent the summary with notify.py (Telegram message id 52).

## 2026-12-02 (Wed, 10:09am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Thu 2026-12-03 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,834.24 (down 0.01% today from $9,835.15), cash $1,162.10. Daily limit (3%) not hit.
- Orders placed today: none (no orders submitted since midnight UTC; nothing was waiting for approval). Nothing to check, cancel or move.
- Bought today: nothing, so no stops or targets to move.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups (stops held, targets new, checked in the full order list). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1083.57 | -$11.43 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 130.34 | +$129.52 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 172.39 | +$7.81 | 165.14 | 184.76 |
| TSLA | 4 | 415.58 | 421.28 | +$22.80 | 376.60 | 493.54 |
| WMT | 15 | 130.69 | 128.13 | -$38.40 | 124.71 | 142.65 |

- Time limit: at today's open PG (bought 11-17) had held 12 trading days, DIS (11-19) 10, WMT (11-24) 7, COST (11-25) 6, TSLA (12-01) 1. None reaches 30, none to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Note: DIS 130.34 is 3.58 below its target 133.92; WMT 128.13 is 3.42 above its stop 124.71.
- Sent the summary with notify.py (Telegram message id 51).

## 2026-12-02 (Wed, 9:18am New York, before the open): approve job

- Nothing waiting for approval in today's morning entry (5 of 5 slots full), so nothing to check or place. Stopped.

## 2026-12-02 (Wed, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,871.53 (pre-market prices), cash $1,162.10. Daily limit: last full trading day (Tue 2026-12-01) +0.21% ($9,814.61 to $9,835.15). Not hit.
- Positions: COST 1, DIS 16, PG 11, TSLA 4, WMT 15 (5 of 5 slots, none free). Matches log.md. Open orders: the 5 bracket targets (COST 1171.16, DIS 133.92, PG 184.76, TSLA 493.54, WMT 142.65), gtc, status new; the 5 stops (COST 1056.92, DIS 116.40, PG 165.14, TSLA 376.60, WMT 124.71), gtc, status held, same bracket groups (checked in the nested orders).
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-12-01): 2 of 30 qualify, DIS and TSLA. Both skipped (already held). No free slot anyway.
- Time limit: at today's open PG (bought 11-17) has held 12 trading days, DIS (11-19) 10, WMT (11-24) 7, COST (11-25) 6, TSLA (12-01) 1. None to sell.
- Looked wrong: nothing. Note: DIS pre-market 131.77 is 2.15 below its 133.92 target.
- Sent the summary with notify.py (Telegram message id 50).

### For the next run
- jobs/approve.md: nothing waiting for approval today.

## 2026-12-01 (Tue, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day, closes 4:00pm. Next open Wed 2026-12-02 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,826.33 (up 0.12% today from $9,814.61, prices at 3:38pm), cash $1,162.11. Daily limit (3%) not hit.
- Bought today: TSLA 4 by bracket e3be78eb, filled in 3 parts (413.82, 416.01 x2, 416.48), average 415.58. Matches the post-open entry.
- Sold today: nothing (the only fills today are the TSLA buy).
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups, checked with nested orders (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1075.86 | -$19.14 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 131.38 | +$146.24 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 171.80 | +$1.27 | 165.14 | 184.76 |
| TSLA | 4 | 415.58 | 422.47 | +$27.56 | 376.60 | 493.54 |
| WMT | 15 | 130.69 | 127.13 | -$53.40 | 124.71 | 142.65 |

- Time limit: at tomorrow's open PG (bought 11-17) has held 11 trading days, DIS (11-19) 9, WMT (11-24) 6, COST (11-25) 5, TSLA (12-01) 1. None reaches 30, none to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Notes: DIS 131.38 is 2.54 below its target 133.92. WMT down 2.23% today, 2.42 above its stop 124.71.
- Sent the summary with notify.py (Telegram message id 49).

## 2026-12-01 (Tue, 10:08am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Wed 2026-12-02 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,787.69 (down 0.27% today from $9,814.61), cash $1,162.11. Daily limit (3%) not hit.
- Orders placed today: TSLA bracket (e3be78eb) filled 4 @ 415.58 at 9:35am. Nothing unfilled, nothing to cancel. Cash checks out: 2,824.43 - 1,662.32 = 1,162.11.
- Stop and target moved to the price paid, using ATR 19.49 from the morning entry. Both moved with replace, same bracket group (e5a2c90c), gtc:
  - TSLA: stop 415.58 - 38.98 = 376.60 (was 374.75), target 415.58 + 77.96 = 493.54 (was 491.70). New ids: stop 864ec558-da9d-4945-8612-8040f52ce262 (held), target 16797ea0-8da4-4c87-b608-852a210b8947 (new).
- Other positions: both exits still with Alpaca, gtc, same bracket groups (targets new in the open orders; stops held, checked in the nested orders). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop | Target |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1074.52 | -$20.48 | 1056.92 (held) | 1171.16 (new) |
| DIS | 16 | 122.24 | 129.17 | +$110.80 | 116.40 (held) | 133.92 (new) |
| PG | 11 | 171.68 | 172.06 | +$4.18 | 165.14 (held) | 184.76 (new) |
| TSLA | 4 | 415.58 | 418.54 | +$11.84 | 376.60 (held) | 493.54 (new) |
| WMT | 15 | 130.69 | 127.84 | -$42.75 | 124.71 (held) | 142.65 (new) |

- Time limit: PG (bought 11-17) day 11 of 30, DIS (11-19) day 9, WMT (11-24) day 6, COST (11-25) day 5, TSLA (12-01) day 0. None to sell.
- Positions: 5 of 5 slots full.
- Looked wrong: nothing. Note: WMT is down 1.68% today (127.84, 3.13 above its stop 124.71).
- Sent the summary with notify.py (Telegram message id 48).

## 2026-12-01 (Tue, 9:18am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 1 trade waiting for approval (TSLA, Telegram message id 45).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:18am.
- `python3 check_approval.py --after-message-id 45` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $9,774.51, cash $2,824.43. Positions COST 1, DIS 16, PG 11, WMT 15 (4 of 5, TSLA not held). Open orders: the 4 bracket targets (COST 1171.16, DIS 133.92, PG 184.76, WMT 142.65), gtc, new; no TSLA order. Matches log.md. Daily limit: last full trading day (Mon 2026-11-30) -0.62% ($9,876.33 to $9,814.61), not hit. TSLA fills the 1 free slot; about $1,655, within the cash.
- Placed 1 bracket order, buy at the market, time in force gtc, for the open (shares, stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| TSLA | 4 | 374.75 | 491.70 | e3be78eb-f278-411a-ab76-cfb9f2de269a | pending_new (stop and target legs held) |

- Sent the summary with notify.py (Telegram message id 47).
- For the post-open job: check the fill and move the stop (2 x ATR) and target (4 x ATR) to the price paid, using ATR 19.49. Once filled, 5 of 5 slots are full.

## 2026-12-01 (Tue, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. 1 trade waiting for approval (TSLA).
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,775.00 (pre-market prices), cash $2,824.43 (close job logged $2,824.48; 5 cents lower, likely a fee, not material). Daily limit: last full trading day (Mon 2026-11-30) -0.62% ($9,876.33 to $9,814.61). Not hit.
- Positions: COST 1, DIS 16, PG 11, WMT 15 (4 of 5 slots, 1 free). Matches log.md. Open orders: the 4 bracket targets (COST 1171.16, DIS 133.92, PG 184.76, WMT 142.65), gtc, status new. Stops COST 1056.92 and WMT 124.71 seen held in the nested orders; DIS 116.40 and PG 165.14 checked held by yesterday's close job.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-11-30): 2 of 30 qualify. DIS skipped (already held). TSLA checked myself: close 413.73 above its 55-day high 407.46 and its 200-day average 380.99; in stocks.txt; not held; fills the 1 free slot. Cash covers it.
- Time limit: at today's open PG (bought 11-17) has held 11 trading days, DIS (11-19) 9, WMT (11-24) 6, COST (11-25) 5. None to sell.
- Looked wrong: nothing. Note: TSLA's 6-month gain is -0.5% (only qualifier, so the ranking doesn't matter). TSLA's ATR is large (19.49, about 4.7% of price), so the stop is about 9.4% below entry; with 4 shares the risk to the stop is about $156.
- Sent the trade with notify.py (Telegram message id 45).

### Waiting for approval
Telegram message id: 45
Only counts before the open on Tue 2026-12-01 (9:30am New York). If not approved by then, drop it.
Size is 20% of $9,775.00 = $1,955.00 per trade, whole shares. Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TSLA | 4 | 413.73 | $1,655 | 19.49 | 374.75 | 491.70 | -0.5% | No earnings in the next 2 days (per news, no calendar). CLSA raised its target to $520 (11/30). Norway's wealth fund to vote against Musk's pay package; EU postponed its assisted-driving vote to 12/15. |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 45. Recheck the account, positions and open orders before placing. Only before 9:30am.
- If placed, the post-open job must check the fill and move the stop and target to the price paid, using ATR 19.49.
- If TSLA is placed, all 5 slots are full.

## 2026-11-30 (Mon, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day (calendar open 9:30, close 16:00). Next open Tue 2026-12-01 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,830.85 (down 0.46% today from $9,876.33, prices at 3:38pm), cash $2,824.48. Daily limit (3%) not hit.
- Bought today: nothing.
- Sold today: ABBV 6 by its bracket stop (288.61) at 11:30am, filled in 4 parts (288.60 x4, 288.53, 288.56), average 288.58. Paid 302.85, so -$85.61 (-4.71%). Alpaca cancelled its target (331.33) as part of the bracket. Cash $1,092.99 + $1,731.49 = $2,824.48, matches Alpaca.
- Stops and targets: the 4 remaining positions still have both with Alpaca, gtc, same bracket groups, checked with nested orders (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| COST | 1 | 1095.00 | 1086.13 | -$8.88 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 128.70 | +$103.36 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 173.30 | +$17.77 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 130.32 | -$5.55 | 124.71 | 142.65 |

- Time limit: at tomorrow's open PG (bought 11-17) has held 10 trading days, DIS (11-19) 8, WMT (11-24) 5, COST (11-25) 4. None reaches 30, none to sell.
- Positions: 4 of 5 slots, 1 free for tomorrow's morning job.
- Looked wrong: nothing. Closed trades since the start: 0 of 4 wins (KO, PEP, COST, ABBV).
- Sent the summary with notify.py (Telegram message id 44).

## 2026-11-30 (Mon, 10:09am New York, market open): post-open job

- Clock: trading day, market open, closes 4:00pm. Next open Tue 2026-12-01 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,801.19 (down 0.76% today from $9,876.33), cash $1,092.99. Daily limit (3%) not hit.
- Orders placed today: none (the morning and approve jobs placed nothing, 5 of 5 slots full). No fills today (account activities empty since 11-27). Nothing to cancel.
- Bought today: nothing, so no stops or targets to move. All 5 positions still have both exits with Alpaca, gtc, same bracket groups (targets new in the open orders; stops held, checked in the nested orders). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop | Target |
| --- | --- | --- | --- | --- | --- | --- |
| ABBV | 6 | 302.85 | 291.03 | -$70.92 | 288.61 (held) | 331.33 (new) |
| COST | 1 | 1095.00 | 1087.84 | -$7.16 | 1056.92 (held) | 1171.16 (new) |
| DIS | 16 | 122.24 | 126.92 | +$74.80 | 116.40 (held) | 133.92 (new) |
| PG | 11 | 171.68 | 172.89 | +$13.31 | 165.14 (held) | 184.76 (new) |
| WMT | 15 | 130.69 | 129.45 | -$18.60 | 124.71 (held) | 142.65 (new) |

- Time limit: PG (bought 11-17) day 9 of 30, DIS (11-19) day 7, WMT (11-24) day 4, ABBV and COST (11-25) day 3. None to sell.
- Looked wrong: nothing. Notes: ABBV is 2.42 above its stop (291.03 vs 288.61). WMT is down 2.76% today (129.45, 4.74 above its stop).
- Sent the summary with notify.py (Telegram message id 43).

## 2026-11-30 (Mon, 9:19am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists nothing under "Waiting for approval" (5 of 5 slots full), so nothing was checked on Telegram, nothing placed, nothing sent. Stopped here.

## 2026-11-30 (Mon, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day (calendar: open 9:30, close 16:00). Market closed, opens 9:30am. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,861.31 (pre-market prices), cash $1,092.99. Daily limit: last trading day (Fri 2026-11-27, early close) +0.36% ($9,840.91 to $9,876.33); last full-session day (2026-11-25) -0.06%. Not hit either way.
- Positions: ABBV 6, COST 1, DIS 16, PG 11, WMT 15 (5 of 5 slots, none free). Open orders: the 5 bracket targets (ABBV 331.33, COST 1171.16, DIS 133.92, PG 184.76, WMT 142.65), gtc, status new; the 5 stops (ABBV 288.61, COST 1056.92, DIS 116.40, PG 165.14, WMT 124.71), gtc, status held, same bracket groups. Matches log.md.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-11-27): 5 of 30 qualify. DIS, COST and WMT skipped (already held). HD (+15.9% 6-mo, ATR 9.15; Stifel trimmed its target to $320, insider sales) and AAPL (+15.1%, ATR 8.23; no earnings in the news) skipped: no free slot (5 positions max).
- Time limit: none of the 5 positions is near 30 trading days (PG, the oldest, bought 11-17).
- Looked wrong: nothing. Note: ABBV pre-market 290.60 is 1.99 above its 288.61 stop.
- Sent the summary with notify.py (Telegram message id 42).

## Lessons (weekly review, 2026-11-27, week of 2026-11-23 to 11-27; the next runs read this)

- Week result: account $9,742.88 (Fri 11-20 close) to $9,901.04 (Alpaca now, after Friday's 1:00pm early close): +$158.16, +1.62%. Since the start: $10,000.00 to $9,901.04, -0.99%. Realized this week -$38.85 (1 closed trade). Unrealized +$91.28 on 5 open positions (ABBV -58.68, COST +3.60, DIS +89.28, PG +17.93, WMT +39.15).
- Closed trades this week (from Alpaca fills): 1, a stop, 0 wins.
  - COST 1: paid 1114.36 (11/17), sold 1075.51 (11/24, stop 1076.20): -$38.85, -3.49%.
- Bought this week: WMT 15 @ 130.69 (11/24), ABBV 6 @ 302.85 (11/25), COST 1 @ 1095.00 (11/25, re-entry the day after its stop).
- Backtest expects (breakout, closed trades): 5-year trades.csv 378 trades, 44.7% wins, avg win +7.99%, avg loss -4.73%. One-year replay 83 trades, 38.6% wins, avg win +8.56%, avg loss -4.79%.
  - This week: 0 of 1 wins, avg loss -3.49%. Since the start: 0 of 3 wins (KO, PEP, COST), avg loss -3.79%, avg win n/a.
  - Three losses in a row happens about 17-23% of the time at a 39-45% win rate, so this is still not evidence against the rule. The losses stay smaller than the backtest's average loss. No wins have closed yet, so the average-win side can't be checked; DIS (+4.6%) is the closest to its target (133.92).
- Fills vs plan (morning plan = last close; backtest buys at the next open; opens are IEX daily bars, approximate):
  - vs the planned last close: WMT +0.86%, ABBV +0.86%, COST +0.30% (all above the plan this week; last week they were mostly below).
  - vs the open: WMT +0.60%, ABBV +0.36%, COST +0.14%. Market buys filled 0-2 minutes after the open. Last week was +0.18% to +0.44%; across 8 buys the average is about +0.33% above the open. The backtest assumes a fill exactly at the open, so live entries cost roughly a third of a percent per trade more. Keep watching.
  - Stop fill: COST gapped below its stop (IEX open 1069.85 vs stop 1076.20). The stop filled at 1075.51, 0.69 under the stop but above the open. The backtest would have sold at the open (gap rule), so this exit was a little better than the backtest assumes.
  - The post-open job moved stops and targets to the price paid every time; higher fills this week meant slightly higher stops, as designed.
- Concentration: 3 of the 5 open positions are consumer staples again (PG, COST, WMT); DIS is media, ABBV healthcare. Last week's KO/PEP stop-outs came the same morning. Still the main risk to watch; see the 11-20 proposal below.
- Re-entry: COST was stopped out on 11/24 and bought again on 11/25 as a fresh breakout. rules.md allows this and the backtest does the same, so it is consistent. Noted only; one case says nothing.
- Full slots: on 11/27 HD (+14.1% 6-mo) and MCD qualified but were skipped because all 5 slots were full. Working as the rules say.
- Process: every job ran on schedule, including the Thanksgiving closure (11/26) and the 1:00pm early close (11/27). All brackets were with Alpaca at every check (stops held, targets gtc). Fills, cash and positions matched log.md every day. The approval flow worked for 2 mornings (WMT, ABBV+COST).
- ABBV is the weakest position, about 4.5 above its 288.61 stop at the latest price (293.07).

- Weekly review summary sent with notify.py (Telegram message id 41). Nothing placed, changed or cancelled.

## Proposed changes (weekly review 2026-11-27; the user decides; any change is backtested first; rules.md not edited)

- No new rule change this week. Three closed trades are far too few to judge win rate or win size.
- The 2026-11-20 sector-cap idea (at most 2 open positions per sector) still stands and got one more data point: this week 3 of 5 slots are again consumer staples. It still needs a sector list for the 30 stocks and a backtest over trades.csv's 5 years (return, drawdown, win rate) before it's worth deciding.
- Worth adding to that backtest (no rule change proposed): apply about +0.3% to each entry price, to see how much the live fills just after the open cost compared with the backtest's fill at the open.

## 2026-11-27 (Fri, 3:38pm New York, market closed after the 1:00pm early close): close job

- Clock: trading day (early close 1:00pm, calendar open 9:30, close 13:00). Next open Mon 2026-11-30 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,884.03 (up 0.44% today from $9,840.91), cash $1,092.99. Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing. No fills today (account activities empty since 11-26).
- Stops and targets: all 5 positions still have both with Alpaca, gtc, same bracket groups, checked with nested orders (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| ABBV | 6 | 302.85 | 292.71 | -$60.84 | 288.61 | 331.33 |
| COST | 1 | 1095.00 | 1098.85 | +$3.85 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 127.65 | +$86.54 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 172.21 | +$5.87 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 133.28 | +$38.85 | 124.71 | 142.65 |

- Time limit: at Monday's open PG (bought 11-17) has held 9 trading days, DIS (11-19) 7, WMT (11-24) 4, ABBV and COST (11-25) 3. None reaches 30, none to sell.
- Looked wrong: nothing. Note: ABBV is 4.10 above its stop (292.71 vs 288.61). Positions: 5 of 5 slots (none free).
- Sent the summary with notify.py (Telegram message id 40).

## 2026-11-27 (Fri, 10:09am New York, market open, early close 1:00pm): post-open job

- Clock: trading day, market open, closes 1:00pm (early close). Next open Mon 2026-11-30 9:30am. Account PA35HKRDP (paper), ACTIVE, value $9,855.71 (up 0.15% today from $9,840.91), cash $1,092.99. Daily limit (3%) not hit.
- Orders placed today: none (the morning and approve jobs placed nothing, 5 of 5 slots full). No fills to check, nothing to cancel.
- Bought today: nothing, so no stops or targets to move. Open orders: the 5 bracket targets (ABBV 331.33, COST 1171.16, DIS 133.92, PG 184.76, WMT 142.65), gtc, status new. Stops held in the same bracket groups (ABBV 288.61, COST 1056.92, WMT 124.71 seen held in the nested orders; DIS 116.40 and PG 165.14 checked held by this morning's job). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop | Target |
| --- | --- | --- | --- | --- | --- | --- |
| ABBV | 6 | 302.85 | 292.17 | -$64.11 | 288.61 (held) | 331.33 (new) |
| COST | 1 | 1095.00 | 1095.73 | +$0.73 | 1056.92 (held) | 1171.16 (new) |
| DIS | 16 | 122.24 | 127.02 | +$76.48 | 116.40 (held) | 133.92 (new) |
| PG | 11 | 171.68 | 172.73 | +$11.55 | 165.14 (held) | 184.76 (new) |
| WMT | 15 | 130.69 | 132.11 | +$21.30 | 124.71 (held) | 142.65 (new) |

- Time limit: PG (bought 11-17) day 8 of 30, DIS (11-19) day 6, WMT (11-24) day 3, ABBV and COST (11-25) day 2. None to sell.
- Looked wrong: nothing. Note: ABBV is 3.56 above its stop (292.17 vs 288.61).
- Sent the summary with notify.py (Telegram message id 39).

## 2026-11-27 (Fri, 9:18am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists nothing under "Waiting for approval" (5 of 5 slots full), so nothing was checked on Telegram, nothing placed, nothing sent. Stopped here.

## 2026-11-27 (Fri, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day, early close 1:00pm (calendar: open 9:30, close 13:00). Market closed, opens 9:30am. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,844.31 (pre-market prices), cash $1,092.99. Daily limit: last full trading day (2026-11-25) change -0.06% ($9,847.08 to $9,840.91), so not hit.
- Positions: ABBV 6, COST 1, DIS 16, PG 11, WMT 15 (5 of 5 slots, none free). Open orders: the 5 bracket targets (ABBV 331.33, COST 1171.16, DIS 133.92, PG 184.76, WMT 142.65), gtc, status new; the 5 stops (ABBV 288.61, COST 1056.92, DIS 116.40, PG 165.14, WMT 124.71), gtc, status held, same bracket groups, checked by id. Matches log.md.
- Scan (scanner sub-agent, `python3 scan.py --live`, prices as of the close on 2026-11-25): 4 of 30 qualify. DIS and PG skipped (already held). HD (+14.1% 6-mo, ATR 9.52) and MCD (+3.4%, ATR 6.22) skipped: no free slot (5 positions max).
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 38).

### Waiting for approval
None.

### For the next run
- jobs/approve.md: nothing waiting for approval today, nothing to check on Telegram.
- Time limit: at today's open PG (bought 11-17) has held 8 trading days, DIS (11-19) 6, WMT (11-24) 3, ABBV and COST (11-25) 2. None reaches 30.
- Early close 1:00pm today; the close job should check the clock.

## 2026-11-26 (Thu, 3:38pm New York, market closed): close job

- Not a trading day: Alpaca's clock shows the market closed, and the calendar has no session on 2026-11-26 (Thanksgiving). Next open Fri 2026-11-27 9:30am, early close 1:00pm.
- Nothing checked or changed, no orders placed or cancelled, nothing sent on Telegram. Stopped here as the scheduled prompt says.

## 2026-11-26 (Thu, 10:08am New York, market closed): post-open job

- Not a trading day: Alpaca's clock shows the market closed, and the calendar has no session on 2026-11-26 (Thanksgiving). Next open Fri 2026-11-27 9:30am, early close 1:00pm.
- No fills to check, no stops or targets moved, nothing sold, nothing sent on Telegram. Stopped here as the scheduled prompt says.

## 2026-11-26 (Thu, 9:18am New York, market closed): approve job

- Not a trading day: Alpaca's clock shows the market closed (Thanksgiving), next open Fri 2026-11-27 9:30am, early close 1:00pm. Nothing waiting for approval this morning. Nothing checked on Telegram, nothing placed, nothing sent.

## 2026-11-26 (Thu, 8:39am New York, market closed): morning job

- Not a trading day: Alpaca's clock shows the market closed, and the calendar has no session on 2026-11-26 (Thanksgiving). Next open Fri 2026-11-27 9:30am, early close 1:00pm.
- Nothing scanned, nothing placed, nothing sent for approval. Stopped here as the scheduled prompt says.
- For the next run: Friday's morning job runs as usual. Positions were 5 of 5 at Wednesday's close (no free slots), with all stops and targets held by Alpaca.

## 2026-11-25 (Wed, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day. Next open Fri 2026-11-27 (market closed Thu for Thanksgiving). Account PA35HKRDP (paper), ACTIVE, value $9,839.16 (down 0.08% today from $9,847.08), cash $1,093.00. Daily limit (3%) not hit.
- Bought today: ABBV 6 @ 302.85 (9:30am, bracket e69d1f68), COST 1 @ 1095.00 (9:32am, bracket 8f4220d9). Sold today: nothing. No other fills.
- Stops and targets: all 5 positions still have both with Alpaca, gtc, checked with nested orders (stops held, targets new, same bracket groups). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| ABBV | 6 | 302.85 | 293.88 | -$53.80 | 288.61 | 331.33 |
| COST | 1 | 1095.00 | 1087.90 | -$7.10 | 1056.92 | 1171.16 |
| DIS | 16 | 122.24 | 125.60 | +$53.76 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 173.33 | +$18.15 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 131.92 | +$18.38 | 124.71 | 142.65 |

- Time limit: at Friday's open, PG (bought 2026-11-17) has held 7 trading days, DIS (11-19) 5, WMT (11-24) 2, ABBV and COST (11-25) 1. None reaches 30, none to sell.
- Looked wrong: nothing. Note: ABBV is down 2.96%, 5.27 above its stop. Positions: 5 of 5 slots (none free). Fri 11/27 is likely an early close (1:00pm), check the clock.
- Sent the summary with notify.py (Telegram message id 37).

## 2026-11-25 (Wed, 10:09am New York, market open): post-open job

- Clock: trading day, market open (closes 4:00pm; next open Fri 2026-11-27, market closed Thu for Thanksgiving). Account PA35HKRDP (paper), ACTIVE, value $9,826.67 (down 0.21% today from $9,847.08), cash $1,093.00. Daily limit (3%) not hit.
- Orders placed today: both brackets filled. ABBV (e69d1f68) filled 6 @ 302.85 at 9:30am. COST (8f4220d9) filled 1 @ 1095.00 at 9:32am. Nothing unfilled, nothing to cancel. Cash checks out: 4,005.10 - 1,817.10 - 1,095.00 = 1,093.00.
- Stops and targets moved to the price paid, using the ATR from the morning entry. All moved with replace, same bracket groups, gtc:
  - ABBV (ATR 7.12): stop 302.85 - 14.24 = 288.61 (was 286.04), target 302.85 + 28.48 = 331.33 (was 328.76). New ids: stop ec36c1de-c9a5-46c9-a577-04b00b77bf91 (held), target 91307d01-00c8-4e8d-8173-4a346d948277 (new). Group c12c0ef0.
  - COST (ATR 19.04): stop 1095.00 - 38.08 = 1056.92 (was 1053.63), target 1095.00 + 76.16 = 1171.16 (was 1167.88). New ids: stop 5b0775ca-48f2-473b-8fe8-2661acd969eb (held), target fe3dc83b-2953-4e8e-a291-c19aa33e6c3e (new). Group 966af202.

| Stock | Shares | Paid | Now | Unrealized | Stop | Target |
| --- | --- | --- | --- | --- | --- | --- |
| ABBV | 6 | 302.85 | 298.24 | -$27.66 | 288.61 (held) | 331.33 (new) |
| COST | 1 | 1095.00 | 1093.76 | -$1.24 | 1056.92 (held) | 1171.16 (new) |
| DIS | 16 | 122.24 | 122.11 | -$2.16 | 116.40 (held) | 133.92 (new) |
| PG | 11 | 171.68 | 173.12 | +$15.79 | 165.14 (held) | 184.76 (new) |
| WMT | 15 | 130.69 | 132.84 | +$32.18 | 124.71 (held) | 142.65 (new) |

- Time limit: PG bought 2026-11-17 (day 6 of 30), DIS 2026-11-19 (day 4), WMT 2026-11-24 (day 1), ABBV and COST today (day 0). None to sell.
- Looked wrong: nothing. Positions: 5 of 5 slots (none free).
- Sent the summary with notify.py (Telegram message id 36).

## 2026-11-25 (Wed, 9:18am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 2 trades waiting for approval (ABBV, COST, Telegram message id 33).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:18am.
- `python3 check_approval.py --after-message-id 33` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $9,857.82 (pre-market prices), cash $4,005.10. Positions: DIS 16, PG 11, WMT 15 (ABBV and COST not held). Open orders: the 3 bracket targets for DIS, PG, WMT; no ABBV or COST orders. Daily limit: last full trading day (2026-11-24) change +0.71% ($9,777.81 to $9,847.08), so new trades are allowed. ABBV and COST make 5 of 5 positions. About $2,893 total, within the cash.
- Placed 2 bracket orders, buy at the market, time in force gtc, for the open (shares, stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| ABBV | 6 | 286.04 | 328.76 | e69d1f68-b272-4f30-939c-d2df499f982a | pending_new (stop and target legs held) |
| COST | 1 | 1053.63 | 1167.88 | 8f4220d9-11e6-402a-92fc-85009f7178af | pending_new (stop and target legs held) |

- Sent the summary with notify.py (Telegram message id 35).
- For the post-open job: check the ABBV and COST fills and move each stop (2 x ATR) and target (4 x ATR) to the price paid, using ATR 7.12 (ABBV) and 19.04 (COST). All 5 slots are now in use.

## 2026-11-25 (Wed, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. 2 trades waiting for approval (ABBV, COST).
- Clock: today is a trading day (full day, closes 4:00pm), market closed, opens 9:30am New York. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,858.90 (pre-market prices), cash $4,005.10. Daily limit: last full trading day (2026-11-24) change +0.71% ($9,777.81 to $9,847.08), so new trades are allowed.
- Positions: DIS 16, PG 11, WMT 15 (3 of 5 slots, 2 free). Open orders: the 3 bracket targets (DIS 133.92, PG 184.76, WMT 142.65), gtc; stops held in the same brackets (DIS 116.40, PG 165.14, WMT 124.71), checked with nested orders.
- Scan: the scanner ran `python3 scan.py --live`, prices as of the close on 2026-11-24. Checked 30 stocks, 4 qualify (ABBV, DIS, COST, WMT). Rechecked by running the scan myself: same result. DIS and WMT are already held, so skipped. ABBV and COST are in stocks.txt, not held, and fill the 2 free slots. Cash covers both (~$2,893).
- Looked wrong: nothing in the account. Note: COST was stopped out yesterday (1075.51) and is a fresh breakout today; rules.md has no re-entry rule. The news feed has no earnings calendar; COST usually reports mid-December (not confirmed).
- Sent the trades with notify.py (Telegram message id 33).

### Waiting for approval
Telegram message id: 33
Only counts before the open on Wed 2026-11-25 (9:30am New York). If not approved by then, drop them.
Size is 20% of $9,858.90 = $1,971.78 per trade, whole shares. Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ABBV | 6 | 300.28 | $1,802 | 7.12 | 286.04 | 328.76 | +41.3% | No earnings in the next 2 days (per news, no calendar). FDA approved Rinvoq for nonsegmental vitiligo (11/23). |
| COST | 1 | 1091.71 | $1,092 | 19.04 | 1053.63 | 1167.88 | +12.2% | No earnings in the next 2 days (per news; usually mid-December). Mizuho: emergency-prep stockpiling lifting sales (11/18); new Canada warehouses. |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 33. Recheck the account, positions and open orders before placing. Only before 9:30am.
- If placed, the post-open job must check the fills and move each stop and target to the price paid, using ATR 7.12 (ABBV) and 19.04 (COST).
- Time limit: PG bought 2026-11-17 (day 8 of 30 at today's open), DIS 2026-11-19 (day 6), WMT 2026-11-24 (day 2). None to sell.
- Market closed Thu 11/26 (Thanksgiving); Fri 11/27 is likely an early close (1:00pm), check the clock.

## 2026-11-24 (Tue, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day. Next open Wed 2026-11-25. Account PA35HKRDP (paper), ACTIVE, value $9,826.56 (up 0.50% today from $9,777.81), cash $4,005.14. Daily limit (3%) not hit.
- Bought today: WMT 15 @ 130.69 (9:31am, bracket e6d0fc0a). Sold today: COST 1 @ 1075.51 (9:32am, stop), -$38.85 (-3.49%). No other fills.
- Stops and targets: all 3 positions still have both with Alpaca, gtc, checked with nested orders (stops held, targets new, same bracket groups). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 121.94 | -$4.80 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 172.33 | +$7.15 | 165.14 | 184.76 |
| WMT | 15 | 130.69 | 131.65 | +$14.40 | 124.71 | 142.65 |

- Time limit: PG bought 2026-11-17 (day 7 of 30 at tomorrow's open), DIS 2026-11-19 (day 5), WMT 2026-11-24 (day 1). None to sell.
- Looked wrong: nothing. Positions: 3 of 5 slots (2 free for the next morning run).
- Sent the summary with notify.py (Telegram message id 32).

## 2026-11-24 (Tue, 10:09am New York, market open): post-open job

- Clock: trading day, market open (closes 4:00pm). Account PA35HKRDP (paper), ACTIVE, value $9,826.44 (up 0.50% today from $9,777.81), cash $4,005.14. Daily limit (3%) not hit.
- Orders placed today: the WMT bracket (e6d0fc0a-feb5-4d91-a085-79b543722cd8) filled 15 @ 130.69 at 9:31am. Nothing unfilled, nothing to cancel.
- WMT stop and target moved to the price paid, ATR 2.99 from the morning entry: stop 130.69 - 5.98 = 124.71 (was 123.61), target 130.69 + 11.96 = 142.65 (was 141.52). Both moved with replace, same bracket group (a0fe5b1d), gtc. New ids: stop 5a68b8db-de98-4087-818a-be5949607385 (held), target 8ac30b48-dd0c-47a2-8ccb-4ff4e12dd04f (new).
- COST stop filled at the open: 1 sold @ 1075.51 at 9:32am (stop 1076.20, -0.69 slippage). Paid 1114.36, so -$38.85 (-3.49%). Its target leg (1190.68) shows as cancelled by Alpaca. Cash checks out: 4,889.98 + 1,075.51 - 1,960.35 = 4,005.14.

| Stock | Shares | Paid | Now | Unrealized | Stop | Target |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 122.18 | -$0.96 | 116.40 (held) | 133.92 (new) |
| PG | 11 | 171.68 | 171.82 | +$1.54 | 165.14 (held) | 184.76 (new) |
| WMT | 15 | 130.69 | 131.76 | +$16.05 | 124.71 (held) | 142.65 (new) |

- Time limit: PG bought 2026-11-17 (day 6 of 30), DIS 2026-11-19 (day 4), WMT today (day 0). None to sell.
- Looked wrong: nothing. Positions: 3 of 5 slots (2 free).
- Sent the summary with notify.py (Telegram message id 31).

## 2026-11-24 (Tue, 9:19am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 1 trade waiting for approval (WMT, Telegram message id 27).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:19am.
- `python3 check_approval.py --after-message-id 27` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $9,773.08 (pre-market prices), cash $4,889.98. Positions: DIS 16, PG 11, COST 1 (WMT not held). Open orders: the 3 bracket targets for DIS, PG, COST; no WMT orders. Daily limit: last full trading day (2026-11-23) change +0.36% ($9,742.88 to $9,777.81), so new trades are allowed. WMT makes 4 of 5 positions. About $1,944, within the cash.
- Placed 1 bracket order, buy at the market, time in force gtc, for the open (shares, stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| WMT | 15 | 123.61 | 141.52 | e6d0fc0a-feb5-4d91-a085-79b543722cd8 | pending_new (stop and target legs held) |

- Sent the summary with notify.py (Telegram message id 30).
- For the post-open job: check the WMT fill and move its stop (2 x ATR) and target (4 x ATR) to the price paid, using ATR 2.99. Also check whether COST's stop (1076.20) filled at the open (COST was 1073.00 pre-market, below the stop).

## 2026-11-24 (Tue, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. 1 trade waiting for approval (WMT).
- Clock: today is a trading day, market closed, opens 9:30am New York. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,764.83 (pre-market prices), cash $4,889.98. Daily limit: last full trading day (2026-11-23) change +0.36% ($9,742.88 to $9,777.81), so new trades are allowed.
- Positions: DIS 16, PG 11, COST 1 (3 of 5 slots, 2 free). Open orders: the 3 bracket targets (DIS 133.92, PG 184.76, COST 1190.68), gtc; stops held in the same brackets (DIS 116.40, PG 165.14, COST 1076.20), checked with nested orders.
- Scan: the scanner ran `python3 scan.py --live`, prices as of the close on 2026-11-23. Checked 30 stocks, 1 qualifies (WMT). Rechecked by running the scan myself: same result. WMT is in stocks.txt, not held, and fits in the 2 free slots. Cash covers it.
- Looked wrong: nothing in the account. Note: COST is 1072.75 pre-market, below its 1076.20 stop, so the stop will probably sell it at the open.
- Sent the trade with notify.py (Telegram message id 27). The COST line in that message was garbled (it said both "above" and "below" its stop), so I sent a one-line correction (Telegram message id 28). The proposal is still message 27.

### Waiting for approval
Telegram message id: 27
Only counts before the open on Tue 2026-11-24 (9:30am New York). If not approved by then, drop it.
Size is 20% of $9,764.83 = $1,952.97, whole shares. Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WMT | 15 | 129.58 | $1,944 | 2.99 | 123.61 | 141.52 | +9.5% | No earnings in the next 2 days (Q3 beat 11/17, outlook raised). Target raises from Guggenheim ($140, 11/23), Morgan Stanley ($135), KeyBanc and Raymond James (11/20). No downgrades. Small insider sale (~$362K, 11/24). Grubhub acquisition reports (11/23). |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 27. Recheck the account, positions and open orders before placing. Only before 9:30am.
- If placed, the post-open job must check the WMT fill and move its stop and target to the price paid, using ATR 2.99.
- Post-open job: check whether COST's stop (1076.20) filled at the open (it was below the stop pre-market). If it did, log the sale and confirm the target leg was cancelled.
- Time limit: PG and COST bought 2026-11-17 (day 6 of 30 at today's open), DIS bought 2026-11-19 (day 4). None to sell.

## 2026-11-23 (Mon, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day. Next open Tue 2026-11-24. Account PA35HKRDP (paper), ACTIVE, value $9,782.52 (up 0.41% today from $9,742.88), cash $4,889.98. Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing (no orders submitted today; no stop or target hit).
- Stops and targets: all 3 positions still have both with Alpaca, gtc, checked with nested orders (stops held, targets new, same bracket groups). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 120.255 | -$31.76 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 170.08 | -$17.60 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1097.58 | -$16.78 | 1076.20 | 1190.68 |

- Time limit: PG and COST bought 2026-11-17 (day 6 of 30 at tomorrow's open), DIS bought 2026-11-19 (day 4). None to sell.
- Looked wrong: nothing. DIS is $3.86 above its stop, COST $21.38. Positions: 3 of 5 slots (2 free for the next morning run).
- Sent the summary with notify.py (Telegram message id 26).

## 2026-11-23 (Mon, 10:10am New York, market open): post-open job

- Clock: trading day, market open (closes 4:00pm). Account PA35HKRDP (paper), ACTIVE, value $9,730.13 (down 0.13% today from $9,742.88), cash $4,889.98. Daily limit (3%) not hit.
- Orders placed today: none (morning run found nothing, approve job had nothing waiting). Nothing to check or cancel.
- Bought today: nothing, so no stops or targets to move.
- Stops and targets: all 3 positions still have both with Alpaca, gtc, checked with nested orders (stops held, targets new, same bracket groups). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 118.40 | -$61.44 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 168.975 | -$29.76 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1087.02 | -$27.34 | 1076.20 | 1190.68 |

- Time limit: PG and COST bought 2026-11-17 (day 5 of 30), DIS bought 2026-11-19 (day 3). None to sell.
- Looked wrong: nothing. DIS is $2.00 above its stop, COST $10.82. Positions: 3 of 5 slots (2 free).
- Sent the summary with notify.py (Telegram message id 25).

- 2026-11-23 (Mon, 9:22am New York, before the open): approve job. Nothing listed under "Waiting for approval" in today's morning entry, so nothing to check or place. Stopped.

## 2026-11-23 (Mon, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day, market closed, opens 9:30am New York. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,764.23 (pre-market prices), cash $4,889.98. Daily limit: last full trading day (2026-11-20) change -0.12% ($9,754.16 to $9,742.88), under 3%, so new trades would be allowed.
- Positions: DIS 16, PG 11, COST 1 (3 of 5 slots, 2 free). Open orders: the 3 bracket targets (DIS 133.92, PG 184.76, COST 1190.68), gtc; stops held in the same brackets (DIS 116.40, PG 165.14, COST 1076.20), checked with nested orders.
- Scan: the scanner ran `python3 scan.py --live`, prices as of the close on 2026-11-20. Checked 30 stocks, 0 qualify. Rechecked by running the scan myself: same result.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 24).

### For the next run
- jobs/approve.md: nothing is waiting for approval today.
- Time limit: PG and COST bought 2026-11-17 (day 5 of 30 at today's open), DIS bought 2026-11-19 (day 3). None to sell.

## Lessons (weekly review, 2026-11-20, week of 2026-11-16 to 11-20; the next runs read this)

- Week result: account $10,000.00 to $9,737.21 (-2.63%) at Friday's close. Realized -$151.24 (2 closed trades), unrealized -$111.45 (DIS, PG, COST still open).
- Closed trades this week (from Alpaca fills): 2, both stops, 0 wins.
  - KO 20: paid 98.969 (11/17), sold 95.54 (11/19, stop 95.55): -$68.58, -3.46%.
  - PEP 13: paid 143.81 (11/17), sold 137.45 avg (11/19, stop 137.37): -$82.66, -4.42%.
- Backtest expects (breakout, closed trades): 5-year trades.csv 378 trades, 44.7% wins, avg win +7.99%, avg loss -4.73%. One-year replay 83 trades, 38.6% wins, avg win +8.56%, avg loss -4.79%.
  - Week: 0% wins, avg win n/a, avg loss -3.94%. The losses were smaller than the backtest's average loss, which fits the 2 x ATR stop. Two losses out of two trades happens about a third of the time at a 40-45% win rate, so 2 trades say nothing about the rule yet. No change to how the desk trades.
- Fills vs plan. The morning job plans at the last close; the backtest buys at the next open.
  - vs the planned last close: KO -0.51%, PG -0.78%, COST +0.06%, PEP -1.79%, DIS -0.10% (fills mostly below the plan because the stocks opened lower).
  - vs the open (IEX opening print, approximate): KO +0.32%, PG +0.18%, COST +0.35%, PEP +0.44%, DIS +0.22%. Market buys filled 0-4 minutes after the open, about 0.2-0.4% above the open. The backtest assumes a fill exactly at the open, so live results will run slightly behind it. Keep watching this.
  - Stop fills: KO 95.54 vs stop 95.55 (-0.01), PEP 137.45 avg vs stop 137.37 (+0.08). No slippage worth noting on the exits.
  - Because the post-open job moves the stop and target to the price paid, a lower fill means a lower stop. Working as designed.
- Concentration: on 11/17 all 4 buys were consumer staples (KO, PG, COST, PEP), and KO and PEP were stopped out within 3 minutes of each other on 11/19. Same-sector positions move together, so 4 slots in one sector behaved like one bigger bet. See Proposed changes.
- News: the PEP downgrade (Bernstein, 11/17 pre-market) came after the scan's close and was in the morning table. PEP opened 2.2% below its last close and was the worst trade. One case is not evidence, and rules.md has no news rule. Keep flagging news like this clearly in the morning table so the user can weigh it before saying "Take it."
- Process: every job ran on time. All brackets were in place with Alpaca at every check, with the stops held and the targets gtc. Fills, cash and positions matched log.md every day.

- Weekly review summary sent with notify.py (Telegram message id 23).

## Proposed changes (the user decides; any change is backtested first; rules.md not edited)

- 2026-11-20 weekly review: consider a sector cap, for example at most 2 open positions in the same sector. If more qualify than that allows, take the biggest six-month gain first, as now.
  - Reason: this week 4 of 4 entries were consumer staples, and two of them hit their stops the same morning. A cap would spread the 5 slots across more independent bets.
  - Evidence is thin (one week, 2 closed trades). It needs a sector list for the 30 stocks and a backtest over trades.csv's 5 years, comparing return, drawdown and win rate, before it's worth deciding.


## 2026-11-20 (Fri, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day. Next open Mon 2026-11-23. Account PA35HKRDP (paper), ACTIVE, value $9,751.80 (down 0.02% today from $9,754.16), cash $4,889.98. Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing (no orders submitted today; no stop or target hit).
- Stops and targets: all 3 positions still have both with Alpaca, gtc, checked by id (stops held, targets new, same bracket groups). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 118.01 | -$67.68 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 169.825 | -$20.41 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1105.58 | -$8.78 | 1076.20 | 1190.68 |

- Time limit: PG and COST bought 2026-11-17 (day 5 of 30 at Monday's open), DIS bought 2026-11-19 (day 3). None to sell.
- Looked wrong: nothing. DIS is $1.61 above its stop. Positions: 3 of 5 slots (2 free for the next morning run).
- Sent the summary with notify.py (Telegram message id 22).

## 2026-11-20 (Fri, 10:09am New York, market open): post-open job

- Clock: trading day, market open (closes 4:00pm). Account PA35HKRDP (paper), ACTIVE, value $9,809.64 (up 0.57% today from $9,754.16), cash $4,889.98. Daily limit (3%) not hit.
- Orders placed today: none (morning run found nothing, approve job had nothing waiting). Nothing to check or cancel.
- Bought today: nothing, so no stops or targets to move.
- Stops and targets: all 3 positions still have both with Alpaca, gtc, checked by id (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 120.58 | -$26.56 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 170.88 | -$8.80 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1110.695 | -$3.67 | 1076.20 | 1190.68 |

- Time limit: PG and COST bought 2026-11-17 (day 4 of 30), DIS bought 2026-11-19 (day 2). None to sell.
- Looked wrong: nothing. Positions: 3 of 5 slots (2 free).
- Sent the summary with notify.py (Telegram message id 21).

## 2026-11-20 (Fri, 9:19am New York, before the open): approve job

- Mode: alert. Today's morning entry (8:38am) lists nothing waiting for approval, so nothing to check or place. Stopped.

## 2026-11-20 (Fri, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day, market closed, opens 9:30am New York. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,792.79 (pre-market prices), cash $4,889.98. Daily limit: last full trading day (2026-11-19) change -1.71% ($9,924.16 to $9,754.16), under 3%, so new trades would be allowed.
- Positions: DIS 16, PG 11, COST 1 (3 of 5 slots, 2 free). Open orders: the 3 bracket targets (DIS 133.92, PG 184.76, COST 1190.68), gtc; stops held in the same brackets.
- Scan: the scanner ran `python3 scan.py --live`, prices as of the close on 2026-11-19. Checked 30 stocks, 0 qualify. Rechecked by running the scan myself: same result.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 20).

### For the next run
- jobs/approve.md: nothing is waiting for approval today.
- Time limit: PG and COST bought 2026-11-17 (day 4 of 30 at today's open), DIS bought 2026-11-19 (day 2). None to sell.

## 2026-11-19 (Thu, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day. Account PA35HKRDP (paper), ACTIVE, value $9,759.90 (down 1.66% today from $9,924.16), cash $4,890.07. Daily limit (3%) not hit.
- Bought today: DIS 16 @ 122.24 (bracket f2226821, filled 9:32am).
- Sold today: KO 20 @ 95.54 (stop, about -$68.58) and PEP 13 @ 137.45 (stop, about -$82.67), both in the morning. Their targets were cancelled by Alpaca. Nothing else bought or sold since the post-open job; cash unchanged at $4,890.07.
- Stops and targets: all 3 positions still have both with Alpaca, gtc (stops held, targets new, same bracket groups). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 120.465 | -$28.40 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 168.325 | -$36.91 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1090.81 | -$23.55 | 1076.20 | 1190.68 |

- Time limit: PG and COST bought 2026-11-17 (day 3 of 30 at tomorrow's open), DIS bought today (day 1 at tomorrow's open). None to sell.
- Looked wrong: nothing. Positions: 3 of 5 slots (2 free for the next morning run).
- Sent the summary with notify.py (Telegram message id 19).

## 2026-11-19 (Thu, 10:09am New York, market open): post-open job

- Clock: trading day, market open (closes 4:00pm). Account PA35HKRDP (paper), ACTIVE, value $9,760.13 (down 1.65% today from $9,924.16), cash $4,890.07. Daily limit (3%) not hit.
- Order placed today: DIS bracket f2226821 filled 16 @ 122.24 at 9:32am. Nothing to cancel.
- Stopped out this morning (bracket stops did their job, nothing for me to do):
  - KO 20 sold @ 95.54 at 9:37am (stop 95.55; paid 98.969): about -$68.58. Its target was cancelled by Alpaca.
  - PEP 13 sold @ 137.45 at 9:40am (stop 137.37; paid 143.81): about -$82.67. Its target was cancelled by Alpaca.
  - Cash check: 3,148.24 - 1,955.84 (DIS) + 1,910.80 (KO) + 1,786.87 (PEP) = 4,890.07, matches Alpaca.
- DIS stop and target moved to the price paid, ATR 2.92 from log.md (stop = 122.24 - 5.84, target = 122.24 + 11.68). Alpaca accepted both replaces: stop 116.40 (new id ece09321, held), target 133.92 (new id cc6dcf05, new), both gtc.

| Stock | Shares | Paid | Now | Unrealized | Stop | Target |
| --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.24 | 121.275 | -$15.44 | 116.40 | 133.92 |
| PG | 11 | 171.68 | 167.56 | -$45.32 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1086.50 | -$27.86 | 1076.20 | 1190.68 |

- Time limit: PG and COST bought 2026-11-17 (day 2 of 30), DIS bought today. None to sell.
- Looked wrong: nothing. Positions: 3 of 5 slots (2 free for the next morning run).
- Sent the summary with notify.py (Telegram message id 18).

## 2026-11-19 (Thu, 9:19am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 1 trade waiting for approval (Telegram message id 15).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:19am.
- `python3 check_approval.py --after-message-id 15` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $9,852.50, cash $3,148.24. Positions KO 20, PG 11, COST 1, PEP 13 (DIS not held). Open orders: only the 4 existing bracket legs. Daily limit: last full trading day (2026-11-18) change -0.45% ($9,969.30 to $9,924.16), so new trades are allowed. 1 new position makes 5 of 5 max. 20% of $9,852.50 = $1,970.50, still 16 shares; about $1,958, within the cash.
- Placed 1 bracket order, buy at the market, time in force gtc, for the open (stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| DIS | 16 | 116.51 | 134.06 | f2226821-8fb2-4510-ae38-e88b25f141cd | pending_new |

- Sent the summary with notify.py (Telegram message id 17).
- For the post-open job: check the fill and move the stop and target to the price paid, using ATR 2.92 (stop = paid - 5.84, target = paid + 11.68). All 5 slots are now used.

## 2026-11-19 (Thu, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. 1 trade waiting for approval.
- Clock: today is a trading day, market closed, opens 9:30am New York. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,863.42 (pre-market prices), cash $3,148.24. Daily limit: last full trading day (2026-11-18) change -0.45% ($9,969.30 to $9,924.16), so new trades are allowed.
- Positions: KO 20, PG 11, COST 1, PEP 13 (4 of 5 slots, 1 free). Open orders: the 4 bracket targets (KO 105.81, PG 184.76, COST 1190.68, PEP 156.69), gtc; stops held in the same brackets.
- Scan: the scanner ran `python3 scan.py --live`, prices as of the close on 2026-11-18. Checked 30 stocks, 1 qualifies (DIS). Rechecked by running the scan myself: same result. DIS is in stocks.txt, not held, and fits the 1 free slot.
- Looked wrong: nothing.

### Waiting for approval
Telegram message id: 15
Only counts before the open on Thu 2026-11-19 (9:30am New York). If not approved by then, drop it.
Size is 20% of $9,863.42 = $1,972.68, whole shares. Stop and target are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DIS | 16 | 122.36 | $1,958 | 2.92 | 116.51 | 134.06 | +18.5% | No earnings in the next 2 days (Q4 reported 11/17, beat). $3B cost plan, dividend +33% to $2.00, $9B FY27 buyback target. Target raises 11/16-11/18 (Jefferies $140, Barclays $135, BofA $135, Raymond James $133). Filing 11/19: Iger intends to sell ~321,690 shares. |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 15. Recheck the account, positions and open orders before placing. Only before 9:30am.
- If placed, the post-open job must check the fill and move the stop and target to the price paid, using ATR 2.92 (stop = paid - 5.84, target = paid + 11.68).
- Existing 4 positions: bought 2026-11-17, day 2 of 30 at today's open. None reaches the time limit.

## 2026-11-18 (Wed, 3:37pm New York, market open, closes 4:00pm): close job

- Clock: trading day. Account PA35HKRDP (paper), ACTIVE, value $9,934.02 (down 0.35% today from $9,969.30), cash $3,148.24. Daily limit (3%) not hit.
- Bought today: nothing. Sold today: nothing (no orders submitted today; no stop or target hit).
- Stops and targets: all 4 positions still have both with Alpaca, gtc (stops held, targets new, checked by id). Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| KO | 20 | 98.969 | 98.015 | -$19.08 | 95.55 | 105.81 |
| PG | 11 | 171.68 | 170.67 | -$11.11 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1102.885 | -$11.48 | 1076.20 | 1190.68 |
| PEP | 13 | 143.81 | 141.94 | -$24.31 | 137.37 | 156.69 |

- Time limit: all 4 bought 2026-11-17, day 1 of 30 today, day 2 at tomorrow's open. None to sell.
- Looked wrong: nothing. Positions: 4 of 5 slots.
- Sent the summary with notify.py (Telegram message id 14).

## 2026-11-18 (Wed, 10:09am New York, market open): post-open job

- Clock: trading day, market open (closes 4:00pm). Account PA35HKRDP (paper), ACTIVE, value $9,924.90 (down 0.45% today from $9,969.30), cash $3,148.24. Daily limit (3%) not hit.
- Orders placed today: none (morning run found nothing, approve job had nothing waiting). Nothing to check or cancel.
- Bought today: nothing, so no stops or targets to move.
- Stops and targets: all 4 positions still have both with Alpaca, gtc, at the prices set on 2026-11-17 (stops held, targets new). Nothing changed.

| Stock | Shares | Paid | Now | Unrealized | Stop (held) | Target |
| --- | --- | --- | --- | --- | --- | --- |
| KO | 20 | 98.969 | 97.66 | -$26.18 | 95.55 | 105.81 |
| PG | 11 | 171.68 | 170.35 | -$14.63 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1104.21 | -$10.15 | 1076.20 | 1190.68 |
| PEP | 13 | 143.81 | 141.95 | -$24.13 | 137.37 | 156.69 |

- Time limit: all 4 bought 2026-11-17, day 1 of 30. None to sell.
- Looked wrong: nothing. Positions: 4 of 5 slots.
- Sent the summary with notify.py (Telegram message id 13).

## 2026-11-18 (Wed, 9:19am New York, before the open): approve job

- Mode: alert. The newest morning entry (today, 8:38am) lists nothing under "Waiting for approval", so there is nothing to approve. Nothing placed, no Telegram check, stopped.

## 2026-11-18 (Wed, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Nothing waiting for approval.
- Clock: today is a trading day, market closed, opens 9:30am New York. The run started at 8:38am, before the 9:25am cutoff.
- Account PA35HKRDP (paper), ACTIVE, value $9,919.61 (pre-market prices), cash $3,148.24. Daily limit: last full trading day (2026-11-17) change -0.31% ($10,000.00 to $9,969.30), so new trades would be allowed.
- Positions: KO 20, PG 11, COST 1, PEP 13 (4 of 5 slots). Open orders: the 4 bracket targets (KO 105.81, PG 184.76, COST 1190.68, PEP 156.69), gtc; stops held in the same brackets.
- Scan: the scanner ran `python3 scan.py --live`, prices as of the close on 2026-11-17. Checked 30 stocks, 0 qualify. Rechecked by running the scan myself: same result. No news check needed.
- Looked wrong: nothing.
- Sent the summary with notify.py (Telegram message id 12).

### For the next run
- jobs/approve.md: nothing is waiting for approval today, so it has nothing to place.
- Post-open job: no new orders today. All 4 positions are at day 1 of 30; none reaches the time limit.

## 2026-11-17 (Tue, 3:38pm New York, market open, closes 4:00pm): close job

- Clock: trading day. Account PA35HKRDP (paper), ACTIVE, value $9,990.27 (down 0.10% today from $10,000.00), cash $3,148.25. Daily limit (3%) not hit.
- Bought today: KO 20 @ 98.969, PG 11 @ 171.68, COST 1 @ 1114.36, PEP 13 @ 143.81 (all filled at the open, about $6,852).
- Sold today: nothing. No stop or target was hit.
- Stops and targets: all 4 positions still have both with Alpaca, gtc, at the prices the post-open job set. Nothing changed.

| Stock | Shares | Paid | Last | Unrealized | Stop (held) | Target (new) |
| --- | --- | --- | --- | --- | --- | --- |
| KO | 20 | 98.969 | 99.265 | +$5.92 | 95.55 | 105.81 |
| PG | 11 | 171.68 | 172.19 | +$5.61 | 165.14 | 184.76 |
| COST | 1 | 1114.36 | 1113.77 | -$0.59 | 1076.20 | 1190.68 |
| PEP | 13 | 143.81 | 142.22 | -$20.67 | 137.37 | 156.69 |

- Time limit: all 4 were bought today (day 0 of 30). None reaches the limit at tomorrow's open, so the post-open job has nothing to sell.
- Looked wrong: nothing. Note for later runs: Alpaca's open-orders list shows only the 4 targets; the stops are in status "held" and only show when looked up by id. That is normal for a bracket.
- Positions: 4 of 5 slots used.
- Sent the summary with notify.py (Telegram message id 11).

## 2026-11-17 (Tue, 10:09am New York, market open): post-open job

- Clock: trading day, market open. Account PA35HKRDP (paper), ACTIVE, value $10,008.91 (up 0.09% today, previous close $10,000.00), cash $3,148.25. Daily limit not hit.
- Fills: all 4 bracket orders from the approve job filled at the open. Nothing to cancel.
- Moved each stop (2 x ATR) and target (4 x ATR) to the price paid, using the ATR from the morning entry. Alpaca accepted all 8 replacements. The stops show as held and the targets as new, in the same bracket groups, gtc.

| Stock | Shares | Paid | ATR(14) | Stop | Target | Stop order id | Target order id |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KO | 20 | 98.969 | 1.71 | 95.55 | 105.81 | a10570a1-a48c-4808-8cdd-1f8682f2a710 | 6e55cba7-9c78-492e-b0a1-3cdaa01b1c97 |
| PG | 11 | 171.68 | 3.27 | 165.14 | 184.76 | d9e53127-7f5e-4fc7-8ab5-cc27c0ed9fdd | c96e2bc1-ebd1-4c6c-ab63-5be07e322cbc |
| COST | 1 | 1114.36 | 19.08 | 1076.20 | 1190.68 | 59f5ed2d-f19f-40e9-b10f-2f9b91fd0df9 | 70526ca0-25c7-46cb-beb7-dcede2875851 |
| PEP | 13 | 143.81 | 3.22 | 137.37 | 156.69 | 5e3b098d-80fc-42ab-b7fd-97e26b713364 | be3ceb7d-16d6-410a-9684-d3a687ffb749 |

- Time limit: all 4 positions were bought today (day 0 of 30). None to sell.
- Positions now: KO 20, PG 11, COST 1, PEP 13 (4 of 5 slots).
- Sent the summary with notify.py (Telegram message id 10).

## 2026-11-17 (Tue, 9:21am New York, before the open): approve job

- Mode: alert. The newest morning entry is from today and lists 4 trades waiting for approval (Telegram message id 7).
- Clock: today is a trading day, market closed, opens 9:30am New York. Checked at 9:20am.
- `python3 check_approval.py --after-message-id 7` printed APPROVED.
- Rechecked: account PA35HKRDP (paper), ACTIVE, value $10,000.00, cash $10,000.00, no positions, no open orders. Daily limit: last full trading day (2026-11-16) change 0.00%, so new trades are allowed. 4 new positions is within the 5 max. About $6,911 total, within the cash.
- Placed 4 bracket orders, buy at the market, time in force gtc, for the open (stop and target from the morning entry):

| Stock | Shares | Stop | Target | Order id | Status |
| --- | --- | --- | --- | --- | --- |
| KO | 20 | 96.05 | 106.34 | 94eb7549-535b-4642-80a1-11d2003bd0a1 | pending_new |
| PG | 11 | 166.48 | 186.10 | dff9bb9f-5bd9-4ba2-85f5-c9f07404b2d3 | pending_new |
| COST | 1 | 1075.58 | 1190.06 | 82126d82-fc24-4fb6-976e-ff1b1d3c053f | pending_new |
| PEP | 13 | 140.00 | 159.29 | a2bebc8d-79a8-433b-9292-51c102ea2e63 | pending_new |

- Sent the summary with notify.py (Telegram message id 9).
- For the post-open job: check the fills and move each stop (2 x ATR) and target (4 x ATR) to the price paid, using the ATR in the morning entry.

## 2026-11-17 (Tue, 8:38am New York, before the open): morning job

- Mode: alert. Nothing placed. Scheduled run, nobody watching, so the trades were sent to Telegram and the run finished.
- Clock: today is a trading day, market opens 9:30am New York. The run started at 8:38am, before the 9:25am cutoff.
- Account (Alpaca paper, PA35HKRDP): value $10,000.00, cash $10,000.00, status ACTIVE, no positions, no open orders.
- Daily limit: last full trading day (2026-11-16) change in portfolio history was 0.00%, so new trades are allowed.
- Scan: the scanner ran `python3 scan.py --live`, prices as of the close on 2026-11-16. 4 of 30 stocks qualify for the breakout (close above the 55-day high close and above the 200-day average). None already held, and 4 trades fit in the 5 free slots, so the six-month ranking did not have to drop any.

### Waiting for approval
Telegram message id: 7
Only counts before the open on Tue 2026-11-17 (9:30am New York). If not approved by then, drop them.
Size is 20% of $10,000 = $2,000 per trade, whole shares. Stop (2 x ATR) and target (4 x ATR) are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | 6-mo gain | News |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KO | 20 | 99.48 | $1,990 | 1.71 | 96.05 | 106.34 | +24.0% | No earnings in the next 2 days. TD Cowen raised its target to $112 (11/17). Officer and EVP share sales (11/12, 11/16). |
| PG | 11 | 173.02 | $1,903 | 3.27 | 166.48 | 186.10 | +23.2% | No earnings in the next 2 days. Raymond James raised its target to $185 (11/16). CFO and another executive sold over $6M. |
| COST | 1 | 1113.74 | $1,114 | 19.08 | 1075.58 | 1190.06 | +3.8% | No earnings in the next 2 days. $30 special dividend and $4B buyback announced 11/10 (ex-date not checked). Northcoast downgrade (11/16); Evercore, Mizuho, BofA, Bernstein target raises. |
| PEP | 13 | 146.43 | $1,904 | 3.22 | 140.00 | 159.29 | +0.3% | No earnings in the next 2 days (Q3 reported 11/10). Bernstein downgraded to Underperform, $128 target (11/17 pre-market, after the scan's close). ~1,000 job cuts. |

### For the next run
- jobs/approve.md: check for "Take it." after Telegram message id 7. Recheck the account, positions and open orders before placing. Only before 9:30am.
- If placed, the post-open job must check the fills and move each stop and target to the price paid, using the ATR above.
- The COST special dividend may cause a price adjustment around its ex-date; check that date if COST is held.
- All four are consumer staples. rules.md has no sector rule; noted for the weekly review.

- 2026-11-17: Cloud connection test ran (no orders placed, changed or cancelled). Step 1 (Alpaca account read) worked, step 2 (scan.py --live) worked, step 3 (notify.py Telegram) worked.

## 2026-11-16 (Mon, evening): mode changed back from auto to alert

- The user asked for alert again. No run happened while the mode was auto, and nothing was placed. The desk proposes trades and waits for approval.

## 2026-11-16 (Mon, evening): mode changed from alert to auto

- The user asked for the switch. Checked first that the account is the Alpaca paper account (number starts with PA, $10,000, no positions). From now on the morning job places qualifying trades without asking.

## 2026-11-16 (Mon, evening): the four waiting trades were dropped

- The user chose not to take KO, PG, COST and PEP from the test run below. Nothing was placed. Nothing is waiting for approval.

## 2026-11-16 (Mon, evening, market closed): morning job, setup test run

- Mode: alert. Nothing placed.
- Account (Alpaca paper): value $10,000.00, cash $10,000.00, no positions, no open orders. Daily limit: the account is new, with no change on the last trading day, so new trades are allowed.
- Scan: `python scan.py --live`, prices as of the close on 2026-11-16. 4 of 30 stocks qualify for the breakout. None already held, and 4 trades fit in the 5 free slots.
- This run was done by hand during the setup. The scanner sub-agent was created in this session and can only be used from the next session on, so the main session ran scan.py and read the news itself.

### Waiting for approval (DROPPED, see the entry above)
Only counts before the open on Tue 2026-11-17 (9:30am New York). If not approved by then, drop them.
Size is 20% of $10,000 = $2,000 per trade, whole shares. Stop and target are estimates from the last close; the post-open job moves them to the price actually paid.

| Stock | Shares | Last close | About | ATR(14) | Stop (est.) | Target (est.) | News |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KO | 20 | 99.48 | $1,990 | 1.71 | 96.05 | 106.34 | No earnings mentioned. Two officer share sales (12 and 16 Nov). No specific reason for the move. |
| PG | 11 | 173.02 | $1,903 | 3.27 | 166.48 | 186.10 | No earnings mentioned. Raymond James raised its price target to $185 from $180 (16 Nov). |
| COST | 1 | 1113.74 | $1,114 | 19.08 | 1075.58 | 1190.06 | No earnings mentioned. Northcoast downgraded to Neutral (16 Nov); BofA raised its target to $1,257 (13 Nov). |
| PEP | 13 | 146.43 | $1,904 | 3.22 | 140.00 | 159.29 | No earnings mentioned. No specific reason for the move. |

### For the next run
- If these were approved and placed, the post-open job must check the fills and move each stop and target to the price paid, using the ATR above.
- All four are consumer staples companies. rules.md has no rule about that; noted for the weekly review.
