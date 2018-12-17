# Compte Rendu

## 16/12/2018
- Implémentation de la physique des murs et de la boule 
- Aperçu du problème de rotation des murs sur des origines différentes -> A régler avec le btCompoundShape

## 10/12/2018
- Installation de la bibliothèque BulletPhysics pour les collisions 
- Prise en main de la bibliothèque et de la gravité de la boule

## 03/12/2018
- Installation de la bibliothèque ReactPhysics pour gérer les collisions via des boxs
- En parallèle, essai de mimer la gravité pour la boule

## 26/11/2018
- Réglage du problème de collision des murs internes
- A faire : Régler le changement de direction de la balle lors de collision avec les murs

## 19/11/2018
- Généraliser la détection de collision avec les murs

## 12/11/2018
- Correction des bugs sur la détection des murs externes

## 05/11/2018
- Uniformisation de la détection de collision et de la création des murs 

## 22/10/2018
- Détection des zones de début et de fin
- Lissage des lignes détectées, optimisation détection des murs

## 15/10/2018
- Passage du mode détection au mode tracking automatiquement
- Amélioration de la détection des murs du labyrinthe
- Correction de bug
- Grouper les détections et la création des murs

## 09/10/2018
- Amélioration du Tracking
- Modification de la détection initiale des bords du labyrinthe 
- Correction de bug
- Mouvement de la boule et détection des premiers contours,
- Déplacement dans fichiers annexes

## 21/09/2018
- Tracking des coins en temps réel
- Calcul de l'homographie
- Détection des murs intérieurs du labyrinthe
- Simplification de la détection des contours extérieurs
- physique de la boule
- déplacement de la boule sur 2 axes en fonction de l'inclinaison du plan
- création de murs dynamiquement en fonction d'un jeu de données indiquant leur emplacement

## 18/09/2018
- Tracking
- Detection des coins du labyrinthe
- Mouvement de la boule et apprentissage de la lib Box2D
- Début sur GLFW

## 17/09/2018
- Detection des bords
- Tracking
- Amélioration du plateau de Jeu en Opengl et déplacement de la sphère (Branche "Alzou" sur Git)
- Installation de logiciels


## 14/09/2018
- installation de OpenCV et GLFW sous linux
- visualisation de la caméra (branche "baptis" du git)
- plateau de jeu en OpenGL (Murs et sphère) (branche "Alzou" sur Git)

## 13/09/2018
- Configuration des librairies
- Installation sur différents logiciels
- Élaboration de la structure des fichiers
- Upload de la structure de fichiers sur Git

## 12/09/2018

### Création du groupe
- Alzahra Hassanein
- Mathias Hadji
- Hugo Di Giovanni
- Baptiste Faraud
- Dylan Dia
- Raphael Ostrov

### Création du GitHub

### étapes 
- Détecter les formes
- Trouver l'axe Z
- Suivi (ou Frame par Frame ?)
- Site Web
- Interface

### étapes détaillées:
* Analyse d'image
     * Initialisation
          * Détecter les coins
          * Trouver l'axe Z
          * Détecter les murs
     * Suivi de l'image
* Modélisation virtuelle (3D)
     * Boule
     * Murs
* Lois de la physique

### choix de techniques
- Utilisation de QR Code
- Seuillage
- Homographie

### Choix de librairie
- OpenGL
- OpenCV
- Box2D
- GLFW

### les dépots git 
- https://github.com/parazite13/aMAZEd
- https://github.com/ebatsin/Aby