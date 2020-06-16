The goal of this RFC is to change the certificate tree structure and make it more manageable.

# Changes in requirements

Individual points are discussed in different paragraphs

- Eliminating Corda
- Non-repudation vs signing certificates
- From issuance to whitelisting
- a certificate/keypair only has value if trust has been placed in it
- whitelisting of individual certificates vs allowing all from a certain CA

## Eliminating Corda

due to several reasons (performance, complexity, etc) the desire to eliminate Corda also eliminates the need for that entire branch of the CA-tree.

Nothing to replace, just gone.

## Non-repudiation vs signing certificates

There are several cryptographic actions that a Nuts node supports. The most important (with regards to future development) are the signing of registry events, the signing of JWT's and setting up the TLS connection. The key-pairs used for signing events (non-repudiation) are the most important as the consequences for fixing any issues with it require the most effort plus they control the use of the other key-pairs. They must be kept separate.

## From issuance to whitelisting



