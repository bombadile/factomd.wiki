# A proposal for refactoring of `ack` method of factomd API

This API call is used to find the status of a transaction, whether it be a factoid, reveal entry, or commit entry.
https://docs.factomprotocol.org/start/factom-api-docs/factomd-api#ack

When using this, you must specify the type of the transaction by giving the chainid field 1 of 3 values:
* `f` for factoid transactions
* `c` for entry credit transactions (commit entry/chain)
* `################################################################` for reveal entry/chain
Where `#` is the ChainID of the entry

**The Proposal:**
1. When looking for the status of entry, you don't need to specify chainID at all – right now API call works the same when you post EntryHash + ChainID `000…000` / real ChainID / random ChainID. I agree with a propose by Paul Bernier to add value `e` to field `chainId`, that to will maintain consistency and will not confuse developers (https://github.com/FactomProject/factomd/issues/679#issuecomment-478745772);
2. Add `commitdata` with `transactiondate` into acknowledge of entry/chain reveal - https://github.com/FactomProject/factomd/pull/815;
4. Fix `commitdata` of entry/chain commit — block time shown instead of tx time;
5. Remove `transactiondatestring` as redundant information;
6. Write a test for function `HandleV2ACKWithChain` - (endpoint `ack` don't have a test at all).


**New description of request will be view as:**

When using this, you must specify the type of the transaction by giving the chainid field 1 of 3 values:
* `f` for factoid transactions
* `c` for entry credit transactions (commit entry/chain)
* `e` OR `################################################################` for reveal entry/chain

Where `#` is the ChainID of the entry (you don't need to specify ChainID at all - only if for beauty and understanding of code)