+++
date = "2027-01-02T00:00:00"
draft = true
title = "Why Quality Factor Investing Matters More Than Ever"
categories = ['Investing']
description = "Why my whole ISA sits in a quality factor ETF, what that screen keeps out of the AI boom, and the trade offs that come with it."
+++

For a period, I was very into Terry Smith. I invested in his Fundsmith Equity fund, watched his shareholder meetings, read his letters and bought his book. His philosophy of buying good companies and then doing nothing stuck with me. The fee was harder to live with; at around 1% a year (0.94% for the I share class, [AJ Bell](https://www.ajbell.co.uk/market-research/FUND:B41YBW7)), I found it hard to justify staying in. It also wasn't available on Trading 212, where I wanted my ISA, because Fundsmith Equity is an OEIC (a type of fund you buy from the manager rather than on the stock market) and Trading 212 doesn't offer them ([Campaign for a Million](https://www.campaignforamillion.com/post/trading-212-review-2026-free-isa-free-sipp-one-fee-one-big-exclusion)), so I was stuck buying it through an advisor on Aviva. Performance was a factor too, though not the main driver.

So in October 2024 I went looking for a Terry Smith style portfolio without his fees, and found the iShares MSCI World Quality Factor ETF (IWFQ). Today, all of my stocks and shares ISA is held in it.

What I like about IWFQ is how it screens out companies with crazy debt levels and erratic earnings, leaving the kind of businesses Terry Smith buys; profitable companies with a moat, in a Buffett-esque style. In this post I'll explain what "quality" means, how IWFQ picks its companies, what its record shows, why I think owning a quality index makes sense in a market fuelled by AI speculation, and the trade offs that come with it.

## What "Quality" Means

A quality company, in this sense, is one that earns high returns on the capital it uses, carries little debt, and produces steady profits year after year.

In theory this shouldn't work as a strategy. If everyone can see that a business is profitable and safe, its share price should already reflect that, leaving no extra return for the people who buy it. In practice, it has. In their paper *Quality Minus Junk*, Asness, Frazzini and Pedersen found that profitable, safe, well run companies earned higher risk adjusted returns across 24 countries, that the market only modestly prices quality in, and that investors tend to make a "flight to quality" during crises ([SSRN](https://papers.ssrn.com/abstract=2312432)). That last point becomes important later on.

## How IWFQ Picks Its Companies

IWFQ follows a set of rules; there's no fund manager deciding what's "good". It copies the MSCI index, which starts from the MSCI World (around 1,300 large and medium sized companies across 23 developed countries) and then scores each one on three measures ([MSCI methodology](https://www.msci.com/eqb/methodology/meth_docs/MSCI_Quality_Indexes_Methodology_May2022.pdf)):

1. **Return on equity:** the last twelve months' earnings divided by the company's book value. How much profit it makes from the money invested in it.
2. **Debt to equity:** total debt divided by book value. How much it has borrowed.
3. **Earnings variability:** how much its earnings growth has jumped around over the last five years.

Each company gets a combined quality score, but crucially it's compared only with companies in its own sector. A bank is judged against other banks and a software firm against other software firms, so the index doesn't simply end up full of whichever industry naturally scores best. The top 300 or so make the cut, each one is weighted by its size multiplied by its quality score, and sector weights are scaled back to match the MSCI World. It's rebalanced twice a year, at the end of May and November.

The three measures also check each other. A company can flatter its return on equity by buying back its own shares, which shrinks its book value; but if it borrows to fund those buybacks, its ratio of debt to equity rises and the score catches it.

The result looks like this ([MSCI factsheet](https://www.msci.com/documents/10199/255599/msci-world-sector-neutral-quality-index-usd-net.pdf), 30 September 2026):

| | MSCI World | Quality index |
|---|---|---|
| Companies | ~1,300 | ~300 |
| Weighting | Size | Size × quality |
| Turnover (12 months) | 3% | 26% |
| Price to book | 4.1x | 6.7x |
| Price to earnings | 22.7x | 23.9x |
| Dividend yield | 1.52% | 1.43% |

It isn't a copy of Fundsmith. Of Terry Smith's ten largest holdings, only Visa and Mastercard are in IWFQ at any real weight ([AJ Bell](https://www.ajbell.co.uk/market-research/FUND:B41YBW7), [iShares holdings file](https://www.blackrock.com/uk/individual/products/270054/ishares-msci-world-quality-factor-ucits-etf/1472631233320.ajax?fileType=csv&fileName=IWQU_holdings&dataType=fund), September and October 2026), while IWFQ holds Microsoft, Apple, Nvidia and Meta, which Smith's top ten doesn't. I'm not looking for a one to one replica, though, but similarity in structure; given their characteristics, I would suspect many of the companies in IWFQ are within Fundsmith's investable universe.

## What the Record Shows

The index IWFQ tracks launched in August 2014. MSCI also publishes back tested figures going back to 1998, applying today's rules to past company accounts, and those show a bigger edge (8.14% a year against 7.38%). Back tests are known to flatter, though; the rules were written in 2014 by people who already knew quality had worked, and a Vanguard study of 370 indexes found their back tested data beat the US market by 10.31% a year on average, but trailed it by 0.93% a year once they went live ([PlanSponsor](https://www.plansponsor.com/vanguard-principal-advises-against-rearview-mirror-investing/)). So I'm judging it on the live record. Here are the full calendar years since launch ([MSCI factsheet](https://www.msci.com/documents/10199/255599/msci-world-sector-neutral-quality-index-usd-net.pdf), USD, net returns):

| Year | Quality index | MSCI World |
|---|---|---|
| 2015 | 2.63% | −0.87% |
| 2016 | 5.05% | 7.51% |
| 2017 | 23.21% | 22.40% |
| 2018 | −7.20% | −8.71% |
| 2019 | 30.65% | 27.67% |
| 2020 | 14.98% | 15.90% |
| 2021 | 23.42% | 21.82% |
| 2022 | −19.16% | −18.14% |
| 2023 | 25.83% | 23.79% |
| 2024 | 16.81% | 18.67% |
| 2025 | 15.49% | 21.09% |

Compounded, that's roughly 10.95% a year for the quality index against 10.92% for the MSCI World over 2015 to 2025 (my calculation from the table), so over its live record the two have been almost exactly level. The path matters, though. By the end of 2023 the quality index was comfortably ahead, up around 132% against 118%; it then gave that lead back in 2024 and 2025, when the market was carried by a handful of AI names (the Magnificent Seven alone produced 53% of the S&P 500's returns in 2024, according to [State Street](https://www.ssga.com/us/en/institutional/insights/mind-on-the-market-20-july-2026)).

It also isn't immune to falls. It held up better in 2018, but in 2022, when interest rates rose sharply and expensive stocks were repriced, it fell *more* than the market. Over the ten years to September 2026 its volatility (14.6% against 14.9%) and Sharpe ratio, which measures return for the risk taken (0.71 against 0.72), have been almost identical to the MSCI World's.

## Why Quality Matters More in the AI Boom

I think the valuations of some companies right now are crazy and built on hype, not fundamentals, and I see it a bit like following the old rule that if you don't understand it, you shouldn't invest in it.

Big Tech used to pay for its growth out of its own profits. The AI spending race has changed that: Alphabet, Amazon, Meta, Microsoft and Oracle issued around $220bn of bonds in 2026 up to 10 August ([MLQ, citing BNP Paribas via Reuters](https://mlq.ai/news/hyperscaler-bond-issuance-reaches-about-220-billion-as-ai-financing-costs-rise/)), and Goldman Sachs expects around a third of hyperscaler capital spending to be funded with debt ([CNBC](https://www.cnbc.com/2026/02/23/big-techs-ai-bond-binge-shatters-unspoken-contract-with-investors.html)). Two of the three measures in the quality screen, debt and earnings stability, are exactly what an AI spending race puts under strain.

Oracle is the extreme example. Its free cash flow for the 2026 financial year was −$23.7bn ([Oracle 8-K](https://www.sec.gov/Archives/edgar/data/0001341439/000119312526265848/orcl-ex99_1.htm)). It took on around $43bn of new debt that year, its debt is about three times its book equity, and in July S&P cut its credit rating to BBB-, one notch above junk ([Reuters](https://live.euronext.com/en/financial-news/analysis-oracle-corp-goes-high-stakes-ratings-gamble-ai-strategy), [TIKR](https://www.tikr.com/blog/oracle-courts-apollo-and-goldman-for-ai-chip-financing-as-debt-tops-169-billion), [TheStreet](https://www.thestreet.com/investing/stocks/orcl-oracle-stock-junk-bond-bankruptcy-fears-warning-investors)). Despite those debt levels, Oracle sits in the broader index. It isn't in IWFQ. One caveat: the screen doesn't measure cash flow directly, so it's the debt that keeps Oracle out, not the cash burn.

## What IWFQ Leaves Out

Comparing IWFQ's holdings with an S&P 500 tracker shows which AI linked names the screen drops ([iShares IWFQ](https://www.ishares.com/uk/individual/en/products/270054/), [iShares CSPX](https://www.ishares.com/uk/individual/en/products/253743/), 13 October 2026). MSCI doesn't publish individual scores, so the reasons below are my inference:

| Company | S&P 500 weight | Likely reason |
|---|---|---|
| Amazon | 3.77% | Volatile profits (a loss in 2022), heavy capex borrowing |
| Broadcom | 2.53% | VMware debt; net debt ~$55bn ([Eulerpool](https://eulerpool.com/stock/Broadcom-Stock-US11135F1012/netdebt)) |
| Micron | 1.60% | Cyclical, variable earnings |
| Tesla | 1.57% | Profits swung and fell |
| AMD | 1.47% | Low return on equity after the Xilinx deal |
| Intel | 0.76% | Recent heavy losses |
| Palantir | 0.71% | Short, volatile profit history |
| Oracle | 0.37% | Debt about 3x book equity |
| **Total** | **12.78%** | |

Only 133 of the S&P 500's 504 holdings are in IWFQ at all, and IWFQ holds 289 companies in total.

It means missing some of the winners, too. In 2026 the biggest contributors to the S&P 500's gains up to July were chipmakers, led by Micron, AMD and Intel ([State Street](https://www.ssga.com/us/en/institutional/insights/mind-on-the-market-20-july-2026)), and IWFQ owns none of those three.

The way I'd put it is that the screen isn't anti-AI, it's anti fragile balance sheet. That's a slight simplification, since not every company above fails on debt; Micron, Tesla and Palantir are more likely out because their earnings jump around, and AMD because of weak returns.

## What It Owns Instead

IWFQ still owns AI, just the financially strongest end of it (13 October 2026):

| | S&P 500 | IWFQ |
|---|---|---|
| Nvidia | 8.22% | 5.31% |
| Apple | 7.40% | 5.84% |
| Microsoft | 6.00% | 6.66% |
| Alphabet (A+C) | 5.55% | 3.13% |
| Amazon | 3.77% | — |
| Meta | 2.50% | 4.35% |
| Tesla | 1.57% | — |
| **Magnificent Seven total** | **35.0%** | **25.3%** |

It also holds the "picks and shovels" makers of chip equipment (ASML 2.96%, Lam Research 1.90%, Applied Materials 1.49%, KLA 1.03% and Advantest 0.79%, around 8% combined), and steady compounders well away from AI: Visa 3.71%, Mastercard 2.12%, Eli Lilly 2.48%, TJX 1.98%, Caterpillar 1.10% and Costco 0.87%. It's global rather than purely American, although around 74% is still in the US.

So yes, the tech holding is large. The point is that it's a smaller dose, and the portfolio overall is less exposed to the biggest AI names than the S&P 500; the tech companies it does hold are more durable than the likes of Oracle or Tesla.

## A Recent Warning: Alphabet

Even the stronger companies can be caught out, and Google is a recent example of how quickly the AI story can turn on a company. On 29 October 2026, Alphabet's Class A shares fell 12.6% after its third quarter results ([Archyde](https://www.archyde.com/alphabet-shares-drop-12-6-percent-as-conversational-search-pressures-ad-revenue/)), wiping roughly $480bn to $500bn off its value (estimates differ) in what Bloomberg called its biggest ever market plunge ([Bloomberg](https://www.bloomberg.com/news/articles/2026-10-28/alphabet-reports-disappointing-revenue-income-shares-drop)). Overall revenue was up 25% to $127.6bn and Google Cloud more than doubled ([Alphabet Q3 2026 results](https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000080/googexhibit991q32026.htm)), but advertising revenue of $82bn missed the $83.4bn analysts expected, and growth in search revenue slowed to 12% from 19% at the start of the year. Google's Chief Business Officer, Philipp Schindler, pointed to the growing volume of AI Mode queries, which make less money than a traditional search ([Archyde](https://www.archyde.com/alphabet-shares-drop-12-6-percent-as-conversational-search-pressures-ad-revenue/)). In other words, Google's own AI is eating into its traditional ads business, while it expects to spend $195bn to $205bn on capital expenditure this year, with more to come in 2027.

Alphabet is a quality company by the screen's measures, and IWFQ holds it, so this hurt my portfolio too. But it held Alphabet at 3.13% against 5.55% in the S&P 500 in the middle of October, so the hit was smaller. That's the whole point of a smaller dose; a quality screen won't spot every AI disappointment, but it limits how much rides on any one of them.

## If the AI Boom Turns to Bust

If AI were to implode, I would still expect a drawdown. I hold a significant tech weighting, but the companies are "quality", so I'd expect a less significant one.

I don't think the valuation premium would hurt the way it did in 2022, either. In my view the opposite may happen. Many AI companies are speculative; investors are buying in because they believe they'll be rewarded at some point in the future. If that trade were to collapse, I'd expect a flight to defensive quality investments, which is the pattern *Quality Minus Junk* found in past crises.

That's an expectation, not a guarantee. 2018 shows a softer landing rather than immunity, and 2022 shows quality can fall harder when the shock is rising rates rather than a bubble bursting. The screen also has blind spots. Meta issued a $30bn bond in October 2025, the largest high grade deal on record outside of mergers and acquisitions, and has a further ~$27bn of financing held off its balance sheet for its Hyperion data centre ([Silicon Analysts](https://siliconanalysts.com/analysis/hyperscaler-ai-capex-depreciation-wall-2026)), yet it was 4.35% of IWFQ against 2.50% of the S&P 500 in the middle of October. Because the screen uses reported accounts and only rebalances twice a year, it lags new borrowing.

## The Trade Offs

The most obvious one is that it lags speculative rallies, as it did in 2024 and 2025. It's still a 100% equity portfolio, though, and those years are specific examples; since launch it has kept pace with the MSCI World overall, and it was comfortably ahead until the AI rally of 2024 and 2025. Given I don't believe in the speculation, I'm happy to have a brief period of underperformance here.

Quality is also expensive. The index trades at 6.7 times book value against 4.1 for the MSCI World, and an index can't avoid overpaying the way a stock picker might. It doesn't protect you in every crash, as 2022 showed, and it's still concentrated, with the top ten holdings making up 37% of IWFQ against 39% of the S&P 500. It costs more than a plain tracker, at around 0.25% a year against less than 0.1%. And for a UK investor there's currency risk, since around three quarters of it is in US companies priced in dollars.

## What Would Make Me Sell?

I would sell if its methodology significantly deviated from what I've described above.

## The Bottom Line

I think the AI boom makes a quality screen more useful, not less, because the screen tilts the portfolio towards companies that can afford the AI race and drops several of those borrowing heavily or relying on speculation to keep up (though, as Meta shows, not all of them). If AI pays off, I still benefit through the likes of Microsoft, Nvidia and the makers of chip equipment; if it doesn't, I'd expect a drawdown, but a less significant one than the market's.

All figures accurate as of October 2026.

### Sources

- [MSCI World Sector Neutral Quality Index factsheet](https://www.msci.com/documents/10199/255599/msci-world-sector-neutral-quality-index-usd-net.pdf) · [MSCI Quality Indexes methodology (May 2022)](https://www.msci.com/eqb/methodology/meth_docs/MSCI_Quality_Indexes_Methodology_May2022.pdf) · [latest methodology](https://www.msci.com/indexes/documents/methodology/2_MSCI_Quality_Indexes_Methodology_20250520.pdf)
- [Asness, Frazzini & Pedersen, *Quality Minus Junk*](https://papers.ssrn.com/abstract=2312432)
- [iShares IWFQ](https://www.ishares.com/uk/individual/en/products/270054/) · [iShares IWFQ holdings file](https://www.blackrock.com/uk/individual/products/270054/ishares-msci-world-quality-factor-ucits-etf/1472631233320.ajax?fileType=csv&fileName=IWQU_holdings&dataType=fund) · [iShares CSPX](https://www.ishares.com/uk/individual/en/products/253743/)
- [AJ Bell: Fundsmith Equity](https://www.ajbell.co.uk/market-research/FUND:B41YBW7) · [AJ Bell: fifth year of underperformance](https://www.ajbell.co.uk/group/news/fundsmith-underperforms-fifth-calendar-year-row) · [Campaign for a Million: Trading 212 review](https://www.campaignforamillion.com/post/trading-212-review-2026-free-isa-free-sipp-one-fee-one-big-exclusion)
- [State Street, Mind on the Market, 20 July 2026](https://www.ssga.com/us/en/institutional/insights/mind-on-the-market-20-july-2026) · [PlanSponsor: Vanguard back-test study](https://www.plansponsor.com/vanguard-principal-advises-against-rearview-mirror-investing/)
- [MLQ / Reuters](https://mlq.ai/news/hyperscaler-bond-issuance-reaches-about-220-billion-as-ai-financing-costs-rise/) · [CNBC](https://www.cnbc.com/2026/02/23/big-techs-ai-bond-binge-shatters-unspoken-contract-with-investors.html) · [Silicon Analysts](https://siliconanalysts.com/analysis/hyperscaler-ai-capex-depreciation-wall-2026)
- [Oracle 8-K](https://www.sec.gov/Archives/edgar/data/0001341439/000119312526265848/orcl-ex99_1.htm) · [TIKR (Oracle)](https://www.tikr.com/blog/oracle-courts-apollo-and-goldman-for-ai-chip-financing-as-debt-tops-169-billion) · [TheStreet](https://www.thestreet.com/investing/stocks/orcl-oracle-stock-junk-bond-bankruptcy-fears-warning-investors)
- [Eulerpool (Broadcom)](https://eulerpool.com/stock/Broadcom-Stock-US11135F1012/netdebt)
- [Alphabet Q3 2026 results](https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000080/googexhibit991q32026.htm) · [Archyde](https://www.archyde.com/alphabet-shares-drop-12-6-percent-as-conversational-search-pressures-ad-revenue/) · [Bloomberg](https://www.bloomberg.com/news/articles/2026-10-28/alphabet-reports-disappointing-revenue-income-shares-drop)
