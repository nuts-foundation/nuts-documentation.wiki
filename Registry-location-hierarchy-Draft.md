# Problem definition

There's a disconnect between identifiers in registries and how software is configured. Most comes from human error, migrations and organisational changes. The basic way to cope with this is to add mappings. This page tries to describe which parts of the registry are used for technical purposes and which parts are used to aid users in finding the right systems.

# Diagram

![Location hierarchy](https://github.com/nuts-foundation/nuts-documentation/raw/master/_static/images/location-hierarchy.png)

# Identifiers

The identifier at the vendor level identifies a Nuts node running at a specific Vendor. It has no specific constraints as long as it's unique.

The identifier at the organisation level is used by the vendor to identify the internal deployment to be used in case the node serves more than one organisation. It's chosen by the vendor and should be globally unique. At the organisation level, extra external identifiers can be added to link this organisation to specific registries.

The same goes for the organisation parts, the only difference is that a organisation part does not have a certificate (it uses the keys from the organisational root) and that it does not have an identifier, since it is linked to the organisational root. Multiple levels of organisation parts may exist. External identifiers do not have to be unique.

# Naming

Naming is important since in most use-cases (or bolts), a user will manually select an organisation to form a legal basis for data transfer. Organisation have to be translated to technical endpoints to send data to, the data will refer to identifiers which the nodes will use to use the correct certificates/keys.

Names for organisational parts will have to be chosen by the organisation themselves. They can use the vendor software to add this to the registry.

# Future work

The location hierarchy could also be used to restrict the legal basis to specific parts of an organisation. This would allow custodians to limit the number of users at the actor side (given the actor has added users to organisational parts and not the root).