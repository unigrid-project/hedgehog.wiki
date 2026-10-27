# REST interface

> **After 0.0.8.** The gridnode endpoints, file storage through `/storage` with its 64 GiB limit, the
> storage settings spork and the `/ledger` endpoints are on the `master` branch and not in release 0.0.8.

A running Hedgehog node can be controlled and queried over HTTPS, on a port separate from the one it uses
to talk to other nodes. Operators use it to read the network settings the board maintains, to inspect
and edit the node's list of peers, to start or stop a gridnode, and to store and retrieve files on the
network. The `hedgehog cli` command is simply a client of this interface, so everything it can do, any
other program can do as well.

## What it offers

The interface is a set of web resources, grouped by purpose:

* **Grid sporks.** Read the network-wide settings described in [Grid sporks](Grid-sporks), see the log
  of who signed each change and list proposed changes. A program fetches a stored spork or a proposal in
  wire form and hands a signed spork back; the node checks the signatures and never signs. A change takes
  effect only after two different board keys have signed it. The board keys and their chain are read
  through `/gridspork/board-keys`.
* **Peers.** List the nodes this node knows about, and add or remove one. `POST /node` answers 201 for a new
  node and 200 with `The node was already known, as a peer told of it, and is configured from now on` for one
  a peer announced, which is configured from then on; 409 is only for a node that was configured before. See
  [Peer-to-peer network protocol](Peer-to-peer-network-protocol) for how nodes talk to each other.
* **Gridnode.** Start or stop announcing this node as a gridnode, list the known gridnodes and read the
  collateral required for the current number of active ones.
* **File storage.** Store a file and get back a fingerprint, then read or delete it with that fingerprint.
  The data is spread over gridnodes with erasure coding, as described in [Network storage](Network-storage)
  and [Erasure coding](Erasure-coding).
* **Legacy chain data.** Look up the balance and transactions of an address in the legacy chain snapshot,
  including mints still waiting to be paid out. See [Legacy chain snapshot](Legacy-chain-snapshot).
* **Ledger.** Read the state of the node's [ledger](Ledger), the balance of an account or a legacy address
  and any block, and send in a signed transaction. See [REST: ledger](REST-ledger).
* **Node control.** Report the version, the chain height and the download status of the snapshot, and shut
  the node down.
* **S3-style buckets.** A small subset of the Amazon S3 object-store operations (create, list and delete
  buckets; put, get, copy, list and delete objects) kept in the node's own data directory. These files stay
  on the one node and are not replicated. On the `s3` branch they are gone, replaced by the
  [S3 endpoint](S3-endpoint) on a port of its own.

## How it works

The node runs an HTTPS server next to its peer-to-peer listener. Each request passes a token check first and
is then handed to the matching resource, which reads or changes the same state the rest of the daemon uses.
For how this listener fits with the other parts of the daemon, see [Architecture overview](Architecture-overview).

```mermaid
flowchart LR
    A[HTTPS request] --> B[Bearer token check]
    B --> C[Resource class]
    C --> D[Daemon state<br/>sporks, peers, storage]
    D --> E[JSON response]
```

**Authentication.** Every request must carry the header `Authorization: Bearer <token>`, including requests
for paths that do not exist. The token is taken from `--resttoken` or the environment variable
`HEDGEHOG_REST_TOKEN`. When neither is set, the node generates a random token at each start and writes it to
a file named `rest.token` in its data directory, readable only by its owner, so a `hedgehog cli` on the same
machine works without configuration. A client on another machine passes the token explicitly. The token is
checked as soon as the head of a request arrives: a request without it is answered with 401 before any of its
body is read, and its connection is closed.

**Encryption.** The server uses a self-signed certificate created at each start. The bundled client accepts
any certificate, so the connection is encrypted but the server is not authenticated. For this reason the
interface listens on `localhost` by default and should be exposed beyond it only with that in mind.

**Spork changes are signed by the board, not the node.** The wire endpoints hand out a stored spork or a
proposal in the form peers exchange, and take a signed spork back. A board member's command fetches the
wire form, checks it, shows what the change sets, signs on its own machine with a key from `-k`,
`--key-file` or `$HEDGEHOG_BOARD_KEY`, and posts the signed spork. The node checks the signatures and the
signature history as it checks a spork from a peer. The board key never reaches the node. A change over a
stored spork is held as a proposal until a second board key has co-signed it, and only then is it stored
and published to the network. The same signing rule is described in [Grid sporks](Grid-sporks).

**Uploads.** File storage through `/storage` accepts files up to the limit in the table below and streams
them, so a large file does not need to fit in memory. The fingerprint returned on upload is the only key to
the file and is sent in a header rather than in the URL.

**Body limits.** The server bounds every request body before a resource reads it: 1 MiB on every path but a
signed spork and the storage uploads. A signed spork posted to `/gridspork/wire` may be up to the 16 MiB a
peer may send. The storage uploads (`/storage` and the S3-style buckets) take up to 64 GiB, or
`--restmaxupload` if that is larger. A body above its limit is answered with 413 and the connection is
closed. A body of any other path that is not complete within 30 seconds is answered with 408. On the `s3`
branch the S3-style buckets and `--restmaxupload` are gone.

## The spork endpoints

The JSON endpoints that show the sporks and the wire endpoints that carry a signed spork in and out of the node are
on [REST: grid sporks](REST-sporks).

## The ledger endpoints

The four `/ledger` endpoints, with their fields and answers, are on [REST: ledger](REST-ledger).

## Key facts

| Item | Value |
| --- | --- |
| Protocol | HTTPS with a self-signed certificate |
| Default address | `localhost`, port `52884` (options `--resthost`, `--restport`) |
| Peer-to-peer port, for comparison | `52883`, listening on all addresses by default |
| Authentication | Bearer token on every request (`--resttoken`, `HEDGEHOG_REST_TOKEN` or `rest.token`) |
| Largest file through `/storage` | 64 GiB |
| Largest upload to the S3-style buckets | 1 GiB by default (`--restmaxupload`); gone on the `s3` branch, see [S3 endpoint](S3-endpoint) |
| Largest request body | 1 MiB, 16 MiB on `POST /gridspork/wire`, 64 GiB on the storage uploads; 413 above it |
| Largest signed spork | 16,777,216 bytes (16 MiB) |
| Spork signing | On the machine of a board member; the node checks both signatures and the key never reaches it |
| Time to send a body other than an upload | 30 seconds, then 408 |
| Largest body of `POST /ledger/transaction` | 4096 bytes, answered with 413 above it |
| Submits that may wait at once | 16, and a place is freed after 60 seconds at the latest |
| Wait for the ledger's answer to a submit | 10 seconds, then 504 |
| Data format | JSON; the wire form of a spork in `application/octet-stream`; XML for the S3-style buckets, which the `s3` branch removes |
| Protocol versions reported by `/version` | `hedgehog/0.0.9`, `hedgehog/0.0.4`, `gridspork/0.0.4`; `hedgehog-ledger/0.0.1` first with `--ledger` |

## In the source

* `application/src/main/java/org/unigrid/hedgehog/server/rest/RestServer.java`: starts the HTTPS listener and
  lists every resource class.
* `application/src/main/java/org/unigrid/hedgehog/server/rest/BearerTokenFilter.java`: the token check.
* `application/src/main/java/org/unigrid/hedgehog/server/rest/GridSporkWireResource.java`: the wire endpoints
  that hand out a stored spork or a proposal and take a signed spork back.
* `application/src/main/java/org/unigrid/hedgehog/server/rest/GridSporkResource.java`: sporks, proposals,
  signature histories and the chain of board keys as JSON, for display; the other spork resources sit in the
  same package.
* `application/src/main/java/org/unigrid/hedgehog/model/spork/BoardKeysInfo.java`: the board keys chain, the
  keys active and those active before, as the `/gridspork/board-keys` endpoint answers them.
* `application/src/main/java/org/unigrid/hedgehog/model/network/codec/SporkWire.java`: the wire form.
* `application/src/main/java/org/unigrid/hedgehog/client/rest/SporkClient.java`: the client of the wire
  endpoints that the command line uses.
* `application/src/main/java/org/unigrid/hedgehog/command/option/BoardKeyOptions.java`: the three sources of
  the board key and their messages.
* `application/src/main/java/org/unigrid/hedgehog/server/rest/RequestBodyLimit.java`: the body limits and the
  413 answer.
* `application/src/main/java/org/unigrid/hedgehog/server/rest/StorageResource.java`: file storage by fingerprint.
* `application/src/main/java/org/unigrid/hedgehog/server/rest/LedgerResource.java`: the four `/ledger` endpoints;
  the JSON records they answer with are in `server/rest/entity/` (`LedgerInfo`, `LedgerAccount`, `LedgerBlock`,
  `LedgerTransactionView`, `LedgerSubmission` and `LedgerSubmitted`).
* `application/src/main/java/org/unigrid/hedgehog/model/bootstrap/LedgerText.java`: how addresses and coin
  amounts are read and written, shared with the command line and the mint spork.
* `application/src/main/java/org/unigrid/hedgehog/command/option/RestOptions.java`: the command-line options.
* `application/src/main/java/org/unigrid/hedgehog/client/rest/RestClient.java`: the client the CLI uses.
* `application/src/main/java/org/unigrid/hedgehog/command/CLI.java`: the `hedgehog cli` subcommands.
