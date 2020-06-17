* TODO (Rein): In general; this document could use some diagrams explaining which key material,
 certificate structures (and relations) and activity/sequence diagrams for at least the most important flows.

The goal of this RFC is to change the certificate tree structure and make it more manageable.

# Changes in requirements

Individual points are discussed in different paragraphs

- Eliminating Corda
- Non-repudation vs signing certificates
- From issuance to whitelisting
- The value of a key-pair

## Eliminating Corda

due to several reasons (performance, complexity, etc) the desire to eliminate Corda also eliminates the need for that entire branch of the CA-tree.

Nothing to replace, just gone.

## Non-repudiation vs signing certificates

There are several cryptographic actions that a Nuts node supports. The most important (with regards to future development) are:

* signing registry events,
* signing of JWTs,
* setting up TLS connections (to other Nuts nodes).

The key-pairs used for signing events (non-repudiation) are the most important as the consequences for fixing any issues with it require the most effort plus they control the use of the other key-pairs. They must be kept separate.

## From issuance to whitelisting

There are two ways to accept certificates for mTLS (_mutual TLS_, in other words the usage of client- and servercertificates for peer authentication): trusting a CA or trusting individual certificates (whitelisting). The use of a CA is more generic but also requires more administration and the need for publishing a CRL. It also scales better to millions of certificates. This last feature is not something we need. Using the mechanism, when used for the vendor-to-vendor TLS connection, of a CA also requires vendors to maintain a CA and publish CRL. With whitelisting the mechanism is simpler, just add the trusted certificates to the list of trusted certificates and remove one when needed. This does require some other sort of trust-anchor: out-of-band-distribution or a different signature. Out-of-band-distribution scales quite badly, even with 100 parties or so. This would mean it has to be published with a signature (or multiple) of another trusted party. This also enables a double trust-root, eg: the certificate is signed by a widely adopted CA (pkio for example) and the event in the registry is signed by the network authority.

## The value of a key-pair 

_A key-pair has no value when it hasn't been used yet_. So an unused compromised key is no problem. Also the importance of a key grows when other parties acknowledge its importance. The (public) key in itself becomes an _authority_ which is a synonym for a vendor.
Using this as a base, we can have certain certificates be self-signed. It's only after others have related information to a certificate, that it becomes important. This will have to be combined with uniqueness and distributed business rules to form a sound foundation. From whom the relations come is also relevant, for a vendor for example it is more important that multiple care organisations vouch for a vendor than that the network controller does.

# Changes in specification

## General node bootstrap

When a node starts for the first time it must generate a CA and signing certificate. The signing certificate must be added as event and be self-signed. The event must include the CA in the tree. The CA certificate and signing certificate must contain the same SAN identifier. Both should have an extra extension indicating type. The CA private key is dumped to the console and must be stored as backup key by the node operator. A mTLS certificate may be generated as well (local, development, test).

* TODO (Rein): Why SAN and not just common name? If SAN, what kind? Why must they equal (CA cert and signing cert SANs)? Why the extension indicating its type?
* TODO (Rein): Dumping a CA private key to console sounds like bad practice to me. What if it gets logged to a log aggregation system? It'd rather have an administrator issue a command which writes the private key to a file (on the administrator's system or the remote node). Maybe protected by a passphrase.

## Network authority bootstrap

The network authority adds its signing certificate(s) to the registry and therefore defines the root of trust. The mTLS certificate of the network authority must be broadcasted using various media.

The network authority adds vendor TLS certificates via signed events. These can be self-signed or have been issued by a TTP for extra trust.

* TODO (Rein): Not completely clear to me reading these 3 sections: do we want to support non-vendors to run a Nuts node?

## Adding a vendor

Since the mTLS certificate can't be used for signing events, the vendor must have a way to add a signing certificate. It does this by just publishing it, it's DN and extensions just have to be unique for other nodes to accept it. This vendor certificate doesn't have any value yet. It's important to remember that both the mTLS certificate and the signing certificate are in control of the vendor. So anything that will be signed with the signing certificate proves the relation from the vendor to the event contents (but not the other way around).

TODO (Rein): What does "publishing it" mean in this context?
TODO (Rein): Why must it be unique? Uniqueness for X.509 extensions is rather eww (since it's ASN.1). You could also use issuerDN + serial which is also unique by convention)

## Adding an organisation

The vendor can add an organisation by uploading a proof and signing the event with its signing certificate.

The proof can be:

- A certificate issued by a TTP, this certificate proves the organisation is a care organisation. (BUT: expensive, not correct, etc) It might also prove some identifiers (SAN).

- Uploading some proof of possession of the registered domain. This can be done by a care organisation member that signs a statement with an Irma signature using the e-mail attribute. The e-mail address used must be found on the website of the organisation (domain also present in entry) or it must be present in the /.well-known/nuts.txt file. This would allow for domains to differ from the e-mail address.

This in itself doesn't proof an organisation is a care organisation. But it would allow for a user to check the advertised website and judge for themselves if it's trustworthy.

An advertised proof-event could be made mandatory for an organisation in the actor role. This event would be signed with the vendor key. This will proof that the organisation member is using the vendor software for adding the proof.

* TODO (Rein): Explain `.well-known`
* TODO (Rein): A certificate in itself is no 'Proof of Possession' (the organisation being the vendor's client), since it's public. Should the private key associated with the certificate be used to sign the proof, so POP is established?
* TODO (Rein): Which TTPs? What are the (global) requirements for a CA to be considered TTP for Nuts?
* TODO: does it have to be renewed. How does the care organisation revoke the proof? << remove info from .well-known?

## The link between mTLS, JWT and login contract

There no longer is a cryptographic link between the mTLS certificate and the signing certificate. The only link will be the vendor ID in the signed event. This is within control of the vendor itself (for the signing certificate). So what if it decides to spoof an identifier? In all cases data will be transmitted when a user is involved. Using the oauth flow, the first step would be for an actor to send the login contract (holds the user with cryptographic proof) in a JWT (signed with the signing key) over a mTLS connection. The SAN from the client certificate can be compared with the SAN from the certificate (also present in registry) that was used in signing the JWT. If there's no match, there's no access.

This does mean that the mTLS certificate has to be verified by the network authority!

* TODO (Rein): "has to be verified by the network authority" what does 'verify' mean in this context?
* TODO (Rein): "vendor ID" is mentioned once in the document and not explained. Is it relevant here? Since it probably won't be present in the certificates discussed here.

# Attack vectors

## Impersonate all the way

This attack would involve a party that doesn't have access to any existing keys or software, just a Nuts node. The first step would be to get accepted to the network. This could be done by faking a company that creates software. The network authority should do a thorough check if the person/company is legit (This would involve an identity check!). There should be enough red-flags there (like the absence of software). In a production network a PKIO certificate could add extra protection. If the attacker actually has all this covered, it could go to the next step. It'll add a signing key corresponding with the mTLS certificate. No harm there. Now it needs a real care organisation to vouch for them or a fake care organisation. The first could be done through fishing, the latter could be done by providing the proof based on domain/email signature. Some websites for care providers have pretty lengthy names, so replacing a character isn't that difficult (UTF-8 anyone?). It fully controls that domain and its email addresses. Done, the attacker now has a care organisation in the registry, a fake organisation with a domain almost the same as a real domain. (It could even copy the entire website to the original domain). The attacker's node will auto-ack any consent that it'll be given. Now it only has to wait for other care organisations to add consent. It's almost impossible for consent-givers to verify if the attacker is legit or not. Once consent has been given it could use a stolen phone (or other token) to provide an identity for the login-contract. It now has data.

But some things will be curious:
 - the organisation will only be an actor, it can't hand out consent since it would generate too many BSN misses.
 - the organisation will only have a very small set of users (stolen devices). This wouldn't be noticeable for a small organisation though. It could be a viable attack on a specific person (celebrity).
 - the logging would be visible for the patient, which contains an unknown person identity.
 - the KvK for the advertised care organisation doesn't match with the real one. (It would be totally different)

In the end it would lead to whoever is trying to do this. But things could be improved:

- a more secure proof, linking the care organisation to the vendor. Certificates, KvK attributes, etc. But these can be expensive, complicated or are simply not there yet.
- the network authority could monitor care organisations added and check their KvK.
- others?

* TODO (Rein): We could disallow obscure characters for care organisation names which also helps to prevent human/copy paste errors (UTF-8 has a bunch of characters which look like a space character or a simple " or ').
* TODO (Rein): What would the network authority check, when is a company considered a valid vendor? This step is also missing in the bootstrap section.

# Loose ends

The mTLS connection uses the vendor mTLS certificate. The JWT did use an organisation certificate, but the key is already controlled by the vendor, so what use does it have? Can the JWT be signed with the same mTLS certificate? This wouldn't be the same signature as used by the TLS connection since it involved the certificate of the other side.

# Importance of signing key

The signing key is quite important for the process of extending the registry. It isn't issued by any party, but generated by the node. Losing the key or compromising it could have devastating consequences. What would be the best way to counter this:

- backup key?
- ca?

* TODO (Rein): we could give the network authority the power to register a new CA certificate for a vendor so it can 

## Backup key
The backup key will be shown (private part) when bootstrapping the node. The public part will be published with the signing certificate. The only action it can undertake is replacing the signing key. It should be kept offline.

## CA
The CA key will be kept offline. In case of compromising the signing key, a new certificate can be added using the CA. This notifies all other nodes that the old one is no longer valid.
**This connects better to the current setup**
