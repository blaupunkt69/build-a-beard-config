# build-a-beard config hosting

Signed game-config JSONs served to the app over HTTPS (spec doc 10 §4.2).
Each file is Ed25519-signed; the app verifies signature, sha256 and version before activating.
