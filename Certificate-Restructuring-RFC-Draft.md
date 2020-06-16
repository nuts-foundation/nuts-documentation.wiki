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

There are several cryptographic actions that a Nuts node supports. The most important (with regards to future development) are the signing of registry events, the signing of JWT's and setting up the TLS connection. The key-pairs used for signing events (non-repudiation) are the most important as the consequences for fixing any issues with it require the most effort plus they control the use of the other key-pairs. They must be kept separate.

## From issuance to whitelisting

There are two ways to accept certificates for mTLS: trusting a CA or trusting individual certificates (whitelisting). The use of a CA is more generic but also requires more administration and the need for publishing a CRL. It also scales better to millions of certificates. This last feature is not something we need. Using the mechanism, when used for the vendor-to-vendor TLS connection, of a CA also requires vendors to maintain a CA and publish CRL. With whitelisting the mechanism is simpler, just add the trusted certificates to the list of trusted certificates and remove one when needed. This does require some other sort of trust-anchor: out-of-band-distribution or a different signature. Out-of-band-distribution scales quite badly, even with 100 parties or so. This would mean it has to be published with a signature (or multiple) of another trusted party. This also enables a double trust-root, eg: the certificate is signed by a widely adopted CA (pkio for example) and the event in the registry is signed by the network authority.

## The value of a key-pair 

_A key-pair has no value if it hasn't been used yet_. So an unused compromised key is no problem. Also the importance of a key grows when other parties acknowledge its importance. The (public) key in itself becomes an _authority_ which is a synonym for a vendor.
Using this as a base, we can have certain certificates be self-signed. It's only after others have related information to a certificate, that it becomes important. This will have to be combined with uniqueness and distributed business rules to form a sound foundation. From whom the relations come is also relevant, for a vendor for example it is more important that multiple care organisations vouch for a vendor than that the network controller does.

# Changes in specification

## Network authority

The network authority 

# TODO

- backup keys
- crypto list from [Trust & Security](Trust-And-Security)
