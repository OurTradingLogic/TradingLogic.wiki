# Trends
1. Up
2. Down
3. Sideways

Method for Trend Identification:
`getMarketTrendLine` in PeekHighLow.py

***

```
from datetime import datetime, timedelta
import Helper.StockList as slist
import Enum.CommonEnum as enum
import Utility.YahooAPI as yapi
import pandas as pd
import Finder.Indicators as tools
import Finder.PeekHighLow as peekHighLow

startdate = datetime.now() - timedelta(365*8) - timedelta(20)
enddate = datetime.now() - timedelta(1)
stockList = slist.StockList(enum.ExportFrom.GSHEET, False).get()
if len(stockList) > 0:
    yahooAPI1 = yapi.YahooAPI(stockList)
    indicator = tools.Indicator()
    dailyData = yahooAPI1.history_data(start=startdate, end=enddate, interval="1d").GetResult()
    marketTrend = enum.Trend.NONE
    for stockname, data in dailyData.items():
        df = pd.DataFrame.from_dict(data)              
        if df['close'].isnull().all():
            continue
        indicator.loadBasic(df)
        peekHL = peekHighLow.PeekHighLow(df)
        latestprice = df['close'][len(df)-1]
        checkContinueTrendCnt = 2
        marketTrend = peekHL.getMarketTrendLine(checkContinueTrendCnt)
```
![image](https://github.com/OurTradingLogic/TradingLogic/assets/85826724/b14e4123-7767-479c-a944-4bf26b6234f7)


![image](https://github.com/OurTradingLogic/TradingLogic/assets/85826724/9d4fa432-2565-48b8-b8f7-8c365ee361a1)


***
