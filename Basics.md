# Prefix
The default prefix to invoke Taiga is `?`, however, this can be customized for each server, by running the `setprefix` command.

# Set up
Run the `?setup` command to allow Taiga to create a `muted` role as well as include channel overrides for that role. The muted role is essential in performing user management and raid control. You can learn more about how Taiga handles user management and raid control [here](https://github.com/woojiahao/Taiga/wiki/Raid-control)

Next, move her bot role `Taiga` to the top of your roles list, or at least be above the roles you wish to be able to manage via Taiga as that is how Discord handles their permission system, the same will apply to the muted role, move above the roles you wish the mute to apply to.

After that, you can begin to customize your preferences for her, a guide for doing so can be found [here](https://github.com/woojiahao/Taiga/wiki/Setting-preferences)

# Command use
All commands by default are only available to only the Owner and the people who hold the highest role in the server. If no roles are configured yet, it will default to making the commands available to everyone to use. 

You can configure which commands are available to users by using the `setpermission` and `setpermissioncategory` commands