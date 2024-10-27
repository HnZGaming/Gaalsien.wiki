
# Ship Sale Mod

Ship Sale Mod allows players to sell and buy ships.

* [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3355403868)
* [GitHub](https://github.com/HnZGaming/ShipSaleMod)

This is HNZ's original mod, although likely implemented elsewhere million times.

## Goal

- Players can sell/buy ships.
- No admins or middlemen required.
- Buyers need to be on site with the ship.

## Workflow

### Selling

1. Look at a ship.
2. Type: `/shipsale sell <price>` to register a price to the ship.

### Buying

1. Look at a ship.
2. Type: `/shipsale view` to read the price tag.
3. Type: `/shipsale buy` to buy the ship.
4. Receive the ship with full ownership.

## Commands

|Command|Description|
|:--|:--|
|`/shipsale sell [price]`|Registers a ship for sale.|
|`/shipsale buy`|Buys a ship at the registered price.|
|`/shipsale view`|Reads the price of a ship.|
|`/shipsale cancel`|Unregisters a ship from sale.|

## Errors

|Command|Message|Description|
|:--|:--|:--|
|`sell`|`Invalid Format for price`||
|`sell`, `buy`, `view`, `cancel`|`Grid not found in visible range`||
|`sell`, `buy`, `view`, `cancel`|`Grid not found`|Replication error|
|`buy`|`Player not found`|Replication error|
|`buy`|`Player account not found`|Replication error|
|`sell`, `cancel`|`Grid not yours`||
|`buy`, `view`|`Grid not on sale`||
|`buy`|`Your own grid`||
|`buy`|`Unowned grid`||
|`buy`|`Insufficient balance`|You're broke!|
