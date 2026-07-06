# Connecticut bettors have wagered $8.7 billion online since 2021, but the state keeps way less than you might think

By Lucas Zabaneh

Since online sports betting became legal in Connecticut in October 2021, people in the state have placed about $8.7 billion in bets across the three licensed operators. What surprised me when I dug into the data is how little of that money actually sticks anywhere. Most of it goes right back out as winnings. The operators kept about $724 million in gross gaming revenue, and the state's share over almost five years is $99.6 million. The data also shows something interesting happening under the surface: people aren't really betting more than they were two years ago, but the sportsbooks are keeping more of every dollar that gets bet.

## The dataset

The dataset is called "Selected Online Sport Wagering Data" and it's published by the State of Connecticut on their open data portal, data.ct.gov. I found it through data.gov. The numbers come from monthly filings that the three licensed operators have to submit to the Connecticut Department of Consumer Protection. This is required under Public Act 21-23, the 2021 law that legalized online sports betting in the state. Each row in the dataset is one operator's totals for one month: how much was wagered, how much bettors won back, gross gaming revenue, and the payment owed to the state (13.75 percent of gross gaming revenue).

Is it trustworthy? It's an official government dataset, which is a good start, but that doesn't automatically make it perfect. The numbers are self-reported by the operators, and they obviously have a financial stake in them. The footnotes on the dataset page show this isn't just a hypothetical concern. Operators have amended their filings at least three times, including a DraftKings correction in December 2025 and a Mohegan Digital correction in 2024 that they blamed on "data latency issues." It's also worth remembering why the state publishes this data at all: they collect taxes on it. That's a reason to trust the payment numbers, but it also means the dataset only tracks money. It tells you nothing about who is betting or how often.

One confusing thing I had to figure out is that the operators are listed under corporate names, not the brands people actually know. MPI Master Wagering License CT, LLC is the Mashantucket Pequot Tribe's license, and DraftKings runs it. Mohegan Digital, LLC is the Mohegan Tribe's license, and FanDuel runs it. CT Lottery Corp ran PlaySugarHouse before switching to Fanatics in 2023. I added a "Brand" column to my sheet so the pivot tables would be readable.

## Data analysis

I imported the CSV into Google Sheets. I kept one untouched tab called Raw_data and made a copy called Clean_data where I did all my work. For cleaning, I renamed the headers that had footnote numbers in them, added the Brand column using an IFS formula, and made sure the Month Ending column was formatted as actual dates. Then I built three pivot tables.

**Pivot 1: totals by brand.** FanDuel and DraftKings are basically tied on total wagers ($3.79 billion vs $3.71 billion), and the CT Lottery platform is a distant third at $1.25 billion. But here's what I found interesting: FanDuel earned $345.6 million in gross gaming revenue while DraftKings earned $290.8 million. Same amount of betting, about $55 million more in profit.

**Pivot 2: totals by fiscal year.** Payments to the state have grown every single year: $7.8 million in 2021/22, then $16.7 million, $21.2 million, $26.4 million, and $27.4 million so far in 2025/26. The 2025/26 number stood out to me because it already passed the full prior year with a month still left in the fiscal year, even though total wagers barely grew at all ($2.18 billion to $2.19 billion). So the growth in state revenue isn't coming from more betting. It's coming from operators keeping more of each dollar.

**Pivot 3: monthly wagers by brand.** DraftKings was on top when the market launched, but FanDuel passed it by mid-2022 and has mostly stayed in the lead since. The monthly numbers also show a really clear seasonal pattern that follows the NFL calendar. Betting spikes every fall and winter and drops hard every summer.

The reason for FanDuel's profit edge is something called hold percentage, which is the share of every dollar wagered that the book keeps. Across the whole period, FanDuel kept 9.1 percent of every dollar bet, compared to 7.8 percent for DraftKings and 7.0 percent for the Lottery platform. FanDuel pushes parlays harder than anyone, and parlays have worse odds for bettors and better margins for the book.

My Google Sheet with the raw data, cleaning, and pivot tables: [My Google Sheet (view-only)](https://docs.google.com/spreadsheets/d/1q9xUxFsULYd-Hv-FhcBX4PeEVShkjh8EUVOSChLaCLY/edit?usp=sharing)

## Charts

![Line chart of monthly online sports wagers by operator in Connecticut, October 2021 through May 2026. FanDuel overtakes DraftKings in mid-2022, and totals spike each NFL season.](chart1_monthly_wagers.png)

*FanDuel overtook DraftKings in Connecticut's online betting race. Monthly online sports wagers by operator, Oct. 2021 - May 2026. Source: Connecticut Department of Consumer Protection via data.ct.gov.*

![Column chart comparing total gross gaming revenue by operator. FanDuel leads with $345.6 million, DraftKings follows with $290.8 million, and the CT Lottery platform trails at $87.8 million.](chart2_revenue_by_brand.png)

*FanDuel keeps more of every dollar bet in Connecticut. Total gross gaming revenue by operator, Oct. 2021 - May 2026. Source: Connecticut Department of Consumer Protection via data.ct.gov.*

I used a line chart for the first finding because it shows change over time, and a column chart for the second because it compares amounts across categories.

## Methods and limitations

- The dataset covers October 2021 through May 2026. It has 168 rows, one per operator per month, and there were no missing values in the numeric columns.
- Fiscal year 2025/26 isn't finished yet (Connecticut's fiscal year ends June 30), so any comparison involving it understates the final total.
- October 2021 was a partial month. The market launched on October 12, so the first data point is lower than a normal full month would be.
- The numbers are self-reported by operators and have been amended at least three times according to the dataset's own footnotes. The published data reflects the corrected amounts.
- Dollar figures are not adjusted for inflation, so some of the growth from 2021 to 2026 is just prices rising in general.
- This data only covers online betting. In-person sports betting at the casinos is reported separately, so this undercounts total sports betting in Connecticut.

## Final summary

The biggest takeaway from this data is that Connecticut's sports betting market has settled down. Betting volume has flattened out around $2.2 billion a year, and the growth in state revenue now comes from the operators holding more of each dollar. In plain terms, that means bettors as a group are losing a bigger share of what they wager than in the early years. A headline about record state revenue is also a headline about record bettor losses, and I think any story about this data has to say that.

The main ethical concern is what this dataset leaves out. It counts dollars, not people. There's nothing in it about problem gambling, and nothing about who is actually doing the betting. The $99.6 million the state has collected came out of somebody's pocket, and this dataset can't tell us whose. Since these are betting apps on people's phones, some of that money is coming from people who can't afford to lose it, and celebrating the state revenue without mentioning that would be misleading.

If I kept reporting this story, I would want to ask the Department of Consumer Protection how these filings get checked, look for data on calls to Connecticut's problem gambling helpline over the same time period, and talk to people who actually bet on these apps. It would also be worth comparing Connecticut to neighboring states like New York and Massachusetts to see if its tax rate and hold percentages are normal or not.

## Sources

- Dataset: [Selected Online Sport Wagering Data, data.ct.gov](https://catalog.data.gov/dataset/selected-online-sport-wagering-data)
- Publisher: Connecticut Department of Consumer Protection, under Public Act 21-23
- Analysis: [My Google Sheet (view-only)](https://docs.google.com/spreadsheets/d/1q9xUxFsULYd-Hv-FhcBX4PeEVShkjh8EUVOSChLaCLY/edit?usp=sharing)
