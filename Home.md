SteamToolMaster is a program made to be useful to trading whilst remaining generally lightweight.
# Core Functions

### SetKey
Sets the programs current metal key price
```
>stmtool setkey
Current Key price is 69.55 Refined
set key: 70.11

New key price is 70.11 Refined
```

### TradePrice
Calculate the cost of multiple different items denoted in keys and refined
```
>stmtool tradeprice
Current Key price is 70.11 Refined
How many different items ? 1

//// Item 1 ////
How many items ? 20
How many keys ? 1
How many refined ? 16
How many reclaimed ? 2
How many scrap ? 2
How many weapons ? 0

//// Total Cost ////
Keys: 24
Refined: 57
Reclaimed: 1
```

### Kitmaker
```
>stmtool kitmaker
Current Key price is 70.11 Refined
Enter the fabricator inputs in the file, example provided.
Press enter when you've pasted the input and saved Kitmaker_input.txt

//// Total Crafting Cost ////
1 keys, 48 Refined,
1.68 keys
```