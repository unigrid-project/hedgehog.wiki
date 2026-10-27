# SOCKS proxy

> **Upcoming.** This page describes `master`. The proxy is not part of a release yet, and details may change.

A Hedgehog daemon can run a local [SOCKS5](https://www.rfc-editor.org/rfc/rfc1928) proxy whose traffic leaves the
Unigrid network at a gridnode. It serves `CONNECT` for TCP and `UDP ASSOCIATE` for UDP, refuses `BIND` and asks for
no authentication. A destination can be an IPv4 or IPv6 address or a host name, which the exit looks up. Browsers,
`curl` and any other SOCKS5 client can use it without knowing of gridnodes.

## How it works

![One proxy session: the SOCKS client, the local node, the members of a shard group, the exit and the destination](images/socks-architecture.svg)

The gridnodes are dealt into *shard groups* of a few members each, anew every epoch. The members of a group keep
a few append-only *chains* in memory, and several clients share each chain. Your node joins one group, writes your
traffic to a chain through one or two of its members and reads the answers from the same chain. One member,
chosen afresh for every session from its random fingerprint, is the *exit*: it resolves the destination, connects
to it and sends what comes back through the chain. A session that its exit does not answer within five seconds
turns to another member, up to three in all.

What your node and the exit send each other is sealed with keys only the two of them hold. The other members and
the other clients on the chain pass the entries on but cannot read them. The exit itself sees what it relays, see
[What to know before relying on it](#what-to-know-before-relying-on-it).

The groups and their chains follow from the communication spork, the list of active gridnodes and the time, so
every node finds the same ones without talking to the others. A session on a chain of the epoch that ended runs on
for ten minutes, or for the length of an epoch if that is shorter, and is then closed at both ends. A chain of an
ended epoch that no client or session holds is dropped once `retentionSeconds` have passed.

## Turning it on

The proxy is off unless the daemon is given a port. These options go after `daemon`, for example
`hedgehog daemon --socks-port 1080`.

| Option | Default | Meaning |
| --- | --- | --- |
| `--socks-port` | `0` | Port of the proxy, 0 to 65535; 0 means no proxy |
| `--socks-host` | `127.0.0.1` | Address the proxy binds to; ignored while `--socks-port` is 0 |

The proxy asks for no credentials. Bound to any address but a loopback one, it is open to everyone who can reach
that address, and the daemon logs a warning saying so. A name for `--socks-host` that does not resolve, or an
address and port that cannot be bound, is an error. The proxy holds at most 512 client connections at once
and closes every one beyond that at once. A client has ten seconds for its greeting and command.

A gridnode (`-G` with its gridnode key) that the network lists as active takes part in the groups and can be the
exit of a session. Any other node only joins a group as a client. A gridnode does not use the group it is a member
of, so a network with a single group cannot be used from its own gridnodes.

A port alone does not switch the proxy on: until the network has a valid
[communication spork](#the-communication-spork), every request is refused with reply `0x02`.

## The communication spork

The communication spork, type `COMMUNICATION` with id 1060, switches the proxy on for the whole network and sets
its parameters. Until a node holds a valid one, the proxy is off on that node, both for its own clients and as a
member of a shard group. Like every [grid spork](Grid-sporks) it takes two board keys: one signs it and a second
co-signs it, see [Changing a spork](Changing-a-spork).

Set it on a running daemon, which `cli` reaches at `--resthost` and `--restport` (localhost and 52884 unless
given). One board key proposes the spork, with the fields below by name. A field left out takes its default, and the
values shown are the defaults:

```
hedgehog cli gridspork-set communication --key-file <board key file> --first-version -D '{"groupSize":8,"reorganizePeriodSeconds":3600,"chainsPerGroup":4,"clientsPerChain":16,"chainCapacityBytes":33554432,"retentionSeconds":30,"maxEntryBytes":16384,"sessionIdleSeconds":300,"communicationFlags":3}'
```

`--first-version` is only for the first spork of the type, as the network holds none of it. `hedgehog cli
gridspork-pending` lists the proposal, and `hedgehog cli gridspork-cosign <digest> --key-file <other board key file>`
co-signs it, with `--first-version COMMUNICATION` for the first one, after which the node passes it on. `hedgehog
cli gridspork-get communication`, or `GET /gridspork/communication`, prints the spork in force.

`cli` refuses a value outside the bounds below before it signs, and so does the daemon it sends the spork to. A
node that holds a spork which breaks the bounds all the same, from a peer or from its spork file, keeps the proxy
off. The flags are read when a connection or an association starts, so a change does not end what already runs, and
`sessionIdleSeconds` applies to the sessions that start after the spork arrives. A change to any other field deals
the groups and chains anew at once, and the sessions an exit relays on a chain whose `chainCapacityBytes`,
`retentionSeconds` or `maxEntryBytes` changed end.

| Field | Default | Allowed | Meaning |
| --- | ---: | --- | --- |
| `groupSize` | 8 | 1 to 65535 | Gridnodes per shard group. The active gridnodes are dealt evenly into as many groups as they fill at this size, and into one group when there are fewer |
| `reorganizePeriodSeconds` | 3600 | 60 to 4294967295 | Length of an epoch, after which the groups and chains are dealt anew |
| `chainsPerGroup` | 4 | 1 to 65535 | Chains each group hosts. A client is placed on the one with the fewest clients |
| `clientsPerChain` | 16 | 1 to 65535 | Clients a chain takes |
| `chainCapacityBytes` | 33554432 (32 MiB) | `maxEntryBytes` to 4294967295 | Memory a chain may hold. While a chain is full, the TCP connections on it wait and the UDP datagrams a client sends are dropped |
| `retentionSeconds` | 30 | 1 to 65535 | How long entries stay on a chain, and a chain of an ended epoch that no client or session holds |
| `maxEntryBytes` | 16384 (16 KiB) | 1024 to 1048576 | Largest entry, its overhead included. A UDP datagram travels in one entry, so this also bounds a datagram |
| `sessionIdleSeconds` | 300 | 1 to 65535 | A session, TCP or UDP, without traffic for this long is closed |
| `communicationFlags` | 3 | 0 to 3 | Allowed commands as bits: `0x01` allows `CONNECT`, `0x02` allows `UDP ASSOCIATE` |

## Using it from a client

Point any SOCKS5 client that can do without authentication at the address and port of the proxy. With `curl`:

```
curl --socks5-hostname 127.0.0.1:<port> https://example.org
```

`--socks5-hostname`, or a proxy URL starting with `socks5h://`, hands the name to the proxy, so the exit looks it
up and the name does not leak to the local resolver. `--socks5` looks the name up on your own machine and sends the
address. A browser takes the proxy as a SOCKS v5 host and port; let it send names through the proxy where it offers
to.

The first connection after a start or a new epoch waits while the node joins a group. A connection or an
association that no exit has answered after two minutes is refused with reply `0x06`.

UDP needs a client that implements `UDP ASSOCIATE`. The proxy answers with the address of a datagram socket of its
own, one for each association, on the address the client reached the proxy at. That socket takes datagrams only from
the IP address of the client's control connection, and from the port the client named in its request or, when it
named port 0, from the port of the first valid datagram it sends. The exit sends the datagrams of an association
from one socket of its own and passes on only the replies that come from an address and port the association sent
to. The association ends with the TCP connection that asked for it, or when its session ends, as it does after
`sessionIdleSeconds` without traffic.

UDP datagrams that cannot be passed on are dropped, as UDP allows:

- fragments, and anything that is not a whole SOCKS5 UDP request;
- one that does not fit one chain entry, about 16 KiB less its address with the default spork, and one the client
  sends while the chain is full;
- one to port 0, and one to a destination beyond the 64 an association keeps at a time;
- one to a host name while four others are being looked up or eight datagrams already wait for that lookup;
- one for the client that is longer than 65 507 bytes with its header, one that arrives while 64 already wait for
  the proxy's event loop, and one that arrives before the client's source is known.

## Replies

The proxy answers each request with one SOCKS5 reply.

| Reply | Sent when |
| --- | --- |
| `0x00` succeeded | The exit connected, and the bound address is its own end of that connection; or the association is up, and the bound address is the proxy's UDP socket |
| `0x01` general failure | The request cannot be read, or the connection ended before the exit replied |
| `0x02` not allowed by ruleset | No valid spork, its flag for the command is unset, or the exit refuses the destination |
| `0x03` network unreachable | No exit answered, no group took the node, or a socket error at the exit |
| `0x04` host unreachable | The name has no address, or there is no route to it |
| `0x05` connection refused | The destination refused the connection |
| `0x06` TTL expired | The connection timed out at the exit, no answer came within two minutes, or the session went idle before the reply |
| `0x07` command not supported | `BIND` |
| `0x08` address type not supported | A destination the proxy does not accept, such as a name spelt as an IP address |

## Where traffic may go

An exit connects only to public addresses. For TCP and UDP alike it refuses loopback, private, link-local,
multicast, documentation and the other special-purpose blocks, and IPv6 addresses that carry a refused IPv4
address; the blocks are listed on [SOCKS proxy implementation](SOCKS-proxy-implementation#destination-policy).

It refuses `localhost` and every name below it without a lookup. A host name that ends in a number, such as `127.1`
or `2130706433`, or holds a colon, a bracket or a percent sign, is refused before anything looks it up, as resolvers
read it as an address. Any other name is looked up once, refused when any of its addresses is refused, and reached
only at the addresses that were checked. A UDP destination is looked up and checked again once its association has
sent nothing to it for a minute. A destination whose address the policy refuses gets reply `0x02`.

## What to know before relying on it

- **The exit sees your traffic.** It relays plaintext to the destination. Only TLS between your client and the
  destination, as with `https://`, keeps it from the exit, and keeps a hostile exit from reading or changing it.
- **The exit is not proven.** A gridnode id is a key string that anyone can claim, so any other writer on the chain
  that sees the OPEN, a group member or another client attached to it, can answer first in the chosen exit's name and
  become the exit of that session. The keys of a session are derived from the whole handshake, so relayed or
  replayed entries cannot be spliced into another session, but nothing detects such an impostor.
- **Not a VPN.** It is a proxy for the applications that are told to use it. There is no virtual network device and
  nothing is captured system-wide.
- **Not anonymous.** There is a single hop: traffic does not pass from one shard group to another before it leaves.
  The members your node attaches to see its network address, and when and how much it sends, but not what. The reply
  to a `CONNECT` names the exit's address, so a client learns where its exit is, and every client on a chain
  receives every entry of that chain, sealed. Anyone who watches both ends of a session can match them by timing and
  size.
- **No half-close.** When your client shuts down its sending side, the connection closes as a whole, and with it the
  session. A protocol that sends a request, shuts down its output and then waits for the answer gets none.
- **Writers can be used up.** A chain takes at most 4096 writers per epoch, a writer being a client attached to it or
  the feed of an exit, and never gives a place back within it. Whoever can write to a chain can use them up, and
  until the epoch turns no new client can attach to it and no exit can start a feed on it.
- **Lost entries.** An entry your node missed is not fetched again; the connection it belonged to breaks once the
  missing entry is too old.
- **UDP with port 0.** A client that names no port in `UDP ASSOCIATE` is identified by the first datagram from its
  IP address, so another program on that address that sends first is taken for the client. Keep the proxy on
  loopback on a machine you trust, or have the client name its port in the request.
- **Ports and the exit's own network.** The destination rules are all that protects the exit's own host and the
  ports of the other gridnodes. There is no rule for ports, so a service that listens on the exit's own public
  address can be reached through it.
- **Limits.** The exit of a gridnode relays at most 256 sessions at once, at most 128 of them on one chain and 64 for
  one writer, and leaves an OPEN beyond that unanswered, so the client asks another member. It closes a session whose
  client sends nothing within 30 seconds of the exit's answer, and one whose destination falls behind by more than
  64 full entries of what the client sends. The local proxy drops a client that falls more than 1 MiB behind what its
  destination sends.

## Peers and protocol versions

The proxy runs between nodes of this release. Two nodes agree on the protocol `hedgehog-proxy/0.0.1` when they
connect, or on `hedgehog-ledger/0.0.1` when both run the [ledger](Ledger), which carries the proxy as well. Only a
peer that agreed on one of them is sent the communication spork and carries chain traffic, on a second QUIC stream,
stream 4.

A node of an earlier release, which offers only `hedgehog/0.0.4` and `gridspork/0.0.4`, and a build of this
version from before the proxy, which offers `hedgehog/0.0.9` first, still connect and exchange the other sporks, but
take no part in the proxy: they are sent no communication spork and get no stream for chain traffic. See
[Peer-to-peer network protocol](Peer-to-peer-network-protocol).

## More

| Page | For |
| --- | --- |
| [SOCKS proxy implementation](SOCKS-proxy-implementation) | Developers: the modules, the SOCKS5 front end, shard groups and exits, sessions and their keys, the exit side and the destination policy |
| [SOCKS proxy chains](SOCKS-proxy-chains) | Developers: chains, entries and their bytes, admission, the chain packets, joins, reconcile and stream budgets |
