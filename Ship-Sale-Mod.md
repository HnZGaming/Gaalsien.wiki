
# Ship Sale Mod

Ship Sale Mod allows players to sell and buy ships.

* [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3355403868)
* [GitHub](https://github.com/HnZGaming/ShipSaleMod)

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
|`sell`|`Invalid Format for price`|Price must be a positive integral number.|
|`sell`, `buy`, `view`, `cancel`|`Grid not found in visible range`|No grid in the line of sight.|
|`sell`, `buy`, `view`, `cancel`|`Grid not found`|Replication error.|
|`buy`|`Player not found`|Replication error.|
|`buy`|`Player account not found`|Replication error.|
|`sell`, `cancel`|`Grid not yours`|Can't sell ships of other players.|
|`buy`, `view`|`Grid not on sale`|Can only buy ships on sale.|
|`buy`|`Your own grid`|Can't buy your own ships.|
|`buy`|`Unowned grid`|Can't buy unowned ships.|
|`buy`|`Insufficient balance`|You're broke!|
