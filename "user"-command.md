## Add, Disable or Enable Users - 'user'
  * add       -->             Add User. Requires:
    * --username, --u TEXT    Username Required
    * --password, --p TEXT    Users password. Required
    * --permission, --m TEXT  Users Permission. Required
    * --name, --n TEXT        Users Name. Required
    * --email, --e TEXT       Users email. Required
  * enable TEXT   -->        Enable user by User ID
  * disable TEXT    -->      Disable user by User ID

### user examples
Notice - The '\\' before the '!' is to treat '!' as a string and instead of a special command.  
Be careful about certain special characters and their commandline implications.  
Don't share the password with the user, force them to reset their password!

    navi user add --username "thor@marvel.avengers" --password "Dietcoke\!12345" --permission 64 --name "Thor" --email "thor@gmail.com"
    
    navi user enable 192939
    
    navi user disable 192939