# A proposal for refactoring of `ack` method of factomd API

This API call is used to find the status of a transaction, whether it be a factoid, reveal entry, or commit entry.
https://docs.factomprotocol.org/start/factom-api-docs/factomd-api#ack

When using this, you must specify the type of the transaction by giving the chainid field 1 of 3 values:
* `f` for factoid transactions
* `c` for entry credit transactions (commit entry/chain)
* `################################################################` for reveal entry/chain
Where `#` is the ChainID of the entry

**Illogical stuff:**
1) When looking for the status of entry, you don't need to specify chainID at all – right now API call works the same when you post EntryHash + ChainID `000…000` / real ChainID / random ChainID.
2) 