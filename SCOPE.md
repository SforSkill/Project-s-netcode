# Périmètre de Project-s-netcode

## 1. Mission
Fournir la technologie réseau temps réel de Project S, indépendante des règles du jeu : transport UDP chiffré, canaux, fiabilité, mesure du lien.

## 2. Responsabilités
| Crate | Contenu |
|---|---|
| `ps-transport` | Transport sans E/S : handshake (`HELLO`/`CHALLENGE`/`CONNECT`/`ACCEPT`), chiffrement (X25519 + HKDF-SHA256 + ChaCha20-Poly1305), séquences et fenêtre anti-rejeu, acquittements, canaux fiable/non fiable, RTT, statistiques de connexion, codec binaire `wire`, simulateur de lien `linksim` (feature `linksim`) |

Le crate ne touche jamais aux sockets : l'appelant fournit les datagrammes reçus et envoie ceux qu'il renvoie. Le serveur, le client et le Lab exécutent donc le même code, testable sur des liens simulés.

## 3. Ne contient jamais
Armes, grenades, règles, schéma des messages de jeu, logique de visibilité, compte ou ticket, paramètre autoritaire confidentiel.

## 4. Dépendances autorisées
Primitives cryptographiques RustCrypto/dalek, `getrandom`, `thiserror`.

## 5. Dépendances interdites
Tout dépôt Project S applicatif (simulation, serveur, client, moteur), runtimes async, HTTP, SQL. `boundaries.toml`.

## 6. Interfaces publiques
`ClientEndpoint`, `ServerEndpoint`, `ServerEvent`, `Connection`, `Channel`, `ConnStats`, `wire::{Reader, Writer}`, `NetError`, `TRANSPORT_VERSION`, `MAX_PACKET`, `MAX_MESSAGE`.

## 7. Contrats
Format des paquets et du handshake : [`docs/network.md`](docs/network.md), version `TRANSPORT_VERSION`. Les messages de jeu transportés sont définis par `ps-sim-net::proto` (Project-s-simulation).

## 8. Performance
Appelé à chaque tick (128 Hz) pour chaque client : pas d'allocation par paquet hors tampons réutilisés, pas de verrou, pas d'E/S. La boucle d'envoi est pilotée par le serveur et reste découplée de la simulation.

## 9. Sécurité
Chiffrement authentifié de chaque paquet, défi anti-usurpation d'adresse avant allocation d'état, fenêtre anti-rejeu. Modèle de menace : [Project-s-server `docs/security.md`](https://github.com/SforSkill/Project-s-server/blob/main/docs/security.md).

## 10. Compilation
`cargo build --workspace`

## 11. Tests
`cargo test --workspace --all-features` : handshake, chiffrement, rejeu, pertes et désordre via `linksim`.

## 12. Versionnement
SemVer, tag `vX.Y.Z`. Changement du format des paquets : `TRANSPORT_VERSION` + version majeure.

## 13. Déploiement
Bibliothèque intégrée dans le processus du serveur et du client (jamais un service séparé).

## 14. Limites connues
Les capacités réseau avancées de la cible (compression delta, priorisation par entité, flux urgent, interfaces de pertinence et de compensation de latence génériques) sont aujourd'hui implémentées de façon spécifique au jeu dans `ps-sim-net` (snapshots), `ps-server` (pertinence, priorités) et `ps-netclient` (interpolation, horloge). Elles migreront ici quand une interface générique sera justifiée par un second usage ou une mesure du Lab.
