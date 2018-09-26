Encryption Type | Description
--- | ---
`STORE` | Encrypt with Advanced Encryption Standard (AES).<br />Unsearchable.<br />Available for all datatypes.
`SEARCH` | Encrypt with fingerprint.<br />Searchable, for exact match.<br />Available for all datatypes.
`INTEGER_ADDITION` | Encrypt with Paillier.<br />Able to perform addition arithmetics.<br />Available only for the `INT` datatype.
`INTEGER_MULTIPLICATION` | Encrypt with ElGamal.<br />Able to perform multiplicative arithmetics.<br />Available only for the `INT` datatype.
`RANGE` | Encrypt with range fingerprint.<br />Searchable, for less than / greater than and exact matches.<br />Available only for the `INT` datatype.

A single column can be encrypted with multiple encryption types, or none. Columns encrypted with multiple encryption types will take up more space in the encrypted database. Columns without any encryption types are stored as plaintext.