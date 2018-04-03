* `STORE`
    * Encrypt with Advanced Encryption Standard (AES).
    * Unsearchable.
    * Available for all datatypes.
* `SEARCH`
    * Encrypt with AES with fingerprint.
    * Searchable.
    * Available for `CHAR`, `VARCHAR` and `INT` datatypes.
* `INTEGER_ADDITION`
    * Encrypt with Paillier.
    * Able to perform addition arithmetics.
    * Available only for the `INT` datatype.
* `INTEGER_MULTIPLICATION`
    * Encrypt with ElGamal.
    * Able to perform multiplicative arithmetics.
    * Available only for the `INT` datatype.

A single column can be encrypted with multiple encryption types, or none. Columns encrypted with multiple encryption types will take up more space in the encrypted database. Columns without any encryption types are stored in plaintext.