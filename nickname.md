# Overview
The nickname command is used to add, remove, update, and retrieve nicknames from the nickname database

# Usage
There are 3 basic operations that the nickname command can perform: 
- Retrieving a nickname
- Setting a nickname
- Removing a nickname

### Retrieving a Nickname
There are two main ways of retrieving a nickname:
- `!nickname <username>` Queries the database for the nickname of the given user
- `!nickname` Queries the database for your own nickname

### Setting a Nickname (Mod Only)
- `!nickname set <username> <nickname>` Sets the nickname of the specified user
- `!nickname set me <nickname>` Sets your Nickname

### Removing a Nickname (Mod Only)
- `!nickname remove <username>` Removes the Nickname of the given user from the database
- `!nickname remove me` Removes your own Nickname from the database

# Examples
`!nickname set Jdog653 Hound Dog` -> Sets Jdog653's Nickname to "Hound Dog"

`!nickname set me Hound Dog` -> Sets my Nickname to "Hound Dog"

`!nickname Jdog653` -> Returns "Hound Dog"

`!nickname` -> Returns "Hound Dog"

`!nickname remove Jdog653` -> Removes Jdog653's Nickname from the database

`!nickname remove me` -> Removes my own nickname from the database
