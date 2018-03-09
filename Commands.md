# Setup and Commands

### README:
After the plugin is installed and startup up, it will generate a single group, _default_, with the permissions: _rocket_, _p_, and _compass(60)_.

Throughout the commands list, the words _groupid_ will be used multiple times, this is the id that the commands use to modify groups. This is NOT the name players see when they do /p.

If you want to remove a permission from a child group that was given by the parent, give the child the permission _~permToRemove_.

The priorities in the groups work in ascending order. i.e. If the player has two groups, _default_ with a priority of 100, and _survivor_ with a priority of 95, it will use the suffix, prefix, and chat color of _survivor_.

### Commands:

All commands are executable from both in-game and the console!

All of the permissions for these commands are _loone.command_. i.e. _loone.create_ or _loone.group_.

**/p**
* All functions from this base-rocket command still work!

**/loone**
* This commands give you a link back to this wiki!

**/loone migrate**
* This command migrates Permissions.xml to your MySQL database!
* NOTE: This will clear all three tables before importing!

**/loone create _groupid_**
* This command creates a new group with the id _groupid_!

**/loone delete _groupid_**
* This command deletes the group with the id _groupid_!
* NOTE: This is irreversible and all players in this group will be removed from it, or migrated to the default group!

**/loone group _groupid_ _property_ _value_**
* This command modifies a specified property of a group!
* NOTE: Valid properties are _name, parent, prefix, suffix, color_ and _priority_.

**/loone default _groupid_**
* This command changes the default group!
* NOTE: All players in the original default group will be migrated to the new one!

**/loone add _groupid_ _permission_ _cooldown_**
* This command adds a permission to a group!
* NOTE: If the cooldown is not specified, it will default to 0.
* NOTE: If the group already has this permission, it will instead change the cooldown.

**/loone remove _groupid_ _permission_**
* This command removes a permission from a group!