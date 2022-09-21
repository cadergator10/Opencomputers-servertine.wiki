# Overview

The big thing about the Servertine system is its incredible modularity as well as the amount of power you get with it.

# Server

Will be added later

# Database

Compared to server module programming, the database is quite a bit harder to make than the server. There is a prefab module located in the "database/database module prefab" folder in the github.

## Passed variables

These are the variables the database gives to you when it's run. It is the line that says, "local workspace, window, loc, database, style = table.unpack({...})"

### workspace

This is the workspace that the entire database is running on. Mostly used for forced draw events used in certain circumstances. Likely won't use this much.

### window

This is where you will be setting all of your GUI elements. You are given a 135 by 33 area to work in to set GUI elements.

### loc

This is the localization file of the database. You can use some of these for your own modules if you want.

### database

This is a table of functions you can run. They will be explained later in this wiki page.

### style

This is the style table. You can use these style colors for your own modules to make them sync up with the database's color scheme.

## Database functions

These are proprietary functions given to you by the database you can use to perform special actions.

### database.update(table,force)

Updates the server with new data.
Set table to a table of the keys (strings) in the userList to update the server with, or leave it nil to update the entire userList to the server.
Set force to true if you want to force the update. If this is set to false, it will only update it if autoUpdate is set to true.

doesn't return anything

### database.save()

Save the userList table. This just acts as a buffer so, if the server goes offline, the userList is saved on the database itself.

doesn't return anything

### database.crypt(string,reverse)

Crypt the string given or decrypt it. Uses the cryptKey saved on the database
Set string to the string you want to decrypt or crypt.
Set reverse to true to decrypt a string. Set it to false or leave as nil to encrypt a string.

returns the encrypted/decrypted string

### database.send(wait,data1,data2)

Send a message through the database.
Set wait to true if you also want to receive the data
Set data1 and data2 to the 2 data points you want to send on the modem broadcast.

Returns nothing if wait is false or nil
If wait is true, then the first thing returned will be true if something was received, false if nothing was, then if true, the rest that is returned is all the data returned by modem_message events.

### database.checkPerms(base,data,reverse)

Checks the permissions of the currently signed in user.
Set base to the base permission that all your module permissions checked will be derived from (eg: security module's base perm. is "security"
Set data to a table of all the sub permissions you want to see if they have on top of that. (if base is "security" and data is {"one","two"}, perms checked would be "all", "security.*", "security.one", and "security.two".)
Set reverse to true if you want the return to be the inverse of what it would be. Useful for disabling buttons.

If reverse is false or nil, then returns true if permission is found, false if no permission is found or is rejected.
If reverse is true, then returns false if permission is found, true if no permission is found or is rejected.

## Variables

### module.name

The name of the module and what is shown on the button on the database.

``module.name = "Example"``

### module.table

A table of the keys that you want to both pull from the server and update to the server.

``module.table = {"exampleKey","exampleKey2"}``

### module.debug

Indicates if debug mode is enabled or disabled. Leave this at false, as if the database's debug mode is enabled, it will change this to true for you.

### module.version

Change this to the version of your module. In the future, the version might be used to alert the user if it's outdated.

``module.version = "1.2.3"``

### module.id

The ID of the module, this should be the same as on the module's text file that is used to download modules.

``module.id = 1234``

## Functions

### module.init(userTable)

The very first function run by the database. It passes the userTable that was downloaded from the server to the database and gives out the table to all modules using this. Set a local variable in the module to the userTable.

``
local GUI = require("GUI")
local userTable
local workspace, window, loc, database, style = table.unpack({...})
module.init = function(usTable)
    GUI.alert("It Workies!")
    userTable = usTable
end``

### module.onTouch()

Run when the module button is pressed on the database. This is when you set up the environment for the database

``
local GUI = require("GUI")
local userTable
local workspace, window, loc, database, style = table.unpack({...})
module.onTouch = function()
    GUI.alert("It Workies!")
end``

### module.close()

This is the function run when the module is closed out of (eg: another module button is pressed) You can use this to perform anything necessary before closng the module and returning a table of what you want to update to the server (if autoupdate is enabled)

``
module.close()
    GUI.alert("Closing module")
    return {"exampleKey","exampleKey2"}
end
``