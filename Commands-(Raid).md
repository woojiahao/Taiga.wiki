Commands (Raid)
# Command list
1. [setraidmessageduration](https://github.com/woojiahao/Taiga/wiki/Commands-(Ra                                                                 id)#setraidmessageduration)
2. [getraidmessagelimit](https://github.com/woojiahao/Taiga/wiki/Commands-(Raid)                                                                 #getraidmessagelimit)
3. [setraidmessagelimit](https://github.com/woojiahao/Taiga/wiki/Commands-(Raid)                                                                 #setraidmessagelimit)
4. [getraidroleexcluded](https://github.com/woojiahao/Taiga/wiki/Commands-(Raid)                                                                 #getraidroleexcluded)
5. [setraidroleexcluded](https://github.com/woojiahao/Taiga/wiki/Commands-(Raid)                                                                 #setraidroleexcluded)
6. [getraidmessageduration](https://github.com/woojiahao/Taiga/wiki/Commands-(Ra                                                                 id)#getraidmessageduration)
7. [viewraiders](https://github.com/woojiahao/Taiga/wiki/Commands-(Raid)#viewrai                                                                 ders)
8. [freeraider](https://github.com/woojiahao/Taiga/wiki/Commands-(Raid)#freeraid                                                                 er)
9. [freeallraiders](https://github.com/woojiahao/Taiga/wiki/Commands-(Raid)#free                                                                 allraiders)

## setraidmessageduration
### Description
Sets how long the user messages are tracked in seconds for raid control
### Syntax
```
?setraidmessageduration { Duration (int) }
```

## getraidmessagelimit
### Description
Displays how many user messages are tracked for raid control
### Syntax
```
?getraidmessagelimit
```

## setraidmessagelimit
### Description
Sets the number of user messages are tracked for raid control
### Syntax
```
?setraidmessagelimit { Number of messages }
```

## getraidroleexcluded
### Description
Displays what roles are being excluded from raid filter
### Syntax
```
?getraidroleexcluded
```

## setraidroleexcluded
### Description
Sets the role that is being excluded from the raid filter, any role higher than                                                                  this is also automatically excluded
### Syntax
```
?setraidroleexcluded { Role ID }
```

## getraidmessageduration
### Description
Displays how long user messages are tracked in seconds for raid control
### Syntax
```
?getraidmessageduration
```

## viewraiders
### Description
Displays all the raiders in the server
### Syntax
```
?viewraiders
```

## freeraider
### Description
Removes a user from the raid list and unmutes them
### Syntax
```
?freeraider { User ID/Mention }
```

## freeallraiders
### Description
Removes all users from the raid list and unmutes them
### Syntax
```
?freeallraiders
```