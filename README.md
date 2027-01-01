# Trading Strategy Optimizer for TradingView

**English** · [Deutsch](README.de.md)

**Backtest and optimize the Pine Script strategy on your TradingView chart, then check whether the best settings hold up or just got lucky.** A free browser extension for Chrome, Edge and Firefox.

### [➜ Add it to Chrome, free](https://chromewebstore.google.com/detail/pjgikffklocmefghdipdiidfebgbklon) · [Firefox version](https://addons.mozilla.org/firefox/addon/trading-strategy-optimizer/)

[Website](https://moabbas911.github.io/) · [Quick start](https://moabbas911.github.io/start/) · [Video demo](https://youtu.be/-gUqxCZSI7I)

<img src="images/result-en.png" width="720" alt="The result card of the Trading Strategy Optimizer: recommended settings, three checks, and a warning that the result is probably luck">

*A run on made-up data. The best-looking settings failed one check, and the panel says so instead of just showing you the number.*

## What it does

You have a strategy on your chart and a handful of settings: lengths, thresholds, stops. Trying the combinations by hand takes an evening. This extension does it for you:

1. It reads the strategy already on your chart and finds its settings. You describe nothing.
2. You tick the ones to test and set a range for each.
3. It runs the backtests on TradingView and ranks every result.
4. Your chart is put back exactly as it was. Nothing changes until you press **Apply to chart**.

You can rank by any figure in TradingView's strategy report (net profit, profit factor, max drawdown, Sharpe, Sortino, win rate and more, for all trades, longs or shorts), or by a formula of your own. Filters keep out results you would never trade, such as "at least 40 trades" or "at most 25% drawdown".

<img src="images/setup-en.png" width="720" alt="Choosing what to optimize for and the range of each strategy setting">

## Is the winner real, or lucky?

Try enough settings and one of them will look brilliant by chance. Four checks look for that:

- **Out-of-sample test.** The last quarter of your data is kept out of the search. The winner is then tested on it.
- **Plateau check.** It re-tests the settings right next to the winner. If 17 works but 16 and 18 fall apart, that is a spike, not an edge.
- **Monte Carlo.** It reshuffles the trades 400 times to show how bad the drawdown could have been.
- **Overfit check.** Across everything it tried: did the settings that ranked well also do well on the data they never saw?

You get the answer as one sentence per check and a verdict in plain words. The first three checks are part of Pro; the free version has a simpler form of the fourth.

## First run

1. [Add the extension](https://chromewebstore.google.com/detail/pjgikffklocmefghdipdiidfebgbklon), then reload any TradingView tab that was already open.
2. Open a chart with a **strategy** on it. An indicator is not enough: TradingView has to show a strategy report (the panel that used to be called the Strategy Tester).
3. Click **Optimizer** at the bottom right of the chart.
4. Tick two or three settings, check their ranges, and press **Run Optimization**.

The [quick start](https://moabbas911.github.io/start/) shows the same steps in more detail.

## Free and Pro

| | Free | Pro |
| --- | --- | --- |
| Figures to rank by | all of them | all of them |
| Backtests per run | 100 | unlimited |
| Backtests at the same time | 1 | up to 16, as far as your TradingView plan allows |
| Search methods | Bayesian (TPE), random, brute force | those and four more |
| Results filters | 1 | 12 |
| Out-of-sample, plateau and Monte Carlo checks | – | yes |
| CSV and JSON export, Excel templates | – | yes |
| Price | free, no account | US$10.89 a month or US$108.92 a year, with a 7-day free trial |

## Guides

- [How to backtest a strategy on TradingView](https://moabbas911.github.io/backtest-tradingview/), and what to check before you trust the result
- [How to optimize a Pine Script strategy without overfitting](https://moabbas911.github.io/optimize-without-overfitting/)

The website, the guides and the panel itself are also in [Français](https://moabbas911.github.io/fr/), [Deutsch](https://moabbas911.github.io/de/), [Español](https://moabbas911.github.io/es/), [Português](https://moabbas911.github.io/pt/), [Italiano](https://moabbas911.github.io/it/) and [Türkçe](https://moabbas911.github.io/tr/).

## Please read

- **TradingView's rules.** TradingView's help centre says that optimization through extensions is not allowed, and that it can suspend accounts for it. The risk is to the TradingView account you use. The panel repeats this before every run.
- **Privacy.** The free version sends nothing about you anywhere. If you activate Pro, your licence key is checked with Gumroad, the shop that sold it. [Privacy policy](https://moabbas911.github.io/privacy/)
- **Not financial advice.** Backtests describe the past. They do not predict what comes next.
- **Independent.** The extension is not made by, affiliated with or endorsed by TradingView.

## Questions and bug reports

[Open an issue](../../issues) and say which browser you use and what you saw. Please leave out your licence key.

This page is for information and support. The extension's source code is not published here.

© 2026 Ai.Contento
