# Verify a package

1. Download the named ZIP from the release and compare its SHA-256 against `catalog.json` (on Windows: `Get-FileHash -Algorithm SHA256 <file.zip>`).
2. Extract the package. The `watermark-receipt.json` is signed by the Unrealm issuer, and each listed GLB has an independent SHA-256 and signed Unrealm mesh watermark. The included `issuer.ed25519` is a public verification key, not a signing key.
3. Verify each extracted GLB's byte checksum against the receipt. The signature envelope uses Ed25519 over the UTF-8 bytes of `Unrealm/receipt/v1` followed by a NUL byte and the canonical JSON `record` (sorted property names, compact separators, Unicode preserved). Use the included public key and the hexadecimal signature. Release construction also verifies the embedded mesh mark and the normalized GLB content digest before publication.
4. If a checksum or signature differs, do not treat the file as a verified Unrealm release. Modified assets may still be permitted by the license, but are not the original verified package.


## Showcase media

The animated previews use a visible Unrealm attribution mark and a signed [media receipt](showcase/media-receipt.json) with the same issuer public key. Verify the GIF bytes using the recorded SHA-256 and validate the Ed25519 envelope as above. This receipt identifies the source offline review film and the associated published package, not a mesh-level watermark or exact render-to-export correspondence.
