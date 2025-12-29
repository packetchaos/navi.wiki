# purpose

The 'action encrypt' and 'action decrypt' commands where created to facilitate the safer transmission of navi command output and/or navi created files.  Pairing this with the navi mail command and you can create end to end workflows. 

# What / How

Both commands require a password to decrypt or encrypt the file you provide.  

# Encryption information

# Command Options

## "action encrypt"

This command takes in the name of the file you want to encrypt, the ability to change the name and the password you want to use to encrypt the file.
  * --name -->      Name of file you want to encrypt  [required]
  * --new_name -->  The new name of the file. (Optional)
  * --password -->  Password you want to encrypt your file with  [required]

## "action decrypt"

This command takes in the name of the file you want to decrypt, the ability to change the file name and the password used to encrypt the file.

  * --name TEXT      Name of file you want to decrypt  [required]
  * --new_name TEXT  The new name of the file. (Optional)
  * --password TEXT  Password you want to decrypt your file with  [required]