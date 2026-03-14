# VERTIK — Plan d'action

## Stack technique

| Couche | Technologie |
|--------|------------|
| Frontend | Next.js 15 (App Router) + React 19 + Tailwind CSS |
| UI | shadcn/ui + Radix UI + Lucide Icons |
| Calendrier | @dnd-kit + composant custom |
| Graphiques | Recharts |
| Backend | Next.js Route Handlers + tRPC |
| Base de données | Vercel Postgres + Prisma ORM |
| Auth | NextAuth.js (Google/Apple) |
| Hébergement | Vercel |

---

## Phase 1 — Fondations & Setup

- [ ] Initialiser le projet Next.js 15 avec App Router et TypeScript
- [ ] Configurer Tailwind CSS + shadcn/ui + Lucide Icons
- [ ] Mettre en place le design system (couleurs par sport, typographie, tokens)
  - Vert = Trail Running
  - Orange = Escalade
  - Bleu = Renforcement
- [ ] Configurer Prisma ORM + schéma de base de données initial
- [ ] Configurer tRPC (router, context, client)
- [ ] Mettre en place l'authentification NextAuth.js (Google OAuth)
- [ ] Configurer Vercel Postgres (dev + staging)
- [ ] Mettre en place ESLint, Prettier, Husky (pre-commit)
- [ ] Configurer CI/CD (GitHub Actions + Vercel)

## Phase 2 — Modèle de données & API

- [ ] Définir le schéma Prisma complet :
  - `User` — id, email, nom, avatar, sports[], préférences, createdAt
  - `Sport` — id, nom, couleur, icône, champsSpecifiques[]
  - `Session` — id, userId, sportId, date, heure, durée, titre, statut, notes, RPE
  - `SessionTrail` — distance, D+, D-, allure, terrain, parcours GPX
  - `SessionEscalade` — type (bloc/voie), cotation max, nb voies, style, cotation flash
  - `SessionRenfo` — exercices[], tonnage total
  - `Template` — id, userId, sportId, nom, contenu JSON
  - `Objectif` — id, userId, titre, date cible, jalons[], statut
  - `WellnessLog` — sommeil, fatigue, douleurs, humeur
- [ ] Générer les migrations Prisma
- [ ] Créer les routers tRPC :
  - `session.*` (CRUD séances)
  - `template.*` (CRUD templates)
  - `wellness.*` (log bien-être)
  - `stats.*` (agrégations)
  - `objectif.*` (CRUD objectifs)

## Phase 3 — Onboarding (US01)

- [ ] Page d'inscription / connexion (NextAuth)
- [ ] Flow d'onboarding :
  - Étape 1 : Choix des sports pratiqués
  - Étape 2 : Configuration des couleurs et préférences
  - Étape 3 : Définition des objectifs initiaux (optionnel)
- [ ] Redirection vers le calendrier après onboarding

## Phase 4 — Calendrier semaine (US02)

- [ ] Layout principal avec sidebar navigation
- [ ] Composant calendrier custom :
  - Vue semaine (par défaut)
  - Vue mois
  - Vue jour
- [ ] Affichage des séances colorées par sport
- [ ] Navigation entre semaines (flèches + date picker)
- [ ] Indicateur de charge hebdomadaire (jauge/barre de progression)
- [ ] Identification visuelle des jours de repos
- [ ] Responsive mobile-first

## Phase 5 — Création de séances (US03)

- [ ] Modal/page de création de séance
- [ ] Formulaire adaptatif selon le sport sélectionné :
  - **Trail** : distance, D+/D-, terrain, allure cible, parcours GPS
  - **Escalade** : type (bloc/voie/grande voie), cotation max, nb voies, style
  - **Renforcement** : groupe musculaire, exercices, séries/réps, charge, tempo
- [ ] Champ de notes libres
- [ ] Upload de photos
- [ ] Statut : planifié / réalisé / annulé
- [ ] Validation et sauvegarde via tRPC

## Phase 6 — Drag & Drop + Duplication (US04, US05)

- [ ] Intégrer @dnd-kit sur le calendrier
- [ ] Drag & drop pour déplacer les séances entre jours
- [ ] Réorganisation des séances dans une même journée
- [ ] Duplication d'une séance (copier vers un autre jour)
- [ ] Duplication d'une semaine type complète
- [ ] Animations fluides sur les interactions

## Phase 7 — Dashboard & Stats (US06, US09)

- [ ] Page dashboard avec vue d'ensemble :
  - Heures par sport (camembert/barres)
  - Charge par semaine (graphique ligne)
  - Comparaison semaine vs semaine précédente
- [ ] Graphiques d'évolution avec Recharts :
  - Volume d'entraînement
  - Intensité (RPE moyen)
  - Progression des cotations escalade
- [ ] Streak / série de jours consécutifs
- [ ] Historique des séances avec recherche et filtres

## Phase 8 — Templates & Ressenti (US07, US08)

- [ ] Sauvegarde d'une séance comme template
- [ ] Bibliothèque de templates avec filtres par sport
- [ ] Création rapide de séance depuis un template
- [ ] Log post-séance :
  - RPE (1-10)
  - FC moyenne (optionnel)
  - Allure réelle / cotation flash (selon sport)
  - Notes de ressenti
- [ ] Marquage visuel séance planifiée vs réalisée

## Phase 9 — Bibliothèque d'exercices

- [ ] Base de données d'exercices de renforcement
- [ ] Filtres : groupe musculaire, équipement, difficulté
- [ ] Possibilité de créer des exercices personnalisés
- [ ] Intégration dans le formulaire de séance renfo (auto-complétion)

## Phase 10 — Objectifs & Compétitions (US10)

- [ ] Page objectifs avec liste et countdown
- [ ] Création d'objectif :
  - Titre, description, date cible, sport associé
  - Jalons intermédiaires
- [ ] Barres de progression
- [ ] Suggestion de périodisation inversée (automatique)
- [ ] Lien visuel objectif ↔ séances sur le calendrier

## Phase 11 — Récupération & Alertes (US11)

- [ ] Log quotidien bien-être :
  - Sommeil (heures + qualité)
  - Fatigue (échelle)
  - Douleurs (localisation + intensité)
  - Humeur
- [ ] Algorithme de détection de surentraînement (charge cumulée + RPE + wellness)
- [ ] Alertes visuelles et suggestions de repos
- [ ] Intégration dans le dashboard

## Phase 12 — Intégrations externes (US12)

- [ ] Import Strava (API OAuth)
- [ ] Import Garmin Connect
- [ ] Synchronisation automatique des activités réalisées
- [ ] Mapping des données importées vers le modèle Vertik

## Phase 13 — Fonctionnalités sociales (US13)

- [ ] Mode coach : création de planning pour un athlète
- [ ] Partage de planning (lien ou invitation)
- [ ] Partage de séances entre amis
- [ ] Notifications de motivation

## Phase 14 — PWA & Mobile (US14)

- [ ] Configuration PWA (manifest, service worker)
- [ ] Mode hors ligne (cache des séances)
- [ ] Installation sur l'écran d'accueil
- [ ] Optimisation tactile et responsive

## Phase 15 — Polish & Production

- [ ] Dark mode
- [ ] Accessibilité WCAG 2.1 AA
- [ ] Optimisation performance (Lighthouse > 90)
- [ ] Tests automatisés (unit + intégration + E2E) — couverture > 80%
- [ ] Documentation API (OpenAPI/Swagger)
- [ ] Export des données utilisateur (conformité RGPD)
- [ ] Droit à l'effacement
- [ ] Guide utilisateur in-app / onboarding contextuel
- [ ] Déploiement production sur Vercel

---

## Correspondance Phases ↔ Sprints

| Sprint | Phases | Durée estimée |
|--------|--------|---------------|
| Sprint 1 | Phases 1-5 (Setup, BDD, Onboarding, Calendrier, Séances) | 4-6 semaines |
| Sprint 2 | Phases 6-7 (Drag & Drop, Dashboard) | 3-4 semaines |
| Sprint 3 | Phases 8-9 (Templates, Ressenti, Exercices) | 2-3 semaines |
| Sprint 4 | Phases 10-11 (Objectifs, Récupération) | 3-4 semaines |
| Sprint 5 | Phases 12-13 (Intégrations, Social) | 3-4 semaines |
| Sprint 6 | Phases 14-15 (PWA, Polish, Production) | 3-4 semaines |

**MVP fonctionnel (Sprints 1-2) : ~8 semaines**
**Version complète : ~18 semaines**

---

## Modèle de données

```
User ──< Session ──< SessionTrail
  │         │──< SessionEscalade
  │         │──< SessionRenfo
  │         └── Sport
  ├──< Template
  ├──< Objectif
  └──< WellnessLog
```

---

## Risques & Mitigations

| Risque | Mitigation |
|--------|-----------|
| Surcharge fonctionnelle MVP | Priorisation MoSCoW stricte, livraison itérative |
| UX trop complexe | Tests utilisateurs dès les wireframes |
| Performance calendrier (volume de données) | Pagination, virtualisation, lazy loading |
| Dépendance API externes (Strava/Garmin) | Feature optionnelle, graceful degradation |
