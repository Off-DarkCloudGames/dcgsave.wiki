## Encryption
DCGSave offers data encryption using the tested Rijndael algorithm.  Using a user-supplied password, a key and initialization vector are created to provide a strong method of encryption to keep data safe.  The encryption and decryption methods work relatively fast to enable saving and loading encrypted data on the fly.  In order to enable encryption you must supply the "encrypt" parameter in the settings table with a value of "true" along with a password.  No further steps are required.

## Plugins
### PlyBlox

Once you have imported DCGSave into your project the DGSaveBlox.dll library will supply the required blocks for use in plyBlox.  Open your plyBlox editor and in it you will see a new menu called "DGSave" this contains three blocks that are used to interact with DCGSave.

Saving is pretty straight forward as demonstrated below:

[Image placeholder]

_The saving and loading blocks must be supplied with the settings block for them to work properly._
_Note: Initializing the variable is no longer neccessary due to updates in v1.0.3 of plyBlox._