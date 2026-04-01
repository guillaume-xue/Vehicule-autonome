# SyncContest - Simulation de Véhicule Autonome

Projet du cours **Programmation synchrone** - Master 2 Informatique, Université de Paris et École d'Ingénieur Denis Diderot.

## Description

SyncContest est un simulateur de véhicule autonome navigant en milieu urbain. Le projet démontre l'utilisation du langage **Heptagon** (langage de programmation synchrone) pour implémenter la logique de contrôle d'un robot autonome. L'application affiche une simulation graphique (SDL2) du véhicule sur une carte avec obstacles et points d'intérêt.

## Prérequis

- **heptc** - Compilateur Heptagon
- **gcc** - Compilateur C (GCC)
- **pkg-config** - Interface pour SDL2
- **SDL2** - Bibliothèque graphique
- **libm** - Bibliothèque mathématique (math library)

### Installation des dépendances (macOS)

```bash
brew install heptagon sdl2 pkg-config
```

### Installation des dépendances (Ubuntu/Debian)

```bash
sudo apt-get install heptagon libsdl2-dev pkg-config
```

## Compilation et Exécution

### Compiler le projet

```bash
make all
```

### Exécuter le simulateur

```bash
./scontest assets/00.iti
```

### Options d'exécution

```bash
./scontest [OPTIONS] file.iti
```

Où `file.iti` est une carte de simulation (fichiers disponibles dans `assets/`).

**Options disponibles :**
- `-v` : Mode verbeux
- `-g` : Afficher les graphiques (défaut)
- `-t` : Démarrer la simulation immédiatement
- `-s <fps>` : Vitesse de simulation (images par seconde, défaut: 60)
- `-o <file>` : Sauvegarder les logs dans un fichier
- `-w` : Mode sans interface graphique (headless)
- `-m <ticks>` : Arrêter après un nombre de pas synchrones
- `-a` : Activer l'audio
- `-e` : Activer les obstacles
- `-h` : Afficher l'aide

### Nettoyer les fichiers générés

```bash
make clean
```

## Structure du Projet

```
├── src/                    # Code source
│   ├── *.ept              # Fichiers Heptagon (logique synchrone)
│   ├── *.epi              # Fichiers d'interface Heptagon
│   ├── *.c/.h             # Code C/en-tête
│   ├── main.c             # Point d'entrée du programme
│   ├── simulation_loop.c  # Boucle principale de simulation
│   ├── vehicle.ept        # Nœud du véhicule
│   ├── control.ept        # Contrôleur du véhicule
│   ├── map.c/.h           # Gestion des cartes
│   ├── trace.c/.h         # Logging et traçage
│   └── ...
├── assets/                # Cartes de simulation (fichiers .iti)
├── rapport/               # Documentation/rapport du projet
├── sujet/                 # Énoncé du projet
├── Makefile              # Configuration de compilation
├── Makefile.version      # Gestion des versions
└── README.md             # Ce fichier
```

## Fichiers Clés

- **vehicle.ept** : Modèle du véhicule avec géométrie et dynamique
- **control.ept** : Nœud de contrôle du pilote automatique
- **city.ept** : Simulation de l'environnement urbain
- **challenge.ept** : Challanges et objectifs de simulation
- **map.c/h** : Chargement et gestion des cartes de simulation
- **simulation_loop.c** : Boucle synchrone principale

## Sujet du Projet

Consultez le [sujet complet](sujet/) pour les détails précis des spécifications et des objectifs du projet.

## Version

Version et année de publication disponibles dans `Makefile.version`.

## Licence

Copyright (C) 2017-2020 Eugene Asarin, Mihaela Sighireanu, Adrien Guatto
