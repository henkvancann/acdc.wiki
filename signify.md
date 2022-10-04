## Definition

Signify is a web client [(key) event](key-event) signing - and key pair creation app that minimizes the use of [KERI](KERI) on the client.

The main reason is that we want to minimize what needs to be put in the client or the cloud. Most proofs should be cryptographically verifiable and it should not be able to be repudiated (successful pointing fingers should be prevented), and this happens when the signatures come straight from the controller.

## Background
On a small set of activities that need to be protected in infrastructure for key management
                - key pair creation
                - key pair storage
                - event generating 
                - event signing
                - event verification