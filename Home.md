# Bollinger Bands trading strategy for Bitcoin

## What are the Bollinger bands?
Bollinger's bands are a way of capping the price between two bands, in this case we are using an upper band and a lower one.

<p align="center">
  <img src="https://user-images.githubusercontent.com/105873794/169353516-c11add2f-f5ba-490c-8900-39da480cecee.png" alt="boll"/>
</p>

In this case the upper band is the orange, the lower one is the blue and the green line represents the actual price of bitcoin.
To calculate them we are using a time interval and a standard deviation, the base price used for this calculation is the typical price **((High + Low + Close)/3)**.


## How the strategy works?

The objective of the strategy is to buy stocks when the price value crosses the lower band, when it crosses again is the moment to buy a stock.
For selling it, we go through the same process, but in this case we wait for the price value to cross the upper band twice.
In this picture I show how the algorithm works, showing the buys in red and sells in blue.

<p align="center">
  <img src="https://user-images.githubusercontent.com/105873794/169574839-6da9ff66-3dd6-437b-8c3f-daf693ca559d.png" alt="boll buys and sells"/>
</p>

## Benefits

In this case I simulate the usage of this strategy in a timeline of one year, in this case I'm not taking in consideration the taxes of the exchange used for the trades. The benefits obtained were the next ones:

<p align="center">
  <img src="https://user-images.githubusercontent.com/105873794/169576744-a9d92956-678e-42af-9fbd-1afe1764c94a.png" alt="Benefits"/>
</p>

As we can see, the winning rate of this algorithm is pretty decent without taking in consideration the taxes. Is a **win rate of 134.9%**.

Now I am going to show the results obtained for investing $500 in the same time-lapse and taking in consideration the taxes from binance, approximately $0.40 the equivalent to 0.001BNB, the binance coin.

<p align="center">
  <img src="https://user-images.githubusercontent.com/105873794/169578008-a11c0c25-0982-4f16-a588-61f8847f0159.png" alt="Benefits taxes"/>
</p>

In this case the **win rate was of 123.8%** a little smaller because of the taxes.

We need to be very careful about taxes because the less we invest the more they affects us, in this case we simulate a inversion of 100$ through the same course and with the same taxes:

<p align="center">
  <img src="https://user-images.githubusercontent.com/105873794/169579641-ecf18839-27ac-41bb-9cc2-445e5f97b796.png" alt="Benefits taxes 2"/>
</p>



The results were much lower, having a **win rate of 79.4%**.

## Conclusions
The benefits of using this algorithm seems pretty decent, more or less like every paid trading bot out there. And one more important thing:
**USE IT AT YOUR OWN RISK, I WOULD NOT ASSUME ANY RESPONSIBILITIES.**


