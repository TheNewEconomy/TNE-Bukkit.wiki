# Currency System
The New Economy supports everything from a server-wide mono-currency system to multiple tiered currencies per world. It
also has support for each currency to be one of three categories. These categories are item, experience, and virtual. In
the following document you will learn about the parts of TNE's currencies, and more about the three categories of currency.


## Categories
  The following documentation will give you further knowledge of the three categories of currency(virtual, item, and experience).

### Experience
 The experience category sets the currency to be based off of a player's total experience that they have obtained via
experience orbs, or other methods. When using this category, a player's balance is displayed where their experience level
is located.

### Virtual
 The virtual category sets the currency to be based off of nothing. This category doesn't equate to any items, or currency,
and is just a value stored in a database for use with shops.

### Item
 The item category sets the currency to be based off of an in-game item. A common example of this would be Gold Ingots. Using
this category would mean whenever a player picks up a gold ingot, they'd gain another piece of currency to be added to their
overall balance for the currency.

## Currencies
 The follow documentation will cover parts of a currency as referred to in TNE. This ranges from Prefixes, to Tiers, to
the numerous configuration options provided by TNE for currencies.

### Basics
 Before you begin configuring your currency system, you must decide if you'll want to use the advanced tiered currency
system, or the basic single currency system. If you wish to use the advanced tiered currency system you'll want to set
the configuration node "Core.Currency.Info.Advanced" to "true", otherwise simply leave it set to "false."

### Systems

- [Basic Single Currency System](Basic%20Currency.md)
- [Advanced Tiered Currency System](Advanced%20Currency.md)