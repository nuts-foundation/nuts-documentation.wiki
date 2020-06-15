Given changes in requirements due to plans for dropping Corda, the requirements have changed and some options have opened up which were previous not possible.

# Nuts Requirements

## Registry
- There's one network authority.
- A vendor can only be added by the network authority.
- A care organisation can only be added by a vendor.
- A vendor has to have proof for the relationship with a care organisation.
- A care organisation "speaks" through the software of the vendor.
- Endpoints are added by both vendors and care organisations.

## Connections
- Mutual TLS (mTLS) is used in all cases.
- Generic endpoints (non medical) only accept vendor certificates.
- [Discussion] Data endpoints (eg: patient records) only accept care organisation certificates. OR Data endpoints (eg: patient records) only accept vendor certificates.
- The vendor has control over which certificates are allowed access to data/generic endpoints.

## Identification

- Identification of users is done by means of a cryptographic signature which can be validated by everyone and for which a TTP is the root of trust.
- The signature combined with the data it signs must uniquely identify a user on the highest security level.

## Authentication

- Users must be related to a care organisation.
- No personal information of users is shared when not needed to. (for example for NEN7513 it's required)
- Adding the user - care organisation relation can only be added by administrators of the care organisation.
- The vendor should be able to remove the user - care organisation relation. (to comply with regulations when revoking credentials)

## Authorization

a.k.a. legal base for exchanging data regarding a patient.

- Authorization is given on the care organisation (custodian - actor) level.
- Authorization is use-case specific.
- The custodian is responsible for registering and checking the authorization.
- When a request for data is made by a user for a patient's records, the user->actor->legalBase->custodian->patient chain has to be valid by means of a cryptographic chain.
- The actor is responsible for authentication, but the root of trust lies with TTP's.

## Crypto

TODO:
- use-cases:
  - TLS connection between registries
  - TLS connection between vendors
  - Event signing vendor
  - Event signing org
  - Encryption
  - JWT signing
- for each use-case:
  - algo's allowed?
  - what if key is stolen?
  - what if key is lost?
  - what if key is old? (key rotation)
  - what if the cert is revoked?
  - how is the cert revoked?
  - what to do after revocation?
  - where is the key used?
  - how often is it used?
  - what is the impact?

# Discussion points

## White/Blacklisting & Certificate origin for mTLS

The problem with mTLS is which certificates to accept? Do we use a CA (and CRL for revoking) or do we whitelist? Either way, the vendor must have control. In most reverse-proxy implementations (and other implementations where TLS termination happens) both options are supported. The pro's and con's for both solutions are listed below.

### Blacklisting

This options uses a CA and a CRL for trust.

Pro's

- new certificates are accepted by default. This is only the case when certificates are issued by a third-party.

Con's:

- requires vendor to maintain a CA and CRL.
- CRL reloading in reverse-proxies is not done automatically.
- No control over denying certificates issued by third party.

### Whitelisting

This option requires every certificate to be added to the CA list of a reverse-proxy.

Pro's:

- no extra bookkeeping required for vendor software. Can all be implemented with the help of a Nuts node.
- precise control over which certificates have access.

Con's:

- requires a reload every time a certificate is whitelisted. (happens once a day maybe)
- list of accepted certificates might get lengthy.
- chain of trust is scattered  across different systems.

## Using vendor or organisation level certificates for data endpoints?

This is only a discussion when a care organisation can add certificates from a third party which also proof the relationship with the vendor. If the vendor issues or registers the certificates with the registry all power lies with the vendor.

The security of Nuts has three layers: mTLS, JWT and Irma. The JWT is already signed with the organisation key, so using it again for mTLS does not add a lot. It might also be the case that a vendor has some generic endpoints which do not involve an organisation context, which can only be accessed by the vendor certificate.

This would imply that, for the sake of simplicity, the vendor certificate is used at TLS level.

# Appendix A glossary

## Actor

Means different things in different context. It always includes the care organisation which is requesting data. It might include the user working for the care organisation and in most cases the vendor of the care organisation is also involved. In the most extended version it means:

- a vendor whose certificate has been added to the registry by the network authority.
- a care organisation whose has been added to the vendor software by either: the vendor or the care organisation itself in which case the root of trust for that certificate is a TTP. [Discussion point]
- a user which has been identified by means of a cryptographic signature.
- a relation between care organisation and user by means of a cryptographic signature where the pri-key is in control of the care organisation.

## Custodian

The keeper of the data for a given patient. This involves the responsible care organisation and it's vendor in the same way as described under _Actor_.