# Uncrafting table

Using the event ```on expanded minecraft uncraft``` you can trigger code everytime a player uncrafts something.

Example:
```
on expanded minecraft uncraft:
   name of event-item is "&dMy sword"
   if event-player does not have permission "coolsword.craft":
      cancel event
```

If a player tries to uncraft a sword named "&dMy sword" without the permission "coolsword.craft", the result is cancelled.

# Giant Crafting Table

You can create your own giant crafts. You also have the event ```on expanded minecraft giant craft``` to trigger code everytime a player tries to craft something on a Giant Crafting Table.

Example of creating your own craft
```
on load:
   wait 4 ticks
   set {_test-sword::*} to air, air, air, air, gold block, gold block, air, netherite block, air, gold block, gold block, gold block, air, netherite block, gold block, gold block, gold block, air, air, netherite block, gold block, gold block, air, air, air, netherite block, netherite block, netherite block, netherite block, air, netherite block, air, air, air, air, air  
   ExpandedMinecraftRegisterGiantCraftingTableCraft("test_sword", {_test-sword::*}, stone sword named "&dTest sword")      
```
**wait 4 ticks** is necessary to let SkItemCreator and all dependencies load before ExpandedMinecraft.

To register a craft, just make a list which must contains all items required to craft. If done right, your list size must be 36 (you must include air). The order is left to right from the top.

Example of listening to a giant craft:
```
on expanded minecraft giant craft:
   event-string is "my_giant_craft"
   if event-player does not have permission "giant.craft":
      cancel event
```

You can use ```event-player```, ```event-item``` which is the result and ```event-string``` which is the crafting ID of the result.