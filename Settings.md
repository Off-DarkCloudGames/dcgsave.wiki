## Supported Types
* String
* Int
* Bool
* Byte
* Char
* Double
* Float
* Short
* Long
* Unsigned - Short
* Unsigned - Int
* Unsigned - Long
* Object

## Settings Table
The _settings table_ is a hashtable that may be passed into the save/load methods.

| Field        | Type           | Description  | Required for |
| ------------- |:-------------:| :-----:|-----:|
| data     | Supported Type | Data to be encrypted | Everything |
| key     | String      |   Unique identifier for data | Everything|
| type | LSTypes      |    Type of data being saved/loaded | Everything|
|method|LSMethod|Method data is being saved/loaded|Everything|
|encrypt|Bool|True = Use encryption|Encryption|
|pass|String|Password to encrypt/decrypt data|Encryption|
|file|String|File being accessed for file saving/loading|File Saving/Loading|
|wuser|String|Username for web saving/loading|Web Saving/Loading|
|wpass|String|Password for web saving/loading|Web Saving/Loading|
|wurl|String|URL to PHP file for web saving/loading|Web Saving/Loading|
|wident|String|Identifier unique to the user|Web Saving/Loading|