# Plant VS ZombWish

## Introduction

## Table des matières
1. [Présentation du jeu](#présentation-du-jeu)
2. [Présentation globale d'Unity](#présentation-globale-dunity)
3. [Les design patterns utilisés par Unity](#les-design-patterns-utilisés-par-unity)
4. [Notions générales de MVC](#notions-générales-de-mvc)
5. [Le MVC sous Unity](#le-mvc-sous-unity)
6. [Design-patterns implémentés](#design-patterns-implémentés)
    1. [Singleton](#singleton)
    2. [Etat](#etat)
    3. [Strategie](#strategy)
    3. [Builder](#builder)
## Présentation du jeu

## Présentation globale d'Unity

## Les design patterns utilisés par Unity

## 

## Notions générales de MVC
Ce projet respect la notion de modèle-vue-contrôleur (MVC), qui est un modèle architectural qui divise l'application en 3 composants :
- **Modèle (Model):** Représente les données et la logique métier.
- **Vue (View):** Gère l'affichage des données et communique avec le modèle.
- **Contrôleur (Controller):** Gère les entrées utilisateurs et met à jour le modèle et la vue.

## Le MVC sous Unity

## Design-patterns implémentés
Dans le cadre de ce projet, plusieurs patterns (ou patrons) ont été mis en œuvre pour résoudre des problèmes spécifiques et améliorer la conception globale.

### Singleton
Le patron singleton permet de garantir qu'une classe n'a qu'une seule instance et fournir un point d'accès de type global à cette classe.

### Etat
Le patron état permet à un objet de modifier son comportement, quand son état interne change. Tout se passe comme si l'objet changeait de classe.
Il peut être utile d'utiliser ce patron quand le comportement d'un objet dépend de son état, et que son comportement doit changer dynamiquement en fonction de cet état.

![State-pattern](https://github.com/B3njaminV/unity-tower-defense/assets/41966770/853848fa-3098-4684-aa35-80347cefc62d)

### Strategie

### Builder

