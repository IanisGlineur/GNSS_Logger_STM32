# GNSS Logger STM32

**Un enregistreur de positions GNSS pour microcontrôleur STM32, que l'on peut faire tourner et tester entièrement sur ordinateur, sans aucun matériel.**

> **Où en est le projet ?** Le cahier des charges est validé et l'architecture est en cours de validation. Le code et les tests automatiques viennent ensuite.

## En bref

Un récepteur GNSS (de type GPS) envoie sa position plusieurs fois par seconde. Ce firmware :

1. **reçoit** ces messages sans en perdre un seul, jusqu'à 10 par seconde ;
2. **vérifie** qu'ils ne sont pas abîmés et écarte ceux qui le sont ;
3. **évalue** la fiabilité de la position : nombre de satellites, précision, ancienneté ;
4. **enregistre** les positions et permet de les exporter vers un tableur ;
5. **se pilote** par quelques commandes série : `status`, `dump`, `config`, `reset`.

Il tourne sur une carte **STM32F4 Discovery** (cœur ARM Cortex-M4), ou sans carte grâce à l'émulateur **Renode**.

## Pourquoi ce projet

C'est un projet personnel open source et gratuit, mené comme un vrai projet industriel : besoin écrit, architecture justifiée, code testé, mesures publiées, et chaque exigence reliée à un test. L'objectif est de montrer une démarche d'ingénierie embarquée complète, plus qu'un gros volume de code.

## Points clés

| | |
|---|---|
| **Sans matériel** | Émulation Renode et tests sur PC, avec rejeu de traces GNSS |
| **Robuste** | Messages corrompus rejetés et comptés, redémarrage automatique en cas de blocage |
| **Sobre** | Moins de 64 Ko de Flash, moins de 16 Ko de RAM, aucune allocation dynamique |
| **Vérifié** | Analyse statique, zéro avertissement, couverture des tests mesurée (prévus en CI) |

## Documentation

| Document | Contenu |
|---|---|
| [Vision](docs/01-vision.md) | Le projet expliqué simplement : objectifs, principes, étapes |
| [Cahier des charges](docs/02-exigences.md) | Les exigences, les critères d'acceptation et les références normatives |
| [Architecture](docs/03-architecture.md) | Les décisions de conception, le découpage du logiciel, la mémoire |
| [Glossaire](docs/glossaire.md) | Les termes techniques expliqués |

## Périmètre

- **Version 1.0** : réception par DMA, lecture des formats NMEA et UBX, indicateurs de qualité, enregistrement, commandes série, réglages conservés, reprise sur incident.
- **Prévu en version 2** : transmission radio des positions (LPWAN).
- **Hors périmètre** : calcul de la position, RTK, interface graphique.

**Limite assumée :** la simulation rejoue des données GNSS enregistrées. Elle ne reproduit pas un vrai signal satellite.

## Licence

Code original sous licence [MIT](LICENSE). Les composants tiers gardent leur propre licence : voir [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
