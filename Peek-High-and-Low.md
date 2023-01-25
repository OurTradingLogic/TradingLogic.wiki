**Finding high and low price** [PeekHighLow](https://github.com/OurTradingLogic/TradingLogic/blob/master/Finder/PeekHighLow.py)

PeekHighLow helps to find Trend, Support/Resistance.

![PeekHighLowSRPoints](https://user-images.githubusercontent.com/85826724/212583783-fe8825bf-6e36-4bdc-bbb1-00b6342bbcb3.jpg)

Additional methods:
> getPeekHighLowWithSRPoints()
> firstSupportPrice()
> firstResitencePrice()
> highestHitResistenceLevelPrice()
> highestHitSupportLevelPrice()
> highestPrice()
> lowestPrice()
> lastRsesitencePrice()
> lastSupportPrice()

***

**Logic for Export Buy/Sell signal based on Support and Resistance with Peek High/Low:**
 
Buy Signal: If latest SRLevel is Support, then check latest price is greater than support high price. 

Sell Signal: If latest SRLevel is Resistance, then check latest price is lesser than resistance low price. 