Description

Ce projet consiste en la conception et la réalisation d’un Battery Management System (BMS) basé sur une carte PCB simple face (1 couche).
Il est destiné à la gestion et à la protection d’un pack de batteries (multi-cellules), en assurant la surveillance des tensions et la protection contre les conditions dangereuses.

Le design a été réalisé sous Altium Designer, avec simulation du schéma et routage PCB optimisé pour une fabrication simple et économique.

Fonctionnalités principales:
 Surveillance de tension cellule par cellule
 Équilibrage passif des cellules (balancing)
 -Protection contre :
surcharge (overvoltage)
décharge profonde (undervoltage)
 Indication d’état via LEDs
 Connecteurs dédiés pour batteries (BAT1 → BAT4)
 Alimentation régulée intégrée
 Architecture modulaire par cellule

 Le système est composé de plusieurs blocs :

🔹 1. Circuits de gestion des cellules

Chaque cellule dispose de :

un comparateur analogique
un réseau de résistances de seuil
des diodes de protection
un transistor de commutation (BD140)
un circuit d’équilibrage avec LED indicatrice
🔹 2. Circuit principal (Main Circuit)
Régulation de tension via régulateur linéaire
Filtrage avec condensateurs (100µF)
Distribution de l’alimentation vers les sous-modules
🔹 3. Alimentation (Power Supply)
Connecteur d’entrée
Distribution vers les différentes cellules
Organisation claire des rails (BAT1, BAT2, BAT3, BAT4)
