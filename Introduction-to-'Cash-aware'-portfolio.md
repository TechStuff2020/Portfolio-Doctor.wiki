Let's take an example of a fictional investor, John, with the following trades.

1. He starts slow with USD 200 purchase
2. Seeing some growth in his stocks, he then makes another additional purchase of USD 200
3. Surely enough, the luck doesn't last long and the market starts to correct. He then sells off USD 300 worth of his stocks
4. Getting accustomed to the market swings, he then makes a bold purchase of USD 400

![image](https://github.com/picaYmica/Portfolio-Doctor/assets/20066864/723a27dd-5e04-488a-9966-1070dec58068)

His broker can easily keep him updated of how his stocks portfolio did, as shown in green line above. 

However, a portfolio doctor would first consider his **net investment** in equities portfolio. Within the scope of above portfolio, John did a net investment of USD 500. For the first two trades of USD 200, he had to bring in USD 400. For the final purchase of USD 400, he already had Cash of USD 300 from previous sale, so he only had to invest an additional USD 100.

> As conceptually, our method considers Cash as a part of the portfolio, any purchase of equities is funded from an 'equities budget' amount which the investor has allocated to equities. 

Thus, the correct value of portfolio (total of cash and equities) hovers around USD 500 as shown below in purple line. Any gains / losses should therefore be benchmarked against USD 500 investment. For simplicity, in below example, Cash is assumed to remain idle - not earning any interest. Therefore all variation in value is due to market price changes in equities.

![image](https://github.com/picaYmica/Portfolio-Doctor/assets/20066864/81b58963-9d06-43c3-8b5d-5f454991bd86)

Further extending above concept, 
* any uninvested Cash would also earn small (albeit non-zero) interest 
* trades would have trading costs/fees which impact the net investment, as more funds will be required to purchase, for example, USD 200 worth of stocks
* investor may be subject to capital gains tax, which cuts into the generated cash from SELL trades

With above factors duly incorporated in portfolio calculation, benchmarking against an index is now more accurate than simple TWR returns. A benchmark could be -

* Lumpsum all-in: where John instead invests USD 500 upfront in a benchmark index
* Regular periodic purchase: to mitigate market timing, John would do 4 equal trades of USD 125 (total USD 500) in the set timeframe. Number of trades in benchmarking (4) is kept same as his actual number of trades, however, the amounts and time-frames are equally spaced to avoid market timing. The time frame is between his first and last trade. 

## Limitation

In a scenario below, a large investment, e.g. USD 100,000 is done at a later stage of trading duration. "Cash-aware" method will assume that these funds were available since the beginning, and consider it as cash component of the overall portfolio.

![image](https://github.com/picaYmica/Portfolio-Doctor/assets/20066864/39c918d1-86a7-4475-a11b-9801520a6646)

Conceptually, it can still be argued that it is a fair assumption. In the context of wealth profile of any investor, certain amount is budgeted (or, allocated) for equities. Barring an unlikely scenario of a windfall of lottery, it is fair to assume, John has always been comfortable with holding USD 100,000 in stocks since the beginning. He simply did not choose to do so - in the context of this portfolio. This USD 100,000 costs his in terms of opportunity cost of keeping this cash idle. 