# LumenLeaf: Plant Light Meter - guide

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié auprès des stores le 2026-11-27.

## De quoi ai-je besoin pour utiliser LumenLeaf ?

Il vous faut un iPhone ou un téléphone Android sur lequel LumenLeaf est installé. Si votre appareil fonctionne en mode appareil photo, il vous faut aussi une feuille de papier d'imprimante ordinaire pour le diffuseur. Vous n'avez besoin ni de compte, ni d'abonnement, ni de connexion internet.

## Comment configurer LumenLeaf pour la première mesure ?

1. Installez LumenLeaf depuis le store de votre téléphone. Voir [Disponibilité](availability.md).
2. Ouvrez l'app et regardez quel mode elle affiche : mode appareil photo ou estimation par le capteur de luminosité ambiante (ALS).
3. En mode appareil photo, suivez le guide intégré et fabriquez le diffuseur en papier. Cela prend environ deux minutes.
4. Choisissez la source de lumière, par exemple la lumière du soleil, une LED blanche ou du HPS.
5. Sur Android, choisissez un mode d'utilisation, par exemple lumière de fenêtre, chambre de culture (croissance) ou micropousses.

## Comment savoir si ma plante reçoit assez de lumière ?

1. Choisissez le profil de la plante, par exemple monstera, pothos ou basilic. Vous pouvez aussi ajouter votre propre plante avec une plage de PPFD personnalisée.
2. Tenez le téléphone au niveau de la surface de la feuille, comme le décrit le README du développeur.
3. Lisez le PPFD en µmol/m²/s.
4. Comparez-le à la plage cible du profil. L'app indique si la lumière est dans la cible, trop faible ou trop forte.

## Comment lire l'intégrale lumineuse journalière (DLI) ?

1. Passez l'affichage sur DLI.
2. LumenLeaf convertit le PPFD en direct en mol/m²/d. Sur Android, l'app utilise la photopériode de votre mode d'utilisation : 12, 14, 16 ou 18 heures par jour.
3. Comparez la valeur à la plage cible de DLI du profil de la plante.

## À quelle hauteur suspendre une lampe horticole ?

1. Mesurez à plusieurs endroits de la chambre de culture pour repérer les points chauds et les coins sombres.
2. Répétez à différentes distances de la lampe. Le README du développeur suggère 30, 60 et 90 cm.
3. Réglez la hauteur de suspension là où le PPFD correspond à l'objectif de votre plante.

## Comment enregistrer et exporter les mesures ?

Ouvrez l'historique des mesures et exportez les mesures au format CSV. La fiche Google Play mentionne cette fonctionnalité.

## Comment estimer le PPFD sans l'app ?

Mesurez l'éclairement avec un luxmètre et multipliez-le par un facteur propre à la source de lumière. Le README du développeur donne ces facteurs approximatifs en µmol/m²/s pour 1000 lux : lumière du soleil 18, LED blanche (3500-5000K) 13 à 15, HPS 12, CMH 14, tube fluorescent T5 12. Pour une mesure directe, utilisez un capteur quantique.
