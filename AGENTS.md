# Project-s-netcode (contexte agents)

Transport réseau de Project S. Lire [`SCOPE.md`](SCOPE.md).

- Sans E/S : jamais de socket, de thread ni de runtime async ici.
- Aucune connaissance du jeu (armes, règles, messages de jeu) : `boundaries.toml`.
- Mode DEEP pour `crypto.rs`, `endpoint.rs`, `conn.rs` : toute modification du format = `TRANSPORT_VERSION`, `docs/network.md` et test de non-régression.

Vérification : `cargo fmt --all -- --check && cargo clippy --workspace --all-targets --all-features --locked -- -D warnings && cargo test --workspace --all-features --locked`.
