[![Lmk logo](../media/neck_icon.svg)](../../README.md)

# Neck

## Pourquoi faire?

Le but est de fournir un outil facilitant l'apprentissage des gammes et des arpèges.

<img src="media/whatFor1.jpg" width="1200">

> Exemple: Apprendre la gamme à 7 notes après avoir appris la gamme pentatonique. On peut mettre en exergue les notes supplémentaires.


## Pourquoi cet outil est unique?

Il permet de superposer des groupes de notes. Pour l'exemple, examinons le cas d'un morceau en la mineur. Lors du passge du cinquième degré vers le premier (accord mi 7 vers la mineur), il est opporun de souligner la tension du cinquième degré puis la résolution sur le premier degré. Un moyen de le faire est de jouer l'arpège diminué un demi-ton en dessous de la tonalité. Pourquoi ça marche?

<img src="media/VI1.jpg" width="1200">

Les notes de l'aprège diminué sont inclues dans la gamme mineure donc ça sonne. Mais en quoi cela souligne t'il une tension? On remarque que les notes communes ne sont ni la tonique, ni la quinte, ni la tierce de la tonalité. Donc pas de résolution mais plutôt une sensation éthérée. Examinons par rapport au cinquième degré 7 (mi 7).

<img src="media/VI2.jpg" width="1200">

Les notes de l'aprège diminué sont inclues dans l'accord mi 7 à l'exception de la tonique (décalage d'un demi-ton). L'utilisation de l'arpège diminué est donc cohérent avec l'accord tout en créant une tension instense avec la tonique de mi 7.

> L'outil offre une visualisation graphique du manche utile pour l'apprentissage des emplacements des notes mais aussi de leur compréhension. L'exemple explique très bien comment et pourquoi l'utilisation de l'arpège diminué est un excellent moyen de souligner tension/résolution du cinquième degré 7 vers le premier.


## Fonctionnalités

### Instrument

- Sélection parmi de multiples instruments et accordages
- Réglage du nombre de cases
- Gaucher/Droitier

<img src="media/instrSettings.jpg" width="600">

- `Menu/Accordage/Créer` (ou raccourci clavier `Alt+A` puis `Alt+C`) pour créer un nouvel accordage avec la possibilité de l'attribuer à un instument existant ou à un nouveau.

<img src="media/instrCreation.jpg" width="500">

- Accordages préchargés.

| **Guitare**             | **Mandoline**       | **Ukulélé**       | **Banjo**               | **Bouzouki**        | **Sitar**      |
|-------------------------|---------------------|-------------------|-------------------------|---------------------|----------------|
|  std (EADGBE)           |  std (GDAE)         |  sopranino (DGBE) |  std (GDGBD)            |  std (CFAD)         |  std (CCGCGCF) |
|  std 4 (EADG)           |  cajun (FCGD)       |  soprano (ADF#B)  |  std (CGDA)             |  irlandais (GDAE)   |                |
|  std 5 (BEADG)          |  open D (DDAD)      |  concert (GCEA)   |  double C (GCGCD)       |  irlandais 2 (GDAD) |                |
|  std 7 (BEADGBE)        |  open G (GDGB)      |  ténor (GDEA)     |  Drop C (GCGBD)         |  irlandais 3 (ADAD) |                |
|  -1/2 (EbAbDbGbBbEb)    |  open A (AEAC#)     |  ténor 2 (EAC#F#) |  D (F#DF#AD)            |                     |                |
|  -1 (DGCFAD)            |  cross A (AEAE)     |  baryton (DGBE)   |  G modal (GDGCD)        |                     |                |
|  open C (CGCGCE)        |  cross G (GDGD)     |  bass (EADG)      |  open C (GCGCE)         |                     |                |
|  open D (DADF#AD)       |  Gee-dad (GDAD)     |                   |  ténor irlandais (GDAE) |                     |                |
|  open Dm (DADFAD)       |  old-timey D (ADAE) |                   |  Chicago (DGBE)         |                     |                |
|  open Dm (EBEG#BE)      |                     |                   |                         |                     |                |
|  open G (DGDGBD)        |                     |                   |                         |                     |                |
|  open G (DGCGCD)        |                     |                   |                         |                     |                |
|  open A (EAEAC#E)       |                     |                   |                         |                     |                |
|  drop C (CGCFAD)        |                     |                   |                         |                     |                |
|  drop D (DADGBE)        |                     |                   |                         |                     |                |
|  drop 2D (DADGBD)       |                     |                   |                         |                     |                |
|  celtique (DADGAD)      |                     |                   |                         |                     |                |
|  Nick Drake (CGCFCE)    |                     |                   |                         |                     |                |
|  Teen Age Riot (GABDEG) |                     |                   |                         |                     |                |

- Menus pour importer/exporter/supprimer des accordages (uniquement les non préchargés).


### Harmonie

- Sélection de la tonalité.
- Sélection du mode de texte dans les empreintes.

<img src="media/harmonySettings.jpg" width="400">

- Sélection de la [couleur du texte](#couleurs-du-manche). *Si la couleur sélectionnée est `Aucune`, pas de texte à l'intérieur des empreintes.*
- Sélection parmi de multiples gammes et arpèges.

<img src="media/selectPanel.jpg" width="1200">

- `Menu/Groupe de notes/Créer` (ou raccourci clavier `Alt+G` puis `Alt+C`) pour créer une nouvelle gamme ou un nouvel arpège avec la possibilité de l'attribuer à une catégorie existante ou à une nouvelle.

<img src="media/intervalCreation.jpg" width="700">

- Arpèges et gammes préchargés.

| **Gamme**             | **Mode grec**        | **Arpège majeur** | **Arpège mineur** | **Arpège suspendu** | **Arpège majeur étendu** | **Arpège mineur étendu** | **Gamme symétrique** | **Divers** |
|-----------------------|----------------------|-------------------|-------------------|---------------------|--------------------------|--------------------------|----------------------|------------|
|  Pentatonique majeure |  Ionien (mode C)     |  M                |  m                |  sus2               |  7b5                     |  Diminuée                |  Chromatique         |  Blue note |
|  Pentatonique mineure |  Dorien (mode D)     |  M7               |  M7               |  sus4               |  7#5                     |  7b5(Demi-diminuée)      |  Par ton             |            |
|  Majeure              |  Phrygien (mode E)   | 7                 | 7                 |                     |  7b9                     |  7#5                     |  Mineure par tierces |            |
|  Mineure              |  Lydien (mode F)     | 6                 | 6                 |                     |  7#9                     |  7b9                     |  Majeure par tierces |            |
|  Mineure harmonique   |  Mixolydien (mode G) | 9                 | 9                 |                     |  add4                    |  7#9                     |  Triton              |            |
|  Mineure mélodique    |  Aeolien (mode A)    |                   |                   |                     |  add#4                   |  add4                    |                      |            |
|  Blues                |  Locrien (mode B)    |                   |                   |                     |  b6                      |  add#4                   |                      |            |
|  Diminuée             |                      |                   |                   |                     |  add9                    |  b6                      |                      |            |
|  Diminuée dominant    |                      |                   |                   |                     |  addb9                   |  add9                    |                      |            |
|  Demi-diminuée        |                      |                   |                   |                     |  add#9                   |  addb9                   |                      |            |
|                       |                      |                   |                   |                     |  b9                      |  add#9                   |                      |            |
|                       |                      |                   |                   |                     |  #9                      |  b9                      |                      |            |
|                       |                      |                   |                   |                     |  6/9                     |  #9                      |                      |            |
|                       |                      |                   |                   |                     |  maj11                   |  6/9                     |                      |            |
|                       |                      |                   |                   |                     | 11                       | 11                       |                      |            |
|                       |                      |                   |                   |                     |  maj13                   | 13                       |                      |            |
|                       |                      |                   |                   |                     | 13                       |                          |                      |            |

- Menus pour importer/exporter/supprimer des arpèges et gammes (uniquement les non préchargés).

### Apparence

#### Sélecteur de couleur

<img src="media/colorPicker.jpg" width="600">

#### Couleurs du manche

<img src="media/neckColors.jpg" width="400"> *Chacun de ces boutons ouvrent le [sélecteur de couleur](#sélecteur-de-couleur)*.

#### Empreintes avec effet 3D 

<img src="media/3d.jpg" width="600">

#### Diagramme

- `Editer Diagramme` puis sélectionner/désélectionner les cases en cliquant dessus. Possibilité de maintenir le bouton de souris pendant le mouvement.
- `Appliquer` pour filter les cases sélectionnées.
- Décocher `Editer Diagramme` pour ne plus afficher le filtre.
- `Réinitialiser` pour supprimer le filtre.

![diagram](media/diagram.gif)

#### Mise en forme

Lorsque le pointeur de la souris se trouve au dessus de l'image du manche:
- Changer le zoom: `molette`
- Changer le ratio hauteur/largeur: `Ctrl + molette`

#### Résultat

- Enregistrer l'image: `Ctrl + s`
- Copier l'image dans le presse-papier: `Ctrl + c`


### Préférences
Afin de ne pas reparamétrer à chaque ouverture, certains réglages peuvent être enregistrés dans les préférences.

- `Menu/Préférences` (ou raccourci clavier `Alt+P`).

<img src="media/preferences.jpg" width="800">


### Langues

- `Menu/Langues` (ou raccourci clavier `Alt+L` puis `Alt+1ère lettre de la langue`).
- Anglais et Français disponibles nativement.
- Possibilité d'importer d'autres langues. *En 2025, Allemand et Espagnol disponibles [ici](https://github.com/lamoke/neck/tree/OM/dev/Extra_languages)*