# Ledger implementation

> **Upcoming.** This page describes the `ledger` branch. It is not part of a release, and details may change.

This page is for a reader who wants to open the code of the ledger or to build an engine on top of it. The
concepts, what the ledger records and why a block needs more than two thirds of the validators, are on the
[Ledger](Ledger) page. Here are the classes, the byte layouts, the order of every check and the
way the block log survives a crash.

## The module

The ledger is the Maven module `ledger`, artifact `hedgehog-ledger`, with one package,
`org.unigrid.hedgehog.ledger`, exported by its `module-info.java`. Nothing else in the repository depends on
it: the `application` module does not use it yet.

| | |
| --- | --- |
| Dependencies | BouncyCastle `bcprov-jdk15on` 1.70 for Ed25519, SLF4J, Lombok |
| Test dependencies | jqwik 1.7.2, Hamcrest 2.2, Jimfs 1.3.2 |
| Compiler release | 17 |
| Language features | Records, a sealed `Transaction`, pattern matching for `instanceof`, switch expressions |
| Run its tests | `mvn -pl ledger test` from the repository root, `-Dtest=BlockLogTest` for one class |

## The classes

| Class | Job |
| --- | --- |
| `LedgerApplication` | The interface a consensus engine drives |
| `Ledger` | Implements it: ties the state, the waiting transactions and the block log together, and refuses to sign twice at a height |
| `LedgerState` | Balances, used references, votes, validators and the tip. Holds every validation rule and computes the state root |
| `Mempool` | Waiting transactions and the newest heartbeat of each validator |
| `BlockLog` | The append-only file of blocks and its crash recovery |
| `Block`, `Endorsement` | A header with its transactions, and one signature of the certificate |
| `Transaction`, `Mint`, `Vote` | The two kinds of transaction. `Transaction` is sealed, so there are no others |
| `Heartbeat` | A validator's signed statement that it sees a tip |
| `ValidatorSet`, `LedgerGenesis` | The ordered keys with the proposer and quorum rules, and the start of the chain |
| `AccountKey`, `Reference` | A 32-byte Ed25519 public key, and a 32-byte single-use mint reference |
| `BlockCodec`, `TransactionCodec` | Byte encoding of blocks, and decoding of transactions |
| `MerkleRoot`, `Digests`, `Ed25519` | Hashing and signing |
| `MintAuthority` | The one question the node answers for the ledger |
| `InvalidBlockException`, `CorruptLogException` | A block that is refused, and a log that cannot be trusted |
| `Bytes` | Package-private helpers for sizes, concatenation and reading |

```mermaid
flowchart TD
    Engine[Consensus engine] --> Ledger
    Ledger --> LedgerState
    Ledger --> Mempool
    Ledger --> BlockLog
    Mempool --> LedgerState
    LedgerState --> MintAuthority
    LedgerState --> ValidatorSet
    LedgerState --> Block
    LedgerState --> MerkleRoot
    BlockLog --> BlockCodec
    BlockCodec --> TransactionCodec
```

## Driving the ledger

A ledger is put together by the caller, in three steps:

1. `new LedgerState(new LedgerGenesis(time, roundLength, new ValidatorSet(keys)), mintAuthority)`;
2. `BlockLog.open(path)`, which creates the file and its directory if they are missing;
3. `new Ledger(state, log)`, which replays every block of the log into the state with all checks. A log
   that was tampered with makes the constructor throw `InvalidBlockException`.

The caller owns the log and closes it. The waiting transactions are kept by a `Mempool` that the ledger
creates itself, with room for 10,000 of them.

| Method of `LedgerApplication` | What it does |
| --- | --- |
| `submit(Transaction)`, `submit(Heartbeat)` | Empty when accepted, otherwise the reason it was refused |
| `propose(seed, time)` | The block this key proposes at the next height, signed by the proposer. Empty when it is not this key's turn or nothing is waiting |
| `sign(block, seed)` | The block with one more signature. Throws if the key is not a validator, the block is wrong, or the key signed another block at that height |
| `validate(block)` | Empty when the block is valid as it stands, certificate included |
| `commit(block)` | Writes the block to the log, then applies it. Throws on an invalid block and leaves no trace |
| `validators()`, `height()`, `tipHash()` | The current set, height and tip hash |
| `isProgressing(now, window)` | Whether more than two thirds of the validators have a heartbeat for this tip within the window |

`Ledger` adds `chainId()`, `round()`, `balanceOf(AccountKey)`, `stateRoot()` and `pending()`. Every public
method of `Ledger` is `synchronized`; `LedgerState` itself is not thread-safe and relies on that.

`MintAuthority` has one method, `boolean authorizes(Mint)`. It is asked about a mint when a transaction is
submitted, when a block is proposed and when a validator checks a block before it signs. It is not asked
when a block that already carries a certificate is checked: the state is then *vouched* for, because more
than two thirds of the validators asked their own authorities before they signed.

## Byte layouts

All integers are big-endian. Every fixed-size field is checked on construction and copied in and out, so a
record cannot be changed through an array it handed out.

| Item | Layout | Bytes |
| --- | --- | ---: |
| Mint | kind `1`, recipient 32, amount 8, reference 32 | 73 |
| Vote | kind `2`, voter 32, candidate 32, action 1 (`1` add, `2` remove), round 8, signature 64 | 138 |
| Block header | height 8, previous hash 64, time 8, state root 64, transaction root 64, proposer 32 | 240 |
| Endorsement | signer 32, signature 64 | 96 |
| Block | header, endorsement count (2), endorsements, transaction count (2), transactions | up to 234,244 |
| Genesis | `UGLEDGR2`, time 8, round length 4, key count 2, keys 32 each | |

A mint has no signature, and an amount of zero or less is refused. A transaction's id is the SHA-512 of its
encoding, so a vote's id includes its signature.

Decoding refuses a block with more than 1000 endorsements or transactions, truncated input, an unknown
transaction kind and trailing bytes. A list is grown one decoded entry at a time and never sized from a
count read off the wire, so a forged count costs nothing until the bytes it promises are there. The largest
block is a full certificate of 1000 validators and 1000 votes.

**What a signature covers.** A vote signs `SHA-512(tag, chain id, voter, candidate, action, round)` with
the tag `Unigrid vote v1`. A heartbeat signs `SHA-512(tag, chain id, validator, height, tip hash, time)`
with the tag `Unigrid heartbeat v1`. A validator signs the block hash. A heartbeat has no byte encoding in
the module; the engine that carries it between nodes has to define one.

## Hashes, signatures and roots

- **SHA-512** comes from the JDK, in `Digests`, over the concatenation of its parts.
- **Ed25519** is the plain algorithm, through the lightweight API of BouncyCastle in `Ed25519`. A key pair
  is made from a 32-byte seed, and `verify` is false for a signature that is not 64 bytes.
- **The Merkle root** has the tree shape of RFC 6962 with SHA-512. A leaf is hashed with a `0x00` prefix and
  an inner node with `0x01`, the left subtree takes the largest power of two below the leaf count, and a
  lone leaf is never duplicated. The root of nothing is the hash of nothing.
- **The block hash** is the SHA-512 of the 240-byte header alone, so a block has one identity whatever its
  certificate. The transactions are bound through the transaction root, a Merkle root over their ids.
- **The chain id** is the SHA-512 of the genesis encoding. The tip of an empty chain is the chain id, so the
  first block names the chain in its previous hash, and every later block names it through the one before.
- **Endorsements** are kept sorted by signer, so the same signatures always give the same bytes.

## The state and its checks

`LedgerState` holds the balances, the set of used references, the votes of the round (sorted by candidate,
then action, then voter), the validator set, the height and the tip hash and time.

**Nothing is changed before it is known to be right.** Every block is checked and applied on a copy of the
state, and the copy replaces the state only when the whole block passed. A refused block leaves the state
as it was. `applicable` uses the same idea to pick transactions that fit together: it walks the
candidates in order on a scratch copy and keeps each one that is still valid after the ones kept before it.

**The state root** is a Merkle root over these leaves, in this order:

1. `H`, the height;
2. `A`, the key and balance of each account, sorted by key;
3. `M`, each used reference, sorted;
4. `V`, each validator in the order of the set, which is also the proposing order;
5. `T`, each open vote: candidate, action and voter, in vote order.

**A mint** is refused when its reference is already used (`Reference already used`), when the balance would
overflow, and when the authority does not authorise it (`Mint is not authorized`).

**A vote** is refused, in this order, when the voter is not a validator, the vote is for another round, the
voter already voted on this candidate, the voter has cast 64 votes, the candidate is already a validator
(for an add) or is not one (for a remove), the candidate is a genesis validator being removed, and finally
when the signature is not valid.

**A block** is checked in this order, and the first failure is its reason:

1. its place: the next height, the tip as previous hash, the proposer of that height, a time not older than
   the tip;
2. its content: 1 to 1000 transactions, and the transaction root they lead to;
3. the certificate by its shape: at least a quorum of endorsements, every signer a validator, the signers
   strictly ascending so that each signs once, and the proposer among them;
4. every signature in the certificate, against the block hash;
5. every transaction, in order, on the copy;
6. the end of a round, if this is its last block;
7. the state root, which must equal the root of the copy.

The cheap checks come before the signatures, which come before the transactions. A validator about to sign
runs `proposalRejection` instead: steps 1, 2, 5, 6 and 7, with the node's own mint authority asked, because
a block with no certificate yet has not been vouched for by anyone.

**A round ends** with the block whose height is a multiple of the round length. The votes are counted per
candidate and action, and a change passes when `votes * 3 > validators * 2`, so exactly two thirds is not
enough. Removals are taken out of the set first, then the added keys are appended in key order up to the
limit of 1000, and the votes start over.

**The proposer** of height `h` is the key at index `(h - 1) % n` of the set. **The quorum** is
`n * 2 / 3 + 1`.

## The waiting transactions and heartbeats

A transaction waits in a slot: a mint is identified by its reference, a vote by its voter and candidate. A
second transaction for a slot that is taken is refused, since it could never be applied after the first.

`submit` refuses, in this order, a taken slot, a full mempool (nothing is evicted), a validator that
already has 64 votes waiting, and anything the current state refuses. `propose` takes the oldest 1000
and keeps those that fit together. After a commit the transactions of the block leave, every remaining one
is checked again against the new state, and every heartbeat is dropped, since each was for the old tip.

A heartbeat is accepted when its validator is in the set, it names the current height and tip hash, it is
strictly newer than the one held for that validator and its signature is valid. `isProgressing` counts the
current heartbeats whose time is within the window on either side of `now`, so a heartbeat dated far ahead
does not count, and compares the count with the quorum.

## Propose, sign and commit

**Propose.**
1. The key must be the proposer of the next height, otherwise the answer is empty.
2. If the key already proposed at this height, it gets the same block back. If it signed another proposer's
   block at this height instead, the answer is empty.
3. The oldest waiting transactions that fit together are picked. With none, no block is made.
4. The block gets the time `max(time, tip time)`, the state root those transactions lead to, and the
   proposer's own signature as the first endorsement. It is remembered as the proposer's promise for this height.

**Sign.**
1. The key must be a validator, and the block must pass `proposalRejection`.
2. If the key has promised a different block at this height, the call throws `IllegalStateException`.
   Otherwise the promise is recorded.
3. The block comes back with the key's endorsement added. Signing the same block twice throws.

Each key has one promise, replaced when the height moves on. **It is kept in memory only**: a restarted
node forgets it, and keeping a validator from signing again after a restart is left to the key handling
around the engine.

**Commit.**
1. The block is checked in full, certificate included. An invalid block throws and nothing else happens.
2. The block is appended to the log and forced to disk.
3. The state is changed by applying the block again, on a copy.
4. The mempool drops what the block holds and what the new state no longer allows.

The log comes before the state, so a crash between the two replays to the same state and a failed write
leaves the state where it was.

## The block log

A record is `length (4)`, `CRC32C of the length (4)`, `CRC32C of the block (4)` and the block itself. There is
no header for the file as a whole. `append` writes the record, forces the channel with `force(false)` and
only then keeps the block in memory. If a write fails, the file is cut back to where the record began, so
the next block does not land behind half a record; if even that fails, the next open repairs it.

`open` reads the file from the start and decides what each record is:

| What it finds | What it does |
| --- | --- |
| A header or data cut short | Torn last write: drops the rest, with a warning |
| A length that fails its checksum, and only zeros to the end of the file | Torn last write: drops the rest, with a warning |
| A length that fails its checksum, and anything else after it | Refuses with `CorruptLogException` |
| A good length checksum, but a length below 0 or above the largest block | Refuses |
| A block checksum that fails on the very last record | Torn last write: drops it |
| A block checksum that fails with more records behind it | Refuses |
| A record whose checksums pass but which does not decode | Refuses |

A refusal leaves the file untouched. The state is not stored at all; it is rebuilt from the blocks by the
`Ledger` constructor.

## Errors and logging

Rejections that are expected, such as a bad transaction or block, are returned as a readable reason in an
`Optional<String>`. An exception is thrown where the caller made a mistake or the data cannot be trusted:
`InvalidBlockException` for a refused block in `apply`, `sign` and `commit`; `IllegalArgumentException`
for a malformed value, a key that is not a validator or a second endorsement; `IllegalStateException` for a
second block at a height; `CorruptLogException`, an `IOException`, for the log. The only log line is the
warning when a torn record is dropped.

## Tests

The tests use jqwik properties and examples, with Hamcrest assertions and a small `Expect.assertThrows`.
Every test that touches a file uses a Jimfs file system.

| Test | Covers |
| --- | --- |
| `AccountKeyTest`, `ReferenceTest` | Size, equality, unsigned order, copies |
| `MintTest`, `VoteTest`, `HeartbeatTest` | Encodings, and that every field is under the signature or the id |
| `TransactionCodecTest`, `BlockCodecTest` | Round trips including the largest block, every truncation, trailing bytes, count limits |
| `DigestsTest`, `MerkleRootTest`, `Ed25519Test` | Hashing, tree shape for odd and empty inputs, a published Ed25519 test vector |
| `BlockTest` | Header size, a hash that ignores the certificate, sorted endorsements, a second endorsement refused |
| `ValidatorSetTest`, `LedgerGenesisTest` | Quorum for every set size, rotation, a chain id that commits to every field |
| `LedgerStateTest` | Mints, vouched and unvouched blocks, overflow, header refusals, a deterministic root |
| `LedgerCertificateTest` | Exact quorum, a short certificate, an outsider, a missing proposer, signatures checked before transactions |
| `LedgerVoteTest`, `LedgerRoundTest` | Every vote rule, a vote moved to another chain, the end of a round, genesis validators never lost, the size limit |
| `MempoolTest` | Slots, the vote and size limits, order, the re-check after a commit, heartbeats and progress |
| `LedgerTest` | Propose, sign and commit end to end, a refused double signature, the same block on a second proposal, restart from the log |
| `BlockLogTest` | A torn tail at every cut, a zero tail, damage in the middle, an impossible length, a rolled-back write |

`LedgerFixtures` and `CodecFixtures` build keys, blocks and random valid values. `FlakyChannel` wraps a real
file channel and fails a write after a chosen number of bytes; it is handed to the log through the
package-private `BlockLog.over`.

## What the implementation does not do yet

- **No answer to a missing proposer.** The proposer of a height is fixed, and a block from anyone else is
  refused, so a proposer that is down stalls that height until the engine finds another way.
- **Rounds follow the traffic.** With no empty blocks, a round of `n` blocks lasts as long as it takes to
  make them, and a change of validators waits for its end.
- **Signed heights are not stored.** See *Propose, sign and commit*.
- **Everything is kept in memory.** The log holds every block, the state every used reference, and a start
  replays every block and verifies every signature.
- **Work is repeated.** A commit checks the block twice, once to decide and once to apply it, and re-checks
  every waiting transaction afterwards.
- **No lock on the log file.** Two processes could open the same file.
- **Time has no unit.** A block must not be older than the tip, and nothing limits how far ahead it is.

## In the source

All paths are on the `ledger` branch of the [Hedgehog repository](https://github.com/unigrid-project/hedgehog),
under `ledger/src/main/java/org/unigrid/hedgehog/ledger/`.

- `LedgerApplication.java` and `Ledger.java` are the interface and its implementation.
- `LedgerState.java` holds the rules, the state root and the end of a round.
- `Mempool.java` holds the waiting transactions and the heartbeats.
- `BlockLog.java` is the file format and its recovery.
- `Block.java`, `BlockCodec.java`, `Mint.java`, `Vote.java` and `TransactionCodec.java` define the bytes.
- `ValidatorSet.java` and `LedgerGenesis.java` define the proposer, the quorum and the chain id.
- `ledger/src/test/java/org/unigrid/hedgehog/ledger/` holds the tests and their fixtures.
