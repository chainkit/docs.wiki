# Shift Left

## Definition of Shift-Left

![](https://github.com/jhansenc/hello_world/blob/master/Shift-Left.png)

The whole process of developing goods from the producer on the left and moving goods to the consumer on the right, this term typically refers to securing the goods closer to the source, the producer itself.

## Chainkit hardening today

Chainkit already allows you to harden files. We offer hardened storage capabilities, currently within AWS. Our upcoming composite storage service allows you to harden against multiple cloud providers.

Chainkit already hardens Git repositories today. Chainkit allows you to harden artifacts of a build process as well, such as Docker Image Manifests and Sidecar files (.ckfs) for binary artifacts and blob files. Plus, any log of the build process is also hardened.


Chainkit allows you to harden the complete build process and environment used to trigger a build. This is often used hand-in-hand with the containerized docker version we use where we verify all overlays when constructing a repeatable dev environment that is already hardened in the supply chain.

Once we reach the registry, a verifier process can always be utilized, along with the Transaction Information (Audit Log) to verify the integrity of all artifacts in the said process.


## Establishing a trail and chain of custody

To complete the process of establishing a chain, the source along with its hash are hardened together and its manifest is sent to the output. This allows us to track individual components all the way back to the source, like a reverse merkle tree.

![](https://github.com/jhansenc/hello_world/blob/master/Chain.png)

## Upcoming integrations

Chainkit storage offers you to offload your secure manifests and data via Azure Blob Storage, Ceph, DigitalOcean Spaces, Google Cloud Storage, IBM Cloud Object Storage, MinIO and Wasabi …. It may be possible to harden any object compositely against two or more providers to improve redundancy and chain of control.

Chainkit log endpoint protection allows you to send logs to Chainkit, hardened right at source. We already have it enabled with our ELK stack and we are coming up with more providers in
a comprehensive way.

Chainkit blockchain offers you tremendous flexibility to put extremely important data on a private blockchain authenticated by multiple parties, or the public blockchain - where anyone in the world can verify the authenticity of your artifacts. We currently support Ethereum and a custom hardened PencilData Blockchain in addition to other private and enterprise blockchain providers.

Chainkit allows you to authenticate with local identities, and it will be possible to send LDAP, OAuth, SAML and SPNego authentication as well, in order to enable transacting with the whole blockchain. Local Identities are audited on the blockchain automatically.

## Summary

Chainkit and its dramatically simplified tooling allows you to quickly harden assets against blockchains, and you will be able to build a chain of trust around all artifacts related to production, workflows and distribution. 
