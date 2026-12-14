# Vision : GNSS Logger STM32

| | |
|---|---|
| **Version** | 0.2 (brouillon) |
| **Date** | 2026-12-13 |
| **Statut** | À valider |
| **Documents liés** | [Cahier des charges](02-exigences.md), [Glossaire](glossaire.md) |

## 1. Contexte et motivation

Les récepteurs GNSS émettent en continu des trames (NMEA, UBX) qu'un système embarqué doit recevoir sans perte, valider, exploiter et enregistrer, souvent avec peu de mémoire et des contraintes de temps réel. Ce projet traite ce problème de bout en bout sur un microcontrôleur STM32.

Il sert aussi de projet de référence : montrer une démarche d'ingénierie complète, du besoin à la validation, en open source.

## 2. Objectif

Réaliser un firmware d'enregistrement GNSS temps réel sur STM32, entièrement **simulable et testable sans matériel**, documenté et vérifié automatiquement par une chaîne d'intégration continue.

## 3. Public cible

| Public | Ce qu'il doit retenir en 2 minutes |
|---|---|
| Recruteurs et responsables techniques | Une démarche rigoureuse : exigences, architecture, tests, CI, traçabilité |
| Ingénieurs embarqués | Un code C propre, portable et mesuré (empreinte, latence, couverture) |
| Contributeurs potentiels | Un dépôt reproductible, simple à compiler, tester et étendre |

## 4. Compétences démontrées

- Firmware STM32 / ARM Cortex-M : UART, DMA, watchdog, configuration persistante
- Parsing de protocoles (NMEA 0183, UBX) et robustesse face aux trames corrompues
- Architecture en couches avec HAL isolée, code testable sur PC
- Tests unitaires et d'intégration, émulation (Renode), rejeu de traces
- Qualité logicielle : analyse statique, avertissements à zéro, couverture mesurée
- Industrialisation : CMake, GitHub Actions, documentation et traçabilité

## 5. Principes directeurs

1. **Coût zéro** : outils libres, aucun matériel obligatoire.
2. **Reproductible** : une commande pour compiler et tester.
3. **Vérifié en continu** : chaque commit est construit et testé par la CI.
4. **Portable** : le cœur est indépendant du matériel, la cible réelle (Nucleo) reste possible.
5. **Documenté et traçable** : chaque exigence est reliée à un test.
6. **Honnête sur les limites** : la simulation n'est pas du signal RF réel, et le dit.

## 6. Périmètre en bref

- **Inclus** : réception UART par DMA, parseurs NMEA et UBX, indicateurs de qualité, enregistrement, CLI série, configuration persistante, reprise sur incident.
- **Exclu** : algorithme de positionnement, RTK, interface graphique, connectivité radio (hors v1, prévue v2).

Détail complet dans le [cahier des charges](02-exigences.md).

## 7. Critères de succès du projet

- CI verte sur la branche principale
- Empreinte Flash/RAM, couverture et résultats de tests publiés à chaque commit
- Toutes les exigences reliées à au moins un test dans la matrice de traçabilité
- Démo reproductible en une commande, décrite dans le README
- Release v1.0 publiée avec une documentation complète

## 8. Planning macro (indicatif)

| Jalon | Contenu | Durée indicative |
|---|---|---|
| J0 | Cadrage, vision | 1 semaine |
| J1 | Cahier des charges | 1 semaine |
| J2 | Architecture et ADR | 1 semaine |
| J3 | Environnement et CI | 1 semaine |
| J4 | Développement itératif (F1 à F5) | 3 à 4 semaines |
| J5 | Développement itératif (F6 à F9) | 2 à 3 semaines |
| J6 | Validation et mesures | 1 à 2 semaines |
| J7 | Finition vitrine et release v1.0 | 1 semaine |

Les durées sont à ajuster selon ta disponibilité.

## 9. Évolutions prévues

- **v2** : connectivité radio LPWAN (exigence F10 du [cahier des charges](02-exigences.md)), hors périmètre de la v1.0.
