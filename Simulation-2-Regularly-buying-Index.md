
This simulation converts actual trades history into simulated scenario where the user purchases the benchmark index in regular, equal installments and continues to hold till date.

Actual trades of net investment $4000:

| **Buy / Sell** | **Date** |**Symbol** | **Amount (Price of the day x Qty) **|
| Buy| 01-Jan-22 |Apple | $1000 |
| Buy| 15-Jan-22 |Microsoft | $3000 |
| Sell| 15-Mar-23 |Apple | $1500 |
| Buy | 15-Apr-23 |Tesla| $1000 |
| Sell | 18-June-23 |Microsoft| $1000 |

Simulated trade:
| **Buy / Sell** | **Date** |**Symbol** | **Amount (Price of the day x Qty) **|
| Buy| 01-Jan-22 (T) |Index | $800 |
| Buy| T+133 days |Index | $800 |
| Buy| T+266 days |Index | $800 |
| Buy| T+399 days |Index | $800 |
| Buy| T+533 days |Index | $800 |

> Note that, $4000 is 'Net investment' amount from above trading activity. Investor was required to have $4000 available in cash for above trades - regardless of the fact that not all money was invested for entire duration. As the user has done 5 trades, we equally divide $4000 in 5 parts of $800. As the trading span is 533 days (from 1-Jan-22 to 18-June-23), this duration too is divided in 5 equal time segments. 

In effect, this simulation will mimic a scenario where the investor opted for regularly buying Index ETF in equal amounts, with same trading frequency. 