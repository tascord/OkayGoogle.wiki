## What is ServerData?
ServerData is just basic information saved in a database that the bot can quickly recall, or use to identify saved bot settings like the welcome message.

## How is the ServerData stored?
Its stored in a Sqlite3 Database.

## Whats stored in ServerData?
* The Servers Name
* The Servers ID
* The Servers ModLog Channel Name
* The Servers Welcome Message
* The Servers Owners ID

## How do I setup ServerData?
Run `setup`. To customize the welcome message run `settings set welcome (welcomemessage)`. To disable the welcome message run `settings set welcome off`. To set the ModLog channel, go to the channel you want to be the ModLog channel and run `settings set modlog`. If you want to remove all server data you can run `settings delete`.

## How do I see what ServerData is stored on the server?
Run `settings`.