# Overview
The `!quote` command is used for adding, deleting, and retrieving quotes from the global quotelist. 

# Usage
The `!quote` command has 4 basic sub-commands:
- Retrieving a quote
- Adding a quote (Mod Only)
- Removing a quote (Mod Only)
- Getting the number of quotes in the quotelist

### Retrieving a quote
There are two ways to retrieve a quote from the quote list, mainly:

- `!quote <quote #>` Retrieves the quote at the specified number

- `!quote` Retrieves a random quote from the quotelist

### Adding a quote (Mod Only)
In order to add a quote, use `!quote add <quote>`

**Note**: The structure of a quote must be very specific. A quote must be surrounded by double-quotes (""), 

then a hyphen followed by the username of the quotee. Finally, the date must be surrounded by parentheses.

Follow this structure: `"Quote" - Username (mm/dd/yy)`

### Removing a quote (Mod Only)
In order to remove a quote, you must supply the quote number to be removed. Use the command `!quote remove <quote #>`

**Note**: This is permanent - if you mess up, then too bad. The quote is gone

### Getting the number of quotes in the quotelist
In order to get the total number of quotes, use the following command: `!quote count`

# Examples

`!quote` -> Returns a random quote from the list

`!quote 1` -> Returns the first quote in the list

`!quote add "This is a test quote" - Jdog653 (3/26/16)` 

            -> Adds the quote "This is a test quote" said by Jdog653 on date 3/26/16

`!quote remove 1` -> Removes the first quote from the list

`!quote count` -> Returns the number of quotes in the quotelist

