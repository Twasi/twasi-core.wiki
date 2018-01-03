# Plugin Permission API
Twasi-core wants to make your life easy, and therefore comes with an easy to use and highly configurable permission system.

## Brief declaration of the entities

### Group
Group defines the basic connection between permission keys and users.

Every group has:
- A list of predefined groups
- A list of excluded members (if you want to use predefined groups but explicitly exclude some users)
- A list of members
- A list of permission keys
- A list of parent groups
- A name

#### Default Groups
There are two default groups already created.

##### Default
One group is called default. Everyone is in the group default (except when the user is explicitly excluded).

##### Moderators
The other group is called moderators. Moderators should have access to the bot's moderation functions. It consist of your twitch moderators per default.

### Member
A member is basically a twitch account, connected using the unique twitch id.

### Predefined Group
A predefined group is a group that is defined by twitch, like mods or subs.

### Permission Key
A permission key is a string splitted by dots. Every action in your plugin should have an own key.

## Basic example: Commands plugin
Example of keys used by the default commands plugin:
- ```commands.moderation.add```
- ```commands.moderation.remove```
- ```commands.moderation.edit```
- ```commands.all.list```
- ```commands.all.execute```

As you can see, the keys are already split up to something like groups. This makes it easier to assign them to a real group (using wildcards). To continue with our example, we would adapt the following groups:

### Default
Everyone should be able to list and execute all commands. Therefore, the already created group default will get this permission key assigned:

```commands.all.*```

The wildcard signals to include all keys that start with commands.all. Therefore all users will be able to list and execute commands.

### Moderators
All moderators should be able to create, update and delete commands. We can also use wildcards here:

```commands.moderation.*```