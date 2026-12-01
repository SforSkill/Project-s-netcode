# Changelog

Toutes les versions de `Project-s-netcode`. Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions [SemVer](https://semver.org/lang/fr/).

## [0.1.1](https://github.com/SforSkill/Project-s-netcode/compare/v0.1.0...v0.1.1) (2026-12-01)


### Bug Fixes

* **deps:** curve25519-dalek 5.1.0 (RUSTSEC-2026-0620), sha2 0.11.3 ([#1](https://github.com/SforSkill/Project-s-netcode/issues/1)) ([ada2055](https://github.com/SforSkill/Project-s-netcode/commit/ada20558db31c9695363840527ece9d07f4ac677))

## [0.1.0] - 2026-11-27

Première version, extraite de `SforSkill/Projet-S` (historique conservé). Format des paquets inchangé.

### Modifié
- `engine-network` → `ps-transport`. `PROTOCOL_VERSION` → `TRANSPORT_VERSION` (même valeur, 1).
- `linksim` n'est compilé qu'avec la feature `linksim` (tests, Lab).
