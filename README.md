# AI IV Guardian

**Peut-on anticiper une complication intraveineuse avant qu'elle ne devienne critique, grâce à l'IA embarquée ?**

Axe de recherche personnel (ENSAM Rabat, 2026).

## Le problème

L'extravasation et l'infiltration intraveineuse périphérique (PIVIE) sont des complications sous-estimées. Quand un cathéter se déplace, les solutés ou les médicaments fuient dans les tissus sous la peau. Chez les nouveau-nés ou les patients âgés, les conséquences peuvent être graves : nécroses, syndrome des loges, séquelles à long terme.

Aujourd'hui :

- la détection repose surtout sur des contrôles visuels périodiques par le personnel soignant, souvent trop tardifs ;
- les rares dispositifs d'alerte automatiques utilisent des technologies propriétaires coûteuses, hors de portée de la plupart des structures de soins.

La littérature récente (bio-ingénierie, capteurs souples) converge vers un constat : **aucune mesure isolée ne suffit** pour détecter tôt sans générer de fausses alertes.

## L'approche explorée

Un dispositif compact, au point de soin et à bas coût, qui combine plusieurs mesures :

- **Bio-impédance** : la résistance électrique du tissu baisse quand du liquide s'accumule.
- **Photopléthysmographie (PPG)** : suivi des petites variations de perfusion sanguine locale.
- **Température cutanée** : détection du refroidissement de la peau causé par la perfusion.

Les signaux sont analysés en temps réel par un réseau de neurones convolutif 1D, quantifié en INT8 (environ 14 Ko), qui tourne directement sur un microcontrôleur ESP32-S3. Tout reste en local : pas de dépendance au cloud, et les données de santé restent confidentielles.

## Questions ouvertes

- Les artefacts de mouvement.
- La variabilité de l'impédance de la peau d'un patient à l'autre.
- Un protocole de validation sur banc d'essai qui imite les tissus humains.

## Statut

Axe de recherche au stade de la conception. Ce projet n'est pas un dispositif médical et n'a pas été validé cliniquement.
