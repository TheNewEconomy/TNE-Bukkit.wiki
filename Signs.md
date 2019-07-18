# Notice
 Before reading this guide, please make sure you place Signs.jar in your /plugins/TheNewEconomy/modules directory.

# Signs Module
 The Signs Module adds signs with various functionality to TNE's Core. These signs range from shops to safes. In the following
sections of this document, you'll learn what permission nodes are required to use the signs, what each sign type does, and
how to use them.

## Types
There are currently 6 sign types in the Signs Module. 

These types are:  
- Safe
- Item
- Town
- Nation
- Village
- Kingdom

## Safe
 The safe sign type is used for players to simultaneously protect items, while also giving them the ability to store
item currency items in it, and use them as if they were in their inventory.

### Usage
 To create a Safe sign you simply type [safe] on the top line of a sign that is placed on the front of a chest.
 
### Basic Information

Permission Node to Create: tne.sign.safe.create

Permission Node to Use: tne.sign.safe.use

## Item
 The item sign is used to buy/sell items via signs. These items may be anything from basic things such as dirt to shulker
boxes full of enchanted items, written books, and potions.

### Usage
 To create an item sign, you simply type [item] on the top line of a sign, and follow the instructions shown in the chat, 
and the in-game UIs.

For an admin sign the format is:    
[item]      
admin
 
### Basic Information

Permission Node to Create: tne.sign.item.create

Permission Node to Use: tne.sign.item.use

Additional Permission Nodes: If you wish to limit what items players may sign, simply only provide the nodes for the items
you would like to sell from the items.yml file, otherwise give them tne.item.sign to allow buying/selling of all items.

## Town
 The Town sign is the same as a Safe sign, except it is for use by mayors of Towns in the Towny plugin.

### Usage
 To create a Town sign you simply type [town] on the top line of a sign that is placed on the front of a chest.
 
### Basic Information

Permission Node to Create: tne.sign.town.create

Permission Node to Use: tne.sign.town.use

## Nation
 The Nation sign is the same as a Safe sign, except it is for use by kings of Nations in the Towny plugin.

### Usage
 To create a Nation sign you simply type [nation] on the top line of a sign that is placed on the front of a chest.
 
### Basic Information

Permission Node to Create: tne.sign.nation.create

Permission Node to Use: tne.sign.nation.use

## Village
 The Village sign is the same as a Safe sign, except it is for use by mayors of Villages in the The New Kings plugin.

### Usage
 To create a Village sign you simply type [village] on the top line of a sign that is placed on the front of a chest.
 
### Basic Information

Permission Node to Create: tne.sign.village.create

Permission Node to Use: tne.sign.village.use

## Kingdom
 The Kingdom sign is the same as a Safe sign, except it is for use by kings of Kingdoms in the The New Kings plugin.

### Usage
 To create a Kingdom sign you simply type [kingdom] on the top line of a sign that is placed on the front of a chest.
 
### Basic Information

Permission Node to Create: tne.sign.kingdom.create

Permission Node to Use: tne.sign.kingdom.use