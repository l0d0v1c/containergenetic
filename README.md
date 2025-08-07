# 🧬 Optimiseur Génétique de Containers

Une application web interactive qui utilise un algorithme génétique pour optimiser l'assemblage de 64 containers en groupes homogènes de 4, en fonction d'objectifs de masse spécifiés.

## 📋 Description

Cette application résout un problème d'optimisation complexe : comment regrouper 64 containers (ayant des masses entre 45-55kg) en 16 groupes de 4 containers, de manière à ce que chaque groupe ait une masse moyenne proche d'un objectif défini avec une tolérance donnée.

L'algorithme génétique évolue une population de solutions sur plusieurs générations pour trouver la configuration optimale.



Démonstration: https://l0d0v1c.github.io/containergenetic/



## ✨ Fonctionnalités

- **Génération aléatoire** : Création de 64 containers avec des masses aléatoires (45-55kg)
- **Interface intuitive** : Définition facile de la masse cible et de la tolérance
- **Optimisation en temps réel** : Visualisation du processus d'évolution génétique
- **Métriques détaillées** :
  - Numéro de génération actuelle
  - Meilleur score de fitness
  - Score moyen de la population
  - Nombre de groupes conformes aux objectifs
- **Visualisation des résultats** : Affichage coloré des containers et groupes optimisés
- **Interface responsive** : Compatible mobile et desktop

## 🎯 Algorithme Génétique

### Paramètres
- **Taille de population** : 100 individus
- **Taux de mutation** : 10%
- **Générations maximum** : 200
- **Sélection** : Tournoi de taille 5

### Fonctions de fitness
La fitness d'une solution considère :
- Écart de la masse moyenne par rapport à l'objectif
- Variance intra-groupe (homogénéité)
- Bonus pour les groupes conformes à la tolérance
- Pénalités pour les écarts importants

### Opérateurs génétiques
- **Crossover** : Croisement partiel préservant la structure des groupes
- **Mutation** : Échange aléatoire de containers entre groupes
- **Élitisme** : Conservation des 2 meilleures solutions

## 🚀 Utilisation

1. **Ouvrir** `index.html` dans un navigateur web
2. **Définir l'objectif** : Saisir la masse cible (45-55kg) et la tolérance (0.1-10kg)
3. **Générer** : Cliquer sur "Générer Containers" pour créer 64 containers aléatoires
4. **Optimiser** : Lancer l'algorithme génétique avec "Optimiser"
5. **Visualiser** : Observer l'évolution des métriques et la solution finale

## 🎨 Interface

- **Containers colorés** : La couleur indique la masse (bleu = léger, rouge = lourd)
- **Groupes optimisés** : Visualisation des 16 groupes avec leurs statistiques
- **Indicateurs visuels** : ✅ pour les groupes conformes, ❌ pour les non-conformes
- **Animations fluides** : Effets visuels lors des interactions

## 📊 Métriques de Performance

- **Score de fitness** : Mesure globale de la qualité de la solution
- **Groupes conformes** : Nombre de groupes respectant l'objectif ± tolérance
- **Progression** : Barre de progression de l'optimisation
- **Statistiques par groupe** : Masse moyenne et variance

## 🔧 Technologies

- **HTML5/CSS3** : Interface responsive avec animations CSS
- **JavaScript ES6+** : Logique d'algorithme génétique
- **jQuery** : Manipulation DOM et gestion d'événements
- **CSS Grid/Flexbox** : Mise en page moderne et responsive

## 📱 Compatibilité

- Tous navigateurs modernes (Chrome, Firefox, Safari, Edge)
- Support mobile et tablet
- Interface adaptative selon la taille d'écran

## 🎓 Cas d'Usage

- **Éducation** : Démonstration d'algorithmes génétiques
- **Logistique** : Optimisation de chargement de containers
- **Recherche** : Étude d'algorithmes d'optimisation
- **Formation** : Apprentissage des métaheuristiques

## 📝 Spécifications Techniques Complètes pour claude code



### Génération des Containers
- Générer exactement **64 containers** avec des **IDs séquentiels** (0-63)
- Masse de chaque container : **50kg ± 5kg** (plage 45-55kg) avec **2 décimales**
- Formule : `Math.round((Math.random() * 10 + 45) * 100) / 100`

### Interface Utilisateur
- **Masse cible par défaut** : 50.0kg (pré-rempli, pas placeholder)
- **Tolérance par défaut** : 0.1kg (pré-rempli, pas placeholder)
- Contraintes de validation : masse cible 45-55kg, tolérance 0.1-10kg

### Représentation Visuelle 3D
- Containers représentés comme **cubes 3D authentiques** avec 6 faces distinctes
- Chaque face positionnée avec `transform: translateZ()` et rotations appropriées
- **Animation de rotation continue** : 6 secondes par cycle complet
- **Synchronisation des groupes** : 
  - Les 4 cubes d'un même groupe tournent de manière **parfaitement synchronisée**
  - Chaque groupe a un délai différent : `(groupIndex * 0.8) % 6` secondes
  - Les cubes dans la grille principale ont des délais **individuels aléatoires**

### Effets Visuels 3D
- **Dégradés de couleur par face** :
  - Face avant : couleur de base `hsl(${hue}, 70%, ${lightness}%)`
  - Face arrière : plus sombre `hsl(${hue}, 60%, ${lightness - 10}%)`
  - Faces latérales : intermédiaire `hsl(${hue}, 65%, ${lightness - 5}%)`
  - Face supérieure : plus claire `hsl(${hue}, 75%, ${lightness + 5}%)`
  - Face inférieure : plus sombre `hsl(${hue}, 55%, ${lightness - 15}%)`
- **Mapping couleur-masse** : Bleu (léger) vers rouge (lourd) selon la formule `hue = 240 - (massNormalized * 120)`

### Dimensions et Responsive
- **Cubes principaux** : 80x80px avec faces à `translateZ(±40px)`
- **Cubes dans groupes** : 60x60px avec faces à `translateZ(±30px)`
- **Animation au survol** : Pause de rotation + scale(1.1)
- **Version mobile** : Grid adaptatif avec cubes 60x60px

### Algorithme Génétique
- **Population** : 100 individus
- **Générations max** : 200
- **Mutation** : 10%
- **Sélection** : Tournoi taille 5
- **Élitisme** : Conservation des 2 meilleurs
- **Fitness** : Écart objectif + variance + bonus conformité

