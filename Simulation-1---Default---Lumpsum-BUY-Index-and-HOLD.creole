
This simulation converts actual trades history into simulated scenario where the user instead purchases a benchmark index as a lumpsum and continues to hold till date.

Actual trades:

| **Buy / Sell** | **Date** |**Symbol** | **Amount (Price of the day x Qty) **|
| Buy| 01-Jan-22 |Apple | $1000 |
| Buy| 15-Jan-22 |Microsoft | $3000 |
| Sell| 15-Mar-23 |Apple | $1500 |
| Buy | 15-Apr-23 |Tesla| $1000 |
| Sell | 15-June-23 |Microsoft| $1000 |

Simulated trade:
| **Buy / Sell** | **Date** |**Symbol** | **Amount (Price of the day x Qty) **|
| Buy| 01-Jan-22 |Index | $4000 |

> Note that, $4000 is 'Net investment' amount from above trading activity. Investor was required to have $4000 available in cash for above trades - regardless of the fact that not all money was invested for entire duration. Fees and taxes are excluded for simplicity, as they also get applied on Index trade. 

In effect, this simulation will mimic a scenario where the investor opted for buying Index ETF as lumpsum and holding it without trading. 