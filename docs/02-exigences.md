# Cahier des charges : GNSS Logger STM32

| | |
|---|---|
| **Version** | 0.4 (brouillon) |
| **Date** | 2026-12-14 |
| **Statut** | À valider |
| **Documents liés** | [Glossaire](glossaire.md) |

## 1. Objectif et périmètre

Firmware embarqué qui reçoit un flux GNSS (NMEA 0183 et UBX) par UART, le valide, calcule des indicateurs de qualité, enregistre les positions et expose une interface série de commande.

L'ensemble est exécutable **sans matériel** (émulation Renode + tests sur PC) et portable sur une vraie carte Nucleo.

### Hors périmètre

- Algorithme de positionnement (réalisé par le récepteur GNSS)
- RTK
- Interface graphique
- Connectivité radio (LPWAN) : **hors v1, prévue v2** (voir F10)

## 2. Exigences fonctionnelles

| ID | Exigence | Priorité |
|---|---|---|
| F1 | Réception UART par DMA + buffer circulaire, sans perte à 115 200 bauds, jusqu'à 10 Hz | Haute |
| F2 | Parseur NMEA (GGA, RMC, GSA, GSV) avec contrôle de checksum | Haute |
| F3 | Parseur UBX (au minimum NAV-PVT) avec contrôle Fletcher | Haute |
| F4 | Rejet des trames corrompues ou tronquées, avec compteur d'erreurs | Haute |
| F5 | Calcul de qualité : nombre de satellites, HDOP, perte de fix, âge de la donnée | Haute |
| F6 | Enregistrement horodaté des positions (format binaire compact + export CSV) | Moyenne |
| F7 | Interface CLI série : `status`, `dump`, `config`, `reset` | Moyenne |
| F8 | Configuration persistante (débit, filtres, période de log) | Moyenne |
| F9 | Watchdog et reprise propre après blocage ou perte du flux | Moyenne |
| F10 | Connectivité radio LPWAN : transmission des positions via un modem | **Hors v1, prévue v2** |

## 3. Exigences non fonctionnelles

| ID | Exigence |
|---|---|
| N1 | Empreinte : Flash < 64 Ko, RAM < 16 Ko (mesurée dans la CI) |
| N2 | Latence trame reçue → position disponible < 20 ms |
| N3 | Aucune allocation dynamique après l'initialisation |
| N4 | Code C (C11), règles de codage inspirées de MISRA C et SEI CERT C, vérifiées par cppcheck, 0 warning avec `-Wall -Wextra` |
| N5 | Couverture des tests unitaires ≥ 85 % sur les parseurs |
| N6 | Architecture en couches : cœur (parseurs, qualité) indépendant du matériel, HAL isolée |
| N7 | Reproductibilité : `cmake` + une commande pour compiler et tester |

## 4. Contraintes

- Budget : 0 € (outils libres uniquement)
- Cible : STM32 Cortex-M4 (ex. famille F4), émulée sous Renode
- Licence : MIT. Les composants tiers (CMSIS, HAL STM32) conservent leur propre licence, voir `THIRD_PARTY_NOTICES.md`
- Données de test : traces GNSS publiques ou générées (aucune donnée personnelle)

## 5. Critères d'acceptation

| Exigence(s) | Critère mesurable |
|---|---|
| F1, F2 | Rejeu d'une trace de 1 h à 10 Hz : 0 trame valide perdue |
| F4 | Injection de 1 000 trames corrompues : 100 % rejetées, 0 crash |
| F9 | Coupure du flux pendant 5 s : alerte levée puis reprise automatique |
| N1, N5 | Taille Flash/RAM et couverture publiées par la CI à chaque commit |

## 6. Livrables

- Dépôt GitHub avec CI verte
- Dossier `docs/` : vision, exigences, architecture, validation
- Matrice de traçabilité exigences ↔ tests
- README avec démonstration
- Release v1.0

## 7. Risques

| Risque | Mitigation |
|---|---|
| Pas de vrai signal RF en simulation : les traces sont injectées dans l'UART émulé | Assumer et documenter cette limite dans le README |
| Dérive du périmètre | Prioriser F1 à F5, traiter F6 à F9 dans un second temps |

## 8. Matrice de traçabilité (à compléter)

| Exigence | Test(s) associé(s) | Statut |
|---|---|---|
| F1 | | À faire |
| F2 | | À faire |
| F3 | | À faire |
| F4 | | À faire |
| F5 | | À faire |
| F6 | | À faire |
| F7 | | À faire |
| F8 | | À faire |
| F9 | | À faire |
| F10 | | Hors v1 (v2) |
| N1 à N7 | | À faire |

## 9. Références normatives

Le projet est un démonstrateur : aucune certification ni conformité réglementaire n'est visée. Les références ci-dessous structurent la démarche.

| Référence | Statut | Usage dans le projet |
|---|---|---|
| NMEA 0183 | Applicable | Format des trames GNSS (F2), à partir de la documentation publique |
| Spécification du protocole UBX (u-blox) | Applicable | Format des trames binaires (F3) |
| ISO/IEC 9899:2011 (C11) | Applicable | Standard du langage (N4) |
| SEI CERT C | Inspiration | Règles de codage sûr (N4) |
| MISRA C | Inspiration | Règles de codage vérifiées dans la mesure du possible avec des outils libres. Aucune conformité formelle n'est revendiquée (N4) |
| ISO/IEC/IEEE 29148 | Inspiration | Structure des exigences : identifiant, testabilité, traçabilité |
| SPDX (`MIT`) | Applicable | Identifiant de licence du dépôt et en-têtes des fichiers sources |
| IEC 61508, ISO 26262, DO-178C | Non applicable | Normes de sûreté fonctionnelle, hors périmètre d'un démonstrateur |
| Directive RED, ETSI EN 300 220 | Non applicable en v1 | Concernerait la v2 (RF) avec du matériel réel : marquage CE et limites d'émission ISM |
