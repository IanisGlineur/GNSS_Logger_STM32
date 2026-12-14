# GNSS Logger STM32

Firmware d'enregistrement GNSS temps réel pour microcontrôleur STM32 (Cortex-M4), conçu pour être **entièrement simulable et testable sans matériel**, documenté et vérifié par intégration continue. Projet open source à coût zéro, mené comme une démarche d'ingénierie complète : du besoin à la validation.

> **Statut : phase de spécification.** Le dépôt contient pour l'instant le cadrage et le cahier des charges. L'architecture, le code et la CI viennent ensuite.

## Objectif

Recevoir un flux GNSS (NMEA 0183 et UBX) par UART, le valider, calculer des indicateurs de qualité, enregistrer les positions et exposer une interface série de commande, avec une empreinte mémoire maîtrisée et sans allocation dynamique.

## Documentation

| Document | Contenu |
|---|---|
| [`docs/01-vision.md`](docs/01-vision.md) | Contexte, objectif, public cible, principes, planning macro |
| [`docs/02-exigences.md`](docs/02-exigences.md) | Cahier des charges : exigences, contraintes, critères d'acceptation, références normatives, matrice de traçabilité |
| [`docs/glossaire.md`](docs/glossaire.md) | Glossaire des termes techniques |

## Périmètre

- **v1.0** : réception UART par DMA, parseurs NMEA et UBX, indicateurs de qualité, enregistrement, CLI série, configuration persistante, reprise sur incident.
- **Hors v1, prévue v2** : connectivité radio LPWAN (exigence F10).
- **Hors périmètre** : algorithme de positionnement, RTK, interface graphique.

## Licence

Code original sous licence [MIT](LICENSE). Les composants tiers conservent leur propre licence : voir [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
