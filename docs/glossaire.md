# Glossaire

Termes techniques utilisés dans le projet GNSS Logger STM32. Voir aussi le [cahier des charges](02-exigences.md) et l'[architecture](03-architecture.md).

## GNSS et protocoles

- **GNSS** : navigation par satellites (GPS, Galileo, GLONASS, BeiDou).
- **Constellation** : ensemble des satellites d'un même système (par exemple tous les satellites GPS).
- **Époque** : instant auquel le récepteur calcule une solution de position. À 10 Hz, il y a 10 époques par seconde.
- **Fix** : position valide calculée par le récepteur. La « perte de fix » correspond à l'absence de position valide.
- **DOP** : indicateur de la précision liée à la géométrie des satellites (plus petit = meilleur).
  - **HDOP** : précision horizontale
  - **PDOP** : précision en position (3D)
- **NMEA 0183** : protocole texte standard des récepteurs GNSS.
  - **GGA** : position et qualité du fix
  - **RMC** : position, vitesse, date
  - **GSA** : satellites utilisés, DOP
  - **GSV** : satellites visibles
- **Degrés-minutes** : format des coordonnées NMEA (`ddmm.mmmm`), converti en degrés décimaux par le firmware.
- **UBX** : protocole binaire propriétaire u-blox.
  - **NAV-PVT** : message regroupant position, vitesse et heure
  - **NAV-DOP** : message donnant les DOP, dont le HDOP (non requis en v1)
- **Fusion NMEA / UBX** : règle qui choisit quelle donnée retenir quand le récepteur envoie les deux formats pour la même époque.
- **RTK** : correction temps réel pour une précision centimétrique (hors périmètre).

## Communication et données

- **UART** : liaison série asynchrone simple (TX/RX), utilisée pour recevoir le flux GNSS et pour la console.
- **Baud** : vitesse de transmission en symboles par seconde (115 200 ici).
- **8N1** : format UART de 8 bits de données, sans parité, 1 bit de stop. Chaque octet occupe 10 bits sur la ligne.
- **DMA** : contrôleur qui copie des données entre un périphérique et la mémoire sans mobiliser le CPU.
- **Mode circulaire (DMA)** : arrivé au bout du buffer, le DMA recommence au début, sans fin.
- **NDTR** : registre du DMA indiquant le nombre d'octets restant avant la fin du tour ; il permet de savoir où le DMA écrit.
- **IDLE (ligne inactive)** : interruption UART déclenchée quand la ligne reste silencieuse après une réception ; elle signale la fin d'une rafale de données.
- **Buffer circulaire** : tampon de taille fixe où l'écriture reboucle au début, adapté aux flux continus.
- **Framer** : module qui repère le début et la fin de chaque trame dans le flux d'octets.
- **Parseur** : code qui lit un flux brut et en extrait des champs structurés.
- **Trame** : un message complet du protocole (début, contenu, contrôle).
- **Checksum** : somme de contrôle servant à détecter une trame corrompue.
- **Fletcher** : algorithme de checksum utilisé par UBX.
- **CRC** : code de contrôle plus robuste qu'un checksum simple, utilisé ici pour la configuration et les enregistrements.
- **Little-endian** : ordre des octets où l'octet de poids faible vient en premier (utilisé par UBX et par les Cortex-M).
- **Virgule fixe** : représentation de nombres décimaux par des entiers à échelle fixe (par exemple des coordonnées en 1e-7 degré).
- **CSV** : format texte tabulaire, lisible avec un tableur ou Python.

## Matériel et firmware

- **STM32** : famille de microcontrôleurs de STMicroelectronics.
- **STM32F407** : microcontrôleur cible (Cortex-M4, 1 Mo de Flash, 192 Ko de RAM).
- **STM32F4 Discovery** : carte de développement de ST équipée d'un STM32F407, retenue comme cible.
- **ST-LINK** : sonde de programmation et de débogage intégrée à la carte.
- **Port série virtuel (VCP)** : liaison série transportée par USB. Sur la STM32F4 Discovery, celle du ST-LINK n'est pas reliée au microcontrôleur : un adaptateur USB-série 3,3 V est nécessaire pour la console sur carte réelle.
- **Cortex-M4** : cœur ARM de la cible.
- **Flash / RAM** : mémoire du programme et des données conservées / mémoire de travail, effacée à la coupure.
- **Secteur Flash** : plus petite zone de Flash que l'on peut effacer. Sur STM32F407, les secteurs font 16, 64 ou 128 Ko.
- **Effacement Flash** : remise à 1 de tous les bits d'un secteur, obligatoire avant de le réécrire. Pendant l'effacement, le processeur ne peut plus lire d'instructions en Flash.
- **HAL STM32Cube** : bibliothèque de ST qui pilote les périphériques du STM32 (UART, DMA, Flash…). Retenue pour le projet.
- **LL (Low Layer)** : drivers ST plus compacts et plus bas niveau que la HAL ; solution de repli si la taille du code dépasse le budget.
- **CMSIS** : définitions standard d'ARM pour les registres et le cœur Cortex-M.
- **Port** : dans ce projet, interface C qui sépare le logiciel du matériel. Une implémentation existe pour la carte et une pour le PC.
- **Driver** : code qui pilote un périphérique (UART, Flash, etc.).
- **CLI** : interface en ligne de commande, ici via la liaison série.
- **Boucle principale (super-loop)** : programme qui enchaîne ses tâches en boucle, sans système d'exploitation.
- **RTOS** : système d'exploitation temps réel avec ordonnanceur de tâches (non utilisé en v1).
- **Interruption** : signal matériel qui suspend brièvement le programme pour traiter un événement urgent.
- **Watchdog** : minuteur matériel qui redémarre le système s'il ne reçoit plus de signal de vie.
- **IWDG** : watchdog indépendant du STM32, cadencé par sa propre horloge.
- **Supervisor** : module logiciel qui surveille le flux GNSS et relance la réception en cas de problème.
- **Allocation dynamique** : usage de `malloc` en cours d'exécution, évité en embarqué (fragmentation, imprévisibilité).
- **Allocation statique** : mémoire réservée une fois pour toutes à la compilation.
- **Latence** : délai entre un événement et sa prise en compte.
- **Bootloader** : programme de démarrage, capable de mettre à jour le firmware (hors périmètre v1).
- **OTA** : mise à jour du firmware à distance.

## Qualité et tests

- **Test unitaire** : test d'une petite fonction isolée.
- **Test d'intégration** : test de plusieurs modules ensemble.
- **Couverture** : pourcentage de code exécuté par les tests.
- **MISRA C** : règles de codage C orientées sûreté (automobile, aéronautique).
- **SEI CERT C** : règles de codage C sûr, publiées librement par le SEI (Carnegie Mellon).
- **ISO/IEC/IEEE 29148** : norme d'ingénierie des exigences, utilisée ici comme inspiration.
- **SPDX** : identifiants normalisés de licences logicielles (ex. `MIT`, `Apache-2.0`).
- **cppcheck / clang-tidy** : analyseurs statiques qui détectent bugs et mauvaises pratiques sans exécuter le code.
- **`-Wall -Wextra`** : options du compilateur activant un maximum d'avertissements.
- **C11** : version 2011 du langage C.
- **Rejeu (replay)** : réinjection de données enregistrées pour des tests reproductibles.

## Outils et processus

- **CI (intégration continue)** : à chaque commit, un serveur compile et teste automatiquement le projet.
- **GitHub Actions** : service de CI de GitHub.
- **CMake** : outil générant la chaîne de compilation de façon portable.
- **Ninja** : outil de compilation rapide, piloté par CMake.
- **Renode** : émulateur exécutant le firmware sans carte réelle ; il fournit une description de la STM32F4 Discovery.
- **QEMU** : autre émulateur, non retenu.
- **Wokwi** : simulateur de circuits en ligne.
- **Doxygen** : générateur de documentation à partir des commentaires du code.
- **Mermaid / PlantUML** : diagrammes décrits en texte, versionnables dans Git.
- **ADR** : fiche courte consignant une décision d'architecture et sa justification.
- **Cahier des charges** : liste des exigences du projet.
- **Critère d'acceptation** : condition mesurable pour considérer une exigence remplie.
- **Matrice de traçabilité** : tableau reliant chaque exigence à ses tests.
- **Issue / milestone** : ticket de suivi / jalon dans GitHub.

## Autres pistes évoquées

- **LPWAN / LoRaWAN** : réseaux radio longue portée et basse consommation (prévus en v2).
- **Duty-cycle** : part de temps d'émission autorisée.
- **Buildroot / Yocto** : outils construisant une image Linux embarquée sur mesure.
