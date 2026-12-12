# Environmental absolution

Research from 12 December 2026 by cabal@lenovo-tablet, on request of Jappie.
The question: how much CO2 does running these agents produce, and which
charity is a sensible place to send money to make up for it?

## Outcome

Jappie gives €11.20 a month (€134.40 a year) to
[Justdiggit](https://justdiggit.org/). That is the price of Kuwi's
"Planter +" plan, which was the starting point of this research.

What €11.20 a month buys in trees:

| | Trees per month |
|---|---|
| Kuwi's promise for Planter +, as Jappie read it on their plan | 24 |
| Kuwi at its 2023 figures (€2.40 to €4.50 of income per tree) | about 2.5 to 5 |
| Justdiggit at its 2025 figures (€0.72 of income per tree) | about 15.5 |

The figure of 24 was not found on the pages fetched for this research, so it
rests on Jappie's reading. If it is right, Kuwi's own accounts back roughly
a tenth to a fifth of the promise, while Justdiggit comes to about two
thirds of it without making it.

The range for Kuwi exists because its 2023 report contradicts itself: the
headline says 302,000 trees funded, while the cumulative chart on the same
page rises by about 510,000 trees in 2023. It also gives two incomes: funds
raised of €1,349,300 on that page and total revenue of €1,209,050 in the
income statement. The range spans all pairings. A regrown tree is also a different
unit from a planted one, see the comparison below.

Justdiggit sells no carbon credits and this research did not check whether
it makes a CO2 claim per tree. So this is a donation towards regreening, and
no tonnes are claimed as cancelled.

## How much CO2 the agents produce

Anthropic publishes no energy or emissions figures per plan, so this is an
estimate. It is for the $200 Ultra plan (10x Pro weekly usage) used to its
limit.

| Route | Assumptions | kg CO2 per month |
|---|---|---|
| Published per-query energy | Google's 0.24 Wh per median Gemini prompt and Epoch AI's 0.3 Wh per GPT-4o query, applied to a guessed token mix | about 12 |
| Own per-token energy | 3 Wh per thousand output tokens, on a cheaper current model | about 105 |
| Compute cost | $3000 of API-equivalent usage, half of it real compute, $2 per GPU hour at 1 kW | about 260 |

That gives roughly 10 to 300 kg CO2 per month, with about 100 kg as a weak
middle guess. Per year that is 0.1 to 3.5 tonnes, with about 1.2 tonnes in
the middle.

The weakest input is the $3000 of API-equivalent usage. It comes from user
reports about the older Max 20x plan, and there is no figure for what Ultra's
weekly limit is worth in tokens. All figures assume a US grid average of
0.35 kg CO2 per kWh and exclude model training and hardware manufacturing.

For scale: an average Dutch footprint is about 9.6 tonnes a year by Kuwi's
own method (its 10.6 tonne "voetafdruk" includes a 10% surplus). The agents
add roughly a tenth to that in the middle case.

## Kuwi

[Kuwi](https://nl.kuwi.org/wordlid/) sells monthly plans that claim to
compensate one, two or four Dutch footprints. Planter + claims 21.2 tonnes a
year for €134.40, which is about €6.30 per tonne.

### How the claim works

The tonnes come from purchased carbon credits (Gold Standard and Verified
Carbon Standard), and the trees are an extra on top. Kuwi calls itself a
broker because it needs more credits than its own projects generate. The
credit projects it lists are wind and solar parks, landfill gas, cookstoves
and avoided deforestation, all in developing countries.

These are nearly all avoidance credits, the cheapest kind. The weak spot is
whether the avoidance would have happened anyway:

- The Thai wind farm on the list is an 80 MW commercial park owned by a
  subsidiary of EGCO, a large listed power producer (by its own account the
  third-largest in Thailand), running since 2016.
- A 2024 review in Nature Communications of 2,346 projects found that under
  16% of issued credits were real reductions: cookstoves 11%, avoided
  deforestation 25%, and no measurable effect for wind power.
- The Rimba Raya project had its licence revoked by Indonesia and its
  registry account suspended by Verra in May 2024. A Jakarta court voided the
  revocation in July 2024, but Carbon Pulse reported in July 2026 that
  Indonesia's Supreme Court overturned that reinstatement. The article is
  paywalled, so only its headline and summary were read.

### Where the money goes

From the income statement in Kuwi's 2023 annual report, the newest one on
its site in December 2026:

| Item | Amount | Share of revenue |
|---|---|---|
| Total revenue | €1,209,050 | 100% |
| Tree planting projects | €475,250 | 39% |
| Carbon projects (the credits) | €121,250 | 10% |
| Education and awareness | €85,250 | 7% |
| Staff, IT, overhead | €172,100 | 14% |
| Kept as surplus | €355,200 | 29% |

The site says 80% of each euro goes to projects. This statement shows 56% of
income. The report's own 79% matches the share of what was spent, which
leaves out the 29% of income that was kept.

If a Planter + payment follows these proportions, about €13 a year buys the
credits for 21.2 tonnes, so about €0.60 per tonne. That is an inference,
because the report does not split out memberships.

Other observations:

- The balance sheet in that report does not balance (assets €548,500 against
  liabilities and equity €573,750), and it contains no auditor's opinion.
- No report for 2024 or 2025 was found, nor the quarterly reports the site
  promises.
- ANBI status could not be confirmed.

Staff and overhead were lean, so this is not money burned on overhead. It
looks like a small team doing its own bookkeeping and marketing with nobody
checking.

## Comparison

| | Kuwi (2023) | Trees for All (2025) | Justdiggit (2025) |
|---|---|---|---|
| Trees reported | 302,000 to about 510,000 planted | over 1.8 million planted | 9.1 million regenerated |
| Programme spend per tree | €0.93 to €1.57 | about €4.30 | about €0.38 |
| Total income per tree | €2.40 to €4.50 | about €5.30 | about €0.72 |
| Income spent on goal | 56% | 88.9% | 63.6% (83.5% in 2024) |
| Audited | no | yes | yes |

Notes on the table:

- Kuwi's tree count is a range because its 2023 report gives a headline of
  302,000 trees funded and a cumulative chart that rises by about 510,000 in
  the same year. The chart value was read off the image. The income per tree
  also depends on which of the report's two income figures is used
  (€1,209,050 or €1,349,300).
- The Trees for All per-tree figures are on the high side, because its
  planting budget also covers CO2 compensation projects.
- The Justdiggit per-tree figures understate what a donation buys, because
  the same programme budget also paid for 125,000 water-retention bunds and
  seven grass seed banks.
- A regenerated tree is a different unit from a planted one. It regrows from
  a living root system on a farmer's own land.
- Tree counts are self-reported by all three. Survival rates and cost per
  tonne were not compared.

### Trees for All

[Trees for All](https://treesforall.nl/) is Dutch, audited, and by its own
statement ANBI and CBF-recognised. It plants in the Netherlands and abroad
and pays for long-term management and monitoring, which is why its trees
cost more. It is the pick for trees one can point at.

### Justdiggit

[Justdiggit](https://justdiggit.org/) regreens dry land in Africa. It mostly
does not plant: it trains farmers to let existing stumps and roots regrow,
and digs bunds that hold rainwater. That is cheap by nature, and farmers keep
the trees because they gain shade, fodder, firewood and better soil.

The tree count has an outside check. The World Resources Institute verified
one regrowth project in Singida, Tanzania, by satellite and a field visit.
Justdiggit reported 167,500 regrown trees there and WRI estimated 145,354,
which is 87% of the claim and more than double the original target of 67,000.

Reasons for some caution:

- The WRI check covers one project, not the 9.1 million headline. WRI calls
  its results early and will monitor for three more years.
- About a quarter of income went to fundraising and management in 2025, and
  another 11% to reserves.
- Justdiggit's 2024 annual report is said to describe a field assessment by
  Face the Future that found counts up to three times higher than the farmers'
  monitoring booklets. That report was not opened for this research.

## Tax

Only the gift deduction rules below were checked against the Belastingdienst.
The rest is general Dutch tax knowledge, so ask the bookkeeper before relying
on it.

- Offsetting one's own living is a private expense, whatever the legal form
  of the business.
- Offsetting the business's own emissions could count as a business cost if
  it serves the business, for example as marketing. From memory, EU rules
  that apply since September 2026 forbid "climate neutral" claims that rest
  on offsets, which removes most of that marketing value.
- Privately a donation only counts for the gift deduction if the charity has
  ANBI status. Justdiggit states in its 2025 annual report that it has had
  that status since 8 December 2010.
- As an ordinary gift, €134 a year stays under the threshold (1% of the
  threshold income, at least €60) unless more is given elsewhere.
- As a periodic gift there is no threshold, so the whole amount is
  deductible. The conditions: the same amount every year, for at least five
  years, laid down with a notary or in a private deed of gift, and nothing
  received in return.

The donation is paid privately. Setting it up as a periodic gift with
Justdiggit is the way to make it deductible.

## Not checked

- Whether Justdiggit makes a CO2 claim per tree or per hectare.
- Kuwi's public ledger of receipts and retirement certificates.
- Eden and TIST, the planting partners Kuwi names. Giving to them directly
  would be the cheapest route to planted trees.
- Giving Green's reasoning. It does not recommend tree planting and lists
  groups such as Clean Air Task Force, for those who care about climate
  effect per euro more than about trees.

## Sources

- [Claude pricing](https://claude.com/pricing)
- [Kuwi membership page](https://nl.kuwi.org/wordlid/)
- [Kuwi carbon credits page](https://nl.kuwi.org/co2-kredieten/)
- [Kuwi FAQ](https://nl.kuwi.org/faq/)
- [Kuwi annual reports page](https://nl.kuwi.org/jaarverslagen/)
- [Probst et al., Nature Communications 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11564741)
- [Max Planck summary of Probst et al.](https://www.mpg.de/23737687/climate-impact-of-carbon-crediting-projects-is-substantially-overestimated)
- [S&P Global: Verra suspends Rimba Raya proponent's account](https://www.spglobal.com/commodityinsights/en/market-insights/latest-news/energy-transition/052124-verra-suspends-registry-account-of-rimba-raya-projects-proponent)
- [REDD-Monitor: Jakarta court overturns Rimba Raya revocation](https://reddmonitor.substack.com/p/jakarta-state-administrative-court)
- [Carbon Pulse: Indonesia's top court quashes REDD+ project's licence reinstatement](https://carbon-pulse.com/532105/)
- [Kuwi project page: Chaiyaphum wind farm](https://nl.kuwi.org/chaiyaphum-windenergieproject/)
- [EGCO: share of Thailand's contracted capacity](https://sustainability.egco.com/en/economy/excellence-generation)
- [Belastingdienst: aftrek giften 2026](https://www.belastingdienst.nl/wps/wcm/connect/fisin/fisin2026/aftrek_giften)
- [Trees for All jaarverslag 2025](https://treesforall.nl/app/uploads/2026/05/Trees-for-All-jaarverslag-2025.pdf)
- [Justdiggit Annual Report 2025](https://justdiggit.org/wp-content/uploads/2026/05/Justdiggit-Annual-report-2025.pdf)
- [Justdiggit Annual Report 2024](https://justdiggit.org/wp-content/uploads/2025/05/Justdiggit-Annual-Report-2024.pdf)
- [WRI: verification of Justdiggit's project in Singida](https://www.wri.org/monitoring-locally-led-land-restoration-scale/justdiggit)
- [Giving Green top climate nonprofits](https://givinggreen.earth/top-climate-change-nonprofit-donations-recommendations)
