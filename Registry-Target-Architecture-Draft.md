Goal is to describe the future architecture of the registry, its place in the Nuts architecture and how to get there.



# Applications

There are 2 main applications for this architecture:

## 1. Distributed Registry
The Registry currently lives on Github as a central source of truth. Since this is a single point of failure and a trusted third party (which we don't want) we want to have a distributed registry.

## 2. Replacing Corda
In the future we wish to replace Corda since it's too "enterprise" (heavy-weight, not sure what its future is if ING stops funding it) and doesn't fit with the rest of Nuts' stack (Java + ArtemisMQ instead of Go) which requires bridging between different technologies which leads to extra complexity and instability. We foresee that we'll be building the replacement ourselves rather than taking something off-the-shelf (make vs "buy") since there seems to be no open source project that complies with our requirements (stable, future-proof, peer-to-peer, Go implementation, lightweight).

Since this is a large and complicated task it's really something for the long term. As such, this architecture should just lay a foundation that can be used in future for the solution to build on that will ultimately replace Corda.

# Overview
The solution provides a base layer which provides capabilities on which the distributed Registry (and in the future the Corda replacement) will be built. 

## Capabilities
![](https://github.com/nuts-foundation/nuts-wiki-assets/raw/master/registry%20target%20architecture%20overview.png)

**Authentication**

Every identity (vendor, organization) presented by a node is authenticated using PKI (Public Key Infrastructure).

**Authorization**

Each document specifies who can alter it. For each document type is specified who can create it (see open question). This is achieved using ACL-like concepts.

**Storage**

Local (to the node), reliable storage of documents conforming to Nuts architecture (based on *sqlite*).

**Discovery**

Discovery of nodes in the network.

**Privacy**

Certain document types might contain sensitive information which we don't want everyone on the network to know about (consents). By encrypting document metadata with the keys of the intended receivers we can make sure only they are able to access that information.

**Distribution**

Reliable distribution of changes (in documents) on the network. Both notifications ("document X has changed") and retrieval ("you asked for the contents of document X, here it is").

**Consensus**

All nodes (eventually) agree on a state (a.k.a. eventual consistency) to resolve conflicting documents and/or split-brain scenarios.

Consensus is established on document hashes, rather than the documents themselves. This helps performance (hashes are a lot smaller than complete documents) and protects private documents.

Note: this is not required until the network grows (in number of nodes), since the chance of a conflict is really small with the initial number of nodes.

**Non-repudiation**

Authenticity of documents is secured by a digital signature backed by the identity from the PKI structure.

**Versioning**

Documents are versioned as to allow updates.

# Realization

## Deployment overview
![](https://github.com/nuts-foundation/nuts-wiki-assets/raw/master/registry%20target%20architecture%20deployment.png)

* gRPC protocol for transport (since it defines a strict wire format, supports backwards compatibility and TLS).
* Gossip protocol for notifying nodes of changes (in documents) and changes in the topology of the network (nodes joining/leaving)
* Consensus protocol for resolving/preventing conflicts (Raft?). Might encompass some sort of CRDT.
* ...

## Protocol

This section proposes a protocol which can be used to implement the network layer.

### Discovery
When a node initially joins the network it makes itself known (to the network) by publishing its endpoints to the _node list_. The node list is made up of all documents with node info on the network. At the same time it reads the node list to discover nodes that could be online. It then connects to these nodes which then become the node's active peers. In the diagram below _node A_ joins the network which is already formed by _B_, _C_ and _D_. After reading the node list _A_ connects to _C_ and _D_:

![](https://raw.githubusercontent.com/nuts-foundation/nuts-documentation/master/_static/images/network_protocol_simple_network.png)

### Bootstrapping
When a new node wants to join the network it doesn't know any peers yet, since discovery is performed by downloading the node list _after_ joining the network. This is solved by having at least 1 _bootstrap node_ which's address is published on a well-known place. This bootstrap node is used to initially connect and read the node list to discover additional nodes.

### Consensus
Consensus will be implemented using Raft (or a similar protocol). Since Raft works best with a small number of nodes (+/- max. 7) we envision that a subset of the network can participate in leader election.

### Failure and membership detection
Failure detection (which nodes are dead) and membership detection (which nodes from the nodelist are actually live) might be implemented using SWIM-Lifeguard (Lifeguard is a set of extensions to SWIM by HashiCorp).

### Document notification
TODO

### Document discovery
TODO

### Document retrieval
TODO

### Access Control Lists (ACL)
When a node adds a document, it might contain sensitive information that not everyone on the network is allowed to read, so it might want to restrict access. Since the retrieval of document contents is effectively pull-based (query documents -> reply), the node being queried can decide whether or not 

### Flow
The diagram below shows the workings of the protocol when (initially) connecting, discovery of new peers and broadcasting a hash.

![](https://raw.githubusercontent.com/nuts-foundation/nuts-documentation/master/_static/images/network_protocol_sd.png)

## Use case: Registry
The registry is essentially a X.509 certificate tree in which vendors enable data exchange for their client organizations by managing their part of the tree.

### Registry version monitoring
There's currently no way to monitor whether our peer Nuts nodes are using the expected (latest) version of the registry (Github or otherwise). Nodes will periodically broadcast their version of the Nuts network to their peers.

### Event distribution
The registry consists of events (vendor registered, organization registered, endpoint registered) each of which describe an entity (vendor/organization/endpoint). These entities map to `documents` thus a registry event is represented as a `document` in the Nuts network layer.

## Use case: Consent exchange
TODO


# Implementation

Implementation path:
1. Distributed Registry alongside current implementation (Github), iterating on the solution until it stable enough to replace the current implementation.
   1. Add API to Network for adding documents (so Registry can add its events as documents, https://github.com/nuts-foundation/nuts-network/issues/10).
   2. Add persistent storage for document log (https://github.com/nuts-foundation/nuts-network/issues/4).
   3. Build the Network TLS trust store from Registry (as long vendor certificates are self-signed, https://github.com/nuts-foundation/nuts-network/issues/8).
   4. Integrate Registry; add processed events to Network document log
   5. Host Bootstrap node
2. Consensus protocol

# Considerations

### Terminology
How do we call the data we're storing and exchanging: records/documents/...?

**Decision**: for now they'll be called "documents".


### Pull v.s. push
Do we notify-pull or push data? Pushing data makes a simpler API, notify-pull enables larger document sizes and provide more security in who is allowed to read the document (for building permissioned p2p exchanges, e.g. Corda).

**Decision**: *notified-pull* since we need p2p exchange (for private documents) but still need consensus (even for private documents), hashes will be used to establish it (consensus).

### Schemas
Do we need a schema repository which specifies which document types are supported, how they're structured and who can create them? Useful for validation and authorization (e.g. only vendors can register organizations).

**Decision**: TODO

### Protocols
Which protocols are we going to use, are we going to build it ourselves or use an existing one? Options:
* Roll our own
* Noise (is it the same as Perlin Noise?): mainly used for trustless networks, while we have a network authority with the Nuts Root CA.
* Kademlia (DHT), but uses UDP while gRPC supports only reliable transports
* libp2p: usuable and broad protocol suite, but its Go implementation is strongly linked to IPFS. It even depends on certain IPFS modules (e.g. https://github.com/libp2p/go-tcp-transport/blob/master/go.mod), while IPFS meant to be built on top of libp2p (instead of the other way around).
* devp2p: protocol suite powering Ethereum (much like libp2p for IPFS).

Some principles from libp2p (and probably devp2p) (e.g. libp2p's multiaddr) are certainly useful for the Nuts network but the generic nature of the libp2p stack (e.g. protocol multiplexing) may introduce additional complexity we don't really need. Also, our intention is to build a full mesh network in the first place (since the number of nodes is relatively small, at least less than 100) while libp2p and devp2p are built to support global-scale blockchain networks.

**Decision**: TODO

### Bootstrapping
A p2p network needs to be bootstrap (find first peer to join the network). There are a few options:
* Out-of-band (feasible)
* Dedicated servers (feasible)
* Local host cache (feasible for reconnecting)
* Random Address Probing (not feasible: too few clients)
* Network layer mechanisms/standard protocols (not feasible: not adopted widely)

(List above is taken from [Decentralized Bootstrapping of P2P Systems](https://networking.ifip.org/2009/Website/proceedings/networking/1569173039.pdf) section 2.1 Bootstrapping P2P Systems)

**Decision**: most feasible for Nuts is to have a dedicated bootstrap node run by the Nuts Foundation. This can be extended by letting trusted vendors act as bootstrap nodes so the Nuts Foundation's node won't become a single point of failure.

When using a bootstrap node we don't want a single point of failure (Nuts Foundation bootstrap node), so we needs something to combat that, options:
* Configure multiple bootstrap nodes in Nuts node.
* Use DNS by registering multiples aliases for the domain (`bootstrap.nuts.nl -> [node.nuts.nl, nuts.vendor1.nl, nuts.vendor2.nl, nuts.vendor3.nl]`) for load balancing and high-availability.

## Other material
* Discovery in Ethereum: https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md