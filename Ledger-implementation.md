# Ledger implementation

> **Upcoming.** This page describes the `ledger-node` branch. It is not part of a release, and details may
> change. The daemon does not start a ledger yet, see [What the implementation does not do yet](#what-the-implementation-does-not-do-yet).

This page is for a reader who wants to open the code of the ledger or to build on it. The concepts, what
the ledger records, how a block is agreed and why it needs more than two thirds of the validators, are on
the [Ledger](Ledger) page. Here are the classes, the byte layouts, the order of every check, the consensus
engine, the sign state, the driver and the way the node carries the traffic.

## The module

The ledger is the Maven module `ledger`, artifact `hedgehog-ledger`, with one package,
`org.unigrid.hedgehog.ledger`, exported by its `module-info.java`. It has no socket code. The
`application` module depends on it (`requires org.unigrid.hedgehog.ledger`) and supplies the transport, the
options and the packets, see [In the application](#in-the-application).

| | |
| --- | --- |
| Dependencies | BouncyCastle `bcprov-jdk18on` 1.85, SLF4J 2.0.20, Lombok 1.18.48 |
| Test dependencies | jqwik 1.10.2, Hamcrest 2.2, Jimfs 1.3.2 |
| Compiler release | 25, set in the parent `pom.xml` |
| Language features | Records, sealed `Transaction` and `Address`, pattern-matching `switch`, switch expressions |
| Run its tests | `mvn -pl ledger test` from the repository root, `-Dtest=BlockLogTest` for one class |

## The classes

**Rules and state**

| Class | Job |
| --- | --- |
| `Ledger` | Implements `ConsensusApp`: ties the state, the waiting transactions and the block log together |
| `LedgerState` | Balances, references, votes, validators, supply and the tip. Holds every validation rule and computes the state root |
| `LedgerAuthority` | What the ledger asks the node: which mints are due, and which mints, claims and transfers it accepts |
| `LedgerGenesis`, `Snapshot` | The start of the chain with the hash and total of the legacy snapshot, and the balances behind it |
| `MintSchedule` | Turns a height of the legacy chain into a time |
| `Mempool` | Waiting transactions and the newest heartbeat of each validator |
| `ValidatorSet` | The ordered keys with the proposer and quorum rules |
| `VerifiedSignatures` | Remembers the claims and transfers whose signatures were checked |

**Data**

| Class | Job |
| --- | --- |
| `Transaction`, `Mint`, `Vote`, `Claim`, `Transfer` | The four kinds of transaction. `Transaction` is sealed, so there are no others |
| `Address`, `AccountKey`, `LegacyAddress` | An Ed25519 public key or a 20-byte legacy address, and the sealed type over both |
| `LegacySignature` | Verifies a signature of the legacy wallet |
| `Reference` | A 32-byte single-use mint reference |
| `Block`, `Certificate`, `Endorsement`, `Precommit` | A header with its certificates and transactions, a view with its signatures, one signature, and what it covers |
| `Heartbeat`, `Status` | A validator's signed statement that it sees a tip, and an unsigned claim of where a chain stands |
| `BlockCodec`, `TransactionCodec`, `ConsensusCodec`, `WireCodec` | Byte encoding of blocks, transactions, consensus messages and the rest |
| `MerkleRoot`, `Digests`, `Ed25519`, `Hashing` | Hashing and signing, and a salted ranking of peer ids |
| `BlockLog` | The append-only file of blocks and its crash recovery |
| `BlockRequest`, `BlockBatch` | A request for blocks, and up to 16 blocks in answer |

**Consensus and node**

| Class | Job |
| --- | --- |
| `Consensus`, `ConsensusApp` | The voting engine for one validator, and the interface it uses to ask the ledger |
| `Message`, `Proposal`, `Ballot`, `Decision`, `BallotBox` | The three consensus messages and the box that counts the ballots of a height |
| `Action`, `Timeout`, `Timeouts` | What the engine asks its caller to do, a timer id, and the waiting times |
| `SignState`, `SignStore`, `SignStateFile` | What a validator has signed, and the file that keeps it |
| `LedgerNode` | One ledger, one engine and one sign state tied together |
| `ChainGuard` | Refuses blocks and statuses that contradict the chain held or a trusted checkpoint |

**Driver and network**

| Class | Job |
| --- | --- |
| `LedgerDriver` | The only caller of a node: intake, gossip, sync, promotion and halting |
| `NodeSupervisor`, `Promotion`, `Recency` | Replaces a node that failed, decides when an observer may vote, and remembers recent trouble |
| `Syncer`, `SyncState`, `PeerView` | Fetches blocks from a peer that is ahead, keeps the claims and doubts about peers, lists the peers |
| `Gossip` | Passes on what is new and charges the sender for what is forged |
| `Door`, `DoorKeeper`, `InboundLanes`, `QueueBudget`, `PeerLimiter` | Sorting, queueing and rate limiting of what arrives |
| `LedgerNetwork`, `LedgerPeer`, `Serial`, `Scheduler` | What the application provides: peers, a serial executor and timers |
| `NodeFactory`, `DriverOptions`, `Checkpoint` | Inside `LedgerDriver`: how a node is built, the settings, and the block a synced ledger must have |

Errors are `InvalidBlockException`, `CorruptLogException`, `CorruptSignStateException`,
`FileLockedException` and `BlockLogBehindException`. `Bytes` holds package-private helpers.

```mermaid
flowchart TD
    Driver[LedgerDriver] --> Supervisor[NodeSupervisor]
    Driver --> Network[LedgerNetwork]
    Supervisor --> Node[LedgerNode]
    Node --> Consensus
    Node --> Ledger
    Node --> SignState[SignStateFile]
    Consensus --> BallotBox
    Consensus -.asks.-> Ledger
    Ledger --> LedgerState
    Ledger --> Mempool
    Ledger --> BlockLog
    LedgerState --> LedgerAuthority
    LedgerState --> ValidatorSet
    LedgerState --> MerkleRoot
    BlockLog --> BlockCodec
    BlockCodec --> TransactionCodec
```

## Driving the ledger

A ledger is put together by the caller, in three steps:

1. `new LedgerState(genesis, authority)`, or with a `Snapshot` as a third argument;
2. `BlockLog.open(path)`, which creates the file and its directory if they are missing;
3. `new Ledger(state, log)`, with an optional clock as a third argument, which replays every block of the
   log into the state with all checks. A log that was tampered with makes the constructor throw
   `InvalidBlockException`. A replay is *vouched*, so it ignores what the authority says now.

The caller owns the log and closes it. The waiting transactions are kept by a `Mempool` that the ledger
creates itself, with room for 10,000 of them.

A node is built on top of that: `new LedgerNode(ledger, seed, timeouts, signStore, clock)`, where a null
seed makes an observer that follows and decides but never votes. In a running system nobody builds that by
hand. The `LedgerDriver` is given a `NodeFactory`, whose `create(signing)` must close the block log between
two builds, open the sign state only for a signing node and return a node whose `signs()` agrees.

| Method of `ConsensusApp` | What it does |
| --- | --- |
| `propose(height, view, proposer, time)` | The block for this height and view, with the proposer's endorsement still to come. Empty when it is not this key's turn, the height is not the next, or there is no work |
| `validate(block)` | Empty when the block is valid as it stands, but with no certificate required. Also refuses a block dated more than 30,000 ms ahead of the node's clock |
| `validateCertified(block)` | Empty when the block is valid with its certificate |
| `hasWork(time)` | Whether a transaction waits, a mint is due, or fees wait to be paid out |

`Ledger` adds `submit(Transaction)` and `submit(Heartbeat)`, which answer empty when accepted and the reason
otherwise; `blocksFrom(from, max)` and `hashAt(height)`, which read the log for peers without waiting for
a commit; `status()`; `validators()`, `height()`, `tipHash()`, `chainId()`, `round()`, `supply()`,
`balanceOf(Address)`, `stateRoot()` and `pending()`; and `isProgressing(now, window)`. `commit(block)` is
package-private: only `LedgerNode` commits. Every public method except `blocksFrom` and `hashAt` is
`synchronized`; `LedgerState` itself is not thread-safe and relies on that.

**The authority** has four methods, all of them the node's policy:

| Method | Asked |
| --- | --- |
| `due(time)` | When a block is proposed or work is looked for. The mints this node knows to be due, in a fixed order; the ledger leaves out the ones already made |
| `authorizes(Mint, time)` | When a mint is submitted, proposed or checked before a vote. The time is the node's clock on submit and the block's time otherwise |
| `authorizes(Claim)` | The same, for a claim |
| `authorizes(Transfer)` | The same, for the fee a transfer pays |

The last two have no default, so an authority that forgot one would not let anything through by accident.
None of them is asked when a block that already carries a certificate is checked: the state is then
*vouched* for, because more than two thirds of the validators asked their own authorities before they
voted. An exception from an authority is turned into the refusal `Could not be checked: <message>` and
logged, so a peer cannot crash the node with an item that makes the authority throw.

## Byte layouts

All integers are big-endian. Every fixed-size field is checked on construction and copied in and out, so a
record cannot be changed through an array it handed out.

| Item | Layout | Bytes |
| --- | --- | ---: |
| Address | type `1` and a key of 32, or type `2` and a legacy address of 20 | 33 or 21 |
| Mint | kind `1`, recipient address, amount 8, reference 32 | 74 or 62 |
| Vote | kind `2`, voter 32, candidate 32, action 1 (`1` add, `2` remove), round 8, signature 64 | 138 |
| Claim | kind `3`, public key 33 or 65, recipient key 32, signature 65 | 131 or 163 |
| Transfer | kind `4`, sender 32, recipient address, amount 8, fee 8, nonce 8, signature 64 | 154 or 142 |
| Block header | height 8, view 4, previous hash 64, time 8, state root 64, transaction root 64, last commit hash 64, proposer 32 | 308 |
| Endorsement | signer 32, signature 64 | 96 |
| Certificate | view 4, endorsement count 2, endorsements | up to 96,006 |
| Block | header, certificate, last commit (a certificate), transaction count 2, transactions | up to 355,322 |
| Genesis | `UGLEDGR3`, time 8, round length 4, key count 2, keys 32 each, snapshot hash 64, snapshot total 8 | |
| Heartbeat | validator 32, height 8, tip hash 64, time 8, signature 64 | 176 |
| Status | chain id 64, height 8, tip hash 64 | 136 |
| Block request | first height 8, most blocks 4 | 12 |
| Block batch | block count 2, then each block as a length 4 and its bytes | up to 16 blocks, 8 MiB |
| Ballot | kind `1`, type 1 (`0` prevote, `1` precommit), height 8, view 4, block hash 64, validator 32, signature 64 | 174 |
| Proposal | kind `2`, height 8, view 4, valid view 4, sender 32, signature 64, block length 4 and block, proof count 2, proof ballots of 173 bytes each | |
| Decision | kind `3`, block length 4 and block | |

A mint has no signature, and an amount of zero or less is refused. A transaction's id is the SHA-512 of its
encoding, so the id of a vote, claim or transfer includes its signature. The three consensus messages are
told apart by their first byte; a heartbeat, a status and a request are encoded alone, with their kind
given by the frame they travel in.

Decoding refuses a block with more than 1000 endorsements or transactions, truncated input, an unknown
transaction kind, an unknown address type, trailing bytes, and a header that names another last commit than
the block holds. A list is grown one decoded entry at a time and never sized from a count read off the
wire, so a forged count costs nothing until the bytes it promises are there. The largest block is two full
certificates of 1000 validators and 1000 claims.

**What a signature covers.** Each signature starts from `SHA-512(tag, chain id, …)`, so none can be replayed
on another chain:

| Signature | Tag | Covers after the chain id |
| --- | --- | --- |
| Vote | `Unigrid vote v1` | voter, candidate, action, round |
| Transfer | `Unigrid transfer v1` | sender, recipient with its type byte, amount, fee, nonce |
| Heartbeat | `Unigrid heartbeat v1` | validator, height, tip hash, time |
| Precommit, which signs a block | `Unigrid precommit v1` | height, view, block hash |
| Prevote | `Unigrid prevote v1` | height, view, block hash or nil |
| Proposal | `Unigrid proposal v2` | height, view, valid view, block hash, and a digest of the proof |

A claim is signed with the legacy wallet instead, over the text `claim <chain id> <recipient key>` in hex.
`LegacySignature` accepts a 65-byte signature on secp256k1 whose header byte says whether the key is
compressed (31 to 34) or not (27 to 30) and matches the key supplied, with the low `s` only. The message
hash is the double SHA-256 of `DarkNet Signed Message:\n` and the text, each with a length byte, so the text
must be plain ASCII and at most 252 bytes. The recovery id is not checked, so a claim is identified by its
address and never by its signature bytes. The compressed and uncompressed encodings of one key are two
different addresses. The key must hash (RIPEMD-160 of SHA-256) to the address being claimed.

## Hashes, signatures and roots

- **SHA-512** comes from the JDK, in `Digests`, over the concatenation of its parts.
- **Ed25519** is the plain algorithm, through the lightweight API of BouncyCastle in `Ed25519`. A key pair
  is made from a 32-byte seed, and `verify` is false for a signature that is not 64 bytes.
- **The Merkle root** has the tree shape of RFC 6962 with SHA-512. A leaf is hashed with a `0x00` prefix and
  an inner node with `0x01`, the left subtree takes the largest power of two below the leaf count, and a
  lone leaf is never duplicated. The root of nothing is the hash of nothing.
- **The block hash** is the SHA-512 of the 308-byte header alone, so a block has one identity whatever its
  certificate. The transactions are bound through the transaction root, a Merkle root over their ids, and
  the last commit through its hash in the header.
- **The chain id** is the SHA-512 of the genesis encoding, which includes the snapshot hash and total. The
  tip of an empty chain is the chain id, so the first block names the chain in its previous hash, and
  every later block names it through the one before.
- **Endorsements** are kept sorted by signer, so the same signatures always give the same bytes.
- **Verified signatures** of claims and transfers are remembered in a table of 10,000, oldest dropped
  first. Only successes are kept.

## The state and its checks

`LedgerState` holds the balances of keys and legacy addresses, the claims that redirect a legacy address to
its claimer, the number of transfers of each key, the set of used references, the votes of the round
(sorted by candidate, then action, then voter), the validator set and the one before it, the supply, the
unclaimed part of the snapshot, the fee pool, and the height, tip hash, tip time and tip certificate.

**Nothing is changed before it is known to be right.** Every block is checked and applied on a copy of the
state, and the copy replaces the state only when the whole block passed. A refused block leaves the state
as it was. `applicable` uses the same idea to pick transactions that fit together: it walks the
candidates in order on a scratch copy and keeps each one that is still valid after the ones kept before it.

**The state root** is a Merkle root over these leaves, in this order:

1. `H`, the height;
2. `S`, the supply;
3. `U`, the unclaimed part of the snapshot;
4. `P`, the fee pool;
5. `A`, the address, balance and transfer count of each account, sorted by address;
6. `R`, each legacy address and the key that claimed it, sorted;
7. `M`, each used reference, sorted;
8. `V`, each validator in the order of the set, which is also the proposing order;
9. `Q`, each validator of the set before this one, in order;
10. `T`, each open vote: candidate, action and voter, in vote order.

**A mint** is refused when its reference is already used (`Reference already used`), when the supply would
overflow (`Supply would overflow`), and when the authority does not authorise it (`Mint is not
authorized`). It credits the recipient, or the claimer if the recipient is a claimed legacy address, and
adds to the supply.

**A claim** is refused, in this order, when the address is already claimed, when its snapshot balance is
negative, when it is above what is left of the snapshot (`Claim is above what the snapshot has left`),
when there is nothing to claim, when the signature is not valid and when the authority does not authorise
it (`Claim is not authorized`). It pays the recipient what the snapshot owes plus the balance the ledger
holds on the address, removes the account, records the redirect and the reference, and lowers the
unclaimed amount. The supply does not change.

**A transfer** is refused, in this order, when its nonce is not the next (`Transfer nonce is N but the next
is M`), when it would overflow, when the balance does not cover amount and fee, when the signature is not
valid and when it pays less than the node demands (`Fee is below what this node demands`). It lowers the
balance by amount and fee, credits the recipient and adds the fee to the pool. A transfer to oneself costs
only the fee. The queue of the mempool uses a variant that lets a nonce in the future wait for the ones
before it.

**A vote** is refused, in this order, when the voter is not a validator, the vote is for another round,
the voter already voted on this candidate, the voter has cast 64 votes, the candidate is already a
validator (for an add) or is not one (for a remove), the set is full, the candidate is a genesis validator
being removed, and finally when the signature is not valid.

**A block** is checked in this order, and the first failure is its reason:

1. its place: the next height, the tip as previous hash, the proposer of that height and view, a time not
   older than the tip;
2. its content: 1 to 1000 transactions, or none while fees wait, and the transaction root they lead to;
3. the certificate by its shape: a view not earlier than the block's, at least a quorum of endorsements,
   every signer a validator, the signers strictly ascending so that each signs once;
4. the last commit by its shape, against the validators of the set before: none for the first block;
5. every signature in the certificate, against the precommit of the block;
6. every signature in the last commit, against the precommit of the block before;
7. the fees of the last commit's signers are paid out;
8. every transaction, in order, on the copy;
9. the end of a round, if this is its last block;
10. the state root, which must equal the root of the copy.

The cheap checks come before the signatures, which come before the transactions. A validator about to
vote runs `proposalRejection` instead: the place, the content, the last commit and its signatures, then
the transactions with the node's own authority asked at the block's time, the end of a round and the root.
It does not check the certificate, because a block with no certificate yet has not been vouched for by
anyone.

**Fees.** Every transfer adds its fee to the pool. At the start of the next block the pool is paid to the
signers of that block's last commit: each gets `pool / n`, and the remainder `pool % n` goes one unit each
to the first signers in key order. A signer can spend what it is paid in the same block. An empty block is
allowed only while the pool is above zero.

**A round ends** with the block whose height is a multiple of the round length. The votes are counted per
candidate and action, and a change passes when `votes * 3 > validators * 2`, so exactly two thirds is not
enough. Removals are taken out of the set first, then the added keys are appended in key order up to the
limit of 1000, and the votes start over.

**The proposer** of height `h` in view `v` is the key at index `((h - 1) % n + v) % n` of the set. **The
quorum** is `n * 2 / 3 + 1`, and one third is `n / 3 + 1`.

**Time** is in Unix milliseconds. A block must not be older than the tip, and the proposer uses the later
of its clock and the tip time. A validator refuses, before it votes, a block dated more than 30,000 ms
ahead of its own clock. A certified block is not refused for being ahead of the clock, but it must still
not be older than the tip.

**Due mints.** `MintSchedule(tipHeight, tipTime)` gives the due time of a spork height as
`tipTime + (height - tipHeight) * 60,000` ms and refuses a height at or below the tip. The ledger itself
only calls `due(time)`: it puts the mints that are due first among the candidates of a proposal, ahead of
the mempool, and cuts the list at 1000.

## The waiting transactions and heartbeats

A transaction waits in a slot: a mint is identified by its reference, a vote by its voter and candidate, a
claim by its legacy address and a transfer by its sender and nonce. A second transaction for a slot that
is taken is refused, except that a transfer may replace a waiting one by paying a strictly higher fee.

`submit` refuses, in this order, a taken slot, a full mempool (nothing is evicted, except that a transfer
may replace one), a validator that already has 64 votes waiting, and anything the current state refuses.
A transfer must have a nonce within 16 of the sender's next, and the transfers it waits behind must leave
its balance covered. `propose` takes the oldest 1000, with each sender's transfers in nonce order, and
keeps those that fit together. After a commit the transactions of the block leave, every remaining one is
checked again against the new state, and every heartbeat is dropped, since each was for the old tip.

A heartbeat is accepted when its validator is in the set, it names the current height and tip hash, it is
strictly newer than the one held for that validator and its signature is valid. `isProgressing` counts the
current heartbeats whose time is within the window on either side of `now`, so a heartbeat dated far ahead
does not count, and compares the count with the quorum. Nothing calls it yet.

## The consensus engine

`Consensus` is the voting side of one validator for one height, after Tendermint (Algorithm 1 of arXiv
1807.04938) with its rounds called *views*. It owns no clock, network or thread and is not thread-safe.
It is told an event, a message, a timeout or news of work, and returns `Action`s: `Broadcast(message)`,
`Schedule(timeout, delay)` and `Decide(block)`. It never looks inside a block; it asks `ConsensusApp`.

**The messages.** A *proposal* carries a block, its view and a *valid view*: `-1` for a new block, or the
earlier view in which the block gathered a quorum of prevotes, in which case the proposal carries those
prevotes as proof and the signature covers a digest of them. A *ballot* is a prevote or precommit for a
block hash, or for nil, the all-zero hash. A *decision* is a block with its certificate, which is how a
node that missed the vote catches up. A precommit's signature is exactly an endorsement.

**The rules**, tried after every event until none applies:

| Rule | What it does |
| --- | --- |
| Start a view | The proposer of the view asks the ledger to propose, or offers its valid block again. Every node sets a propose timer |
| Prevote | With the proposal of this view, the node prevotes the block if the ledger validates it and the node is not locked on another block, or its lock is from a view no later than the proposal's valid view. A re-proposal needs a quorum of prevotes as proof. Otherwise it prevotes nil |
| Lock and precommit | More than two thirds of prevotes for the proposal's block, in the prevote step: remember it as valid, lock on it, and precommit it |
| Precommit nil | More than two thirds of nil prevotes in the prevote step: precommit nil |
| Decide | More than two thirds of precommits for a block of a proposal the node holds, in that proposal's view, in any view: build the certificate and ask `validateCertified`. If that refuses, the node remembers it and does not retry within the view |
| Timers | Once more than two thirds of the prevotes of the view are in, a prevote timer starts, and on expiry the node precommits nil. Once more than two thirds of the precommits are in, a precommit timer starts, and on expiry the node starts the next view. On a propose timeout the node prevotes nil |
| Skip | If more than one third of the validators are heard in a higher view, go to the highest such view |

A ballot or proposal more than 32 views ahead is not stored, only noted as proof that its sender has
reached that view. A proposal is accepted only for this height, as the first of its view, from the
proposer of that view, with a valid signature and a block whose view agrees. The ballot box counts the
first word of a validator per type and view, and records a contradicting second one as `Equivocation`
evidence. Nothing consumes the evidence yet.

**Waiting times** (`Timeouts.DEFAULT`) are the base plus a step for each view, in milliseconds:

| Timer | Base | Step |
| --- | ---: | ---: |
| Propose | 3000 | 500 |
| Prevote | 1000 | 500 |
| Precommit | 1000 | 500 |

**A quiet chain** rests. When a precommit timer fires and the node has no work, no lock, no valid block, no
refused decision and has seen no proposal of this view or ballot of a later one, it stops its timers
instead of starting a new view. It resumes when
work arrives, or at the first message of the height. While it rests it re-sends what it signed for a
while, between 5 and 60 seconds depending on the view, and then goes silent.

**Commit** is done by `LedgerNode`, not the engine. For each `Decide` it calls `ledger.commit(block)`,
starts the engine at the next height, loops while that height decides at once (a network of one
validator), and saves the sign state. The driver then cancels the timers of the height and sends a status.

## The sign state

`SignState` holds only what this validator has signed for the height it is working on, and its position:
the view and step, the next view it may sign in, the block it is locked on and the valid block with their
views, and its proposals and ballots. Received messages are not stored; peers send them again. It holds at
most one proposal and two ballots per view, and none in a view above its own.

`SignStateFile` keeps it in a file the caller names:

| Part | Size |
| --- | ---: |
| Magic `UGSS` | 4 |
| Version `2` | 1 |
| Size of the validator set | 4 |
| Length of the payload | 4 |
| Payload | |
| SHA-512 of everything before | 64 |

A save writes `<name>.tmp`, forces it, moves it over the real file in one atomic step and forces the
directory, where the file system supports that, so a crash leaves the old state or the new one. A stale
`.tmp` is ignored. The first load or save takes an exclusive lock on `<name>.lock` and holds it until the
file is closed, so a second node over the same path gets `FileLockedException`. The set size is stored
because the set can change, and the largest accepted file is computed from it, for up to 4096 views.

`LedgerNode` calls `persist()` after every event and before the actions go back to the driver, so nothing
leaves the node that is not on disk. A write is skipped if the state equals what is on disk. On start:

- a state at a height below the next is ignored, because that height is decided;
- a state at the next height is restored, and the engine re-sends what it holds;
- a state above the next means the block log lost its tail, and start throws `BlockLogBehindException`:
  restore the tail from a peer and never delete the sign state.

A damaged file throws `CorruptSignStateException`: too short, wrong magic or version, a set size outside
1 to 1000, a length or checksum that does not match, or a payload that does not decode. A state that
`Consensus.restore` refuses, such as foreign signatures or a precommit with no lock behind it, stops the
node. If an event or
a save throws, the node stops and refuses further events; the driver builds a replacement from the same
files, which restores the last saved state. Observers neither read nor write a sign state.

## The driver

`LedgerDriver` is the only caller of a node. It is given a `NodeFactory`, a `Serial` executor, a
`Scheduler`, a `LedgerNetwork`, a `PeerLimiter`, a clock, `DriverOptions` and a seed, or none for an
observer. All its logic runs one task at a time on the `Serial`. Network threads only enqueue.

**Intake.** The network calls `onTransaction`, `onHeartbeat`, `onMessage`, `onStatus` and
`onBlockRequest`, each with the size of the frame, and `onPeerConnected` when a stream opens:

1. The `Door` sorts the item on the calling thread, from a snapshot the driver publishes after each run. A
   penalised peer is cut. A transaction or request is plausible; so is a heartbeat from a current
   validator, a status from a connected peer, a ballot or proposal for the next two heights from a
   validator, and a decision for the next height. The rest is junk.
2. `QueueBudget` bounds the queue in items and bytes, in total, per peer, and for junk, which gets a tenth.
   An item that does not fit is dropped and counted.
3. `InboundLanes` runs the control lane, which is never dropped, then at most 64 inbound items per run.
4. `PeerLimiter` takes a token per item. Block requests are served while the ledger can be read, the rest
   only while a node is ready.
5. `Gossip` and the node take the item.

**Limits** of the `PeerLimiter`: a token bucket per peer and per kind, and a shared one per kind, given as
capacity and refill per second.

| Kind | Per peer | Shared |
| --- | --- | --- |
| Transaction | 200 / 50 | 2000 / 500 |
| Heartbeat | 20 / 2 | 500 / 20 |
| Consensus | 2000 / 500 | 20,000 / 5000 |
| Status | 10 / 1 | 200 / 20 |
| Block request | 40 / 10 | 200 / 100 |

Junk draws from a bucket of 1000 / 250. A peer's score decays by 10 points a minute and a peer that reaches
100 is penalised for 60 seconds: dropped at the door, and its connections closed once. A refusal for the
peer's own empty bucket costs 1 point, and one for the shared bucket costs nothing. The limiter never counts
a clock set back. It protects the node and authenticates no one: a forwarder on the loopback address that
hands every connection to the node as one from the same host gives each its own id, buckets and score.

**Gossip.** A node sends what it makes itself to every peer. What it takes in as new it passes on to at most
`relayFanout` (8) other peers, ranked by a hash of the item and the peer id, never back to the sender. The
sender is charged only for what is provably forged: 1 point for a transaction with a bad signature, 2 for a
ballot from a non-validator or with a bad signature, a proposal from a non-proposer or a decision whose
certificate fails. Honest nodes differ in policy and state, so nothing else costs anything.

**Status and sync.** A status goes to all peers every `statusMillis`, after a decision (at most once a
second), to a peer when it connects, and after a sync that moved the ledger. `SyncState` keeps at most 256
claims of the form "peer X is at height H" and lets one lapse after twice the status interval. A peer that
stays silent is doubted for the status interval, doubling with each failure in a row up to ten minutes; a
peer that served a wrong block is doubted for ten. `Syncer` runs one request at a time, to a peer chosen
by: nodes this one dialled first, then the one that last delivered, then a salted hash. It starts on a tick
when a claim is one block above the ledger, and on a status two or more above. A request is
`BlockRequest(height + 1, 16)` with a timeout of 3 seconds. Each block of a batch goes through the node as
a decision, so it is checked in full, one block per task. A wrong first block costs the peer 50 points
and ten minutes of doubt, and an empty batch costs 5. Batches are paced 250 ms apart.

**Promotion.** A node with a seed starts as an observer. `Promotion` lets it vote when the grace period has
passed and either no peer claims a height above its ledger or its ledger has reached the highest claim, or
no request is outstanding. A status with another chain id costs its sender 10 points and is not counted.
On promotion the observer is closed and a signing node is built and started; if that fails, the observer
stays and the driver tries again with a delay that doubles to 60 seconds. A voting node is never demoted.

**Supervision.** `NodeSupervisor` holds the single node and never reuses one that threw. A failure of the
node itself restarts it at once; a second within `restartWindowMillis` halts the driver. A peer's item that
makes the node throw bans that peer and replaces the node: at once the first time, and after a delay that
doubles to 60 seconds for later ones within the window. A halt keeps the first reason, closes the node,
which releases the sign-state lock, stops the timers and keeps the ledger so blocks can still be served.
The reasons are a block that differs from the trusted checkpoint, two certified blocks at one height, a
chain that diverged, a node that could not be built or failed twice, a factory that built a node with the
wrong signing flag, an `Error` thrown in the node, and a failure of the driver's own machinery. `ChainGuard` checks certificates against the current validator set, so
it does not see a fork among an earlier set.

**Heartbeats.** A voting node signs one every `heartbeatMillis`, submits it to its own ledger and sends it
to all peers.

**Options** (`DriverOptions.DEFAULT`; every value must be above 0):

| Option | Default |
| --- | ---: |
| `tickMillis` | 1000 |
| `heartbeatMillis` | 10,000 |
| `statusMillis` | 10,000 |
| `graceMillis` | 30,000 |
| `restartWindowMillis` | 10,000 |
| `requestTimeoutMillis` | 3000 |
| `maxQueuedInbound` | 10,000 |
| `maxQueuedPerPeer` | 16 |
| `maxQueuedBytes` | 64 MiB |
| `maxQueuedBytesPerPeer` | 8 MiB |
| `relayFanout` | 8 |
| `trusted` | none |

A key node is built twice at each start, an observer and then a voter, and the log is replayed twice. The
driver starts the observer, checks the blocks already held against the checkpoint, and ticks once a second:
it re-sends held messages, looks for a sync, checks promotion and, if a node is ready, signs a heartbeat
and reports a status. `close()` ends the node, cancels the timers and completes `closed()`; a caller waits
for it before reopening the same files.

## In the application

The `application` module carries the ledger's traffic over the existing P2P stack and checks the options.
The ledger rides on the same UDP port and the same QUIC connections as the other protocols, 52883 by default.

- **The protocol.** `Network.getProtocols()` lists `hedgehog-ledger/0.0.1`, `hedgehog/0.0.4` and
  `gridspork/0.0.4`, in that order. The server and the client add the ledger pipeline when that list
  holds the ledger protocol, which it always does. A stream carries the ledger only if its connection
  settled on the first: `LedgerProtocol` reads the answer once per connection and does not cache a
  connection that has not finished its handshake, and `LedgerGateway.speaks` is the gate. `GET /version`
  lists the protocols.
- **The packets.** `Packet.java` has `LEDGER_TRANSACTION` 4000, `LEDGER_CONSENSUS` 4010, `LEDGER_HEARTBEAT`
  4020, `LEDGER_STATUS` 4030, `LEDGER_BLOCK_REQUEST` 4040 and `LEDGER_BLOCK_BATCH` 4050. A frame is the
  magic `0xBABE` (2 bytes), the type (2) and the size (4), then the body. The decoder bounds the size by
  type before it buffers anything, so a heartbeat or status has an exact size. A variable body has a 4-byte
  length, and a request and its batch carry an 8-byte request id that pairs them. A malformed frame closes
  only its stream, and so does a ledger packet on a stream that did not settle on the protocol.
- **The gateway.** `LedgerGateway` is an application-scoped bean that hands what the handlers receive to the
  attached driver, and drops it when none is attached. `attach(driver)` and `detach()` are the ends of the
  wiring. It also answers `speaks(stream)` and announces a stream to the driver on its first word.
- **The peers.** `NettyLedgerNetwork` implements `LedgerNetwork`: the open streams of the topology's nodes,
  plus the newest inbound streams that have spoken the ledger, at most 64 and two per id, each filtered by
  the protocol gate. One id is one peer, and the stream this node opened wins. `NettyLedgerPeer` is one
  stream: it sends a transaction, message, heartbeat or status as its packet, drops it quietly when the
  stream cannot take it, and pairs a block request with its batch. A peer's id is the IP address, the
  first 64 bits of an IPv6 address with `/64`, or `ip:port` on the loopback address, where the port is the
  socket's until the peer's Hello gives the port it listens on.
- **The options.** `LedgerOptions` is mixed into `daemon`: `--ledger`, `--ledger-key`, `--ledger-genesis`
  and `--ledger-trusted`. `LedgerSetup.validate()` runs at start, when `--ledger` is given. It loads the
  key file, checks that the genesis file is a regular file and parses the checkpoint as
  `<height>:<128 hex characters>`, with a height of at least 1.
- **The key file.** `LedgerKeyFile` reads one line of 64 hexadecimal characters, the seed of the
  validator. `create` refuses an existing path, writes a temporary file with owner-only permissions and
  publishes it with a hard link, which fails if the path is taken, so a key is never replaced; only a
  file system without hard links gets a plain move. `load` refuses a file that a group or others can
  read, with the advice to run `chmod 600`, wherever POSIX permissions exist, and reads at most 128
  bytes. A seed is never printed.
- **The command.** `hedgehog util ledger-key-generate <file>` creates a key file with `create` and prints
  the public key, as it is put in a genesis. It fails if the file exists.

## The block log

A record is `length (4)`, `CRC32C of the length (4)`, `CRC32C of the block (4)` and the block itself. There is
no header for the file as a whole. `append` writes the record, forces the channel with `force(false)` and
only then keeps the block in memory. If a write fails, the file is cut back to where the record began, so
the next block does not land behind half a record; if even that fails, the next open repairs it. `range`
copies a window of the log for a peer.

`open` reads the file from the start and decides what each record is:

| What it finds | What it does |
| --- | --- |
| A header or data cut short | Torn last write: drops the rest, with a warning |
| A length that fails its checksum, and only zeros to the end of the file | Torn last write: drops the rest, with a warning |
| A length that fails its checksum, and anything else after it | Refuses with `CorruptLogException` |
| A good length checksum, but a length below 0 or above the largest block, 355,322 bytes | Refuses |
| A block checksum that fails on the very last record | Torn last write: drops it |
| A block checksum that fails with more records behind it | Refuses |
| A record whose checksums pass but which does not decode | Refuses |

A refusal leaves the file untouched. The state is not stored at all; it is rebuilt from the blocks by the
`Ledger` constructor. The log has no lock of its own: only the sign state is locked, so a driver opens one
node per data directory and closes it before it opens another over the same files.

## Errors and logging

Rejections that are expected, such as a bad transaction or block, are returned as a readable reason in an
`Optional<String>`. An exception is thrown where the caller made a mistake or the data cannot be trusted:
`InvalidBlockException` for a refused block in `apply` and `commit`; `IllegalArgumentException` for a
malformed value or a second endorsement; `CorruptLogException` and `CorruptSignStateException` for a log or
sign state that cannot be trusted; `FileLockedException` for a sign state held by another node;
`BlockLogBehindException` for a log that lacks blocks the sign state has passed; and `ArithmeticException`
where a sum would overflow, which a check turns into `Could not be checked`. Logging is a warning when a
torn record is dropped, one when a check could not be made, and what the driver reports when it halts or
replaces a node.

## Tests

The tests use jqwik properties and examples, with Hamcrest assertions and a small `Expect.assertThrows`.
Every test that touches a file uses a Jimfs file system.

| Test | Covers |
| --- | --- |
| `AccountKeyTest`, `AddressTest`, `ReferenceTest` | Size, equality, order, both address kinds, copies, derived references |
| `MintTest`, `VoteTest`, `ClaimTest`, `TransferTest`, `HeartbeatTest` | Encodings, and that every field is under the signature or the id |
| `LegacySignatureTest` | Both key encodings, low `s`, a header that must match the key, ASCII only, a vector made by an independent implementation |
| `TransactionCodecTest`, `BlockCodecTest`, `CertificateTest` | Round trips including the largest block, every truncation, trailing bytes, count limits |
| `DigestsTest`, `MerkleRootTest`, `Ed25519Test` | Hashing, tree shape for odd and empty inputs, a published Ed25519 test vector |
| `BlockTest`, `ValidatorSetTest`, `LedgerGenesisTest` | Header size, a hash that ignores the certificate, quorum for every set size, rotation by view, a chain id that commits to every field |
| `MintScheduleTest` | The height-to-time rule, overflow and negative values |
| `LedgerStateTest`, `LedgerClaimTest`, `LedgerTransferTest`, `LedgerFeeTest`, `LedgerConservationTest` | Mints, claims, transfers, fee payout, and that no money is made or lost |
| `LedgerCertificateTest`, `LedgerLastCommitTest`, `LedgerVoteTest`, `LedgerRoundTest` | Exact quorum, views, the last commit, every vote rule, the end of a round, genesis validators never lost |
| `LedgerClockTest`, `LedgerWorkTest`, `LedgerValidateTest`, `LedgerAuthorityTest`, `LedgerBlacklistTest` | Due mints, the 30-second limit, what counts as work, certified blocks that policy would refuse, a throwing authority |
| `MempoolTest`, `MempoolTransferTest` | Slots, limits, the nonce window, replacing by fee, heartbeats and progress |
| `LedgerTest`, `LedgerServeTest` | Propose, validate and commit end to end, restart from the log, serving blocks |
| `BlockLogTest` | A torn tail at every cut, a zero tail, damage in the middle, an impossible length, a rolled-back write |
| `ConsensusViewTest`, `ConsensusViewsTest`, `ConsensusRestoreTest` | One view, view changes, timers, locks, proofs, resting, restoring a saved state |
| `ConsensusSimulationTest`, `LedgerNetworkTest` | Many nodes on a simulated network with delays, loss, partitions, crashes and restarts from disk |
| `SignStateTest`, `SignStateFileTest`, `LedgerNodeTest`, `ChainGuardTest` | The format, every damaged byte, atomic save, the lock, save before send, a log behind the sign state |
| `LedgerDriverTest`, `LedgerDriverSyncTest`, `LedgerDriverDoorTest`, `LedgerDriverNetworkTest`, `PeerLimiterTest`, `WireCodecTest` | Events, forwarding, scoring, halting, sync and promotion, queue limits, drivers on a virtual network |

In the application, `LedgerSyncNetworkTest` runs real QUIC servers on one host and syncs, gossips and halts on
a wrong checkpoint; `NettyLedgerNetworkTest` covers peer naming, ordering and limits; and further tests cover
the protocol gate, the pipeline and the options.

`LedgerFixtures` and `CodecFixtures` build keys, blocks and random valid values. `FlakyChannel` wraps a real
file channel and fails a write after a chosen number of bytes; it is handed to the log through the
package-private `BlockLog.over`. A simulated network, a virtual-time memory network and a manual scheduler
drive the engine and the driver.

## What the implementation does not do yet

- **Nothing starts the ledger.** No code outside the tests builds a `LedgerDriver`, opens the log and sign
  state, loads a genesis or calls `LedgerGateway.attach`. The `--ledger` options are checked and then
  ignored, there is no genesis that comes with the node, and the node factory is not written.
- **No authority in the node.** Nothing implements `LedgerAuthority` outside the tests. `MintSchedule` and
  `Snapshot` have no production user, so nothing yet turns the mint storage spork of
  [Grid sporks](Grid-sporks) into mints, or the legacy snapshot into claimable balances.
- **No REST endpoints or commands** for the ledger.
- **Heartbeats go unused.** `isProgressing` has no caller.
- **No penalty for equivocation.** The evidence is recorded and lost at the next start.
- **Waiting transactions are not stored.** A restart drops them.
- **Signed heights depend on the file.** A sign state that is deleted or replaced by an older copy is not
  noticed, and the directory is not flushed on Windows or an in-memory file system.
- **A fork among an earlier validator set goes unseen.** `ChainGuard` checks certificates against the
  current set only.
- **Rounds follow the traffic.** With no empty blocks, a round of `n` blocks lasts as long as it takes to
  make them, and a change of validators waits for its end.
- **Everything is kept in memory.** The log holds every block, the state every used reference, and a start
  replays every block and verifies every signature, twice for a validator.
- **Work is repeated.** A block is checked with its certificate when the engine decides, again when the
  ledger commits it and a third time when the state applies it, and every waiting transaction is checked
  again afterwards.
- **No lock on the log file.** Two processes could open the same block log.

## In the source

- `ledger/src/main/java/org/unigrid/hedgehog/ledger/ConsensusApp.java`: the interface the engine asks the ledger through
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/Ledger.java`: its implementation, tying the state, the waiting transactions and the log together
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/LedgerState.java`: the rules, the state root and the end of a round
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/LedgerAuthority.java`: the questions the node answers
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/MintSchedule.java`: a spork height turned into a time
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/Snapshot.java`: the legacy balances the genesis commits to
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/Mempool.java`: the waiting transactions and the heartbeats
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/BlockLog.java`: the file format and its recovery
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/Block.java`: the header, the certificates and the transactions, with `Certificate.java` and `BlockCodec.java` beside it
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/TransactionCodec.java`: decoding of the four transactions, defined in `Mint.java`, `Vote.java`, `Claim.java` and `Transfer.java`
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/LegacySignature.java`: the proof of a claim; `Address.java` and `LegacyAddress.java` define the accounts
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/ValidatorSet.java`: the proposer and the quorum
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/LedgerGenesis.java`: the start of the chain and the chain id
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/Consensus.java`: the voting engine, with `BallotBox.java`, `Proposal.java`, `Ballot.java` and `Timeouts.java`
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/SignStateFile.java`: the file of what was signed, with `SignState.java`
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/LedgerNode.java`: one ledger, one engine and one sign state together
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/LedgerDriver.java`: a node run against a network
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/NodeSupervisor.java`: replacing a node that failed
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/Syncer.java`: fetching blocks from a peer that is ahead
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/Gossip.java`: passing on what is new
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/PeerLimiter.java`: the rate limits and penalties
- `ledger/src/main/java/org/unigrid/hedgehog/ledger/WireCodec.java`: the encodings of heartbeat, status, request and batch
- `application/src/main/java/org/unigrid/hedgehog/service/ledger/LedgerGateway.java`: where the pipeline hands packets to the driver
- `application/src/main/java/org/unigrid/hedgehog/service/ledger/NettyLedgerNetwork.java`: the peers, with `NettyLedgerPeer.java` for one stream
- `application/src/main/java/org/unigrid/hedgehog/service/ledger/LedgerSetup.java`: the check of the ledger options at start, with `LedgerKeyFile.java` for the key
- `application/src/main/java/org/unigrid/hedgehog/command/option/LedgerOptions.java`: the command-line options
- `application/src/main/java/org/unigrid/hedgehog/command/util/LedgerKeyGenerate.java`: `util ledger-key-generate`
- `ledger/src/test/java/org/unigrid/hedgehog/ledger/`: the tests and their fixtures
