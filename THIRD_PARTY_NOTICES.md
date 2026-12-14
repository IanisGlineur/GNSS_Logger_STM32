# Composants tiers

Le code original de ce dépôt est sous licence **MIT** (voir [LICENSE](LICENSE)).

Les composants tiers ci-dessous conservent **leur propre licence**. Ils sont placés dans `third_party/`, chacun avec son fichier de licence et ses en-têtes d'origine, qui ne doivent pas être modifiés.

| Composant | Licence | Emplacement | Remarque |
|---|---|---|---|
| CMSIS (Arm) | Apache-2.0 | `third_party/CMSIS/` | Conserver la licence, les mentions de copyright et le fichier NOTICE éventuel. Indiquer toute modification. |
| Fichiers de périphériques CMSIS STM32 (ST) | Apache-2.0 | `third_party/cmsis_device/` | Vérifier l'en-tête de chaque fichier |
| Pilotes HAL/LL STM32Cube (ST) | BSD-3-Clause | `third_party/stm32_hal/` | Conserver la licence et les mentions de copyright |

Les licences exactes dépendent des versions utilisées : vérifier l'en-tête de chaque fichier tiers avant publication.

Les outils de développement (Renode, QEMU, arm-gcc, CMake, etc.) ne sont pas redistribués dans ce dépôt et ne sont pas concernés.
