# Covarvo

We build software for people who research stocks and manage their own portfolios. In Covarvo, you can open a company’s financials, see where it ranks against its peers, and try a change in a paper portfolio before putting money behind it.

Our portfolio strategy, **Covox L Max**, looks for companies with price momentum, profits backed by operating cash flow, and a strong balance sheet. By default, it selects five companies. The app shows what you already own, what the strategy would buy or sell, and how much cash you’d have left.

### How often is it worth trading?

We tested two review schedules for an experimental intraday strategy over the same 22 trading sessions. With trading costs set to zero, checking positions every 30 minutes produced a smaller loss than checking every two hours. Charging just five cents per $100 bought or sold reversed the result. The faster schedule lost 8.97% over the period. The slower one lost 6.44%.

![Historical simulation comparing portfolio returns at three trading costs. At zero cost the 30-minute and two-hour schedules returned −2.03% and −3.60%. At 0.05% per side they returned −8.97% and −6.44%, and at 0.10% they returned −15.42% and −9.21%.](https://raw.githubusercontent.com/Covarvo/.github/main/profile/images/review-frequency.png)
