# Uncrafting table

Using the event ```on expanded minecraft uncraft``` you can trigger code everytime a player uncrafts something.

Example:
```
on expanded minecraft uncraft:
   name of event-item is "&dMy sword"
   if event-player doesn't have permission "coolsword.craft":
      cancel event
```

If a player tries to uncraft a sword named "&dMy sword" without the permission "coolsword.craft", the result is cancelled.