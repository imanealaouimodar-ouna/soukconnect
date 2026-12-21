# SoukConnect

### Plateforme SaaS de commerce en ligne pour les coopératives artisanales marocaines

**Projet fil rouge · Module M114**  
Développement web et génie logiciel  
**INNIA · Settat, Maroc**

---

## Présentation du projet

**SoukConnect** est une plateforme SaaS qui ambitionne de faciliter la digitalisation des coopératives artisanales marocaines.

Le projet vise à leur offrir un espace numérique leur permettant de valoriser leurs produits, de développer leur visibilité et de simplifier la gestion de leurs ventes en ligne.

À travers ce projet, nous explorons la conception logicielle, les structures de données, les tests automatisés et le développement web autour d'une problématique économique concrète.

### Notre vision

Créer une solution accessible et évolutive qui contribue à rapprocher l'artisanat marocain du commerce numérique.

## Objectifs

- **Digitaliser l'artisanat** en proposant un catalogue de produits en ligne.
- **Valoriser le savoir-faire local** grâce à une présentation structurée des produits.
- **Faciliter la gestion commerciale** des coopératives.
- **Appliquer les principes du génie logiciel** à un projet concret.
- **Construire une architecture évolutive** au fil des travaux pratiques.

## Technologies et concepts

| Domaine | Technologie ou approche |
|---|---|
| Langage principal | Python |
| Programmation | Orientée objet |
| Tests | pytest |
| Versionnement | Git et GitHub |
| Interface web | Pages web |
| Architecture | Organisation modulaire |
| API | Prévue au TP8 |
| Intelligence artificielle | Volet prévu au TP8 |

## Architecture du dépôt

```text
soukconnect/
├── soukconnect/       # Code de l'application Python
├── tests/             # Tests automatisés
├── web/               # Interfaces et pages web
├── docs/              # Conception et documentation
├── mesures/           # Mesures de performance
├── IA.md              # Journal d'utilisation de l'IA
├── requirements.txt   # Dépendances Python
└── README.md          # Présentation du projet
```

## Installation

### Prérequis

- Python
- Git

### 1. Cloner le dépôt

```bash
git clone https://github.com/imanealaouimodar-ouna/soukconnect.git
cd soukconnect
```

### 2. Créer un environnement virtuel

```bash
python -m venv .venv
```

### 3. Activer l'environnement

**Windows · PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 4. Installer les dépendances

```bash
python -m pip install -r requirements.txt
```

## Tests automatisés

Pour exécuter la suite de tests :

```bash
python -m pytest
```

Les tests permettent de vérifier le comportement des fonctionnalités développées et de suivre la qualité du code.

## Feuille de route

| Étape | Domaine | État |
|---|---|---|
| TP1 | Environnement et Git | ✅ Terminé |
| TP2 | Modèle objet | ⏳ À réaliser |
| TP3 | Héritage et interfaces | ⏳ À réaliser |
| TP4 | Structures linéaires | ⏳ À réaliser |
| TP5 | Arbres et complexité | ⏳ À réaliser |
| TP6 | Tests et qualité | ⏳ À réaliser |
| TP7 | Travail collaboratif | ⏳ À réaliser |
| TP8 | API web et volet IA | ⏳ À réaliser |

## Démarche de développement

SoukConnect se construit progressivement à travers les huit travaux pratiques du module M114.

La démarche privilégie :

- la clarté et la modularité du code ;
- la documentation des choix de conception ;
- la vérification des fonctionnalités par les tests ;
- le suivi des performances ;
- la traçabilité des contributions et de l'utilisation de l'IA.

## Équipe du projet

| Nom complet | GitHub | Rôle au TP1 |
|---|---|---|
| Imane ALAOUI MODAR | [@imanealaouimodar-ouna](https://github.com/imanealaouimodar-ouna) | Pilote |
| Binome | [] | Copilote |

## Contexte académique

Projet réalisé dans le cadre du module **M114 · Développement web et génie logiciel**, à **INNIA, Settat**.

**SoukConnect — Valoriser l’artisanat marocain à l’ère du numérique.**