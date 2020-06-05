# Abstract

The main goal of the Nuts software is to provide a basic layer for answering that one question: may a care professional access the medical data from a patient stored by a specific care organisation. We already defined the different roles (actor, subject, custodian), we provided a means for identifying (attribute based) a user with a session and we solved the problem distributing the legal base on which data may be exchanged. All of these solutions are defined at the care organisation level, the user session is only authenticated by the vendor and not yet by the care organisation. This RFC will address that problem.

The main challenge of this RFC is to associate a user identity with a care organisation. We have several requirements:

- every person can be a user, this must not be limited to certain registries or qualifications
- no personal data may be distributed across the network unless there's grounds to do so.
- it should be user friendly to register a user, for both large and small organisations.
- it should be easy to integrate with existing user management.
- it must be based on cryptography rather than trust.
- the care organisation should be in the lead for registration, not the vendor.

Based on these requirements, the main idea is to add Hardware Security Modules (HSM) as an authenticating layer. A care organisation will be able to register HSM's through a piece of vendor software. These HSM's are given to the system administrators who work for the care organisation. This will let the sys-admins be an anonymous party in the registry. The sys-admins will use the HSM to sign the identity of any person who should be a user on the network. The signature and the user identity will only be stored on the node of that vendor, it'll not be distributed via the registry. The authentication data will then become part of the oauth flow where in addition to the user session token, the HSM signature will be included in the access-token request. This will update the first version of the Nuts authentication spec which contains:

- the user is linked to a vendor web session via an attribute based signature.
- the user has confirmed working for the care organisation as described in the login contract.
- the care organisation has confirmed the user is working for them by means of the HSM signature locally and the HSM registration in the registry.
- the care organisation is linked to the vendor by means of the registered public key in the registry.
- data transport is linked to a specific vendor through the two-way TLS authentication where the client certificate of the vendor is registered in the registry.
- and lastly: the vendor has been vouched for by the network controller.

Only point missing here is to prove a care organisation has chosen the vendor by providing some means of third-party authentication, eg: the care organisation could upload a private key and certificate issued by a third party. But this would be part of a different RFC :)

Given all this, we now have enough data to know if a user is authenticated for retrieving data as defined in the registered legal base.

# Webauth

The term Hardware Security Module, mentioned earlier, might be a bit of an overstatement (and maybe even wrong in the eyes of hardcore security experts). What we actually mean is security keys, like the [yubikey](https://www.yubico.com/). Security keys allow for setting cryptographic signatures outside the influence of the vendor. They are relatively cheap, easy to use and integrate well into almost every platform.

The use of these keys has been standardised in the [webauthn](https://www.w3.org/TR/webauthn/) specification. Also see: https://webauthn.io/ and https://webauthn.guide/.

## Terminology

(taken from specification)

| term | description |
|--|--|
| Authenticator | A cryptographic entity used by a WebAuthn Client to (i) generate a public key credential and register it with a Relying Party, and (ii) authenticate by potentially verifying the user, and then cryptographically signing and returning, in the form of an Authentication Assertion, a challenge and other data presented by a WebAuthn Relying Party (in concert with the WebAuthn Client). |
| Webauthn client | A WebAuthn Client is an intermediary entity typically implemented in the user agent (in whole, or in part). Conceptually, it underlies the Web Authentication API and embodies the implementation of internal methods. It is responsible for both marshalling the inputs for the underlying authenticator operations, and for returning the results of the latter operations to the Web Authentication API's callers. | 
| WebAuthn Relying Party | The entity whose web application utilizes the Web Authentication API to register and authenticate users. |

## Privacy
By default a Webauthn client will not ask for any details about the specific device. A device can be registered by a rawID and the associated public key. The authenticator will link the WebAuthn relying party to the rawID/public key internally. The WebAuthn relying party is usually defined by the URL. An authenticator will issue a different ID for each new registration so there's now way of knowing if a device is used elsewhere. The Nuts registry will contain the rawID and public key. A vendor should link the rawID to something more human readable for internal usage, things like: "vault key 1" or "Bob's key" are easier to trace within the organisation. This description should not be published to other registries.

## Cryptography
Each device supports their own suite of algorithms. The Webauthn specification links to the [CBOR Object Signing and Encryption (COSE) specification](https://tools.ietf.org/html/rfc8152#page-37) which in turn links to [Elliptic Curve Cryptography Subject Public Key Information](https://tools.ietf.org/html/rfc5480#section-4) for the different combinations that can be used. For RSA type keys, the specification refers to (PKCS #1: RSA Cryptography Specifications Version 2.2)[https://tools.ietf.org/html/rfc8017]. Since Cose is not that much different from Jose, the storing of keys/signatures should be a problem using JWK/JWS.

## Types of devices
There are two types of devices: _cross-platform_ and _platform_. Cross-platform are the USB,NFC and bluetooth type of devices. Platform devices include, fingerprint readers and facial scans. For know we do not prefer one or another.

# Registration of security key

## Key registration hierarchy

The basic principle of the security keys is: _keys can add keys_ and _keys can authenticate users_. But this leaves the question of how to add the first key?

The first key will be added with the signature of the care organisation private key (kept by the vendor). Once a security key is registered, only security keys can add/remove security keys. If the bootstrap fails, for example because the security key is broken, the care organisation key/certificate may revoke a security key if-and-only-if a single security key is active at the given time..

Any security key may add a new security key or may revoke another security key. This will keep this part simple in a system that is growing in complexity. Security key registrations are only valid in the context of the care organisation (through the registry hierarchy) and it's vendor (through the relying party ID). So a key that gets stolen can only be abused if the thief has access to the secured environment of the care organisation hosted by the vendor. The boundary of a two-factor authentication step should provide the care organisation enough time to revoke the key.

## Registered keys overview

Keys are registered using the software provided by the vendor. If a vendor would handout security keys to a care organisation, there's no way for the care organisation to check which keys are registered other than using the vendor software for checking this. Therefore the network controller could provide a portal which gives an overview of the registered keys.

## Key revocation

Key revocation follows the same design as other records in the registry. Nothing is deleted but a new record is provided pointing to the previous one. This allows for proving signatures were valid in the past.

Note: since _all keys are equal_, signature checking can't follow the hierarchy, security keys should be treated as _special_ this might heart the implementation a bit...

## Security Key registration event a.k.a. SecurityKeyEvent

The data specification below will be the payload for the `SecurityKeyEvent`. The Organisation should match the one used to sign the event.

| field | type | description |
|--|--|--|
| Organization | Identifier | reference to the organisation the security key belongs to. Also needed to find public key for signature verification.
| credential | JKW | credential in JWK format. Note that the credentialID can be added as "kid"

Note: it is not needed to store the relying party ID since that can be kept private to the node.

## Registration flow

### Initial key registration

![initial registration](https://raw.githubusercontent.com/wiki/nuts-foundation/nuts-documentation/images/Nuts%20webauthn%20registration-initial.png)

For registering the first security key, an administrator logs in and goes to the key overview page. This is something under the control of the vendor. When no keys are present, it should start the flow for registering the first key. This will send the administrator to a Webauthn registration flow. The administrator will be asked to activate their security key. This will give the vendor the Authenticator data which has to be send to the Nuts node. The Nuts node will check if it's the first key and will sign it with the organisation key. It'll then broadcast the SecurityKeyEvent to all the other nodes. The other nodes will only accept this event if it's the first key for this organisation. 

### Additional key registration

![initial registration](https://raw.githubusercontent.com/wiki/nuts-foundation/nuts-documentation/images/Nuts%20webauthn%20registration-additional.png)

The flow for adding a security key for an organisation is quite similar, only after the new key has been activated, the newly acquired Authenticator data has to be signed by another security key. This means that the Authenticator data is only a request until it's signed. This means that any administrator that already has an activated security key should be able to see all requests and should be able to sign the request. A signature can be acquired by sending the hash of the authenticator data (or pub key) as challenge to an already registered key. After activation the vendor software will have the new authenticator data, the challenge for this data, the signature and the authenticator data of the already registered key. Together this data should be sent to the Nuts node which will register it on the network. A signature on an event is a JWS which is able to hold the identity of the signing key so it can be matched against the registry.

### Final remarks on flows

The flows illustrate that there's quite some things to implement for the vendor. This raises the question if the Nuts node should add some form of security key storage as default functionality.

The [webauthn guide](https://webauthn.guide) covers the technical aspects of the registration flow. 

# Authentication

![initial registration](https://raw.githubusercontent.com/wiki/nuts-foundation/nuts-documentation/images/Nuts%20webauthn%20registration-authentication.png)

For the authentication part it's required to register a user identity (according to Nuts contracts) locally. This will allow a user to use this proof-of-relationship when requesting medical data at a different care organisation (together with the signed login contract). To register a user identity, a user has to be invited (or on its own initiative) to disclose a set of attributes (initials, date of birth, birthname, e-mail address as stated in login contract V2) and have it signed by a security key. So after logging in, a user goes to the disclosure page and starts the Irma flow. The user will be asked to scan a qr-code with their Irma app and disclose the set of attributes. It could be possible to just add these by hand, but we have to make sure they match exactly with what is registered in the Irma app. The disclosed attributes will have to be stored by the vendor. The administrator must then approve the request, this is done by getting a hash from the set of attributes and send it as a Webauthn challenge to the administrator security key. After interaction with the security key the vendor software will have a signature. Together with the authenticator data and set of attributes this can be registered at the Nuts node. The Nuts node will not distribute these to other nodes. This signature will only be used in the oauth flow.

# Extension to the Nuts OAuth flow

The bearer-token provided by a Nuts node already has an optional attribute called [osi](https://nuts-documentation.readthedocs.io/en/v0.13.2/pages/rfc/access_tokens_rfc.html#osi) where the signature of a security key can be added to the JWT. This must be the base64-encoded JWK which has been registered at the [authentication step](https://github.com/nuts-foundation/nuts-documentation/wiki/Privacy-preserving-user-authentication-Draft#authentication). The access-token response should not include this signature in the JWT since it might make the JWT to big for a http header.

Note: additional checks needed when signing login contract? If not authenticated display message?