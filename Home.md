# Simple Economy Command Reference

Simple Economy adds a virtual currency system, player-to-player transfers, an item marketplace, and a quick-sale feature based on prices set by the administration.

All commands can be entered via the in-game chat or the server console. Commands that require specifying a player use their in-game username.

## 1. Player Commands

### Checking Balance

```text
/eco balance
```

Displays the player's current balance.

### Transferring Money to Another Player

```text
/eco pay <player> <amount>
```

Transfers the specified amount from your balance to another player's balance.

**Example:**
```text
/eco pay Steve 250
```

Conditions:
- The amount must be greater than zero.
- The sender must have sufficient funds.
- You cannot transfer money to yourself.
- This command is available to all players.

## 2. Marketplace Commands

### Viewing Listings

```text
/market list
```

Displays a list of active marketplace listings.

Each listing shows:
- Listing ID;
- Item;
- Quantity;
- Total price for the entire lot;
- Seller's name.

Up to 20 listings are displayed per command execution.

### Listing an Item for Sale

```text
/market sell <price>
```

Lists the item held in your main hand on the marketplace.

The specified price applies to the entire lot, not to an individual unit.

**Example:**
```text
/market sell 500
```

Ensure the item you wish to sell is in your main hand before executing the command.

### Purchasing a Listing

```text
/market buy <ID>
```

Purchases the listing with the specified ID. **Example:**
```text
/market buy 12
```

Conditions:
- You cannot purchase your own listings;
- You must have sufficient funds in your balance;
- The entire lot must fit into your inventory.

If there is not enough free space, the purchase is canceled. No funds are deducted, and the listing remains on the market.

### Removing your own listing

```text
/market cancel <ID>
```

Removes your listing from the market and returns the items to your inventory.

**Example:**
```text
/market cancel 12
```

You can only remove your own listings. There must be sufficient space in your inventory to accommodate the entire lot being returned.

## 3. Administrative Economy Commands

Using administrative commands requires **Permission Level 2**.

### Adding funds

```text
/eco add <player> <amount>
```

Adds the specified amount to a player's balance.

**Example:**
```text
/eco add Steve 1000
```

### Removing funds

```text
/eco remove <player> <amount>
```

Deducts the specified amount from a player's balance.

**Example:**
```text
/eco remove Steve 250
```

You cannot deduct more funds than the player currently has in their balance.

### Setting a balance

```text
/eco set <player> <amount>
```

Sets a player's balance to a specific value, replacing the previous amount.

**Example:**
```text
/eco set Steve 5000
```

### Viewing another player's balance

```text
/eco balance <player>
```

Displays the current balance of the specified player. **Example:**
```text
/eco balance Steve
```

## 4. Administrative Quick-Sell Commands

Using these commands requires **permission level 2**.

An administrator can set standard prices for items, allowing players to sell them via the quick-sell system.

All prices are specified per single unit of an item.

### Setting the price for an item in the main hand

```text
/eco price set <price>
```

Sets the price for the item currently held in the administrator's main hand.

**Example:**
```text
/eco price set 10
```

In this case, the item will be sold at a price of $10 per unit.

### Setting the price by item ID

```text
/eco price set <item ID> <price>
```

Allows you to set a price without needing to hold the item in your hand. This command can also be used from the server console.

**Example:**
```text
/eco price set minecraft:iron_ingot 10
```

### Viewing the price of an item held in hand

```text
/eco price get
```

Displays the price set for the item currently held in the main hand.

### Viewing the price by item ID

```text
/eco price get <item ID>
```

**Example:**
```text
/eco price get minecraft:iron_ingot
```

If no price has been set, the command will notify you.

### Viewing all set prices

```text
/eco price list
```

Displays a list of items for which standard quick-sell prices have been established.

### Removing the price for an item held in hand

```text
/eco price remove
```

Removes the standard price for the item currently held in the main hand. ### Removing a price by item ID

```text
/eco price remove <item ID>
```

**Example:**
```text
/eco price remove minecraft:iron_ingot
```

Once a price is removed, the item can no longer be sold via the quick-sell feature until an administrator sets a new price.

## 5. Additional Information

- Virtual currency has no physical form as an in-game item.
- All financial transactions are recorded in the history.
- A price must be set for an item before it can be sold via the quick-sell feature.
- The marketplace is intended for trading between players.
- A 5% commission is charged on the value of any item sold on the marketplace.
- Listings do not have an expiration date.