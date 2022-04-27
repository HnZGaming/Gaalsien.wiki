## Panel Extension

We have a system that collects all player stores in the world and sends out the listings to everyone's LCD panels.

* Data is synchronized across sectors. You'll see the Earth server's stores from the Space server's panels.
* NPC store blocks will not be listed.
* You'll still need to get to the store block in order to do the trading.
* Panels won't show you the exact location of the store (for obvious reason) so you'll probably need to coordinate with the owner first.
* Future development will make it even easier to trade.

![image](https://user-images.githubusercontent.com/5270319/165592841-bd15ae59-6d3b-4f47-b1c8-e4200c892bd4.png)

## How to set up LCD panels

Write the command in the custom data.

To see all "offers",

```
!stores -t Offer
```

To see all "orders",

```
!stores -t Order
```

* System will read the custom data and figure out an appropriate display text.
* It may take some time to load up the data.

![image](https://user-images.githubusercontent.com/5270319/165592028-43a86345-da8a-4b0b-8065-ea34f7faad2c.png)
![image](https://user-images.githubusercontent.com/5270319/165592377-733e6e23-17a4-43b7-a380-64412c9b05df.png)

## How to set up store blocks

Just place a store block and add offers/orders.