Encryption Type | Description
--- | ---
`STORE` | Encrypt with Advanced Encryption Standard (AES).<br />Unsearchable.<br />Available for all datatypes.
`SEARCH` | Encrypt with fingerprint.<br />Searchable, for exact match.<br />Available for all datatypes.
`ADDITION` | Encrypt with Paillier.<br />Unsearchable.<br />Able to perform addition and subtraction arithmetics.<br />Available only for numeric datatypes.
`MULTIPLICATION` | Encrypt with ElGamal.<br />Unsearchable.<br />Able to perform multiplication and division arithmetics.<br />Available only for numeric datatypes.
`RANGE` | Encrypt with range fingerprint.<br />Searchable, for less than / greater than matches. Less / greater or equals to matches requires the `SEARCH` encryption type as well.<br />Available only for the `INT` datatype.

A single column can be encrypted with multiple encryption types, or none. Columns encrypted with multiple encryption types will take up more space in the encrypted database. Columns without any encryption types are stored as plaintext.