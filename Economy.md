You can display the list of store blocks and item offers/orders in the whole world.

Git repo: https://github.com/ryo0ka/TorchTradeBlocks

![image](https://user-images.githubusercontent.com/5270319/165592841-bd15ae59-6d3b-4f47-b1c8-e4200c892bd4.png)

## Installation

Write the command in the panel block's **custom data**.

To see all "offers",

```
!stores -t Offer
```

To see all "orders",

```
!stores -t Order
```

![image](https://user-images.githubusercontent.com/5270319/165592028-43a86345-da8a-4b0b-8065-ea34f7faad2c.png)
![image](https://user-images.githubusercontent.com/5270319/165592377-733e6e23-17a4-43b7-a380-64412c9b05df.png)

Place your own store block to show your offers/orders to other players.

## Advanced Setup

|Option|Option (Full)|Type|Required|Example|Description|
|---|---|---|---|---|---|
|`-t`|`-type`|`Offer` or `Order`|o|`-t Offer`|Show either offers or orders.|
|`-l`|`-lines`|Number|x|`-l 10`|Limit the number of lines & auto-scroll the overflow.|
|`-d`|`-debug`|`true` or `false`|x|`-d true`|Show debug info.|
|`-i`|`-included`|List of player names|x|`-i "ryo" "baba booey"`|Show offers/orders from specific players only|
|`-e`|`-excluded`|List of player names|x|`-e "ryo" "baba booey"`|Don't show offers/orders from specific players|

Example: `!stores -t Offer -e ryo "baba booey" -l 12`

## Commands

Type following commands in the **game chat**.

|Command|Description|
|---|---|
|`!stores commands`|Show available commands|
|`!stores help`|Show the help page|
|`!stores items`|Show all offers/orders in the world|