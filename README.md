# lab_agent


---
marp: true
theme: default
paginate: true
backgroundColor: #FDFEFE
color: #154360
_class: lead
---

# LAB Agent  
### Intelligent Project Assistant

**Réalisée par :** Yousra Akajou  
**Encadrée par :** Mr. Essarraj Fouad  
**Projet :** Lab Agent  
**Année universitaire :** 2025 – 2026

---

## Sommaire

- Notion d’Agent intelligent  
- Principes des Rules  
- Fonctionnement des Workflows  
- Importance des Skills  
- Cas pratique  
- Organisation du projet

---

## Qu’est-ce qu’un Agent ?

Un **Agent** est un assistant intelligent conçu pour automatiser et structurer le travail de développement.

🔹 Il interprète les besoins de l’utilisateur  
🔹 Il comprend le contexte technique du projet  
🔹 Il agit selon des règles prédéfinies  
🔹 Il génère des résultats fiables et cohérents  

👉 Objectif : **gagner du temps et améliorer la qualité du travail**

---

## Les Rules : cadre général

Les **Rules** constituent la base de fonctionnement de l’agent.

- Elles définissent les standards du projet  
- Elles s’appliquent automatiquement à chaque action  
- Elles assurent une structure claire et homogène  
- Elles réduisent les erreurs humaines  

📎 Exemples :  
Conventions Laravel, organisation des dossiers, bonnes pratiques de code

---

## Les Workflows : logique d’exécution

Les **Workflows** représentent des scénarios d’actions organisées.

- Activés par des commandes spécifiques  
- Décomposent une tâche en étapes claires  
- Guident l’agent du début à la fin  
- Garantissent un processus maîtrisé  

📎 Exemples :  
Création d’une fonctionnalité, refactoring, ajout d’un module

---

## Les Skills : expertise ciblée

Les **Skills** sont les compétences spécialisées de l’agent.

- Chaque skill répond à un besoin précis  
- Activé uniquement lorsque nécessaire  
- Améliore la précision et la pertinence des réponses  
- Rend l’agent adaptable et intelligent  

📎 Exemples :  
Blade UI, validation des formulaires, traductions Laravel, packages Spatie

---

## Exemple concret

### Commande utilisateur :
```bash
/build-ui-feature Movie
```
### Réaction de l’Agent :

- ✔ Application des Rules du projet
- ✔ Activation de la Skill UI / Blade
- ✔ Suivi du Workflow UI Feature
- ✔ Génération d’un code propre et maintenable

## Organisation du dépôt
```bash
.agent/
├── rules/
│   ├── laravel-structure.md
│   └── code-style.md
├── skills/
│   ├── blade-ui.md
│   └── form-validation.md
└── workflows/
    ├── create-feature.md
    └── update-module.md
```
