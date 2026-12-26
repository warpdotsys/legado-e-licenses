# legado-e-licenses

Static distribution channel for Ed25519-signed RL2 offline license tokens (`licenses/<sha256-lookup-id>.key`).

- Contains **no source code** and **no private keys**.
- Tokens placed here must **not** contain PII (email, subject, orderId).
- Each token is bound to its target instance's `deviceKeys` and verified strictly against the server's embedded Ed25519 root public key.
