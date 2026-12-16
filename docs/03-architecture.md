# Architecture : GNSS Logger STM32

| | |
|---|---|
| **Version** | 1.0 |
| **Date** | 2026-12-16 |
| **Statut** | Validé |
| **Documents liés** | [Vision](01-vision.md), [Cahier des charges](02-exigences.md), [Glossaire](glossaire.md) |

## 1. Objet et portée

Ce document décrit l'architecture logicielle du firmware v1.0. Il commence par les **décisions structurantes** (cf. 2), puis détaille le découpage en couches et en modules, le flux de données, le modèle d'exécution, la gestion des erreurs, le stockage et le budget mémoire.

Il couvre les exigences F1 à F9 et N1 à N7 du [cahier des charges](02-exigences.md). F10 (LPWAN, v2) est hors périmètre et n'est pas traitée ici.

Statuts utilisés : **Acceptée** (validée), **Proposée** (en attente de validation), **À décider** (ouverte ; l'architecture ne doit pas en dépendre).

## 2. Décisions d'architecture (ADR)

Chaque décision structurante fait l'objet d'une fiche courte : contexte, décision, conséquences. Une décision acceptée n'est pas réécrite : si elle change, une nouvelle fiche la remplace.

### ADR-001 : boucle principale sans RTOS

- **Statut** : Acceptée (2026-12-15)
- **Contexte** : peu de tâches, toutes courtes et non bloquantes ; budget mémoire serré ; besoin de tests déterministes sur PC.
- **Décision** : boucle principale coopérative et interruptions courtes. Pas de RTOS en v1.
- **Conséquences** : moins de code, pas de piles multiples, comportement reproductible. En contrepartie, chaque tâche doit rester bornée en durée. Un RTOS (par exemple FreeRTOS) pourrait devenir pertinent en v2 avec un modem.
- **Alternative écartée** : FreeRTOS dès la v1 (complexité et RAM supplémentaires sans besoin avéré).

### ADR-002 : ports substitués à l'édition de liens

- **Statut** : Acceptée (2026-12-15)
- **Contexte** : le même code doit tourner sur PC, sous Renode et sur carte (N6, N7).
- **Décision** : chaque port est un en-tête de fonctions ; CMake lie `platform/stm32f4` ou `platform/host` selon la cible.
- **Conséquences** : aucun surcoût à l'exécution, pas de pointeurs de fonctions (plus proche de l'esprit MISRA). Une seule implémentation par binaire.
- **Alternative écartée** : tables de pointeurs de fonctions (souplesse inutile ici).

### ADR-003 : réception par DMA circulaire et interruption IDLE

- **Statut** : Acceptée (2026-12-15)
- **Contexte** : F1 exige zéro perte à 10 Hz ; N2 demande une faible latence.
- **Décision** : DMA en mode circulaire vers un buffer de 1 Ko, interruptions demi-transfert, transfert complet et IDLE.
- **Conséquences** : pas d'interruption par octet ; fin de trame détectée rapidement. Le support de l'interruption IDLE et du DMA par le modèle Renode est **à vérifier en J3** ; à défaut, la réception se fera par scrutation périodique du compteur DMA.

### ADR-004 : parseurs en flux, octet par octet

- **Statut** : Acceptée (2026-12-15)
- **Contexte** : flux mixte NMEA + UBX, trames coupées arbitrairement entre deux lectures, robustesse F4.
- **Décision** : un `framer` à machine à états alimenté octet par octet, puis décodage d'une trame complète. Décodage UBX champ par champ en little-endian.
- **Conséquences** : indépendant de la façon dont les octets arrivent, facile à tester (y compris par injection aléatoire), portable quels que soient l'alignement et l'ordre des octets de la machine hôte.

### ADR-005 : arithmétique entière (virgule fixe)

- **Statut** : Acceptée (2026-12-16)
- **Contexte** : le Cortex-M4F a une FPU, mais les résultats doivent être identiques sur PC et sur cible, et `strtod` / `printf` flottants coûtent cher en Flash.
- **Décision** : coordonnées en 1e-7 degré décimal signé (`int32`), qui est l'unité déjà utilisée par UBX NAV-PVT ; altitude en mm ; DOP ×100. Pas de flottants dans le cœur.
- **Conséquences** : résultats bit à bit identiques entre cibles, code plus compact. Les données UBX s'utilisent sans conversion. Les données NMEA, au format degrés-minutes (`ddmm.mmmm` + N/S, `dddmm.mmmm` + E/O), sont converties en entiers. Exemple : `4807.038,N` → 48° + 7,038′ / 60 = 48,1173° → `481173000`. Cette conversion est à tester avec soin (hémisphères, bornes, nombre variable de décimales).

### ADR-006 : allocation statique uniquement

- **Statut** : Acceptée (2026-12-16)
- **Contexte** : N3 interdit l'allocation dynamique après l'initialisation ; toutes les tailles maximales sont connues à l'avance.
- **Décision** : aucune allocation dynamique, y compris à l'initialisation. Buffers et tables dimensionnés à la compilation.
- **Cas des satellites** : le nombre de satellites visibles varie selon les constellations reçues, mais il est **borné**. La table des satellites a une capacité fixe (`GNSS_MAX_SATS` = **64**, valeur acceptée, couvrant largement GPS, Galileo, GLONASS et BeiDou en simultané). Au-delà, les satellites en excès sont ignorés et comptés, sans erreur. La valeur sera confirmée sur des traces multi-constellations en J4.
- **Conséquences** : empreinte RAM connue à l'édition de liens et mesurée en CI. Aucun risque de fragmentation ni d'échec d'allocation en fonctionnement.
- **Alternative écartée** : `malloc` (fragmentation, durée non déterministe, échec possible à l'exécution, interdit par MISRA C règle 21.3).

### ADR-007 : HAL STM32Cube pour l'accès aux périphériques

- **Statut** : Acceptée (2026-12-16)
- **Contexte** : la HAL STM32Cube est plus simple et largement documentée ; les drivers LL du même paquet (même licence BSD-3-Clause) sont plus compacts mais plus bas niveau.
- **Décision** : HAL STM32Cube pour UART, DMA, Flash et IWDG. Ce choix ne concerne que `platform/stm32f4`.
- **Conséquences** : développement plus rapide, code lisible par d'autres développeurs STM32. Si la mesure de la CI montre un dépassement du budget N1, les fonctions concernées pourront passer en LL, sans impact sur le cœur ni sur l'application.

### ADR-008 : stockage des données en Flash interne

- **Statut** : Acceptée (2026-12-16)
- **Portée** : uniquement l'emplacement des données (configuration et enregistrements) dans des secteurs Flash distincts du programme. Il ne s'agit pas d'un bootloader : la mise à jour du firmware est hors périmètre v1.
- **Décision** : plan mémoire de la Flash (cf. 8.1) ; configuration en double copie A/B avec CRC ; journal dans une zone dédiée, sans écrasement en v1 ; aucun effacement pendant l'acquisition (cf. 7.4).
- **Stratégie du journal** : quand le journal est plein, l'enregistrement s'arrête et l'état est signalé. L'acquisition, le calcul de qualité et la CLI continuent de fonctionner. Le journal est effacé sur commande, après récupération des données par `dump`.
- **Conséquences** : pas de composant externe (coût zéro, émulable). Zéro perte de flux (F1 respectée). Capacité du journal limitée (cf. 8.3).
- **Alternatives écartées pour la v1** : journal circulaire avec une courte perte de flux à chaque effacement (contraire à F1) ; journal circulaire sans perte, avec la chaîne d'acquisition exécutée en RAM pendant l'effacement (coût en RAM incompatible avec N1, non vérifiable sous Renode).
- **Évolution envisagée (hors v1)** : écriture de fichiers CSV sur une mémoire externe, destinés à être importés dans une base de données. Un fichier serait effacé de la mémoire externe une fois sa présence confirmée dans la base.
- **Alternative écartée pour l'instant** : configuration dans les petits secteurs de 16 Ko (1 et 2). Cela imposerait de découper le programme autour d'eux dans le script d'édition de liens, pour un gain de place inutile sur 1 Mo.

### ADR-009 : carte cible STM32F4 Discovery

- **Statut** : Acceptée (2026-12-16)
- **Décision** : carte STM32F4 Discovery (STM32F407G-DISC1), microcontrôleur STM32F407VG : Cortex-M4F jusqu'à 168 MHz, 1 Mo de Flash, 192 Ko de RAM.
- **Conséquences** :
  - Renode fournit une description de cette carte (`stm32f4_discovery-kit.repl`), base des scénarios d'émulation.
  - Les limites N1 (64 Ko de Flash, 16 Ko de RAM) restent volontairement très inférieures aux capacités de la puce.
  - La RAM CCM de 64 Ko n'est pas utilisée : elle n'est pas modélisée par défaut dans Renode.
  - **Sur carte réelle**, le port série virtuel du ST-LINK intégré n'est pas relié au microcontrôleur. La console demande donc un adaptateur USB-série **3,3 V** sur les broches d'un UART (par exemple USART2 : PA2/PA3). Cela ne concerne que les essais facultatifs sur carte, pas l'émulation.
  - L'affectation des UART (GNSS et console) sera fixée en J3.

## 3. Vue d'ensemble

### 3.1 Couches

| Couche | Rôle | Dépend de | Matériel ? |
|---|---|---|---|
| **Application** (`app/`) | Orchestration : boucle principale, pompage du flux, enregistrement, CLI, supervision | Cœur, Ports | Non |
| **Cœur** (`core/`) | Logique métier pure : découpage des trames, parseurs NMEA et UBX, état GNSS, qualité, format d'enregistrement, configuration | Rien (bibliothèque C standard « freestanding » uniquement) | Non |
| **Ports** (`ports/`) | Interfaces abstraites vers le matériel : en-têtes C seulement | Rien | Non |
| **Plateforme** (`platform/stm32f4/`, `platform/host/`) | Implémentations des ports pour une cible donnée | Ports, code fournisseur (`third_party/`) | Oui (STM32) / Non (PC) |

### 3.2 Règles de dépendance (N6)

1. Le **cœur** n'inclut que `<stdint.h>`, `<stdbool.h>`, `<stddef.h>` et ses propres en-têtes. Aucun en-tête STM32, aucune E/S.
2. L'**application** inclut le cœur et les ports, jamais un en-tête de plateforme.
3. Seule la **plateforme** inclut CMSIS et la HAL.
4. Ces règles sont vérifiées automatiquement en CI : le cœur est compilé seul sur PC, et un contrôle des `#include` refuse toute dépendance interdite.

### 3.3 Diagrammes des modules

Le découpage est présenté en trois vues courtes plutôt qu'en un seul grand schéma, pour rester lisible.

#### Vue 1 : les couches

```mermaid
flowchart TB
    APP["Application<br/>app/"]
    CORE["Cœur<br/>core/"]
    PORTS["Ports<br/>ports/"]
    STM["Plateforme STM32F4<br/>platform/stm32f4/"]
    HOST["Plateforme PC<br/>platform/host/"]
    VENDOR["CMSIS, HAL STM32Cube<br/>third_party/"]

    APP --> CORE
    APP --> PORTS
    STM -.->|implémente| PORTS
    HOST -.->|implémente| PORTS
    STM --> VENDOR
```

Flèche pleine : « utilise ». Flèche pointillée : « implémente ». Le cœur n'a aucune flèche sortante : il ne dépend de rien.

#### Vue 2 : chaîne de traitement dans le cœur

```mermaid
flowchart LR
    RXP["rx_pump<br/>(app)"] --> FRM["framer"]
    FRM --> NMEA["nmea"]
    FRM --> UBX["ubx"]
    NMEA --> ST["gnss_state"]
    UBX --> ST
    ST --> QUAL["quality"]
```

Les modules `framer`, `nmea` et `ubx` incrémentent aussi les compteurs du module `stats` (non représenté).

#### Vue 3 : modules applicatifs et ports utilisés

```mermaid
flowchart LR
    RXP["rx_pump"] --> P1["port_gnss_rx"]
    LOG["logger"] --> P2["port_storage"]
    CLI["cli"] --> P3["port_console"]
    SUP["supervisor"] --> P4["port_watchdog"]
    SUP --> P5["port_system"]
    SUP --> P6["port_clock"]
```

Le module `main` appelle `rx_pump`, `supervisor`, `logger` et `cli` à chaque tour de boucle (cf. 6.1).

### 3.4 Arborescence du dépôt

Arborescence acceptée ; les dossiers seront créés au jalon J3.

```
GNSS_Logger_STM32/
├── src/
│   ├── core/          # logique pure, testée sur PC
│   ├── app/           # orchestration
│   └── ports/         # en-têtes d'interface
├── platform/
│   ├── stm32f4/       # drivers, startup, linker script
│   └── host/          # implémentation PC (rejeu de traces)
├── tests/
│   ├── unit/          # tests du cœur
│   ├── integration/   # app + platform/host, rejeu
│   └── renode/        # scénarios d'émulation
├── traces/            # traces GNSS de test (publiques ou générées)
├── third_party/       # CMSIS, HAL STM32Cube (licences d'origine)
└── docs/
```

## 4. Description des modules

### 4.1 Cœur

| Module | Responsabilité | Exigences |
|---|---|---|
| `framer` | Reçoit le flux octet par octet, détecte le début de trame (`$` pour NMEA, `0xB5 0x62` pour UBX), délimite la trame, se resynchronise après erreur. Gère un flux mixte NMEA + UBX. | F1, F4 |
| `nmea` | Vérifie le checksum, découpe les champs, décode GGA, RMC, GSA, GSV en entiers (virgule fixe). Rejette les champs hors plage. | F2, F4 |
| `ubx` | Vérifie la longueur et le checksum Fletcher-8, décode NAV-PVT octet par octet (little-endian, sans cast de structure). Ignore proprement les classes/ID non gérés. | F3, F4 |
| `gnss_state` | Conserve la dernière solution valide (position, altitude, heure UTC, type de fix, satellites, DOP) avec la source et l'instant de réception, ainsi que la table des satellites visibles (capacité fixe, ADR-006). | F5, N2 |
| `quality` | Calcule les indicateurs : nombre de satellites utilisés et visibles, HDOP, état et pertes de fix, âge de la donnée. | F5 |
| `record` | Encode et décode un enregistrement binaire compact ; produit la ligne CSV correspondante. | F6 |
| `config` | Structure de configuration, valeurs par défaut, validation des plages, sérialisation avec CRC. | F8 |
| `stats` | Compteurs : trames valides, checksum faux, trames tronquées, champs invalides, trames inconnues, débordements de réception, satellites ignorés. | F4 |

Remarque sur les sources de données : NAV-PVT fournit le PDOP mais **pas le HDOP**. Le HDOP vient de GGA ou GSA ; s'il est requis en mode UBX seul, il faudra ajouter NAV-DOP (hors minimum F3).

**Politique de fusion NMEA / UBX (acceptée)**. Un récepteur u-blox peut émettre à la fois des trames NMEA et UBX pour une même époque.
- Par défaut, la dernière solution valide reçue l'emporte, champ par champ, et la source est mémorisée.
- Un mode **priorité stricte UBX** est prévu comme option de configuration (cf. 8.2) : les données NMEA ne sont alors utilisées que si aucune trame UBX valide n'a été reçue depuis un délai donné.

### 4.2 Application

| Module | Responsabilité | Exigences |
|---|---|---|
| `main` | Initialisation (plateforme, config, état), puis boucle principale. | Toutes |
| `rx_pump` | Lit les octets disponibles via `port_gnss_rx` et les passe au `framer`. | F1, N2 |
| `logger` | À chaque période de log, applique les filtres de configuration et écrit un enregistrement via `port_storage`. | F6, F8 |
| `cli` | Assemble les lignes reçues sur la console, exécute `status`, `dump`, `config`, `reset`. `dump` exporte les enregistrements en CSV. | F6, F7, F8 |
| `supervisor` | Détecte la perte du flux, relance la réception après erreur UART, rafraîchit le watchdog si tout progresse, enregistre la cause du dernier reset. | F9 |

### 4.3 Ports

Chaque port est un en-tête C déclarant des fonctions. L'implémentation est choisie **à l'édition de liens** par CMake (ADR-002).

| Port | Fonctions principales (indicatif) | STM32F4 | PC (host) |
|---|---|---|---|
| `port_gnss_rx` | init, nombre d'octets disponibles, lecture, état d'erreur, redémarrage | UART + DMA circulaire + interruption IDLE | lecture d'un fichier de trace |
| `port_console` | lecture non bloquante, écriture | second UART | stdin / stdout |
| `port_clock` | temps monotone en ms | SysTick | horloge simulée pilotable par les tests |
| `port_storage` | lecture, écriture, effacement d'une zone (config ou log) | Flash interne | tableau en RAM ou fichier |
| `port_watchdog` | init, rafraîchissement | IWDG | factice (compte les rafraîchissements) |
| `port_system` | cause du dernier reset, redémarrage logiciel | registres RCC, `NVIC_SystemReset` | simulé |

## 5. Flux de données

### 5.1 Chaîne de réception

```mermaid
flowchart LR
    GNSS["Récepteur GNSS<br/>ou trame injectée"] -->|UART 115 200 bauds| DMA["DMA circulaire"]
    DMA --> BUF["Buffer de réception<br/>(RAM, 1 Ko)"]
    BUF -->|rx_pump| FRM["framer"]
    FRM -->|trame NMEA| NMEA["nmea"]
    FRM -->|trame UBX| UBX["ubx"]
    NMEA & UBX --> ST["gnss_state"]
    ST --> QUAL["quality"]
    ST --> LOG["logger"] --> STO["Flash : journal"]
    QUAL --> CLI["cli : status"]
    STO --> CLI2["cli : dump (CSV)"]
```

### 5.2 Réception par DMA (F1)

- Le DMA écrit en continu dans un buffer circulaire en RAM, sans intervention du processeur.
- La position d'écriture se déduit du compteur DMA (`taille - NDTR`). La boucle principale lit de sa position de lecture jusqu'à la position d'écriture.
- Les interruptions **demi-transfert**, **transfert complet** et **ligne inactive (IDLE)** ne font que mémoriser l'instant (pour N2) et, pour le transfert complet, incrémenter un compteur de tours. Ce compteur permet de détecter un débordement (le DMA a fait un tour de plus que le lecteur).

### 5.3 Dimensionnement

| Grandeur | Valeur | Commentaire |
|---|---|---|
| Débit maximal de la liaison | 11 520 octets/s | 115 200 bauds, format 8N1 (10 bits par octet) |
| Volume par époque (estimation) | ≈ 600 octets | GGA, RMC, GSA, 3 à 4 GSV, NAV-PVT (100 octets). À remesurer sur traces réelles : plusieurs constellations augmentent le nombre de GSV |
| Débit utile à 10 Hz | ≈ 6 000 octets/s | ≈ 52 % de la liaison |
| Buffer DMA | 1 024 octets | ≈ 170 ms de marge à 6 000 octets/s, ≈ 89 ms au débit maximal |
| Contrainte induite | Une itération de boucle doit durer nettement moins de 89 ms | Cible de conception : < 5 ms hors effacement Flash (cf. 7.4) |

## 6. Modèle d'exécution

### 6.1 Boucle principale sans RTOS (ADR-001)

```
init()
boucle :
    rx_pump()      # vide le buffer DMA, parse, met à jour gnss_state
    supervisor()   # perte de flux, erreurs UART, watchdog
    logger()       # écrit un enregistrement si la période est échue
    cli()          # traite une ligne de commande si complète
```

Les tâches sont non bloquantes : aucune attente active, aucun `delay`. Chaque tâche traite une quantité bornée de travail par itération.

### 6.2 Interruptions et données partagées

| Source | Travail en interruption | Données partagées avec la boucle |
|---|---|---|
| DMA RX GNSS (HT, TC) et UART IDLE | Horodatage, compteur de tours | `last_rx_ms`, `wrap_count` (écrites en IT, lues en boucle) |
| UART erreurs (ORE, FE, NE) | Mémorisation d'un drapeau d'erreur | `rx_error_flags` |
| UART console RX | Copie de l'octet dans un petit buffer circulaire | buffer console (un producteur, un consommateur) |
| SysTick | Incrément du compteur ms | `tick_ms` |

Règles :
- Un seul écrivain par variable partagée. Les variables partagées sont `volatile` et de taille ≤ 32 bits (accès atomique sur Cortex-M4).
- Les buffers circulaires sont à un seul producteur et un seul consommateur : pas de section critique nécessaire si les index sont mis à jour après les données.
- Aucun traitement de trame en interruption : la latence des interruptions reste courte et le cœur reste testable sur PC.

### 6.3 Latence (N2)

La latence mesurée va de l'instant de la dernière interruption de réception (fin de trame, détectée par IDLE) à la mise à jour de `gnss_state`. Avec une boucle < 5 ms et un parsing de quelques centaines d'octets, la cible de 20 ms laisse de la marge.

Limite : sous Renode, le temps est virtuel. La mesure est indicative ; une mesure sur carte réelle reste possible ensuite.

## 7. Gestion des erreurs et reprise

### 7.1 Trames invalides (F4)

| Cas | Détection | Action |
|---|---|---|
| Checksum NMEA faux | `nmea` | Trame rejetée, compteur incrémenté |
| Fletcher UBX faux | `ubx` | Trame rejetée, compteur incrémenté |
| Trame tronquée ou trop longue | `framer` (longueur max, nouveau début de trame avant la fin) | Trame rejetée, resynchronisation sur le prochain début |
| Champ hors plage ou mal formé | `nmea`, `ubx` | Trame rejetée, compteur dédié |
| Type de trame non géré | `nmea`, `ubx` | Ignorée, compteur « inconnues » (pas une erreur) |
| Débordement du buffer DMA | `rx_pump` (compteur de tours) | Données perdues comptées, resynchronisation |

Le champ de longueur UBX est **validé avant usage** : comme le checksum n'est vérifié qu'en fin de trame, une longueur corrompue pourrait sinon provoquer un débordement de buffer. Toute longueur supérieure à la taille du buffer de trame entraîne un rejet immédiat et une resynchronisation. Côté NMEA, la longueur est bornée à 82 caractères (maximum de la norme).

### 7.2 Perte du flux (F9)

- Le `supervisor` considère le flux perdu si aucune trame valide n'est reçue pendant un délai configurable (**2 s par défaut**, valeur acceptée).
- Une alerte est levée (état visible par `status`, compteur, événement daté).
- Si une erreur UART est présente, la réception DMA est redémarrée.
- Dès qu'une trame valide arrive, l'état repasse à « flux présent » sans intervention.

Critère d'acceptation associé : coupure de 5 s, alerte levée puis reprise automatique.

### 7.3 Watchdog (F9)

- Watchdog indépendant (IWDG), délai de l'ordre de 1 s (accepté).
- Il n'est rafraîchi que si la boucle principale a fait au moins une itération complète. Un blocage dans une tâche provoque un reset.
- Au démarrage, la cause du reset (watchdog, logiciel, alimentation) est lue, mémorisée dans une variable en RAM non initialisée par le démarrage, puis affichée par `status`.

Complémentarité : le `supervisor` traite les problèmes extérieurs (flux absent, erreur UART) pendant que le firmware fonctionne ; le watchdog, matériel et indépendant, récupère les cas où le firmware lui-même est bloqué.

### 7.4 Effacement Flash pendant le fonctionnement

**Ce qui ne pose pas de problème** : l'écriture du programme en Flash, faite une fois par le programmateur (ST-LINK) ou par Renode avant l'exécution. Le firmware ne tourne pas à ce moment-là.

**Ce qui pose problème** : l'effacement des secteurs de **données** (configuration, journal) pendant que le firmware tourne. Une Flash NOR ne peut faire passer des bits que de 1 à 0 ; pour réécrire, il faut d'abord effacer un secteur entier. Sur STM32F407 (une seule banque Flash), le processeur est bloqué pendant l'effacement dès qu'il lit une instruction en Flash. Pour un secteur de 128 Ko, cela dure de l'ordre de la seconde (valeur exacte à relever dans la datasheet).

**Effet sur l'acquisition** : la réception matérielle (UART + DMA vers la RAM) ne dépend pas de la Flash et continue. En revanche, le traitement (code exécuté depuis la Flash) est suspendu. Le buffer DMA de 1 Ko se remplit en ≈ 170 ms : au-delà, les données sont perdues.

Choix **acceptés** (ADR-008) :
- Aucun effacement pendant l'acquisition. Le journal est effacé par commande explicite.
- Journal plein : l'enregistrement s'arrête et l'état est signalé (pas d'écrasement circulaire en v1). Le reste du firmware continue de fonctionner.
- Configuration : écriture uniquement sur commande `config save` ; la perte de flux pendant cette opération est acceptée et documentée.
- Le délai du watchdog doit dépasser la durée d'effacement, ou l'effacement doit se faire depuis du code en RAM avec rafraîchissement. À trancher au jalon J3.

Renode ne modélise pas fidèlement ces durées : ce point sera vérifié par analyse et, si possible, sur carte.

## 8. Stockage

### 8.1 Plan de la Flash (ADR-008)

Le STM32F407VG possède 1 Mo de Flash découpé en 12 secteurs de tailles inégales.

| Secteurs | Adresses | Taille | Contenu |
|---|---|---|---|
| 0 à 4 | `0x0800 0000` – `0x0801 FFFF` | 128 Ko | **Programme** : code et constantes (< 64 Ko utilisés, N1) |
| 5 | `0x0802 0000` – `0x0803 FFFF` | 128 Ko | **Configuration, copie A** |
| 6 | `0x0804 0000` – `0x0805 FFFF` | 128 Ko | **Configuration, copie B** |
| 7 à 11 | `0x0806 0000` – `0x080F FFFF` | 640 Ko | **Journal des positions** |

Ce qui n'est **pas** stocké en Flash, et donc perdu à la coupure d'alimentation : le buffer de réception, l'état GNSS courant, la table des satellites, les compteurs d'erreurs et la cause du dernier reset. Cette dernière est en RAM non initialisée : elle survit à un reset logiciel ou watchdog, mais pas à une coupure d'alimentation.

### 8.2 Configuration persistante (F8)

| Élément | Choix |
|---|---|
| Contenu | Débit UART GNSS, période de log, filtres d'enregistrement, délai de perte de flux, mode de fusion NMEA / UBX (dernière solution valide ou priorité stricte UBX) |
| Filtres | Enregistrer seulement si fix valide, nombre minimal de satellites, HDOP maximal |
| Format | Mot magique, version du format, longueur, champs, CRC-32 |
| Robustesse | Deux emplacements A / B avec numéro de séquence ; au démarrage, la copie valide la plus récente est retenue, sinon les valeurs par défaut |
| Emplacement | Secteurs 5 et 6 (cf. 8.1) |

### 8.3 Enregistrements (F6)

Format binaire **accepté** (28 octets, multiple de 4 pour la programmation Flash) :

| Champ | Type | Unité |
|---|---|---|
| Date et heure UTC | `uint32` + `uint16` | secondes depuis 2000-01-01, millisecondes |
| Latitude, longitude | `int32` ×2 | 1e-7 degré |
| Altitude | `int32` | mm |
| HDOP | `uint16` | ×100 |
| Satellites utilisés | `uint8` | |
| Type de fix | `uint8` | |
| Source, drapeaux | `uint8` ×2 | NMEA / UBX, validité |
| CRC-16 | `uint16` | intégrité de l'enregistrement |
| Réservé | `uint16` | alignement, évolutions |

Capacité du journal (640 Ko) : ≈ 23 400 enregistrements, soit ≈ 6 h 30 à une période de 1 s, ≈ 39 min à 10 Hz.

L'export CSV est produit à la volée par `dump`, enregistrement par enregistrement : aucun fichier CSV n'est stocké.

## 9. Portabilité et cibles d'exécution

Le même code cœur et application est compilé pour toutes les cibles :

| Cible | Plateforme | Usage | Exigences vérifiées |
|---|---|---|---|
| PC, tests unitaires | cœur seul | Tests des parseurs, qualité, format, config ; couverture | F2 à F5, F8, N5 |
| PC, intégration | app + `platform/host` | Rejeu de traces (1 h à 10 Hz en accéléré), injection de 1 000 trames corrompues, perte de flux simulée | F1 à F9 |
| Renode | firmware ARM complet + `platform/stm32f4`, carte STM32F4 Discovery émulée | Exécution du binaire réel, trace injectée dans l'UART émulé, CLI | F1, F7, F9, N1 |
| STM32F4 Discovery (facultatif) | firmware ARM complet | Mesures réelles (latence, effacement Flash) ; nécessite un adaptateur USB-série 3,3 V pour la console | N2, cf. 7.4 |

## 10. Budget mémoire prévisionnel (N1, N3)

Estimation à remplacer par les mesures de la CI (`arm-none-eabi-size`).

### 10.1 RAM (cible < 16 Ko)

| Poste | Estimation |
|---|---|
| Buffer DMA GNSS | 1 024 o |
| Buffer de trame (framer), max(NMEA 82 o, UBX NAV-PVT 100 o) avec marge | 256 o |
| Buffer d'écriture log | 256 o |
| Console : buffer RX, ligne de commande, sortie | 512 o |
| Table des satellites (64 entrées × 8 o) | 512 o |
| État GNSS, qualité, statistiques, configuration | ≈ 512 o |
| Pile | 2 048 à 4 096 o |
| Code plateforme (handles HAL, divers) | ≈ 512 o |
| **Total estimé** | **≈ 5,5 à 7,5 Ko**, marge confortable |

### 10.2 Flash (cible < 64 Ko de code)

| Poste | Estimation | Levier si dépassement |
|---|---|---|
| Startup, vecteurs, CMSIS | 1 à 2 Ko | |
| Drivers HAL : UART, DMA, Flash, IWDG | 10 à 20 Ko | Passage en LL (ADR-007) |
| Cœur et application | 10 à 20 Ko | |
| Formatage de texte | 1 à 20 Ko | Pas de `printf` de la newlib complète ; formatage d'entiers maison ou newlib-nano sans flottants |

Les zones de configuration et de journal (cf. 8.1) sont hors de ce budget de code.

### 10.3 Allocation (N3, ADR-006)

Toutes les structures sont allouées statiquement. `malloc` n'est jamais appelé, et l'édition de liens échoue si une fonction de la bibliothèque y fait appel (stub `_sbrk` qui ne renvoie pas de mémoire, à valider en J3).

## 11. Traçabilité exigences → architecture

| Exigence | Modules | ADR | Moyen de vérification prévu |
|---|---|---|---|
| F1 | `rx_pump`, `framer`, `port_gnss_rx` | 003, 004 | Rejeu 1 h à 10 Hz (PC et Renode), compteur de débordement à 0 |
| F2 | `nmea` | 004, 005 | Tests unitaires, traces réelles |
| F3 | `ubx` | 004 | Tests unitaires, trames de référence |
| F4 | `framer`, `nmea`, `ubx`, `stats` | 004 | Injection de 1 000 trames corrompues, test aléatoire |
| F5 | `gnss_state`, `quality` | 005, 006 | Tests unitaires, scénarios de perte de fix |
| F6 | `logger`, `record`, `port_storage` | 008 | Tests unitaires du format, `dump` comparé à la trace |
| F7 | `cli`, `port_console` | | Tests d'intégration PC, scénario Renode |
| F8 | `config`, `port_storage` | 008 | Tests de corruption A/B, redémarrage |
| F9 | `supervisor`, `port_watchdog`, `port_system` | 001 | Coupure de flux de 5 s, blocage simulé |
| N1 | Toutes | 006, 007, 009 | Mesure `size` en CI |
| N2 | `rx_pump`, `gnss_state` | 001, 003 | Horodatage, mesure sous Renode puis sur carte |
| N3 | Toutes | 006 | Aucun symbole `malloc` dans le binaire |
| N4 | Toutes | 005 | cppcheck, `-Wall -Wextra -Werror` en CI |
| N5 | Cœur | 004 | gcovr, seuil 85 % en CI |
| N6 | Découpage en couches | 002 | Compilation du cœur seul, contrôle des `#include` |
| N7 | Construction | 002 | Une commande de build et de test (outil à définir en J3) |

## 12. Risques d'architecture

| Risque | Mitigation |
|---|---|
| Modèles Renode incomplets (DMA, IDLE, durées Flash) | Vérification dès J3 ; repli sur scrutation ; tests d'intégration sur PC comme filet principal |
| Effacement Flash bloquant (cf. 7.4) | Pas d'effacement pendant l'acquisition ; limite documentée |
| Volume réel par époque supérieur à l'estimation (multi-constellation) | Mesure sur traces en J4 ; buffer DMA et table des satellites redimensionnables à la compilation |
| Dépassement du budget Flash par la HAL | ADR-007 : passage ciblé en LL ; mesure dès le premier build |
| Pas de port série virtuel sur la Discovery réelle | Adaptateur USB-série 3,3 V pour les essais sur carte ; aucun impact en émulation |

## 13. Historique

| Version | Date | Changements |
|---|---|---|
| 0.1 | 2026-12-14 | Première version |
| 0.2 | 2026-12-15 | Diagrammes découpés en trois vues ; politique de fusion acceptée avec option de priorité stricte UBX ; délai de perte de flux de 2 s accepté ; ADR-001 à ADR-004 acceptées ; précisions sur ADR-005 et ADR-008 |
| 0.3 | 2026-12-16 | Décisions (ADR) déplacées en section 2 avec un tableau de synthèse ; ADR-005, 006, 007 et 009 acceptées (HAL, STM32F4 Discovery) ; plan Flash concret pour le STM32F407 ; table des satellites à capacité fixe ; section 7.4 réécrite |
| 0.4 | 2026-12-16 | ADR-008 acceptée (journal arrêté quand il est plein, évolution vers mémoire externe et base de données notée) ; tableau de synthèse des ADR retiré ; renvois internes réécrits avec « cf. » ; « trace injectée » remplacé par « trame injectée » dans le schéma de réception |
| 0.5 | 2026-12-16 | Table de 64 satellites, watchdog d'environ 1 s et arborescence du dépôt acceptés |
| 1.0 | 2026-12-16 | Format d'enregistrement de 28 octets accepté ; document validé |
