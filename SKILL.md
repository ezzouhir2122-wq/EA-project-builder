---
name: ea-project-builder
description: >
  Génère la structure complète d'un nouveau projet selon le Three Engine Model (EA Command Centre).
  UTILISER CE SKILL DÈS QUE l'utilisateur veut créer une nouvelle application, un nouveau projet,
  une automatisation, une formation, ou toute structure de dossiers pour un projet, même s'il dit
  simplement "crée-moi un projet", "nouveau projet", "initialise un projet", "setup projet",
  "structure d'application", "lance le projet X", "démarre l'app Y".
  Le skill conduit une interview interactive adaptée au type de projet, puis crée tous les fichiers
  et dossiers dans Claude Code avec un git repo initialisé et un premier commit.
  Types supportés : app-web, automation-n8n, ai-agent, formation-ofppt, saas, api-backend, ebook-digital, custom.
---

# EA Project Builder — Three Engine Model

Génère une structure de projet complète et adaptée à partir d'un titre, un objectif, et une interview rapide.

---

## PHASE 0 — Identification du type de projet

Dès que le skill est déclenché, **demander immédiatement** :

```
Quel type de projet veux-tu créer ?

1. 🌐 app-web       — Site web, landing page, interface utilisateur
2. ⚙️  automation-n8n — Workflow n8n, automatisation de processus
3. 🤖 ai-agent      — Agent IA, chatbot, assistant conversationnel
4. 📚 formation-ofppt — Module de formation, cours, support pédagogique
5. 🚀 saas          — Application SaaS, plateforme multi-utilisateurs
6. 🔌 api-backend   — API REST, backend, microservice
7. 📦 ebook-digital — Produit digital, ebook, guide, template
8. 🔧 custom        — Autre / structure personnalisée
```

Ensuite poser dans l'ordre :
1. **Titre du projet** (si pas encore donné)
2. **Objectif principal** (une phrase : ce que le projet doit accomplir)

Puis lancer l'interview du type correspondant (voir `references/interviews.md`).

---

## PHASE 1 — Interview Interactive

Conduire l'interview section par section. **Ne pas tout poser d'un coup.**

- Attendre la réponse avant de passer à la section suivante
- Si l'utilisateur dit "skip" ou "plus tard" → noter comme placeholder, continuer
- Sauvegarder les réponses accumulées mentalement (pas de fichier tmp nécessaire en claude.ai)

**Sections communes à tous les types :**

### Section A — Contexte
- Pour qui est ce projet ? (client, usage personnel, apprenants OFPPT, etc.)
- Quelle est la deadline ou la durée prévue ?
- Travailles-tu seul ou avec d'autres personnes sur ce projet ?

### Section B — Stack & Outils
- Quels outils/technologies prévois-tu d'utiliser ?
- As-tu déjà des credentials ou API keys pour ce projet ?
- Y a-t-il des intégrations externes nécessaires ? (WhatsApp, Google, Stripe, etc.)

### Section C — Livrables
- Quels sont les 3-5 livrables attendus à la fin ?
- Quel est le premier livrable à produire (MVP / version 1) ?
- Comment sauras-tu que le projet est réussi ?

**Sections spécifiques par type** → voir `references/interviews.md`

---

## PHASE 2 — Génération de la Structure

Après l'interview, créer la structure dans le répertoire courant de Claude Code.

### Règles de génération

1. **Vérifier d'abord** si un dossier du même nom existe → ne jamais écraser
2. Créer le dossier racine : `[nom-projet-en-kebab-case]/`
3. Initialiser git : `git init` puis premier commit après création des fichiers
4. Utiliser `.gitkeep` pour les dossiers vides
5. **Tous les noms en kebab-case** — pas d'espaces, pas de caractères spéciaux

### Structure de base (tous types)

```
[nom-projet]/
├── CLAUDE.md                    ← Fichier de commande principal (généré depuis template)
├── CLAUDE.local.md              ← Overrides locaux (non commité)
├── .env.example                 ← Variables d'environnement (modèle)
├── .gitignore                   ← Fichiers exclus du git
├── README.md                    ← Description du projet
│
├── .claude/
│   ├── settings.json
│   └── rules/
│       ├── permissions.md       ← Restrictions permanentes
│       └── voice.md             ← Ton et style de communication
│
├── intel/
│   ├── projet.md                ← Fiche projet (titre, objectif, contexte)
│   ├── stack.md                 ← Technologies et outils
│   ├── client.md                ← Infos client ou audience cible
│   └── focus.md                 ← Priorités actuelles et deadlines
│
├── blueprints/                  ← SOPs Markdown — un fichier par workflow
│   └── .gitkeep
│
├── equipment/                   ← Scripts Python — un script par tâche déterministe
│   └── .gitkeep
│
├── templates/
│   ├── closeout.md              ← Template fin de session
│   └── session-brief.md         ← Template début de session
│
├── references/
│   ├── three-engine-model.md    ← Référence du modèle (copie standard)
│   ├── playbooks/
│   │   └── .gitkeep
│   └── goldstandard/
│       └── .gitkeep
│
├── live/
│   ├── state.md                 ← État de session (lire en premier à chaque session)
│   ├── tasks.md                 ← Liste de tâches persistante
│   └── [projets actifs]/
│
├── decisions/
│   └── ledger.md                ← Journal de décisions (append-only)
│
├── .tmp/                        ← Fichiers temporaires (non commités)
│   └── .gitkeep
│
└── archive/                     ← Rien ne se supprime — tout s'archive ici
    └── .gitkeep
```

**Ajouter ensuite les dossiers spécifiques au type** → voir `references/structure-types.md`

---

## PHASE 3 — Remplissage des Fichiers Clés

Utiliser les réponses de l'interview pour remplir :

### CLAUDE.md
Suivre le template dans `references/claude-md-template.md`.
Rester sous 120 lignes. Ne pas dupliquer le contenu des fichiers intel/.

### intel/projet.md
```markdown
# [Titre du Projet]

**Objectif :** [objectif principal]
**Type :** [type de projet]
**Créé le :** [date]
**Statut :** En cours — Phase initiale

## Description
[description issue de l'interview]

## Pour qui
[audience / client]

## Livrables attendus
- [livrable 1]
- [livrable 2]
- [livrable 3]

## Critères de succès
[comment savoir que le projet est réussi]
```

### live/state.md
```markdown
# Session State — [Titre Projet]

**Mis à jour :** [date de création]

## Dernière session
- **Date :** [date]
- **Résumé :** Initialisation du projet. Structure créée.

## Tâches ouvertes
- [ ] Compléter la Phase 2 du projet
- [ ] [tâches issues de l'interview]

## Priorités actuelles
[top 3 depuis l'interview]

## Projets actifs
- [nom du projet] — Phase initiale
```

### .gitignore (standard)
```
.env
CLAUDE.local.md
.claude/settings.local.json
node_modules/
.tmp/
credentials.json
token.json
*.pyc
__pycache__/
*.log
.DS_Store
```

---

## PHASE 4 — Git Init & Premier Commit

```bash
cd [nom-projet]
git init
git add .
git commit -m "feat: initialise projet [titre] — Three Engine Model"
```

---

## PHASE 5 — Livraison Finale

Après création, livrer dans cet ordre :

1. **Arborescence complète** du projet créé (tree ou liste indentée)
2. **Résumé de l'interview** — ce qui a été capturé
3. **Premier Blueprint suggéré** — quel workflow créer en premier ?
4. **Premier Equipment suggéré** — quel script Python construire en premier ?
5. **Cheat sheet de démarrage** :

```
DÉMARRER CHAQUE SESSION :
→ Lire live/state.md en premier
→ Vérifier live/tasks.md
→ Puis répondre à la demande

FIN DE SESSION :
→ Mettre à jour live/state.md
→ Logger les décisions dans decisions/ledger.md

POUR CONSTRUIRE UN WORKFLOW :
→ Créer un fichier dans blueprints/
→ Dire "construis un blueprint pour [tâche]"

POUR UN SCRIPT DÉTERMINISTE :
→ Créer un fichier dans equipment/
→ Dire "construis l'equipment pour [tâche]"
```

---

## Règles Non-Négociables

- Ne jamais écraser un projet existant — vérifier avant de créer
- `.claude/skills/` reste vide après setup — les skills se construisent à la demande
- Un seul sujet par fichier de règles dans `.claude/rules/`
- Toutes les credentials dans `.env` uniquement
- CLAUDE.md sous 120 lignes — la philosophie va dans `references/three-engine-model.md`
- Rien ne se supprime — tout va dans `archive/`
- kebab-case pour tous les noms de fichiers et dossiers

---

## Fichiers de référence

- `references/interviews.md` — Questions spécifiques par type de projet
- `references/structure-types.md` — Dossiers additionnels par type
- `references/claude-md-template.md` — Template complet du CLAUDE.md
- `references/three-engine-model.md` — Référence du modèle Three Engine