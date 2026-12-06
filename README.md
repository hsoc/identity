# John Economou — Personal Cryptographic Identity

Ιωάννης Οικονόμου

An independently controlled post-quantum cryptographic identity linked to my legally verified identity through an EU-qualified electronic signature under eIDAS.

## Cryptographic specifications

| Property | Value |
|---|---|
| Algorithm | ML-DSA-87 |
| Standard | NIST FIPS 204 |
| Security category | 5 |
| Document digest | SHA-512 |
| Identity binding | eIDAS Qualified Electronic Signature |
| Qualified signing service | Gov.gr / BYTE |
| Established | 6 December 2026 |

## Public key fingerprint

SHA-512 over DER-encoded SubjectPublicKeyInfo:

`6849c3e14a30a215250c31e59646f23664951e4fffd2bd4ec92e81bd5c3b4896b7b8c44f5aafa1dbd8e85a8662e3b590308fb1b4d42afb8047af65b5afa7d552`

## Identity documents

- [Timestamped identity declaration](economou-identity-timestamped.pdf) — Includes an APED document timestamp covering both digital signatures.
- [Dual-signed identity declaration](economou-identity-final.pdf)
- [eIDAS-qualified identity declaration](economou-identity-qes.pdf)
- [Post-quantum public key](pq-public.pem)
- [Post-quantum certificate](pq-cert.pem)
- [File checksums](SHA512SUMS)
- [Key status](STATUS.md)

## Independent verification

1. Validate the qualified electronic signature against the official European Trusted Lists.
2. Calculate the SHA-512 fingerprint of the public key in the post-quantum certificate.
3. Confirm that it matches the fingerprint contained in the qualified-signed declaration.
4. Verify the ML-DSA-87 signature using compatible software, such as pyHanko.
5. Check available key revocation information.

The conventional eIDAS-signed declaration is provided separately for compatibility with validators that do not yet support post-quantum PDF signatures.

## Trust and legal status

The post-quantum private key is independently owned and controlled by me. The qualified-signed declaration establishes its association with my verified legal identity.

The post-quantum certificate is self-issued. Signatures created with it do not automatically constitute qualified electronic signatures under eIDAS.

The original legal identity binding relies on conventional cryptography. Long-term quantum resistance requires continued preservation and renewal of cryptographic evidence.

## Philosophy

Personal identity. Self-custody. Open standards. Independent verification.
