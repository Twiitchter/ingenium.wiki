# Configuration Files
### (conf.lua + conf.*.lua)

These files contain information for various functions to use as reference.
Can contain full table data, names, hashes, variables. Anything that may need to be used or altered by users of this resource.


# Base Database File
### db.sql

This should be imported into your SQL DB Manager to establish the database.
Please rename it to something more appropriate once imported, and ensure you have appropriately set permissions on your user access too it.
I recommend using a "FiveM" or other Username, User for your database manager for the purposes of your database resource, with permissions set to: [Insert, Update, Select and Delete] Only.

# Server Configuration
### server.cfg

This will be imported and used for txadmin as your webpage, or standalone if you wish to not use it, for what ever reason.
Ideally you don't want or need additional cfg's but you can always use them if oyu want.

Please be sure to amend permissions for commands wither within the sever.cfg or execute the command server side to add them there.