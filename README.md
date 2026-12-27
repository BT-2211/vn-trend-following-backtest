# Long-Only Trend-Following in Vietnamese Equities under T+2 Settlement and Trading Costs

Backtest of moving-average trend-following rules (main case: the 50/200 golden cross) on 10 large HOSE stocks, 2016–2026, simulating the trading rules of the Vietnamese stock market.

**Main finding:** after costs, the golden cross had a similar Sharpe ratio to buy-and-hold over 2016–2026 (1.04 against 1.00) but a lower return (15.7% against 21.0% a year), and it was weaker out of sample (Sharpe 0.81 against 1.06). Fees and tax explain about 0.3 percentage points of the return gap and T+2 explains none of it. The rest is return missed while the strategy held cash.

## Research question

Does a moving-average strategy give better risk-adjusted returns than buying and holding the same 10 Vietnamese blue-chip stocks, once Vietnam's real trading rules are applied?

## Vietnamese market rules simulated

| Rule | How it is modelled |
|---|---|
| Next-day execution | The signal uses the close of day *t*, so the order fills at the ATC (closing auction) of day *t+1* |
| T+2 settlement | Shares bought on day *T* can only be sold from day *T+2* |
| Long-only | No short selling: the holding is either the stock (1) or cash (0) |
| Fees and tax | 0.15% brokerage on buys, 0.15% brokerage + 0.10% personal income tax on sells (0.40% per round trip) |

## Data

`data/vn_daily.csv`: daily adjusted prices (thousand VND) of FPT, VCB, HPG, VNM, MWG, MBB, SSI, VIC, GAS, CTG and the VN-Index, from the VCI source via the `vnstock` library, provided as a cleaned file by the course. Data starts in mid-2014; the backtest starts on 1 January 2016 so that the 200-day moving average has enough history.

## Method

- **Signal:** hold a stock while its 50-day average is above its 200-day average; hold cash otherwise.
- **Portfolio:** 10 equal sleeves. The portfolio return is the average of the 10 daily stock returns.
- **Samples:** in-sample 1 January 2016 to 6 July 2023 (70%), out-of-sample 7 July 2023 to 30 September 2026 (30%). The 50/200 rule was chosen before testing and was not adjusted afterwards.
- **Robustness:** seven pre-set tests, listed in `robust_test` in `qlab.py`. GOLD means at least 6 passed, SILVER 5, otherwise FAIL. The 50/200 rule is also compared with 20 other moving-average rules.

## How to run

```bash
pip install -r requirements.txt
python run_all.py
```

In Google Colab, one cell:

```
!git clone https://github.com/BT-2211/vn-trend-following-backtest && cd vn-trend-following-backtest && pip install -r requirements.txt && python run_all.py
```

Running twice gives identical results.

## Repository structure

```
qlab.py          all functions (data check, indicators, Vietnamese execution rules, metrics, robustness tests)
run_all.py       runs the full study and writes every table and figure
data/            vn_daily.csv
outputs/         result tables (CSV), created by run_all.py
figures/         charts (PNG) and the LaTeX results table, created by run_all.py
```

| Output file | Contents |
|---|---|
| `data_check.csv` | Missing/duplicate days, invalid candles, moves beyond the ±7% band, zero-volume days |
| `baseline_stats.csv` | CAGR, volatility, Sharpe, max drawdown, worst month: golden cross vs benchmarks |
| `golden_cross_details.csv` | Return before vs after costs, time in market, trades per year, in-sample vs out-of-sample Sharpe |
| `vn_rules_effect.csv` | Sharpe with each rule switched on/off (look-ahead, T0, costs, T+2, T+3) |
| `long_only_vs_short.csv` | Long-only vs a hypothetical version with short selling |
| `strategy_leaderboard.csv` | 21 trend-following rules, 7 robustness tests, GOLD/SILVER/FAIL, Deflated Sharpe |
| `per_stock.csv`, `yearly_returns.csv`, `robustness_golden_cross.csv` | Supporting tables |

## Main results

| 2016–2026 | CAGR | Sharpe | Max drawdown |
|---|---|---|---|
| Golden cross 50/200 | 15.7% | 1.04 | −31.6% |
| Buy-and-hold 10 stocks (daily rebalanced) | 21.0% | 1.00 | −40.1% |
| Buy-and-hold 10 stocks (no rebalancing) | 20.1% | 0.95 | −40.9% |
| VN-Index | 11.1% | 0.66 | −45.3% |

The golden cross is shown after fees and tax. The benchmarks have no trading costs.

![Value of 1 VND invested and drawdown, 2016–2026](figures/fig_equity.png)

**What supports the rule**

- It lost less when the market fell: −7.3% in 2022, against −23.9% for buy-and-hold.
- Fees and tax cost little: CAGR 16.1% → 15.7% (about 0.3 percentage points per year); Sharpe 1.06 → 1.04.
- T+2 had no effect: Sharpe 1.04 with T+0, T+2 or T+3 settlement.

**What counts against it**

- Out of sample its Sharpe ratio was 0.81, against 1.06 for buy-and-hold (in sample: 1.14 against 0.99). None of the 21 rules beat buy-and-hold out of sample; the best reached 0.99.
- It passed 5 of 7 tests (SILVER). It failed the drawdown test (no worse than −30%) and the stock-level test (beating buy-and-hold in at least 6 of 10 stocks): by Sharpe ratio it won in only 4 (HPG, MBB, SSI, VIC).
- It ranked 14th of the 21 rules by Sharpe ratio. 14 of the 21 were graded GOLD.
- The Deflated Sharpe Ratio of 0.96 belongs to the best rule (MA 10/150), not to 50/200, and does not compare with buy-and-hold.

## Limitations

- Survivorship bias: the 10 stocks were chosen because they are large today.
- All orders fill at the ATC price: no slippage, no 100-share lot size, no limit-down days where selling is impossible.
- Cash earns no interest.
- One period (2016–2026).
- The 21-rule comparison uses 15 moving-average pairs from the course's robustness lab and 6 price-above-average rules. It was run after the 50/200 rule was fixed, as a check, not to pick a better rule.
- T+2 is used for the whole period, although before 29 August 2022 shares could only be sold from T+3. Re-running with T+3 gives the same Sharpe ratio for the golden cross (1.04).
- The 10-stock portfolio averages daily returns, i.e. it is rebalanced to equal weights every day without rebalancing costs. `baseline_stats.csv` also reports a true buy-and-hold (no rebalancing) for comparison.
- The short-selling comparison is hypothetical and simplified: it ignores borrowing costs and T+2 for short positions.
- HOSE suspended trading on 23–24 January 2018 after its trading system failed on 22 January. The data keeps these two days with zero volume and unchanged prices. The code does not block orders on these days, although they could not have been filled in practice.

## Acknowledgements

Developed during the one-to-one course "Quant Project for Study-Abroad Applications" under the mentorship of Nguyen Van Thanh. The lab notebooks and core functions come from the course materials; `qlab.py` and `run_all.py` combine them into one pipeline.

AI assistance: Claude (Anthropic) was used to combine the lab code into `qlab.py` and `run_all.py`, to assemble the 21-rule comparison, to draft this README and to edit the report.

## References

- Brock, W., Lakonishok, J., & LeBaron, B. (1992). Simple technical trading rules and the stochastic properties of stock returns. *Journal of Finance*, 47(5), 1731–1764.
- Bailey, D. H., & López de Prado, M. (2014). The deflated Sharpe ratio: correcting for selection bias, backtest overfitting and non-normality. *Journal of Portfolio Management*, 40(5), 94–107.

## License

The MIT license covers the code only. The price data comes from VCI via `vnstock` and is subject to their terms.
