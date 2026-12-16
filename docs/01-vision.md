# Vision : GNSS Logger STM32

| | |
|---|---|
| **Version** | 1.0 |
| **Date** | 2026-12-16 |
| **Statut** | Validé |
| **Documents liés** | [Cahier des charges](02-exigences.md), [Architecture](03-architecture.md), [Glossaire](glossaire.md) |

## 1. De quoi parle ce projet ?

Un récepteur GNSS (la famille de systèmes à laquelle appartient le GPS) calcule sa position plusieurs fois par seconde et l'envoie en continu sous forme de petits messages texte ou binaires.

Ce projet consiste à écrire le **logiciel d'un petit boîtier électronique** chargé de recevoir ces messages, de vérifier qu'ils sont corrects, d'évaluer la fiabilité de la position, puis de l'**enregistrer**. On peut le voir comme une « boîte noire » de position : elle garde la trace de l'endroit où se trouvait l'appareil, et de la confiance qu'on peut accorder à cette information.

Ce logiciel tourne sur un **microcontrôleur** : un processeur très économe, avec peu de mémoire, comme on en trouve dans les objets connectés, les véhicules ou les machines agricoles. Il doit tout traiter à temps, sans rien perdre, avec des ressources limitées.

## 2. Pourquoi ce projet ?

Le projet a deux objectifs :

1. **Résoudre un vrai problème technique** : recevoir un flux de données continu sans perte, rejeter les données abîmées et fonctionner longtemps sans intervention.
2. **Montrer une méthode de travail complète** : exprimer le besoin, concevoir, réaliser, tester et prouver que le résultat répond au besoin. Le projet est public (open source) et sert de vitrine pour des employeurs.

## 3. Ce qui rend le projet particulier

- **Aucun matériel n'est nécessaire.** Le boîtier est reproduit sur ordinateur par un logiciel de simulation. N'importe qui peut donc l'essayer gratuitement. Une vraie carte électronique (STM32F4 Discovery) reste utilisable pour aller plus loin.
- **Tout est vérifié automatiquement.** À chaque modification, un service en ligne reconstruit le logiciel et rejoue tous les tests. Une erreur est donc repérée tout de suite.
- **Tout est expliqué.** Chaque besoin est écrit, numéroté et relié au test qui prouve qu'il est satisfait.

## 4. À qui s'adresse-t-il ?

| Lecteur | Ce qu'il doit retenir en deux minutes |
|---|---|
| Recruteur, responsable technique | Une démarche rigoureuse et complète : besoin, conception, tests, preuves |
| Ingénieur en systèmes embarqués | Un code propre, portable, et des performances mesurées (mémoire, rapidité, part du code testée) |
| Contributeur potentiel | Un projet facile à récupérer, à construire et à faire évoluer |

## 5. Savoir-faire démontrés

- Programmation d'un microcontrôleur : liaisons série, transferts de données automatiques, surveillance du bon fonctionnement, mémorisation des réglages
- Lecture de protocoles de communication GNSS et résistance aux messages corrompus
- Conception en couches : la partie « intelligente » du logiciel est séparée du matériel, donc testable sur un simple ordinateur
- Tests automatisés, simulation et rejeu d'enregistrements réels
- Qualité logicielle : analyse automatique du code, aucun avertissement toléré, part du code testée mesurée
- Industrialisation : construction automatique, documentation et traçabilité

## 6. Principes

1. **Gratuit** : uniquement des outils libres, aucun achat obligatoire.
2. **Reproductible** : une seule commande pour construire et tester.
3. **Vérifié en continu** : chaque modification est testée automatiquement.
4. **Portable** : le cœur du logiciel ne dépend pas d'une carte électronique précise.
5. **Traçable** : chaque besoin est relié à un test.
6. **Honnête sur les limites** : la simulation rejoue des données GNSS enregistrées. Elle ne reproduit pas un vrai signal satellite, et le projet le dit clairement.

## 7. Étapes prévues

| Étape | Contenu | Durée indicative |
|---|---|---|
| J0 | Cadrage et vision | 1 semaine |
| J1 | Cahier des charges | 1 semaine |
| J2 | Architecture et décisions de conception | 1 semaine |
| J3 | Mise en place des outils et des tests automatiques | 1 semaine |
| J4 | Réalisation : réception, décodage, qualité | 3 à 4 semaines |
| J5 | Réalisation : enregistrement, commandes, réglages, reprise | 2 à 3 semaines |
| J6 | Validation et mesures | 1 à 2 semaines |
| J7 | Finitions et publication de la version 1.0 | 1 semaine |

Les durées sont indicatives et pourront être ajustées.

## 10. Et après ?

Une **version 2** ajoutera la transmission des positions par radio longue portée et basse consommation (LPWAN). Cette évolution est hors du périmètre de la version 1.0.
