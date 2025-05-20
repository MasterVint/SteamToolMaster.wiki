SteamToolMaster is a program made to be useful to trading whilst remaining generally lightweight. These are the functions provided by the standard distribution.

### SetKey
Sets the programs current metal key price
```
>stmtool setkey
Current Key price is 69.55 Refined
set key: 70.11

New key price is 70.11 Refined
```

### TradePrice
Calculate the cost of multiple different items denoted in keys and metal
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
calculate the cost of crafting a kit from a specialized/professional killstreak fabricator
```
>stmtool kitmaker
Current Key price is 70.11 Refined
Enter the fabricator inputs in the file, example provided.
Press enter when you've pasted the input and saved Kitmaker_input.txt

//// Total Crafting Cost ////
1 keys, 48 Refined,
1.68 keys
```

### EditAlias
Edit the aliases used by the program. <br>
Q: What is an Alias? <br>
A: Let's explain with an example: trp, trade and price is shown under "TradePrice" here, which means that calling "stmtool trp", "stmtool trade" or "stmtool price" all trigger the function TradePrice, just like "stmtool tradeprice" would.
```
>stmtool editalias
Functions and their respective aliases:
1. TradePrice
    1.1 trp
    1.2 trade
    1.3 price
2. KitMaker
    2.1 ktm
    2.2 kit
3. SetKey
    3.1 key
    3.2 set
4. EditAlias
    4.1 ali
    4.2 edit

// Either Add, Remove or Edit an alias //
// Example: add 1
// Example: remove 1.1
// Example: edit 1.1
add 1 pris
Added "pris" as an alias for "TradePrice"
```