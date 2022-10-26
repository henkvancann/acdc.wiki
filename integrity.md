## Definition
In KERI's "security first" approach Authenticity includes _technical integrity_ of data involved. This includes:
1. [internal consistency](internal-inconsistency)
2. external consistency or [duplicity](duplicity) evident


## KERI related
A side-benefit of how integrity is implemented in KERI is [non-repudiation](non-repudiable) - done via a crypto-hash verification via the signer's public key - is not inherent in the meaning of integrity.
Furthermore for KERI integrity, as an assessment of the substance or the content itself, does not fall within its narrow definition. 
**Our criterium is cryptographic verifiability**. Once you can't verify, for KERI this type of non-technical integrity is not included in `integrity`.

## ToIP related
On today's Technology Architecture TF call,..., we defined authenticity to include integrity.\
[Source ToIP issue 10](https://github.com/trustoverip/TechArch/issues/10)

[message integrity](https://github.com/trustoverip/TechArch/issues/10) seems to be included in `technical integrity`.

The further separation of Authenticity and Integrity in the ToIP glossary can be largely adopted by KERI? {TBW}
