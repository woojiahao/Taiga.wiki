Taiga's moderation system is relatively simple:
> 3 strikes and you're out!

## Warns
Warns are the same as a 0 weight strike and usually serve as a way to track a user's behavior.

## Strikes
User infractions are handled via strikes, which can hold weights from 0 to 3. A user can be infracted using the [`strike`](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#strike) command. 

### Strike expiration
Strikes expire after a month of their issue and will no longer count to the user's accumulated strike count when further strikes are issued. But their history will still be kept and can be viewed using the `history` command.

### Strike 1
Users with an accumulated strike count of 1 will receive a hour long mute.

### Strike 2
Users with an accumulated strike count of 2 will receive a day long mute.

### Strike 3
Users with an accumulated strike count of 3 will be banned from the server

## History
A user's strike record can be viewed using the [`history`](https://github.com/woojiahao/Taiga/wiki/Commands-(Moderation)#history) command.