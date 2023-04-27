# Fantom p2p protocol message exchange

This page describes the protocol interactions of a fantom node. 

# Introduction
[Fantom](https://fantom.foundation) uses `[go-ethereum](https://github.com/ethereum/go-ethereum)`’s [devp2p](https://geth.ethereum.org/docs/tools/devp2p) protocol as the communication layer. It reuses its p2p server and message passing portions and builds on top of that. Consequently, messages are [RLP](https://ethereum.org/en/developers/docs/data-structures-and-encoding/rlp/) encoded.

Fantom basically instantiates the p2p server and the rpc server. It then creates a service which is used to register its protocols (implementations of `[]p2p.Protocol`) with the node stack. 

The fantom code is notified by the node stack of new messages from peers, and sends messages via the stack. It therefore reuses message listening and sending from lower layers.

It may be informative to consult [ethereum's networking layer documentation](https://ethereum.org/en/developers/docs/networking-layer/) for more information about the basics of ethereum’s networking. 

# Protocols
Fantom currently runs 3 protocols:

* FTM62
* FTM63
* fsnap/1

`fsnap/1` is based on go-ethereum’s snap sync protocol. We are therefore not going into details about it on this page.

FTM62 and FTM63 are the custom protocols used by fantom.


# Common Messages (FTM62 and FTM63)
## Handshake
The first layer of handshake is also reused from the underlying go-ethereum code. The handshake is the fundamental first step for nodes to know each other. Only after a successful handshake are nodes going to establish stable peer connections and accept further messages.

The handshake is a cryptographic message exchange. 
Please refer to [rlpx.md](https://github.com/ethereum/devp2p/blob/master/rlpx.md) for further details about the basic ethereum handshake.

Upon successful handshake, the p2p layer hands over the peer to the fantom protocol handler. The latter first runs some sanity checks to ban peers which are evaluated as not compatible with the fantom protocols.

At this point, fantom performs its own handshake on top. It sends a `Handshake` message to the peer:

