# Ledger sporks

> **Upcoming.** This page describes the `ledger-node` branch. It is not part of a release, and details may
> change. The blacklist and fee sporks exist only on that branch.

Part of [Ledger](Ledger). The ledger takes its policy from four [Grid sporks](Grid-sporks): what to mint and
when, how much may exist, which legacy addresses may not claim, and the lowest fee of a transfer. Each is
changed by two board keys like any other spork. This page says what each one means to the ledger and how to
set it. The code behind it is on [Ledger in the daemon](Ledger-in-the-daemon#the-authority).

| Spork | Id | What the ledger does with it | Without it |
| --- | ---: | --- | --- |
| [Mint storage](#mint-storage) | 1000 | Mints each entry once, when it is due | Nothing is minted |
| [Mint supply](#mint-supply) | 1010 | Mints nothing that would pass the maximum supply | Nothing is minted |
| [Ledger blacklist](#ledger-blacklist) | 1040 | Holds back claims of the listed legacy addresses | No claim is taken |
| [Ledger fee](#ledger-fee) | 1050 | Takes no transfer that pays less than the minimum | No transfer is taken |

**A spork is policy, not a rule of the chain.** Each node answers from the sporks it holds, and the answers
are asked only of what is not certified yet. A block that more than two thirds of the validators signed stands
whatever a node's sporks say, so a change of spork never forks the chain, and a node that replays old blocks
is not bothered by sporks that changed since. A node whose sporks differ from the others' only refuses to
vote for some blocks, which delays them.

**A node that does not know waits.** A spork that is not set is a no, as the table shows. So is a spork that
the node knows to be out of date: when a peer passes on a newer version, signed by the network keys, that
this node has not stored yet, the node answers no for that spork until it has stored the newer one. This
also holds for a newer version that the node turned down, for example a rival version of the history, until
the network settles on one. A peer without a network key cannot make a node wait.

A proposal counts too. While a change waits for its second signature, every node that receives the proposal
from a peer knows that a newer version is on its way, and answers no for that spork until the change is
co-signed or the proposal lapses after 60 minutes. The node that the change is proposed on, through REST,
waits as well, from the moment it signs the proposal, and does not rely on a copy coming back from its peers.
For a blacklist that matters: claims are held back on every node, the proposing one too, so none is taken on
the old list while the new one waits for its second signature.

```mermaid
sequenceDiagram
    participant A as Board member A
    participant NA as Node of A
    participant B as Board member B
    participant N as The other ledger nodes
    A->>NA: propose a new fee, signed once
    NA->>N: the proposal
    Note over NA,N: the fee spork is behind on every node: no new transfer is taken
    B->>N: co-sign the proposal
    N->>N: store the new fee spork
    Note over NA,N: transfers are judged on the new fee
```

A renewal proposes every stored spork at once, so it holds all four until it is co-signed. Agree on a change
before it is proposed, and co-sign it soon after, so that the part of the ledger it governs is not held up
for long. A short lockout is the price of a blacklist that takes effect quickly.

## Before the ledger can run

These are not in the code and are for the foundation to do:

- make the Ed25519 keys of the validators, with `hedgehog util ledger-key-generate`, and put their public keys
  in the genesis;
- pin the snapshot release whose hash and total go into the genesis;
- set the mint supply spork, and the blacklist spork with the 67 addresses of legacy spork 18, so that claims
  can be taken;
- set the fee spork, so that transfers can be taken.

## Mint storage

The entries of the mint storage spork, an address, a number and an amount, are minted by the ledger. The
number says when, and what it means depends on the address:

| Address | The number is | Minted at | Example key |
| --- | --- | --- | --- |
| An old-style Unigrid address, base58 | A height of the legacy chain | The time of the snapshot's last block, plus one minute for every height after it | `Uexample1111111111111111111111111/1263520` |
| A ledger account: its public key as 64 lower-case hex characters | Unix time in whole seconds, from 0 to 4,294,967,295 (1970 to 2106) | That time | `3f2a…c9/1796083200` |

![A legacy height above the snapshot tip becomes a time one minute per height after the tip time; an account entry names its time; entries whose time has passed are due](images/ledger-mint-schedule.svg)

- **An entry at or below the snapshot's last height never mints.** Its amount is already in the snapshot
  balances and reaches the ledger through a claim.
- **An entry to an old-style address** goes to that address on the ledger. Its owner claims it with the
  rest of the address's balance, and once the address is claimed, later mints to it go to the claimer.
- **An entry mints once.** Its reference is derived from the address and the number, so whatever node
  proposes it, it is made once. A second entry for the same address with another number is a second grant.
- **An address is minted what the spork grants it, and no more.** The grant is the sum of the amounts of all
  the entries of the address that can mint: every entry of an account, and for an old-style address those
  above the snapshot's last height. A mint is refused once the mints made to the address so far, plus this
  one, would pass that sum. That closes a gap: a later version of the spork can replace an entry by another
  for the same address, with a new number and so a new reference, and without the cap the address would be paid
  twice for what the spork grants it once. A spork that only moves an entry that was paid, to another height or
  time, therefore mints nothing more. The total is counted from the blocks, so every node and a replay of the
  log agree, and it counts under the address the entry names: a legacy address that has been claimed goes on
  counting under its own address, and what fits is still paid to the claimer.
- **An entry that cannot be minted is skipped** and logged once at debug level: an address of neither form,
  upper-case hex, or an amount that is not a whole number of 1e-8 units above zero. Amounts are cut at eight
  decimals, never rounded up. The REST interface does not let such an entry be proposed: it answers 400 with
  the reason, so that no node finds out only when the entry is due.
- **An amount in a spork has at most 8 decimals and 12 digits before the point.** A frame with a larger
  number is dropped as corrupt, and the REST interface answers 400 with the reason before it signs one.

Propose an entry for an old-style address with a height:

```console
$ hedgehog cli gridspork-grow mint-storage --address Uexample1111111111111111111111111 --height 1263520 \
    -D 500 -k <key of A>
```

For a ledger account, `--time` takes the seconds or an ISO-8601 instant with a zone, which the command turns
into seconds. `--height` and `--time` are the same option:

```console
$ hedgehog cli gridspork-grow mint-storage --address <account, 64 hex> --time 2026-12-01T00:00:00Z \
    -D 500 -k <key of A>
```

The entry appears under the key `<account>/1796083200`, and the ledger mints it at that moment. An instant is
refused for an old-style address, which takes a height in digits only. A time that has passed is refused for
an account unless `--allow-past` is given, since it would mint at once and a date written in digits, such as
20260601, is easily taken for seconds. Over REST the number goes in the path:
`PUT /gridspork/mint-storage/{address}/{height}`, with the seconds in place of the height for an account.
A number outside the range of its kind of address is answered with 400 and the reason.

## Mint supply

The ledger mints nothing that would take the supply above the maximum of the mint supply spork. The limit
holds for a block as a whole: each mint is judged on the supply with the mints before it in the same block.
A mint that can never fit is not offered at all, so it does not keep the validators busy. The maximum is cut
at eight decimals. Set it as described on [Grid sporks](Grid-sporks#mint-supply-1010).

## Ledger blacklist

A list of legacy addresses whose claims the ledger holds back, at most 4096 of them. It is held as the
20-byte hashes of the addresses, in lower-case hex, so equal lists sign the same bytes. A *set* replaces the
whole list.

The command takes a file with one old-style address per line. Text after `#` is a comment, and blank lines
are skipped:

```text
# From legacy spork 18
Uexample1111111111111111111111111
Uexample2222222222222222222222222   # second address
```

```console
$ hedgehog cli gridspork-set ledger-blacklist -D blacklist.txt -k <key of A>
Accepted
$ hedgehog cli gridspork-get ledger-blacklist
```

The command decodes the addresses itself and stops at the first line that is not a legacy address, naming the
line. Over REST, `PUT /gridspork/ledger-blacklist` takes the hashes, and `GET` answers 204 while none is set:

```json
{ "legacyAddresses": [ "0a1b2c3d4e5f60718293a4b5c6d7e8f901234567" ] }
```

A claim that a block already holds stands, blacklist or not, since the block was certified.

## Ledger fee

The lowest fee a transfer must pay for this node to take it, in coins, from 0 to 1 with at most eight
decimals. A fee of 0 takes every transfer. The limit of one coin keeps a mistyped fee from pricing every
transfer out of the ledger.

```console
$ hedgehog cli gridspork-set ledger-fee -D 0.001 -k <key of A>
Accepted
$ hedgehog cli gridspork-get ledger-fee
```

The command keeps the digits as typed, so no rounding reaches the node. Over REST,
`PUT /gridspork/ledger-fee` takes `{ "minimumTransferFee": 0.001 }`, and `GET` answers 204 while none is set.
The fees paid go to the validators that signed the block before, see [Ledger](Ledger#transactions).

## Co-signing

Both new sporks are *governed* and co-signed like every other: the set commands print only a reason phrase,
so the second member reads the digest from `gridspork-pending`, compares `data` with what was agreed, and
co-signs, see [Grid sporks](Grid-sporks#co-signing-a-change). Nodes publish them to their peers with the
other sporks every three minutes and when a connection comes up, but only between nodes that run
`--ledger`: they travel only over connections that settled on the ledger protocol. A node of release 0.0.8
would misread them, and never receives them. Both board members must therefore propose and co-sign these
two sporks on nodes started with `--ledger`, or the change does not reach the network.

## In the source

- `application/src/main/java/org/unigrid/hedgehog/service/ledger/SporkLedgerAuthority.java`: what the ledger asks of the sporks
- `application/src/main/java/org/unigrid/hedgehog/model/bootstrap/MintEntry.java`: an entry of the mint spork as a mint
- `application/src/main/java/org/unigrid/hedgehog/model/spork/LedgerBlacklist.java` and `LedgerFee.java`: the two sporks
- `application/src/main/java/org/unigrid/hedgehog/model/spork/SporkLag.java`: which sporks a node knows to be out of date
- `application/src/main/java/org/unigrid/hedgehog/command/cli/spork/`: `ledger-blacklist`, `ledger-fee` and `mint-storage`
