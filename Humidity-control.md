# Humidity control 

[[Sample humidity dataset]]

## R code
    plot(head(h, 800), type="l")
    lines(EMA(head(h, 800), 25) + 3, col="blue")
    lines(EMA(head(h, 800), 25) + 5, col="blue")

## Graph
