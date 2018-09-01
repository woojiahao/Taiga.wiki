# Command list
1. [echo](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#echo)
2. [nuke](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#nuke)
3. [mute](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#mute)
4. [history](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#history)
5. [strike](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#strike)
6. [warn](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#warn)

## echo
### Description
Echos a message into another channel, the message to echo cannot contain mentions
### Syntax
```
?echo { Channel Mention/ID } { Message }
```

## nuke
### Description
Nukes a certain number of messages, from 0 up to 99
### Syntax
```
?nuke { Number to nuke, 0-99 }
```

## mute
### Description
Mutes a user for a specified period of time, defaulted to minutes
### Syntax
```
?mute { User Mention/ID } { Duration } { Reason }
```

## history
### Description
Displays the history of a specific member
### Syntax
```
?history { User ID/Mention }
```

## strike
### Description
Infracts a user
### Syntax
```
?strike { User ID/Mention } { Strike weight (0-3) } { Strike reason }
```

## warn
### Description
Infracts a user with a 0 weight strike
### Syntax
```
?strike { User ID/Mention } { Strike reason }
```