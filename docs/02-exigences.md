# Cahier des charges : GNSS Logger STM32

| | |
|---|---|
| **Version** | 1.0 |
| **Date** | 2026-12-16 |
| **Statut** | Validé |
| **Documents liés** | [Vision](01-vision.md), [Architecture](03-architecture.md), [Glossaire](glossaire.md) |

## Comment lire ce document

Ce document liste **ce que le logiciel doit faire** (exigences fonctionnelles, notées F) et **les qualités qu'il doit avoir** (exigences non fonctionnelles, notées N). Chaque exigence a un identifiant unique, réutilisé dans l'architecture, les tests et la matrice de traçabilité.

La colonne « En clair » reformule chaque exigence sans jargon. En cas de doute, c'est la colonne « Exigence » qui fait foi. Les termes techniques sont définis dans le [glossaire](glossaire.md).

## 1. Objectif et périmètre

Le firmware reçoit un flux GNSS (NMEA 0183 et UBX) par liaison série (UART), le valide, calcule des indicateurs de qualité, enregistre les positions et propose une interface de commande par liaison série.

L'ensemble fonctionne **sans matériel**, grâce à l'émulation Renode et à des tests sur PC. Il est aussi exécutable sur la carte réelle **STM32F4 Discovery**.

### Hors périmètre

- Le calcul de la position, réalisé par le récepteur GNSS
- Le RTK (précision centimétrique)
- Toute interface graphique
- La connectivité radio LPWAN : **hors v1, prévue en v2** (voir F10)

## 2. Exigences fonctionnelles : ce que le logiciel doit faire

| ID | Exigence | En clair | Priorité |
|---|---|---|---|
| F1 | Réception UART par DMA + buffer circulaire, sans perte à 115 200 bauds, jusqu'à 10 Hz | Recevoir toutes les données du récepteur, jusqu'à 10 positions par seconde, sans en perdre une seule | Haute |
| F2 | Parseur NMEA (GGA, RMC, GSA, GSV) avec contrôle de checksum | Lire les messages texte standard des récepteurs GNSS et vérifier qu'ils ne sont pas abîmés | Haute |
| F3 | Parseur UBX (au minimum NAV-PVT) avec contrôle Fletcher | Lire les messages binaires des récepteurs u-blox et vérifier leur intégrité | Haute |
| F4 | Rejet des trames corrompues ou tronquées, avec compteur d'erreurs | Écarter les messages abîmés ou incomplets, et les compter | Haute |
| F5 | Calcul de qualité : nombre de satellites, HDOP, perte de fix, âge de la donnée | Indiquer à quel point la position est fiable et récente | Haute |
| F6 | Enregistrement horodaté des positions (format binaire compact + export CSV) | Garder l'historique des positions, avec l'heure, et pouvoir l'ouvrir dans un tableur | Moyenne |
| F7 | Interface CLI série : `status`, `dump`, `config`, `reset` | Piloter le boîtier par quelques commandes tapées depuis un ordinateur | Moyenne |
| F8 | Configuration persistante (débit, filtres, période de log) | Conserver les réglages après un redémarrage | Moyenne |
| F9 | Watchdog et reprise propre après blocage ou perte du flux | Redémarrer seul en cas de blocage, et reprendre quand les données reviennent | Moyenne |
| F10 | Connectivité radio LPWAN : transmission des positions via un modem | Envoyer les positions par radio | **Hors v1, prévue v2** |

## 3. Exigences non fonctionnelles : les qualités attendues

| ID | Exigence | En clair |
|---|---|---|
| N1 | Empreinte : Flash < 64 Ko, RAM < 16 Ko (mesurée dans la CI) | Le logiciel reste petit, et sa taille est mesurée automatiquement |
| N2 | Latence trame reçue → position disponible < 20 ms | Une position reçue est exploitable en moins de 20 millièmes de seconde |
| N3 | Aucune allocation dynamique après l'initialisation | La mémoire est réservée une fois pour toutes, pour éviter les pannes imprévisibles |
| N4 | Code C (C11), règles de codage inspirées de MISRA C et SEI CERT C, vérifiées par cppcheck, 0 warning avec `-Wall -Wextra` | Le code suit des règles de sûreté reconnues, vérifiées par des outils, sans aucun avertissement du compilateur |
| N5 | Couverture des tests unitaires ≥ 85 % sur les parseurs | Au moins 85 % du code de lecture des messages est exercé par des tests |
| N6 | Architecture en couches : cœur (parseurs, qualité) indépendant du matériel, HAL isolée | La logique principale ne dépend pas de la carte électronique et peut être testée sur PC |
| N7 | Reproductibilité : `cmake` + une commande pour compiler et tester | N'importe qui peut construire et tester le projet en une commande |

## 4. Contraintes

| Contrainte | Valeur |
|---|---|
| Budget | 0 € : outils libres uniquement |
| Cible | Microcontrôleur STM32F407 (Cortex-M4), carte **STM32F4 Discovery**, émulée sous Renode |
| Licence | MIT. Les composants tiers (CMSIS, HAL STM32) gardent leur propre licence : voir `THIRD_PARTY_NOTICES.md` |
| Données de test | Traces GNSS publiques ou générées, sans aucune donnée personnelle |

## 5. Critères d'acceptation : comment on prouve que c'est réussi

| Exigence(s) | Critère mesurable |
|---|---|
| F1, F2 | Rejeu d'une trace de 1 h à 10 Hz : 0 trame valide perdue |
| F4 | Injection de 1 000 trames corrompues : 100 % rejetées, 0 crash |
| F9 | Coupure du flux pendant 5 s : alerte levée, puis reprise automatique |
| N1, N5 | Taille Flash/RAM et couverture publiées par la CI à chaque commit |

## 6. Livrables

- Dépôt GitHub avec une CI verte
- Dossier `docs/` : vision, exigences, architecture, validation
- Matrice de traçabilité exigences ↔ tests
- README avec démonstration
- Release v1.0

## 7. Risques

| Risque | Mitigation |
|---|---|
| Pas de vrai signal radio en simulation : les traces sont injectées dans l'UART émulé | Assumer et documenter cette limite dans le README |
| Dérive du périmètre | Traiter F1 à F5 en priorité, puis F6 à F9 |

## 8. Matrice de traçabilité

Elle sera complétée au fil du développement : chaque exigence doit être reliée à au moins un test.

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

Le projet est un démonstrateur : il ne vise aucune certification ni conformité réglementaire. Les références suivantes structurent la démarche.

| Référence | Statut | Usage dans le projet |
|---|---|---|
| NMEA 0183 | Applicable | Format des trames GNSS (F2), d'après la documentation publique |
| Spécification du protocole UBX (u-blox) | Applicable | Format des trames binaires (F3) |
| ISO/IEC 9899:2011 (C11) | Applicable | Standard du langage (N4) |
| SEI CERT C | Inspiration | Règles de codage sûr (N4) |
| MISRA C | Inspiration | Règles vérifiées autant que possible avec des outils libres, sans revendiquer de conformité formelle (N4) |
| ISO/IEC/IEEE 29148 | Inspiration | Structure des exigences : identifiant, testabilité, traçabilité |
| SPDX (`MIT`) | Applicable | Identifiant de licence du dépôt et en-têtes des fichiers sources |
| IEC 61508, ISO 26262, DO-178C | Non applicable | Normes de sûreté fonctionnelle, hors périmètre d'un démonstrateur |
| Directive RED, ETSI EN 300 220 | Non applicable en v1 | Concerneraient la v2 (radio) sur du matériel réel : marquage CE et limites d'émission dans les bandes ISM |
