## Abstract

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
