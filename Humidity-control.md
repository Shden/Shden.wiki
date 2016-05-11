# Humidity control 

* [View a sample dataset](https://github.com/Shden/Shden/tree/master/doc/ventilation/humidity-3-days.csv) of humidity data
* and [look at corresponding graph](https://github.com/Shden/Shden/tree/master/doc/ventilation/humidity-EMA.pdf) with EMA averages as per R code sample below

## R code
    plot(head(h, 800), type="l")
    lines(EMA(head(h, 800), 25) + 3, col="blue")
    lines(EMA(head(h, 800), 25) + 5, col="blue")

where EMA stands for of course Exponential Moving Average.