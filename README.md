# Simulation-d-un-drone-1D-altitude---Python-
# Simulation d’un Drone 1D (Altitude) sous Python

## Description
Ce projet porte sur la simulation du contrôle en altitude d’un drone en une dimension (1D) à l’aide du langage Python.  
Le modèle considère uniquement le mouvement vertical du drone et utilise un contrôleur PID pour assurer le suivi d’une consigne d’altitude.

L’objectif est de stabiliser le drone à 10 mètres sans oscillations importantes ni dépassement notable.

---

## Modèle dynamique

L’équation du mouvement utilisée est :

m z¨ = T - mg - kv

avec :

- m : masse du drone (kg)
- T : poussée totale des moteurs (N)
- g : gravité (9.81 m/s²)
- k : coefficient de frottement
- z : altitude

---

## Contrôleur PID

La loi de commande utilisée est :

u(t)=Kp e(t)+Ki∫e(t)dt+Kd de/dt

avec :

e(t)=zref-z

Paramètres utilisés :

- Kp = 2.5
- Ki = 0.8
- Kd = 2.0

---

## Fonctionnalités du projet

- Simulation dynamique du drone en 1D
- Contrôle automatique par PID
- Consigne progressive pour éviter le dépassement
- Anti-windup
- Saturation de la poussée
- Contrainte physique empêchant une altitude négative
- Visualisation graphique de l’altitude

---

## Technologies utilisées

- Python 3
- NumPy
- Matplotlib

---

## Installation

Cloner le dépôt :

```bash
git clone https://github.com/votre-utilisateur/drone-1D-simulation.git
cd drone-1D-simulation
```

Installer les dépendances :

```bash
pip install numpy matplotlib
```

---

## Exécution

Lancer le script :

```bash
python drone1D.py
```

---

## Résultat attendu

Le drone :

- décolle progressivement,
- suit la consigne de 10 m,
- se stabilise sans oscillations importantes.

---

## Structure du projet

```bash
drone-1D-simulation/
│
├── drone1D.py
├── README.md
└── rapport.pdf
```

---

## Perspectives

Améliorations possibles :

- Extension vers drone 2D/3D
- Ajout perturbations (vent)
- Contrôle avancé MPC ou LQR
- Implémentation sur drone réel

---

## Auteur

RAKOTOARISON Luciano  
Master 2 Mécatronique  
École Supérieure Polytechnique d’Antsiranana
