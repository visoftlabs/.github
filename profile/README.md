<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/visoftlabs/.github/main/profile/visoftlabs-dark.svg">
  <img alt="Paweł Nowak's R&D: zero-knowledge proofs over bank data, Lean-verified Rust, privacy-preserving LLM gateway" src="https://raw.githubusercontent.com/visoftlabs/.github/main/profile/visoftlabs-light.svg">
</picture>

### Personal R&D

**PayMoney**
- Revolut transactions proven from XMSS-signed TLSNotary attestations: a Plonky3 proof per leg, aggregated into one signed sum; 7 STARK proofs aggregated and the root verified in a fresh Chromium worker in 350.4 s at about 5.9 GB peak Wasm memory.
- Payment page from Ed25519 compact-JWS orders with Polish VAT split payment; invoice totals proven in Lean against art. 106e: overflow refused exactly when it occurs, totals invariant under line order.
- Code: [github.com/visoftlabs/paymoney/tree/archive/zk](https://github.com/visoftlabs/paymoney/tree/archive/zk)

**bareminimum**
- Gateway that pseudonymizes Polish personal data before it leaves the operator: fine-tuned GLiNER2 NER for names and places, LightOnOCR for scanned pages, checksum grammars (PESEL, NIP, IBAN, Luhn) and HMAC-keyed stand-ins that keep a name's declension.

**Quantum-resistant privacy vault**
- Design on Stwo over M31 with Poseidon2 commitments and hash-based threshold authorization, leaving no Shor target in authorization, settlement or proving.

### Forks

| Repository | Branch | Change |
| --- | --- | --- |
| [visoftlabs/mpz2](https://github.com/visoftlabs/mpz2/tree/feat/paymoney) | `feat/paymoney` | Poseidon2-KoalaBear permutation as a Boolean circuit, with its byte hash. |
| [visoftlabs/tlsn](https://github.com/visoftlabs/tlsn/tree/feat/paymoney) | `feat/paymoney` | Hash algorithm 128: TLSNotary commitments with Poseidon2-KoalaBear, on the mpz2 circuit. |
| [visoftlabs/Plonky3-recursion](https://github.com/visoftlabs/Plonky3-recursion/tree/feat/paymoney) | `feat/paymoney` | Exposes CommonDataTargets::preprocessed_commitment for PayMoney's proof aggregation. |
