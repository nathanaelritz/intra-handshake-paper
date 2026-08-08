# Formal Analysis of draft-fossati-seat-early-attestation-06

## Overview

This folder contains artifacts for the formal specification and symbolic analysis of the binding mechanisms proposed in [draft-fossati-seat-early-attestation-06](https://www.ietf.org/archive/id/draft-fossati-seat-early-attestation-06.html#name-attestation-binder-definiti) for attested TLS protocols.

The models herein systematically evaluate the protocol's cryptographic binding properties across three levels of the TLS handshake, as well as the resilience of the protocol against the compromise of individual signing keys. To isolate the properties of the specification, these models evaluate the `ClientHello...ServerHello` transcript checkpoint, alongside an alternate `(sr, exp0, mode, pubEK)` binder construction, across various bootstrapping and caching configurations.


## Results

The models demonstrate that when the binding mechanisms are implemented well, strong injective-agreement (`G3`) is achieved. Furthermore, the attestation signing key provides **Compound Authentication**, ensuring protocol security even if both the long-term (LTK) and ephemeral (EK) signing keys are compromised. Complete EK resilience requires an established root-of-trust, modeled here via a cached Attestation Result (AR).

✅ = Binding Holds
🟢 = Property Holds  
⚪ = Gap / Property Fails  

| Property | Draft-06 + Cached AR | Draft-06 Alt + Cached AR | Draft-06 Bootstrap | Draft-06 Alt Bootstrap | Draft-06 SelfSign | Draft-06 Alt SelfSign | Original (Broken) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **G1 Binding (`gxy`)** | ✅ | ✅ | ✅ | ✅  | ✅ | ✅  | ✅ |
| **G2 Binding (`kch`)** | ✅ | ✅ | ✅ | ✅  | ✅ | ✅  | ⚪ |
| **G3 Binding (`kc`)**  | ✅ | ✅ | ✅ | ✅  | ⚪ | ⚪ | ⚪ |
| **AK (Compound Auth)** | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 | ⚪ |
| **LTK Resilience**     | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 | ⚪ |
| **EK Resilience**      | 🟢 | 🟢 | ⚪ | ⚪ | ⚪ | ⚪ | ⚪ |

## Evaluation Criteria

The symbolic models evaluate the following core properties:

1. **Correlation Goals (Binding):**
* **G1:** Correlation of Evidence to the DH Shared Secret (`gxy`).
* **G2:** Correlation of Evidence to the Handshake Traffic Key (`kch`).
* **G3:** Correlation of Evidence to the Application Traffic Key (`kc`).


2. **Key Resilience:** Evaluates whether injective-agreement and secrecy hold if a specific key is leaked to the attacker.
* **LTK Resilience:** Resilience against the loss of the long-term identity key.
* **EK Resilience:** Resilience against the loss of the ephemeral TLS signing key.
* **AK Resilience (Compound Auth):** Resilience against the loss of the attestation signing key.

## Acknowledgements

This work is an adaptation and extension incorporating input from the following prior art:

* [Intra-handshake.fail (CVE-2026-33697): High-severity CVE in Attested TLS](https://www.researchgate.net/publication/408219182_Intra-handshakefail_CVE-2026-33697_High-severity_CVE_in_Attested_TLS)
* [Verified Models and Reference Implementations for the TLS 1.3 Standard Candidate](https://ieeexplore.ieee.org/document/7958594)

Thank you to all involved authors and researchers!

## Copyright and License

Copyright 2026 Muhammad Usama Sardar.

Copyright 2026 Nathanael Ritz.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

```
[http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

```

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
