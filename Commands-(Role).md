# Command list
1. [assign](https://github.com/woojiahao/Taiga/wiki/Commands-(Role)#assign)
2. [getjoinrole](https://github.com/woojiahao/Taiga/wiki/Commands-(Role)#getjoinrole)
3. [roles](https://github.com/woojiahao/Taiga/wiki/Commands-(Role)#roles)
4. [setjoinrole](https://github.com/woojiahao/Taiga/wiki/Commands-(Role)#setjoinrole)
5. [clearjoinrole](https://github.com/woojiahao/Taiga/wiki/Commands-(Role)#clearjoinrole)
6. [unassign](https://github.com/woojiahao/Taiga/wiki/Commands-(Role)#unassign)

## assign
### Description
Assigns a role to the specified user, the role must not be higher than my role
### Syntax
```
?assign { Role ID } { User Mention/ID }
```

## getjoinrole
### Description
Displays the join role that will be assigned to new members on join in the server
### Syntax
```
?getjoinrole
```

## roles
### Description
Displays all roles and their IDs in the server
### Syntax
```
?roles
```

## setjoinrole
### Description
Sets the join role that will be assigned to new members on join in the server
### Syntax
```
?setjoinrole { Role ID }
```

## clearjoinrole
### Description
Clears the join role
### Syntax
```
?clearjoinrole
```

## unassign
### Description
Removes a role from the user, the role must not be higher than my role
### Syntax
```
?unassign { Role ID } { User Mention/ID }
```