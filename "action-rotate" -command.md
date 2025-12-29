# Purpose

The purpose of this command is to have navi change the api keys in an automated way.  This can make enable the ability to change your API keys at the end of your automation script. 


# What / How

This command requires you to grab your user ID.  There is no way to grab the current user's ID using their API keys alone.  

You can get your user ID from the navi command: 'navi explore info users'.  Do not grab the UUID.

The '-db' option writes the new api keys to the navi.db database.

# Command options

  * --userid -->  User ID  [required]
  * -db    -->        Update keys in the navi database
