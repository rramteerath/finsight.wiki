Current accepted date periods... all, ytd, qtd, mtd.

1. Calculating returns for period "all" is simply based on all transactions in the system and all dates.
2. For all other periods...  
    a. Calculate start and end dates for specified periods.  
    b. If transaction dates fall before the start date, get the price of the item on the start date. Note that the start date may not be a trading day so get the price on the next trading day.  
    c. Get the price on the last trading day within the date period i.e. less than the end date.  
    d. Performance is based on the difference in prices calculated in #b and #c times the quantity.  
    e. Any sell orders would have been removed from the relevant lot and should not exist to affect the calculation quantity.

TODO:  
1. Provide an option to include dividends as part of part of the gain/loss calculation or as a fully separate transaction.  
2. Ability to take tax considerations into account for reinvested dividends, distributions. More longer term todo. 
