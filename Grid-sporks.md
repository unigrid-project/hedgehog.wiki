# Grid sporks

> **After 0.0.8.** The storage spork, type 1030, with its REST resource and `gridspork-get` and
> `gridspork-set` support, is on the `master` branch and not in release 0.0.8. So are the `block`, `cliff`
> and `percent` fields of a vesting schedule, the ledger blacklist and ledger fee sporks, the mint
> storage entries that name a ledger account, and the board keys spork, type 3000, with the chain of
> changes to the board keys. Release 0.0.8 has the mint storage, mint supply, vesting storage and
> statistics key sporks, and all of the co-signing described below.

A *grid spork* is a small, signed settings record that every node on the Unigrid network holds and
passes on to its peers. Sporks let the network's key holders change shared parameters, such as the
maximum coin supply or the rules for network storage, on every node at once, without a software
release and without a consensus round. A node accepts a change only if two different trusted keys
signed it, so no single key can alter the network on its own.

## What a spork holds

Each spork has a type, a current value, the previous value, a timestamp for each and the signatures that
authorise it. The previous value is always a full copy of the value it replaced, never a difference. A
node keeps at most one spork of each type. A mint storage spork holds at most 16,384 entries, a vesting
storage spork at most 4,096 schedules, and a signature history at most 4,096 entries.

| Type | Id | What it carries | A change is |
| --- | ---: | --- | --- |
| [Mint storage](#mint-storage-1000) | 1000 | Amounts credited to an address at a chain height | A *grow*: adds or replaces entries |
| [Mint supply](#mint-supply-1010) | 1010 | The network's maximum supply | A *set*: replaces the value |
| [Vesting storage](#vesting-storage-1020) | 1020 | Vesting schedules per address | A *grow*: adds or replaces an address |
| [Storage](#storage-1030) | 1030 | The parameters of [Network storage](Network-storage) | A *set*: replaces the value |
| [Statistics public key](#statistics-public-key-2001) | 2001 | A public key held as text | Cannot be changed from Hedgehog |
| [Board keys](#board-keys-3000) | 3000 | The chain of changes to the keys that sign sporks | A *change*: appends one change to the chain |

The [Ledger](Ledger) adds two more, the ledger blacklist (1040) and the ledger fee (1050), and gives the
mint sporks a use, see [Ledger sporks](Ledger-sporks). The upcoming `socks-proxy` branch uses the
id 1040 for the communication spork instead, which switches on the [SOCKS proxy](SOCKS-proxy).

A *set* replaces the whole value. A *grow* starts from the value already stored, or from the value of a
proposal still waiting for its second signature, so several changes can go into one co-signature. No
change can remove an entry. A spork of a type the node does not know is ignored and logged at debug level.

### Mint storage (1000)

Holds amounts to be credited later: a map from an address and a block height of the legacy chain to an
amount of coins. One entry credits that amount to the address at that height. The legacy chain does not
mint these amounts, so Hedgehog adds those whose height lies above the current chain height to the
balance that `/bootstrap/address` reports, see [Legacy chain snapshot](Legacy-chain-snapshot).

The [Ledger](Ledger) has no block heights, so it turns each height into a time: the time of the last block
of the snapshot plus one minute for every height after it. It mints the amount when that time comes.
Entries at or below the snapshot's last height are already in the snapshot balances and are never minted
again. An entry may also name a ledger account, with a time in seconds in place of the height, see
[Ledger sporks](Ledger-sporks#mint-storage).

An entry with the same address and height as an existing one replaces its amount.

Read it with `gridspork-get mint-storage`. Propose an entry with
`gridspork-grow mint-storage --address <address> --height <height> -D <amount>`, with a board key in `-k`,
`--key-file` or `$HEDGEHOG_BOARD_KEY`; the command signs the next version on the machine and hands it to
the node in wire form. `GET /gridspork/mint-storage/{address}/{height}` reads one entry back. No JSON
request changes a spork.

### Mint supply (1010)

Holds one number, the maximum coin supply, which is zero until a value is set. Hedgehog stores and
distributes it and shows it in `GET /gridspork`, and the [Ledger](Ledger) mints nothing beyond it. Release
0.0.8 enforces nothing of it. It is the only spork of a release with the *governed* flag, which is meant to
send a change to a vote of the network. Nothing checks that flag yet.

Read it with `gridspork-get mint-supply`. Propose a value with
`gridspork-set mint-supply -D <number>` and a board key; the command signs it on the machine and hands it to
the node in wire form. No JSON request changes a spork.

### Vesting storage (1020)

Holds one vesting schedule per address. A schedule has these fields:

| Field | Meaning |
| --- | --- |
| `amount` | The amount that vests; can be empty |
| `start` | When the schedule starts |
| `duration` | How long it runs |
| `parts` | The number of parts it is divided into |
| `cliff`, `percent`, `block` | Stored with the schedule; Hedgehog gives them no meaning (after 0.0.8) |

Hedgehog stores and distributes the schedules and calculates no releases from them. Proposing a schedule
for an address replaces the schedule that address already has. A new address is an old-style Unigrid
address or a ledger account of 64 lower-case hex characters; the node refuses another at
`/gridspork/wire` with `The vesting of <address> is to an address that is neither an old-style Unigrid
address nor a ledger account of 64 lower-case hexadecimal characters`. No command sets this spork: it can
be submitted only in wire form, by a program that builds and signs the spork itself. Read it with
`GET /gridspork/vesting-storage` or `GET /gridspork/vesting-storage/{address}`.

### Storage (1030)

Holds the parameters of [Network storage](Network-storage) and [Erasure coding](Erasure-coding). Storage
stays switched off on a node until a valid storage spork has been accepted. The values below are the
defaults of a new proposal.

| Parameter | Default | Allowed | What it sets |
| --- | ---: | --- | --- |
| `maxBytesPerNode` | 10 GiB | 0 or more | Disk quota of a gridnode |
| `chunkSize` | 1 MiB | A multiple of `fragmentSize`, large enough for its tag and manifest | Size of an encrypted chunk |
| `fragmentSize` | 64 KiB | Above 0 | Size of a fragment |
| `maxOuterDataChunks` | 32 | 1 to 255 | Data chunks in a stripe |
| `outerParityPercent` | 50 | 0 to 200 | Parity chunks of a stripe, as a percentage of its data chunks |
| `innerParityPercent` | 50 | 0 to 200 | Parity fragments of a chunk; 16 data and 8 parity make the 24 guaranteed fragments |
| `maxParityPercent` | 100 | `innerParityPercent` to 25500 | Upper bound on the fragments of a chunk |
| `repairIntervalMinutes` | 60 | 1 or more | Length of a repair epoch |
| `repairThresholdPercent` | 50 | 1 to 100 | Share of the parity fragments that must be missing before repair starts |
| `tombstoneDays` | 30 | 1 to 65535 | How long a delete is remembered |
| `manifestCopies` | 3 | 1 to 16 | Copies of the manifest written per upload |
| `placementSlack` | 8 | 0 to 255 | Extra gridnodes ranked beyond the fragments of a chunk |
| `extraPoolPercent` | 20 | 0 to 90 | Share of the quota that the non-guaranteed fragments may use |

The stripe and chunk limits also require that data and parity together stay within 255 chunks, and the
fragments of a chunk within 255 fragments. The REST interface answers 400 with the reason when a proposal
breaks a rule. A node does not validate a value that arrives from a peer, but it keeps storage switched
off while its stored value is invalid.

Read it with `gridspork-get storage`. Propose a value with `gridspork-set storage -D '<json>'` and a board
key; the command prints the stored and proposed data, signs on the machine and prints the answer, such as
`202 Accepted` and the proposal with its digest. No JSON request changes a spork.

### Statistics public key (2001)

Holds a public key as text, empty by default. A value is hexadecimal digits and nothing else; the node
refuses another at `/gridspork/wire` with `The public key of the statistics is hexadecimal digits and
nothing else`. Nothing in Hedgehog reads it. It has no REST resource or CLI command, and Hedgehog never
creates a new version of it, so it exists on a node only when it arrives from a peer or is already in
`spork.db`. It is left out of the periodic publish described below.

## Board keys (3000)

The board keys sign every other spork. Type 3000 carries the chain of changes to them: each change lists
the keys that are active after it, and a node that holds no spork of this type goes by the keys built into
the release. The chain is how the board replaces a key without a release.

**The chain.** The first change follows on the *root*, the SHA-512 digest of the tag `hedgehog/board-keys/1`,
the epoch number 1 and the built-in keys in ascending order. A change holds these fields:

| Field | Content |
| --- | --- |
| `sequence` | Its place in the chain, from 0 |
| `madeAt` | When it was made |
| `previous` | The digest of the change before it, or the root |
| `active` | The keys active after it, 2 to 16, in ascending order |
| `approvals` | A signature of the change by each key that approved it, at most 32, in ascending order of their keys |

A change holds when it follows on the change before it or the root, lists 2 to 16 keys of P-521 in
lower-case hex, in ascending order without repeats and not the same set as the keys before it, and carries
approvals in ascending order of their keys: a quorum of the keys active before it and every key it adds.
The quorum is `max(2, n/2+1)` of the n keys before it, so two keys approve a board of two or three and
three approve a board of four. No other key approves a change. An approval signs the tag
`hedgehog/board-keys/change/1` and what the change decides, which is its sequence, its time, the digest
before it and its keys. The digest a change follows on is the SHA-512 of the tag
`hedgehog/board-keys/link/1` and the same bytes without the approvals, as whoever holds a change can drop
an approval beyond the quorum.

A chain holds at most 64 changes, a change at most 16 keys and at most 32 approvals. A chain of 64 changes
has no next: `util board-keys propose` refuses another with `Nothing was proposed: The chain of board keys
holds 64 changes, the most it can; a release with a new root starts a new one`.

The head of the spork is signed and co-signed by two different keys of the active set that its own chain
ends in, whatever keys the node goes by at the time. Its signature log may name any key that was ever
active, the built-in keys included, so the history stays readable after a key is switched off. A node
replaces a version only with one that holds the stored chain and adds to it, or that holds the same chain
and is newer. No other chain takes its place, however new, and a change that follows on another version is
refused. The 60-minute window that bounds a data-changing sibling, and the first-version rule of the other
types, do not apply. An approval of a change and the head of a version of the board keys take signatures in
one form only: DER of the shortest length, with the lower of the two values of `s`.

**Reading the chain.** `gridspork-get board-keys` prints what `GET /gridspork/board-keys` answers:

| Field | Content |
| --- | --- |
| `epoch` | 1 |
| `builtInKeys` | The board keys built into the release, or the private network's `--network-keys` |
| `chain` | The changes, each with `sequence`, `madeAt`, `previous`, `active` and `approvals`, each approval with `key` and `signature` |
| `active` | The keys active now |
| `inactive` | The keys that were ever active and are not now |

A node that holds no spork of the type answers an empty `chain`, and `active` and `inactive` as the keys it
goes by.

**Making a change online.** The change file holds no secret: it lists the keys before and after and the
approvals, and passes from one board member to the next.

1. A member proposes the change on a machine with a copy of a spork database, or without one for a network
   that holds no board keys yet:
   `hedgehog util board-keys propose --spork-db <file> --activate <key> --deactivate <key> --output <change file>`.
   `--activate` and `--deactivate` repeat. The command prints `sequence: <n>`, each key before the change as
   `before: <key>`, each key after it as `after: <key>`, `quorum: <q> of the <n> keys active before it`,
   each added key as `approve too: <key>` and `output: <file>`. It refuses through
   `Nothing was proposed: <reason>` a chain that does not hold from the root of this machine, a change that
   changes nothing, one that leaves fewer than 2 or more than 16 keys, an added key that is already active
   and a key to switch off that is not: `The change changes nothing; give --activate or --deactivate`,
   `A change leaves 2 to 16 keys active, not <n>`, `<16 hex> is already active`, `<16 hex> is not active`.
   The output file must not exist: `--output <file> exists and is not overwritten`.
2. Every member who is to approve runs
   `hedgehog util board-keys approve <change file> --spork-db <file> -k <key>`, or gives the key with
   `--key-file` or `$HEDGEHOG_BOARD_KEY`. The command verifies the chain the file follows on from the root
   and takes the keys active before the change from that chain, not from the file, so a file that hides a
   key is refused:
   `The change of the board keys is refused: the keys active before it are <keys>, not <keys> as the change
   file says`. The key must be active before the change or added by it, or
   `The board key is neither active before the change nor added by it, so it does not approve it`. The
   approval is written into the file, in place of an earlier approval by the same key, and the command
   prints `approvals: <n> of <q> that the keys before it need` and
   `added keys that approved it: <a> of <b>`.
3. A member proposes the spork with the change against a node:
   `hedgehog cli gridspork-set board-keys -D <change file> -k <key>`. The key must be one of the keys the
   change makes active. Add `--first-version` when the node holds no spork of the type; without it the
   command prints `The node holds no BOARD_KEYS spork, so nothing was signed; give --first-version to make
   the first version of it`. The command appends the change to the stored chain, verifies the whole chain
   and signs the head with the key. A change that switches off a key which signed a spork that the node
   holds and that is counting is refused unless `--allow-uncounted` is given, since that spork would count
   for nothing until keys that stay sign it again: `the change switches off keys that signed sporks the node
   holds, which would count for nothing until keys that stay sign them again: <TYPE> signed by <16 hex> and
   <16 hex>; ... . Renew them first with keys that stay, or give --allow-uncounted`.
4. A second member co-signs with `hedgehog cli gridspork-cosign -k <key of B> <digest>`, where the key is
   another key of the new active set. The node stores the spork once both signatures hold, goes by the new
   chain and passes the spork on to its peers.

Both read the result with `gridspork-get board-keys`. Every `cli` command that signs installs the chain of
its node before it judges a key, and refuses a node whose chain does not hold from the root of this machine
or that its own keys did not sign: `The board keys that the node holds do not hold from the root of this
machine, or two of their keys did not sign them (see --network-keys)`.

**Making a change offline.** A board that does not want to build the spork on a node writes it into a spork
database file instead:

1. `hedgehog util board-keys apply <spork database> --change <change file> --output <new file>` writes the
   database with the change appended. Its board keys spork is a first version that no one signed. The
   command prints `board keys: <n> changes`, each active key as `active: <key>` and `output: <file>`. It
   refuses a change file it cannot read with `Cannot read the change of the board keys <file>: <reason>`,
   a change that does not follow on the chain with `The change of the board keys is refused: <reason>`,
   and one that breaks the rules of the chain with `Nothing was applied: <reason>`.
2. Two members run `hedgehog util spork-db sign` on the output, one after the other, with different keys
   that the change makes active. The first signs the board keys spork, and every other spork in the file
   that two active board keys did not sign, as a first version of its data; the second co-signs it.
3. `hedgehog util spork-db import <file>` installs the result on the node, which then publishes the spork
   to its peers. The import refuses a file whose chain does not carry on the chain of the node, see
   [Signing a spork database again](#signing-a-spork-database-again).

**The record of the longest chain.** A command line keeps the longest chain it verified in
`board-keys-<16 hex of the root>.seen` in its user data directory, with `board-keys-<16 hex of the
root>.seen.lock` beside it. A longer chain takes the record's place, and the command prints each change it
added:

```console
Recorded in /home/user/.local/share/hedgehog/board-keys-7b1e04aa9d2c8f31.seen the 1 change of the board keys that the node holds; a node or a file that holds less of the chain, or another chain, is refused from now on:
  change 0, made at 2026-10-24T10:00:00Z, adds 3f2a5b7c9d1e4f60, switches off none, approved by 44f21a0c9b7e6d18 7c0e35b9a1d24f68
```

From then on a node or a file that holds no chain is refused with `The node holds no board keys, while
this machine verified <n> changes before (<file>): it is behind the board or holds changes of it back, and
nothing goes by the keys it makes active. Use one that holds the whole chain, or delete <file> only to
start over from the chain that the release ships.`, with `The file <file> holds` in place of `The node
holds` when a command reads a file. A chain with fewer changes is refused in the same words, beginning
`The node holds 1 change of the board keys, fewer than the 2 that this machine verified before (<file>)`;
one that parts from the record names the change:

```console
The node holds a chain of the board keys that parts at change <i> from the one that this machine verified before (<file>):
  verified here: change <i>, made at <time>, adds <keys|none>, switches off <keys|none>, approved by <keys|none>
  held there: change <i>, made at <time>, adds <keys|none>, switches off <keys|none>, approved by <keys|none>
Nothing goes by the keys of a chain that parts from the one verified here. Find out which of the two the board made, and delete <file> only to start over from the chain that the release ships.
```

A record that cannot be read ends the command with `The record of the board keys <file> cannot be read:
<reason>; delete it only to start over from the keys built into the release`. Delete a record only to start
over; with no chain shipped by this release, that is the built-in keys. The `cli` commands that sign a
spork read the chain of the node and keep the record, and so do `util board-keys propose` and `approve`
with `--spork-db`, `util board-keys apply` and `util spork-db sign`. A private network has a root of its
own and a record of its own beside it.

**Releases and forks.** A release may ship a chain as `/board-keys/release.chain`. A node, a command line
and a util command go by it before anything else, and every chain they take holds it; a release whose chain
does not hold from its root does not start. This release ships no chain. A private network has its own root
and goes without it.

Until a release ships a chain or counts the epoch up, a quorum of any key set that the board ever had can
sign a chain from the built-in root that a node which starts fresh takes, since a fresh data directory has
no record yet. A key that the board switched off must therefore be destroyed, and a release made after a
change of the board keys ships the chain or counts the epoch up. A new epoch starts from new built-in keys
and makes every change before it void.

A node that holds a chain and receives another chain of which neither holds the other keeps its own, and
logs once for each such chain `The chain of board keys of the spork <digest> is a fork of the chain this
node holds, which it keeps; a release with a new root, or an import of the chain of the board on each node,
mends a fork`.

Two stolen keys of the four built-in keys can sign any ordinary spork, as any two active keys can, but they
cannot change the board keys: a change needs three of the four. If two of the four are stolen, the board
cannot switch them off either; a release with a new root is needed to remove them.

**On the network.** A node publishes the board keys first, before the other sporks, to each peer every
three minutes and whenever a connection comes up. The spork travels only over a connection that settled on
`hedgehog/0.0.9` or on the ledger protocol, as a node of 0.0.8 cannot read the type, see
[Peer-to-peer network protocol](Peer-to-peer-network-protocol#what-nodes-say-to-each-other). A node of
0.0.8 refuses every spork signed by a key it does not know, so it must be upgraded before the board keys
change. It cannot read a `spork.db` that holds a board keys spork either, and moves the file aside as
`spork.db.unreadable-<epoch seconds>`.

**A known limit.** An attacker who holds at least eight distinct /16 networks, enough of them that a node
dials, can delay sporks over P2P: those connections share three quarters of the node's checks, and eight of
the attacker's networks can spend that pool's node ceiling. The board can then submit the spork over REST to
more nodes; REST submissions are not limited by that budget.

## Who may change a spork

Trust comes from the *board keys*. The default of the `--network-keys` option is the four board keys of
Stiftelsen The Unigrid Foundation, and an operator can override it on the command line; a change of the
board keys replaces them without a release, see [Board keys](#board-keys-3000). An ordinary spork's head
must be signed by two different keys active now, and every entry of its signature log by a key that was
active at some time; the board keys spork is signed by two keys of its own chain. A key that the board
switched off signs nothing new, but the history it signed stays valid.

The `cli` signing commands read the chain of the node they talk to and go by the keys it makes active;
`--network-keys` gives them the built-in keys that the chain is rooted in. A private network passes its own
list to its nodes and to every signing command. A node goes by a chain only when it is longer than the one
it holds, so a chain that does not grow is one it has moved past, or a fork, against which it keeps its own.

Signatures use ECDSA with SHA-512 on the P-521 curve. A change needs two of them, from different active
board keys, and both cover exactly the same bytes: the type, flags, both timestamps, the current and previous
values and the signature history described below. Those bytes are the spork's own wire encoding, so a
node that receives a spork from a peer checks exactly what the signer signed. A change to the governed
mint supply spork may instead be put to a vote of the network; that path is not in Hedgehog yet.

An incoming spork is compared with the stored one first, so a spork that is not newer costs no signature
check. The checks are paid from the budget under [Key facts](#key-facts), and a co-signed spork that is
accepted gives its checks back, so a peer that sends several genuine sporks in a row has each of them
checked. A proposal gives nothing back.

## Co-signing a change

A change takes two board members. The first signs a *proposal*. The second, using a different board key,
co-signs it by its *digest*, and only then does the change become an accepted spork. The digest is the
SHA-512 of the bytes both signatures cover, written as 128 lower-case hex characters, so it names exactly
one version of one change. When a later version replaces the accepted spork, its signature history
records both signers.

**The board member signs on their own machine.** `gridspork-set`, `gridspork-grow`, `gridspork-cosign` and
`gridspork-renew` read what the node holds in the wire form peers exchange, check it, show what the
change sets, sign on this machine and hand the signed spork back in the same form. The board key never
leaves the machine, and no message repeats it. The node checks the signatures as it checks those of a
spork from a peer. The key comes from exactly one of three sources:

| Source | How |
| --- | --- |
| `-k <hex>`, `--key <hex>` | The private board key on the command line, where other users of the machine can read it in the list of processes |
| `--key-file <path>` | A regular file that holds the board key in hex and that only its owner can read; on a file system with POSIX permissions a file that a group or others hold any permission on is refused, with `chmod 600` named as the remedy |
| `$HEDGEHOG_BOARD_KEY` | The environment |

A missing key, two sources at once, a file that cannot be read as a key, or a key that is not a current board
key ends the command with exit code 2 and the usage, before the node is contacted. On a network with keys of
its own, `--network-keys` tells the command which public keys are the board's. A change of the board keys is
signed and co-signed by the keys it makes active, so `gridspork-set board-keys` and `gridspork-cosign`
accept a key that a pending change adds.

```mermaid
sequenceDiagram
    participant A as Board member A
    participant NA as Node of A
    participant P as Other nodes
    participant NB as Node of B
    participant B as Board member B
    A->>NA: read the stored spork and the pending proposal
    A->>A: check, show, sign with key A
    A->>NA: hand back the signed spork
    NA-->>A: held as a proposal, with its digest
    NA->>P: publish the proposal
    P->>NB: pass on the proposal
    Note over NA,NB: every node holds it for up to 60 minutes
    A-->>B: send the digest
    B->>NB: read the proposal in wire form
    B->>B: check, show, co-sign with key B
    B->>NB: hand back the co-signed spork
    NB->>NB: check both signatures and the history, store
    NB->>P: publish the accepted spork
    P->>P: check, store and pass on
```

**The steps**

1. Member A proposes the change on A's node, with the command for the spork type, for example
   `hedgehog cli gridspork-set mint-supply -D 1000000000 -k <key of A>`. The command reads what the node
   holds, prints the stored head and the stored and proposed data in full, signs, and hands the spork back.
   The answer is `202 Accepted` and the proposal, with its `digest` and `expires`.
2. A sends B the digest and the value they agreed, over a channel they trust.
3. B runs `hedgehog cli gridspork-pending` on B's node and compares `type` and `data` with what was
   agreed, and `signer` with A's public key. Nothing else checks the value: the node checks the keys and
   that the data can be acted on, not what was agreed. If the list is empty, the proposal has not reached
   B's node yet. Nodes publish their proposals every three minutes.
4. B co-signs within 60 minutes of A's proposal:
   `hedgehog cli gridspork-cosign -k <key of B> <digest>`. A digest is 128 lower-case hex characters;
   anything else ends the command with exit code 2 and the usage, before the node is asked. The command
   prints the proposal, the stored head and both data sets, signs here and hands the result back. It takes
   several digests and tries each one, even after an error.
5. Both check the result with `hedgehog cli gridspork-get <type>` and `hedgehog cli gridspork-log`.

`gridspork-set` and `gridspork-grow` make a first version only with `--first-version`. Without it, when the
node reports that it holds no spork of the type, the command prints `The node holds no <TYPE> spork, so
nothing was signed; give --first-version to make the first version of it` and ends with exit code 2 before it
signs. A node can hide what it holds, and a first version takes the place of any other first version, so give
the option only for a type the network has no spork of. With it, the command prints `Making the first version
of the <TYPE> spork, as the node holds none`.

**What the command checks before it signs**

A node hands out what it holds, and anything between the node and this machine can have changed it, so the
command checks it first and sends nothing when it fails:

| Check | Message |
| --- | --- |
| The stored spork is signed and co-signed by two different keys that were ever board keys, with a log those keys signed | `The <TYPE> spork that the node holds is not one that board keys signed, so nothing is signed on top of it` |
| The stored spork is not stamped more than 2 minutes ahead | `The <TYPE> spork that the node holds is stamped ahead of the clock of this machine, made at <time>, so nothing is signed on top of it` |
| The proposal is signed by a current board key and made over the stored spork as its next version or its renewal | `The <TYPE> proposal that the node waits on is not one that a current board key made from the spork it holds, so nothing is signed on top of it` |
| The proposal is at most 60 minutes old and not more than 2 minutes ahead | `The <TYPE> proposal that the node waits on was made at <time>, longer ago than a proposal waits, so nothing is signed on top of it`, or the same with `stamped ahead of the clock of this machine` in place of `longer ago than a proposal waits` |

The command prints the stored head, the stored data and the proposed data in full before it signs.
`gridspork-set` and `gridspork-grow` print a failed check as `Nothing was signed: <message>` and other
failures as `The spork was not proposed: <message>`; `gridspork-cosign` prints
`Co-signing <digest> refused: <message>`, and `gridspork-renew` prints
`Renewing refused, nothing was proposed: <message>`.

**A proposal must be made from what the node holds.** A node holds a proposal when it was made from the
spork the node stores, as the next version or as a renewal, with the stored head as the last entry of its
log; a node that stores none holds a first version made over nothing. A node that lags behind takes the
proposal only after it has caught up; a sibling made over the stored version, and a first version over a
stored spork, are not held. A first version is made over nothing, and co-signed only when the operator says
so: `Co-signing <digest> refused: the node holds no <TYPE> spork, and a version over nothing takes the
place of the one the network holds; give --first-version <TYPE> to co-sign the first version of it`.

**When co-signing fails**

| Message | Cause | What to do |
| --- | --- | --- |
| `The board key is not one of the current board keys of the network (see --network-keys)` | The key is not a current board key, or is malformed | Use a current board key |
| `No spork awaits a co-signature under <digest>` | The digest is unknown, the proposal expired, or it was already co-signed | Check `gridspork-pending` and `gridspork-get <type>`; ask A to propose again |
| `Co-signing <digest> refused: A second, different network key has to co-sign the spork` | B used A's key | A different board member must co-sign |
| `The node answered <digest> with another spork, which was not co-signed` | The node holds no proposal under the digest, or hands out another one | Read `gridspork-pending` again; the proposal may have been replaced |
| `Co-signing <digest> refused: The spork does not follow on the stored spork and the proposal held` | The stored spork moved on, for example because a newer one was stored | Read the stored spork, then ask A to propose again |
| `Co-signing <digest> refused: the <TYPE> spork that the node holds is <signing>; give --switched-off <TYPE> to co-sign a renewal of it` | A key that signed the stored spork was switched off since | Name the type with `--switched-off`; only a renewal of that spork is co-signed |
| `Co-signing <digest> refused: the <TYPE> proposal is no renewal of the spork that the node holds, which is <signing>, and only a renewal is co-signed over it` | The stored spork was signed by a switched-off key and the proposal changes its data | Use a node that stores the spork; the change must be proposed over a renewal of it |

A spork that a switched-off key signed reads `signed by <16 hex> (switched off) and <16 hex>`. A refused
co-signature leaves the proposal pending.

**Good to know**

- A node holds one proposal per type. A newer proposal replaces the older one on every node, except that a
  proposal for the board keys which holds less of the chain does not replace one that holds more. A *grow*
  started while one is pending carries the pending entries forward, while a *set* replaces the pending
  value. Either way the digest changes, so take it from the newest answer.
- A proposal lives 60 minutes from its own timestamp, in memory only. It is dropped without notice when
  that time passes, and a node that restarts loses it. A proposal stamped more than two minutes ahead of
  a node's clock is refused.
- Any node can hold the proposal, so B does not need A's node. Each member works on their own node.
- `util key-sign` and `util key-validate` sign and check arbitrary data with a key. They are not part of
  this flow.

Peers pass on only what they have not seen before, so a spork spreads through the network and then
stops. Nodes also publish their stored sporks, except the statistics key, to each peer every three
minutes and whenever a connection comes up, as far as the peer reads them, which is how a node that was
offline, or is new, catches up.
The transport is described in [Peer-to-peer network protocol](Peer-to-peer-network-protocol).

One background thread saves `spork.db` every three minutes. On start a node keeps from the file only an
ordinary spork that two different board keys signed and co-signed, though not necessarily keys active now,
with a signature log that board keys signed; an ordinary spork whose signers were switched off since stays,
and counts for nothing until it is signed again. It leaves out a spork in the slot of another type, one
stamped further ahead than clocks drift apart, one with an amount beyond the bounds of the wire, and a board
keys spork whose chain does not hold. Before it drops anything it copies the file to
`spork.db.unsigned-<epoch seconds>` and logs one warning per dropped type naming the copy, such as
`The stored MINT_STORAGE spork is left out: two different board keys did not sign it. The file as it was is
kept as <path>`. A stored spork stamped further ahead is logged at error level: `The stored <TYPE> spork is
stamped at <time>, further ahead of the clock of this machine, <time>, than clocks drift apart: the clock of
this machine may be behind. The spork is left out, and the file as it was is kept as <path>`. A `spork.db`
that cannot be read is moved aside as `spork.db.unreadable-<epoch seconds>` and the node starts without it;
a node of 0.0.8 cannot read a file that holds a board keys spork and moves it aside so. A running node holds
`spork.db.lock` in its data directory; a second node does not start while that lock is held, and
`util spork-db import` refuses.

### When two changes race

Two board members may propose different changes over the same stored version, and each proposal may be
co-signed on a node that has not yet seen the other. Both versions are then valid, made over the same
version with logs of the same length, so nodes hold one or the other for a moment. A proposal waits at
most 60 minutes for its co-signature, so both fall within the change window below, and every node ends up
with the newer one; the older change is lost and has to be proposed again over the newer version.
Members avoid a race by checking `gridspork-pending` before they propose and by changing one spork type
at a time.

Two changes of the board keys do not race this way: each must hold the chain of the version it follows
on, so a change comes after the one before it or not at all.

The 60-minute window in the acceptance rules below exists because a node that shows a member an older
version than the network holds could otherwise get a new version signed that drops the newest change.
With the window, that works only within the hour after a change, and only when both members who sign use
such a node.

Before signing, the signing commands print one line about the stored version:
`Stored <TYPE> made at <time>, digest <16 hex>, signed by <16 hex> and <16 hex>`. `gridspork-log` on a
second node shows the same time, digest and signers, so a member can compare the two before signing.

### Examples

The keys, address, digests and times below are made up, and output that repeats data is abbreviated.
Both members work on their own node.

**Mint storage.** Member A wants 500 coins credited to a ledger account at 00:00 UTC on 1 December 2026.
The account is 64 lower-case hex characters, and its entry names the time in epoch seconds. The command
takes an ISO-8601 instant and turns it into 1796083200. An entry for an old-style Unigrid address names a
height of the legacy chain instead, see [Ledger sporks](Ledger-sporks#mint-storage).

```console
$ hedgehog cli gridspork-grow mint-storage --address 3f2a5b7c9d1e4f6081a2b3c4d5e6f708192a3b4c5d6e7f8091a2b3c4d5e6f708 \
    --time 2026-12-01T00:00:00Z -D 500 -k <key of A>
Stored MINT_STORAGE data:
none
Proposed MINT_STORAGE data, signed now:
{
  "mints" : {
    "3f2a…f708/1796083200" : 500
  }
}
202 Accepted
{
  "type" : "MINT_STORAGE",
  "timeStamp" : "2026-10-16T10:00:00Z",
  "expires" : "2026-10-16T11:00:00Z",
  "signer" : "<public key of A>",
  "digest" : "9c41d7e00123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef01234567",
  "data" : {
    "mints" : {
      "3f2a…f708/1796083200" : 500
    }
  }
}
```

A sends B the digest together with the account, the amount and the time. B checks that the pending time is
the same and co-signs:

```console
$ hedgehog cli gridspork-pending
$ hedgehog cli gridspork-cosign -k <key of B> \
    9c41d7e00123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef01234567
Proposal 9c41d7e0…01234567 of MINT_STORAGE, made at 2026-10-16T10:00:00Z and signed by <public key of A>
Stored data:
none
Proposed data:
{
  "mints" : {
    "3f2a…f708/1796083200" : 500
  }
}
Co-signed 9c41d7e0…01234567
```

**Storage.** Member A raises the quota of a gridnode from 10 GiB to 20 GiB. A *set* replaces the whole
value, so the JSON carries every parameter:

```console
$ hedgehog cli gridspork-set storage -k <key of A> -D '{
    "maxBytesPerNode": 21474836480, "chunkSize": 1048576, "fragmentSize": 65536,
    "outerParityPercent": 50, "maxOuterDataChunks": 32, "innerParityPercent": 50,
    "maxParityPercent": 100, "repairIntervalMinutes": 60, "tombstoneDays": 30,
    "manifestCopies": 3, "placementSlack": 8, "repairThresholdPercent": 50,
    "extraPoolPercent": 20 }'
Stored STORAGE made at 2026-10-01T09:00:00Z, digest 7b1e04aa9d2c8f31, signed by 44f21a0c9b7e6d18 and 7c0e35b9a1d24f68
Stored STORAGE data:
{
  "maxBytesPerNode" : 10737418240,
  …
}
Proposed STORAGE data, signed now:
{
  "maxBytesPerNode" : 21474836480,
  …
}
202 Accepted
{
  "type" : "STORAGE",
  "timeStamp" : "2026-10-16T10:00:00Z",
  "expires" : "2026-10-16T11:00:00Z",
  "signer" : "<public key of A>",
  "digest" : "e208ab550123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef01234567",
  "data" : {
    "maxBytesPerNode" : 21474836480,
    …
  }
}
```

B compares the proposed data with the agreed values before co-signing:

```console
$ hedgehog cli gridspork-cosign -k <key of B> \
    e208ab550123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef01234567
Proposal e208ab55…01234567 of STORAGE, made at 2026-10-16T10:00:00Z and signed by <public key of A>
Stored STORAGE made at 2026-10-01T09:00:00Z, digest 7b1e04aa9d2c8f31, signed by 44f21a0c9b7e6d18 and 7c0e35b9a1d24f68
Stored data:
{
  "maxBytesPerNode" : 10737418240,
  …
}
Proposed data:
{
  "maxBytesPerNode" : 21474836480,
  …
}
Co-signed e208ab55…01234567
```

If B had co-signed with A's key, the command would have printed
`Co-signing <digest> refused: A second, different network key has to co-sign the spork`.

## When a replacement is accepted

Every version carries a signature history (log). When a node makes a new version over its stored one,
the stored version's own signatures and digest become the next entry of the log. The entries are
chained, so removing or rewriting an earlier entry breaks the current signatures. The history can be
read with `gridspork-log`.

A node replaces the spork it holds only when the incoming version is signed by two different active
board keys, its log begins with the stored log unchanged, every new history entry is validly signed by a
key that was active at some time, and one of these holds:

- the log is longer and goes on from the stored version: the entry right after the stored log is the
  stored version itself, with the same signatures and a digest equal to the SHA-512 of its signed bytes;
- the log is the same length and the version is a sibling, made over the same previous version with the
  same previous value and previous timestamp, and it is newer than the stored one.

A node that missed several versions still takes the newest, since its log goes on from the node's
version. A version built on another version than the one the node holds is refused, however long its
log.

A version of the board keys spork is judged by its chain instead: it must hold the stored chain and add a
change, or hold the same chain and be newer. Its signature log may name any key that was ever active, and
its head is signed by keys that its own chain makes active.

A sibling that keeps the data, a renewal, replaces the stored version at any time. A sibling that
changes the data replaces it only while its timestamp is at most 60 minutes after the stored version's.
Two first versions, with a previous time stamp of EPOCH and an empty signature log, settle by their time
stamps alone: the newer wins however far apart they were made. None of this applies to the board keys.

### Renewing after a key change

A spork that a key the board switched off has signed stays in `spork.db`, but counts for nothing: the
ledger and every other reader acts only on a spork that two active board keys signed, and a node does not
publish it. `gridspork-set` and `gridspork-grow` refuse to build on it: `The MINT_SUPPLY spork that the node
holds is signed by <16 hex> (switched off) and <16 hex> and counts for nothing; renew it first with
gridspork-renew --switched-off MINT_SUPPLY, as nothing is signed on top of it`. It counts again once two
keys that stay sign it again.

`gridspork-renew` proposes every spork the node holds again with its data unchanged, including one that a
switched-off key signed, but only once its type is named. Without it the command refuses all:
`Renewing refused, nothing was proposed: the MINT_SUPPLY spork is signed by <16 hex> (switched off) and
<16 hex>; give --switched-off MINT_SUPPLY to renew it`. Give `--switched-off <TYPE>` once for each such
type. Each such spork is shown as `Stored MINT_SUPPLY is signed by <16 hex> (switched off) and <16 hex>,
made at <time>, and counts for nothing until it is signed again`.

`gridspork-cosign` co-signs a renewal of such a spork only on a node that stores it, and only when the type
is named: `Co-signing <digest> refused: the MINT_SUPPLY spork that the node holds is <signing>; give
--switched-off MINT_SUPPLY to co-sign a renewal of it`. It refuses a proposal that changes the data of the
spork, as two stolen keys that the board switched off can forge the stored spork: `Co-signing <digest>
refused: the MINT_SUPPLY proposal is no renewal of the spork that the node holds, which is <signing>, and
only a renewal is co-signed over it`. Both members sign with keys that are active now, so the renewed spork
counts again once the second signature holds. Data that only switched-off keys ever signed comes back
through [`util spork-db sign`](#signing-a-spork-database-again).

The rest is as for any change:

1. Member A runs `hedgehog cli gridspork-renew -k <key of A>`. The command reads every spork the node
   holds, checks each stored head and prints all their data before it signs anything. It then signs every
   spork with its data unchanged and hands each one back; every answer is `202 Accepted` and the
   proposal, with its `digest` and `expires`. If any stored spork cannot be signed, nothing is proposed.
   If the node holds no spork, the command prints `No sporks to renew`.
2. Member B runs `hedgehog cli gridspork-cosign -k <key of B> <digest> <digest> …` with those digests,
   each 128 lower-case hex characters, and `--switched-off <TYPE>` for each type that needs it.

Do not renew while a proposal for a value is pending: the renewal is newer and replaces it.

## Signing a spork database again

`hedgehog util spork-db` checks a spork database, signs its sporks again with board keys and installs the
result on the node of this machine. It works on the file and never asks a node. The board key comes from
`-k`, `--key-file` or `$HEDGEHOG_BOARD_KEY`, and `--network-keys` names the board keys that the release is
built with, as for the other signing commands. A file that holds a board keys spork is judged by the keys
that its chain makes active.

| Command | Arguments | What it does |
| --- | --- | --- |
| `validate` | `<file>` | Prints each spork with its digest, signers, log length, whether the board signed it and whether its content holds, then `valid: yes` or `valid: no` |
| `sign` | `<file> --output <new file>` and a board key | Writes a new file with each spork signed or co-signed |
| `import` | `<file>` | Installs the file as `spork.db` in the data directory of this machine |

`validate` exits with 0 when two current board keys signed every spork and the content of each holds, with 1
when not, and with 2 when the file cannot be read. A line looks like

```console
MINT_SUPPLY: made 2026-10-01T09:00:00Z, digest 7b1e04aa9d2c8f31, signer 44f21a0c9b7e6d18, co-signer 7c0e35b9a1d24f68, log entries 0, signed by the board, content valid
```

and a type that the file does not hold is `VESTING_STORAGE: absent`. A signer that is no active board key
reads `not a board key`, a spork that only one key signed reads `co-signer none` and `not signed by the
board`, a spork that only keys the board switched off signed reads `signed by board keys that are switched
off`, and content that does not hold reads `content not valid: <reason>`. The last line is `valid: yes` or
`valid: no`.

`sign` needs an `--output` file that does not exist yet, and refuses a file or a link there with
`--output <file> exists and is not overwritten`. It judges every spork and builds its text before it shows or
signs any, then prints each spork in full, its time stamp, previous time stamp, flags, data, previous data
and signature log head, and signs it. A spork that two active board keys signed is left as it is and printed
as `MINT_SUPPLY: signed by the board, left as it is`. A spork that they did not sign becomes a first version
of the same data, made now, and is printed as `MINT_SUPPLY: a first version of its data, made
at 2026-10-23T10:00:00Z and signed by 44f21a0c9b7e6d18`. A first version that one active board key signed is
co-signed and printed as `MINT_SUPPLY: co-signed by 7c0e35b9a1d24f68`. The command exits
with 0 and prints `output: <file>`. A refusal exits with 2 and, when the new output file was made, leaves no
output file.

A spork signed once but not as a first version, such as a proposal over a stored spork, previous data that
was never stored, or a signature log, is refused:

```console
Nothing was signed: the MINT_SUPPLY spork is signed once and is no first version of its data, which is all this command co-signs; co-sign a proposal over a stored spork with gridspork-cosign
```

A second run with the key that signed is refused with

```console
Nothing was signed: the MINT_SUPPLY spork cannot be signed: A second, different network key has to co-sign the spork
```

Content that does not hold, text that cannot be shown as it is, and a first version stamped ahead of the
clock of this machine are refused the same way, with `Nothing was signed: ` and the reason.

The two runs are the two signatures. The first run makes and signs a first version of every spork that two
active board keys did not sign, and co-signs a first version that one active board key already signed; the
second, on that output with a different board key, co-signs it. The keys therefore never have to be on one
machine, and `validate` shows `valid: yes` on the result. A board keys spork in the file is no different: its
first version holds the chain of the file, and the two keys that sign it are keys that chain makes active.

What the file holds is judged as history the network already carried, not as a change, so its entries are not
checked as new mints are. A mint storage entry at a height of the old chain was paid by that chain; the ledger
mints by time, to ledger accounts.

`import` prints the same lines as `validate` and installs the sporks only when the last is `valid: yes`. A
file whose board keys do not carry on the chain of the node is refused before that, as it would take the
node back to keys that the board switched off, or onto a fork: `Nothing was imported: the board keys of
<file> do not carry on the chain of board keys of the node, which would take the node back to keys that the
board switched off, or onto a fork`, exit 1. Otherwise it prints `Nothing was imported: two current board
keys did not sign every spork of <file>, or the content of one does not hold` and exits with 1. Once it
carries on the chain of the node, a file that holds less of the chain of board keys than this machine's
record (`board-keys-<16 hex of the root>.seen`), or a chain that parts from it, is refused too, with
`The file <file> holds ...` and exit 2; one that holds more of the chain than the record updates the record
only after it has been installed; if that write fails, the command prints `The chain of board keys of <file>
was not recorded: <reason>` and still exits with 0, as the database is installed. It copies the `spork.db` it replaces to `spork.db.<epoch seconds>` and
prints `backup: <path>`, or
`backup: none, the node holds no spork database`, then installs the file as a node reads it from the wire
and prints `imported: <path>`. It exits with 0 when it installs, with 1 for a database that is not signed by
the board, does not hold, or whose board keys do not carry on the chain of the node, and with 2 when the
file cannot be read or installed, or holds less of the chain than the record or parts from it.

`import` refuses while another process holds `spork.db.lock`: `Nothing was imported: the spork database in
<data directory> is in use: a node runs on it, or an import; stop the node of this machine first`. A node of
an earlier release takes no lock, so stop it before an import all the same: it keeps its sporks in memory and
writes them over the file when it saves. The command prints the reminder first:

```console
note: stop the node of this machine before the import, as it keeps its sporks in memory and writes them over the file when it saves
```

A file that is not a spork database, holds a spork in the slot of another type, or holds an amount beyond the
bounds of the wire ends any of the three commands with exit code 2 and `Cannot read the spork database
<file>: <reason>`. For a misplaced spork the reason is `the MINT_STORAGE slot holds a spork that is no
MINT_STORAGE spork`; for an amount it is `the MINT_SUPPLY spork holds an amount beyond the bounds of the
wire`.

Installing on one node is enough. A node that starts with the database publishes the sporks to its peers
every three minutes and whenever a connection comes up, and a peer with no spork of a type takes the first
version of it; a peer that holds another first version takes the newer one by its time stamp.

## Key facts

| Item | Value |
| --- | --- |
| Signatures needed | Two, from different active board keys; the board keys spork by two keys of its own chain |
| Default network keys | Four built-in board keys; a chain replaces them without a release |
| Board keys spork | Type 3000, the chain of changes to the board keys, at most 64 changes |
| A change of the board keys | 2 to 16 keys, different from the keys before it; `max(2, n/2+1)` of the n keys before it approve it, and every key it adds |
| Board keys record | `board-keys-<16 hex of the root>.seen` and `board-keys-<16 hex of the root>.seen.lock` in the user data directory |
| Chain shipped by a release | `/board-keys/release.chain`; none in this release |
| Algorithm | ECDSA, SHA-512, P-521 (`secp521r1`) |
| Board key | From exactly one of `-k <hex>`, `--key-file <path>` or `$HEDGEHOG_BOARD_KEY`; it never leaves the machine |
| Signed spork submission | `POST /gridspork/wire` with `application/octet-stream`, at most 16,777,216 bytes |
| Proposal digest | SHA-512 of the signed bytes, 128 lower-case hex characters |
| Proposals held | One per spork type, in memory only |
| Proposal lifetime | 60 minutes from its timestamp; a stamp more than 2 minutes ahead is refused |
| Change window | A data-changing sibling's timestamp is at most 60 minutes after the stored version's; two first versions settle by time stamp alone; a version of the board keys must hold the stored chain, and be longer or, for the same chain, newer |
| First version | A previous time stamp of EPOCH and an empty signature log; `--first-version` on `gridspork-set` and `gridspork-grow`; `--first-version <TYPE>` on `gridspork-cosign`, once for each type |
| Switched-off sporks | Stay in `spork.db`, count for nothing and are not published until two active board keys sign them again |
| Mint storage size | At most 16,384 entries |
| Vesting storage size | At most 4,096 schedules |
| Signature history | At most 4,096 entries |
| Signature checks | For what peers send, at most 256 a second for the node and 128 for a type; the connections this node dialed take three quarters of each (192 and 96), inbound connections the quarter left (64 and 32); a source is its network group, IPv4 /16 or IPv6 /32, or stands alone when it is loopback, private, or a configured peer this node dialed; a source pays 12 a second of a type on a dialed connection, 8 on an inbound one, and has one bucket for all types together of 24 a second on a dialed connection, 8 on an inbound one, so a pool's node ceiling takes at least 8 sources to spend; a signature that verified is not checked again while the node remembers it, up to 8,192 signatures; at most 12 proposals a minute for a type from one signer over P2P; what arrives over REST is not counted against the checks |
| Publish interval | Every 3 minutes; all but the statistics key are published, each only if it counts, the board keys first |
| Save interval | Every 3 minutes, on one background thread; every type is saved, counting or not |
| Unreadable `spork.db` | Moved aside as `spork.db.unreadable-<epoch seconds>`; the node starts without it |
| Dropped sporks | `spork.db` copied to `spork.db.unsigned-<epoch seconds>`, and one warning per dropped type |
| Lock | `spork.db.lock` in the data directory, held while the node runs |
| Stored in | `spork.db` in the user data directory |
| Default network port | 52883 (`--netport`) |

## In the source

- `application/src/main/java/org/unigrid/hedgehog/model/spork/GridSpork.java`: the base type and the acceptance rules
- `application/src/main/java/org/unigrid/hedgehog/model/spork/MintStorage.java`, `MintSupply.java`, `VestingStorage.java`, `StorageSpork.java`, `StatisticsPubKey.java`, `LedgerBlacklist.java` and `LedgerFee.java`: the spork types
- `application/src/main/java/org/unigrid/hedgehog/model/spork/BoardKeys.java`, `KeyChange.java`, `BoardKeyChain.java`, `ProposedKeyChange.java` and `model/crypto/ActiveKeys.java`: the chain of board keys and the rules a change holds by
- `application/src/main/java/org/unigrid/hedgehog/model/spork/BoardKeysAuthority.java` and `BoardKeysRecord.java`: taking, installing and recording a chain
- `application/src/main/java/org/unigrid/hedgehog/command/util/BoardKeysCommand.java`, `BoardKeysPropose.java`, `BoardKeysApprove.java`, `BoardKeysApply.java` and `ChangeFile.java`: the change file and the three `util board-keys` commands
- `application/src/main/java/org/unigrid/hedgehog/command/cli/spork/BoardKeysSpork.java`: `gridspork-set board-keys` and `gridspork-get board-keys`
- `application/src/main/java/org/unigrid/hedgehog/model/spork/BoardKeysEncoder.java` and `BoardKeysDecoder.java`: the chain in wire form
- `application/src/main/java/org/unigrid/hedgehog/model/spork/PendingSporks.java`: proposals waiting for a second key
- `application/src/main/java/org/unigrid/hedgehog/model/spork/VerifySlots.java` and `SporkLag.java`: when an incoming spork's signatures are checked
- `application/src/main/java/org/unigrid/hedgehog/model/spork/PendingSporkInfo.java`: how a proposal is listed, with its digest
- `application/src/main/java/org/unigrid/hedgehog/model/spork/SignatureLog.java`: the signature history
- `application/src/main/java/org/unigrid/hedgehog/model/crypto/NetworkKey.java`: the keys active now and every key that was active, with the chain that made them
- `application/src/main/java/org/unigrid/hedgehog/model/network/handler/PublishSporkChannelHandler.java`: receiving sporks
- `application/src/main/java/org/unigrid/hedgehog/model/network/schedule/PublishSporkSchedule.java`: the periodic publish
- `application/src/main/java/org/unigrid/hedgehog/model/producer/SporkDatabaseProducer.java`: loads, prunes and saves `spork.db`
- `application/src/main/java/org/unigrid/hedgehog/model/spork/SporkDatabaseLock.java`: the lock a running node holds on `spork.db`
- `application/src/main/java/org/unigrid/hedgehog/model/spork/content/SporkContent.java`: the content rules a spork is checked by before it is signed or taken
- `application/src/main/java/org/unigrid/hedgehog/model/network/codec/SporkWire.java`: the wire form that the commands and the node's wire endpoints read and write
- `application/src/main/java/org/unigrid/hedgehog/server/rest/GridSporkWireResource.java`: handing out a stored spork or a proposal in wire form, and taking a signed spork back
- `application/src/main/java/org/unigrid/hedgehog/server/rest/GridSporkResource.java` and the other spork resources: reading sporks and proposals as JSON, for display
- `application/src/main/java/org/unigrid/hedgehog/client/rest/SporkClient.java`: the checks a command makes on what the node hands out
- `application/src/main/java/org/unigrid/hedgehog/command/option/BoardKeyOptions.java`: the three sources of the board key and their messages
- `application/src/main/java/org/unigrid/hedgehog/command/util/SporkDbCommand.java`, `SporkDbValidate.java`, `SporkDbSign.java`, `SporkDbImport.java` and `SporkDatabaseFile.java`: checking, signing again and installing a spork database
- `application/src/main/java/org/unigrid/hedgehog/command/cli/GridSporkCosign.java`: the co-sign command; `GridSporkPending.java`, `GridSporkRenew.java` and `GridSporkLog.java` sit beside it
- `application/src/main/java/org/unigrid/hedgehog/command/cli/spork/SporkProposal.java`: fetching, checking, showing, signing and submitting a change; `gridspork-get`, `gridspork-set` and `gridspork-grow` sit beside it
