Stellar Destination Tags
========================
Destination tags are identifiers that can be attached to a transaction. This is useful for those (such as exchanges and merchants) that want to accept payments to a single account and identify what the payment is for.

This guide describes the use cases for destination tags as well as the process of using them.

## Bitcoin Addresses vs Stellar Accounts
This sub-section is tailored for developers already familiar with Bitcoin and want to understand the motivation behind destination tags.

In Bitcoin, addresses can have as little as 1 satoshi (0.00000001 BTC) and an exchange can have thousands of Bitcoin addresses. One reason for this is that each user on the exchange can have multiple deposit addresses. This lets exchange backend determine which deposit belongs to which user.

Stellar is designed differently and uses the concept of accounts. Accounts are required to have a minimum balance to keep bloat down (50 STR as of 8/3/2014). The minimum balance helps prevent spam and ledger bloat.

If an exchange created new Stellar accounts for each user to deposit to, they would end up having to keep a 50 STR minimum balance for each account. Although the Stellar system allows for accounts to be deleted and funds transferred to another account, this would be a cumbersome way to get around the minimum balance mechanism.

Luckily, the Stellar system has a feature that makes things a lot easier: **destination tags**.

## Destination Tags
Destination tags (abbreviated as dt) are used to distinguish what a specific payment was intended for.

Exchanges can use these destination tags to give users a place to deposit their funds into by creating a unique destination tag for each user. A user can send a payment to that address and the destination tag will be recorded in the ledger. The exchange can then easily identify whom the deposit is intended for.

A destination tag is stored as a `unit32` that contains a number ranging from `0` to `4294967294` (2^32-2). Note: `4294967295` does not work in the client.

## Requiring Destination Tags
If someone sends a payment to an exchange deposit address without the destination address, the exchange wouldn't know who the deposit belongs to. By setting a flag, users won't be able to deposit without specifying a destination flag. To make dts required, submit an AccountSet transaction with a flag of `65536` (use `131072` to make it optional).

```
curl -X POST https://live.stellar.org:9002 -d '
{
  "method": "submit",
  "params": [
    {
      "secret": "sMasterSeedHereXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
      "tx_json": {
        "TransactionType": "AccountSet",
        "Account": "gAccountIDHereXXXXXXXXXXXXXXXXXXXX",
        "Flags": "65536"
      }
    }
  ]
}'
```

If you query the [account_info](https://www.stellar.org/api/#api-account_info) endpoint, the returned JSON will say that the flag is non-zero and something other than `65536` (often `131072`).

## End user usage
Users can send a payment with a destination tag in several ways.

An address with a destination tag is a normal address appended with `&dt=` and then the tag.

For example, an address with a destination tag of `15923937` would look like this:
<!-- Ha .. using the C syntax highlighter makes it look nice :D -->
```c
gHQWDV1qa55xQmGRUEdYhuYP14yJnDtGkS&dt=15923937
```

Clients may support sending to a federated address with destination tag such as `name*stellar.org&dt=15923937` but it is best to use just the address since some clients might not support it.

Some clients will also show a prompt to enter a destination tag the recipient has a flag requiring destination tags.
