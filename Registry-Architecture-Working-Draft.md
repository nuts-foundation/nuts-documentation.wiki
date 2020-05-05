Goal is to describe the future architecture of the registry, its place in the Nuts architecture and how to get there.

# Motivation

There are 2 main drivers for this architecture:

## 1. Distributed Registry
The Registry currently lives on Github as a central source of truth. Since this is a single point of failure and a trusted third party (which we don't want) we want to have a distributed registry.

## 2. Replacing Corda
In the future we wish to replace Corda since it's too "enterprise" (heavy-weight, not sure what its future is if ING stops funding it) and doesn't fit with the rest of Nuts' stack (Java + ArtemisMQ instead of Go) which requires bridging between different technologies which leads to extra complexity and instability. We foresee that we'll be building the replacement ourselves rather than taking something off-the-shelf (make vs "buy") since there seems to be no open source project that complies with our requirements (stable, future-proof, peer-to-peer, Go implementation, lightweight).


