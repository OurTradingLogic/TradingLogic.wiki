**Logic for Export Buy/Sell signal based on Support and Resistance with Peek High/Low:**
 
Buy Signal: If latest SRLevel is Support, then check latest price is greater than support high price. 

Sell Signal: If latest SRLevel is Resistance, then check latest price is lesser than resistance low price. 

**Logic for Export Buy/Sell signal based on Standard Deviation 20  with Peek High/Low:**
 
Buy Signal: If latest price is greater than SMA20, then check last peek high price is less than SMA20 on that time. 

Sell Signal: If latest price is smaller than SMA20, then check last peek low price is greater than SMA20 on that time. 