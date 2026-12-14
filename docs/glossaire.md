# Glossaire

Termes techniques utilisés dans le projet GNSS Logger STM32. Voir aussi le [cahier des charges](02-exigences.md).

## GNSS et protocoles

- **GNSS** : navigation par satellites (GPS, Galileo, GLONASS, BeiDou).
- **Fix** : position valide calculée par le récepteur. La « perte de fix » correspond à l'absence de position valide.
- **HDOP** : indicateur de la précision horizontale liée à la géométrie des satellites (plus petit = meilleur).
- **NMEA 0183** : protocole texte standard des récepteurs GNSS.
  - **GGA** : position et qualité du fix
  - **RMC** : position, vitesse, date
  - **GSA** : satellites utilisés, DOP
  - **GSV** : satellites visibles
- **UBX** : protocole binaire propriétaire u-blox.
  - **NAV-PVT** : message regroupant position, vitesse et heure
- **RTK** : correction temps réel pour une précision centimétrique (hors périmètre).

## Communication et données

- **UART** : liaison série asynchrone simple (TX/RX), utilisée pour recevoir le flux GNSS.
- **Baud** : vitesse de transmission en symboles par seconde (115 200 ici).
- **DMA** : contrôleur qui copie des données entre un périphérique et la mémoire sans mobiliser le CPU.
- **Buffer circulaire** : tampon de taille fixe où l'écriture reboucle au début, adapté aux flux continus.
- **Parseur** : code qui lit un flux brut et en extrait des champs structurés.
- **Trame** : un message complet du protocole (début, contenu, contrôle).
- **Checksum** : somme de contrôle servant à détecter une trame corrompue.
- **Fletcher** : algorithme de checksum utilisé par UBX.
- **CSV** : format texte tabulaire, lisible avec un tableur ou Python.

## Matériel et firmware

- **STM32** : famille de microcontrôleurs de STMicroelectronics.
- **Cortex-M4** : cœur ARM de la cible.
- **Nucleo** : carte de développement STM32 économique.
- **Flash / RAM** : mémoire du programme / mémoire de travail.
- **HAL** : couche d'abstraction matérielle. Elle isole le code métier du microcontrôleur et le rend testable sur PC.
- **Driver** : code qui pilote un périphérique (UART, flash, etc.).
- **CLI** : interface en ligne de commande, ici via la liaison série.
- **Watchdog** : minuteur matériel qui redémarre le système s'il ne reçoit plus de signal de vie.
- **Allocation dynamique** : usage de `malloc` en cours d'exécution, évité en embarqué (fragmentation, imprévisibilité).
- **Latence** : délai entre un événement et sa prise en compte.
- **RTOS** : système d'exploitation temps réel avec ordonnanceur de tâches.
- **Bootloader** : programme de démarrage, capable de mettre à jour le firmware.
- **OTA** : mise à jour du firmware à distance.

## Qualité et tests

- **Test unitaire** : test d'une petite fonction isolée.
- **Test d'intégration** : test de plusieurs modules ensemble.
- **Couverture** : pourcentage de code exécuté par les tests.
- **MISRA-C** : règles de codage C orientées sûreté (automobile, aéronautique).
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
- **Renode / QEMU** : émulateurs exécutant le firmware sans carte réelle.
- **Wokwi** : simulateur de circuits en ligne.
- **Doxygen** : générateur de documentation à partir des commentaires du code.
- **Mermaid / PlantUML** : diagrammes décrits en texte, versionnables dans Git.
- **ADR** : fiche courte consignant une décision d'architecture et sa justification.
- **Cahier des charges** : liste des exigences du projet.
- **Critère d'acceptation** : condition mesurable pour considérer une exigence remplie.
- **Matrice de traçabilité** : tableau reliant chaque exigence à ses tests.
- **Issue / milestone** : ticket de suivi / jalon dans GitHub.

## Autres pistes évoquées

- **LPWAN / LoRaWAN** : réseaux radio longue portée et basse consommation.
- **Duty-cycle** : part de temps d'émission autorisée.
- **Buildroot / Yocto** : outils construisant une image Linux embarquée sur mesure.
