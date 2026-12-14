<div align="center">

# TeamFlow

**L’espace de travail de notre équipe pour réussir le projet 8 : répartir, suivre, apprendre et s’entraîner à l’oral.**
Six pôles équilibrés, des étapes à cocher, un planning de 5 jours et une banque de questions pour la soutenance, réunis dans une seule page.

[![Démo](https://img.shields.io/badge/Démo_en_ligne-6366f1?style=for-the-badge)](https://samah-boudallaa.github.io/TeamFlow/)

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/déployé_sur-GitHub_Pages-222?logo=github&logoColor=white)

[Contexte](#contexte) · [Équipe](#équipe-et-répartition) · [Fonctionnalités](#fonctionnalités) · [Démarrage](#démarrage-rapide) · [Déploiement](#déploiement-sur-github-pages) · [Personnalisation](#personnalisation)

</div>

---

## Contexte

Projet réalisé dans le module **Analyse de données Web** du Bachelor **Sciences des données** (École Supérieure de Technologie, Université Cadi Ayyad), sous l’encadrement de **Pr. Wafae LAHLAYL**.

**Sujet 8 : Créer un tableau de bord de suivi des KPI Web.**
Problématique : comment présenter de manière synthétique les indicateurs utiles au responsable d’un site ?

Le sujet demande un objectif de pilotage, 4 à 6 KPI documentés (définition, formule, unité, période, source, sens attendu), un tableau de bord **Looker Studio** avec au moins deux visualisations et des filtres, trois constats appuyés par les données, et des données simulées clairement identifiées si on en utilise.

TeamFlow est l’outil qui nous permet de nous organiser : chacune sait ce qu’elle doit faire, quand, avec quoi, et ce qu’elle doit être capable d’expliquer devant l’enseignante.

---

## Équipe et répartition

Pas de cheffe d’équipe : **six responsables, six pôles, 12 h chacune (72 h au total)**. Chaque pôle est relu par une autre membre, et une facilitatrice différente anime le point quotidien (sans autorité hiérarchique).

| # | Pôle | Responsable | GitHub | Livrable principal |
|---|---|---|---|---|
| 1 | Cadrage & KPI | **Samah Boudallaa** | [Samah-boudallaa](https://github.com/Samah-boudallaa) | Fiche KPI |
| 2 | Données réelles | **Chaymae El Bahloul** | [Chaymae-El-Bahloul](https://github.com/Chaymae-El-Bahloul) | Fiche source, dictionnaire des données |
| 3 | Préparation & qualité | **Khadija Rizqy** | [khadija-rizqy](https://github.com/khadija-rizqy) | Notebook pandas, CSV propre |
| 4 | Dashboard Looker Studio | **Khadija El Basri** | [KhadijaElBasri](https://github.com/KhadijaElBasri) | Dashboard fonctionnel partagé |
| 5 | Analyse & recommandations | **Nezha En-Naji El Idrissi** | [Nezha-en-naji-el-idrissi](https://github.com/Nezha-en-naji-el-idrissi) | Tableau de contrôle, 3 constats |
| 6 | Rapport & soutenance | **Majda Chaaboun** | [majda-chaaboun](https://github.com/majda-chaaboun) | Rapport PDF, slides, démo |

**Relecture croisée** : chaque pôle *i* relit le pôle *i + 1* (le pôle 6 relit le pôle 1). Chacune doit pouvoir expliquer tout le projet à l’oral.

---

## Fonctionnalités

### Piloter
- **Tableau de bord** : progression globale, étapes terminées, questions maîtrisées, facilitatrice du jour et carte de chaque pôle
- **Ma mission** : objectif, trois étapes à cocher (jour et durée), livrable, outils, notions à maîtriser, relectrice
- **Planning** sur 5 jours avec l’objectif de chaque journée et la checklist des livrables

### Équipe et données
- **Équipe** : fiches des six membres avec lien direct vers leur profil GitHub
- **Données réelles** : guide pour trouver un jeu de données réel et autorisé (quatre pistes, limites, règles de confidentialité)

### S’entraîner
- **Flashcards Q&R** : 34 questions réparties en 7 thèmes (KPI, Données, Préparation, Looker Studio, Analyse, Projet, Éthique), avec filtre « Mon pôle »
- **Simulation orale** : 6 questions tirées au hasard et adressées à l’une d’entre nous, 75 secondes chacune, score et thèmes à revoir

### Confort
- Thème **clair** ou **sombre** (suit le système par défaut, choix mémorisé)
- Adapté au mobile, à la tablette et à l’ordinateur
- Aucune dépendance externe : une seule page HTML

---

## Démarrage rapide

```bash
git clone https://github.com/Samah-boudallaa/TeamFlow.git
cd TeamFlow
```

Ouvrir ensuite `index.html` dans le navigateur. Aucune installation n’est nécessaire.

---

## Déploiement sur GitHub Pages

1. Vérifier que le fichier de la plateforme s’appelle bien **`index.html`** à la racine du dépôt.
2. Sur GitHub : **Settings → Pages**.
3. Dans *Build and deployment*, choisir **Deploy from a branch**, puis la branche **`main`** et le dossier **`/ (root)`**, et enregistrer.
4. Après une à deux minutes, la page est disponible sur :

```text
https://samah-boudallaa.github.io/TeamFlow/
```

Chaque `git push` sur `main` met la page à jour automatiquement.

---

## Architecture

```text
TeamFlow/
├── index.html    # plateforme complète (HTML, CSS et JavaScript)
└── README.md
```

**Choix techniques** : JavaScript sans framework, variables CSS pour les thèmes, icônes SVG intégrées, `localStorage` pour la progression.

---

## Personnalisation

Les données se trouvent au début du script de `index.html`.

```js
// Membres : [nom complet, nom court, identifiant GitHub, couleur]
["Nom Prénom", "Prénom", "github-id", "#7c3aed"],

// Question Q&R : [thème, numéro du pôle (0 à 5), question, réponse]
["KPI", 0, "Question ?", "Réponse courte."],
```

Chaque pôle (objet de la liste `P`) contient son objectif, ses trois étapes `[titre, détail, jour, heures]`, son livrable, ses outils et les notions à maîtriser.

---

## Données et confidentialité

- L’avancement et les réponses aux flashcards sont enregistrés **uniquement dans le navigateur** de la personne qui utilise la page : ils ne sont **pas partagés** entre nous
- Aucun compte, aucun serveur, aucun outil d’analyse
- Les données du projet (jeu de données, KPI, dashboard) sont documentées dans le rapport, avec leur source, leur licence et leur nature (réelle, de test ou simulée)

---

## Roadmap

- [ ] Avancement partagé entre les six membres
- [ ] Export et import de la progression
- [ ] Intégration du dashboard final et de ses captures
- [ ] Questions supplémentaires issues des retours de répétition

---

## Équipe

| | |
|---|---|
| **Samah Boudallaa** | [GitHub](https://github.com/Samah-boudallaa) |
| **Chaymae El Bahloul** | [GitHub](https://github.com/Chaymae-El-Bahloul) |
| **Khadija Rizqy** | [GitHub](https://github.com/khadija-rizqy) |
| **Khadija El Basri** | [GitHub](https://github.com/KhadijaElBasri) |
| **Nezha En-Naji El Idrissi** | [GitHub](https://github.com/Nezha-en-naji-el-idrissi) |
| **Majda Chaaboun** | [GitHub](https://github.com/majda-chaaboun) |

## Licence

Projet pédagogique distribué sous licence **MIT**. Ajoutez un fichier `LICENSE` au dépôt si vous souhaitez l’appliquer.
