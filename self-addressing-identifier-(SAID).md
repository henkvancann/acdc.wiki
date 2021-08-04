## Definition

An identifier that is deterministically generated from and embedded in the content they identify, making it self-referential.

## Definition
An identifier for data, deterministically generated from and embedded in the content it identifies, making it self-referential and verifiable. A SAID and its data provide mutual tamper-evidence.

### To generate a SAID

1. Populate the data that the SAID will identify.
2. Include in the data a placeholder (typically, the empty string) for the SAID itself.
3. Canonicalize the data, if needed.
4. Hash the result.
5. Assign the hash value to the SAID.
6. Replace the placeholder with the newly generated SAID, so the SAID is embedded in the data it identifies.

### To verifying that a SAID identifies a specific chunk of data

1. Canonicalize the data, if needed.
1. In the data, replace the SAID value with a placeholder (typically, the empty string).
1. Hash the result.
1. Compare the hash value to the SAID.