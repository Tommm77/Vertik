<p align="center">
  <img src="public/logo.png" alt="Vertik Logo" width="80" />
</p>

<h1 align="center">⛰️ VERTIK</h1>

<p align="center">
  <strong>Planificateur d'entraînement multi-sport</strong><br/>
  🏃 Trail Running · 🧗 Escalade · 💪 Renforcement
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-black?logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind" />
  <img src="https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma" alt="Prisma" />
  <img src="https://img.shields.io/badge/Deployed%20on-Vercel-000?logo=vercel" alt="Vercel" />
</p>

---

## 😤 Le problème

Les athlètes multi-sport n'ont **aucune solution adaptée** pour planifier et suivre leurs entraînements :

| Outil | Problème |
|-------|----------|
| TrainingPeaks, Intervals.icu | 😵 Trop complexes, interfaces datées |
| Apps mono-sport | 🔒 Une seule discipline, pas de vue globale |
| Google Calendar | 📅 Trop générique, zéro métrique sportive |

**Résultat** : pas de vision globale de la charge, risque de surentraînement, difficulté à équilibrer les disciplines.

---

## 💡 La solution

**Vertik** est une application web moderne qui unifie la planification d'entraînement pour les athlètes multi-sport. Un seul espace pour tous tes sports, avec des métriques adaptées à chaque discipline.

### ✨ Ce que Vertik apporte

| | Valeur | Description |
|---|--------|-------------|
| 🗓️ | **Unification** | Un calendrier unique pour le trail, l'escalade et le renfo. Plus besoin de jongler entre plusieurs apps. |
| 🎯 | **Spécificité** | Dénivelé et allure pour le trail, cotations pour l'escalade, séries/réps/charge pour le renfo. |
| ⚡ | **Simplicité** | Prise en main immédiate. Planifie ta semaine en moins de 5 minutes. |
| 🎨 | **Esthétique** | Une interface soignée, agréable au quotidien. Pas un tableur déguisé. |

---

## 🧑‍🤸 Pour qui ?

> **Athlète amateur multi-sport** (25-45 ans) qui s'entraîne 4 à 6 fois par semaine entre trail running, escalade et renforcement musculaire. Il veut un outil **beau, simple et rapide** pour planifier sa semaine et suivre sa progression.

---

## 🚀 Fonctionnalités clés

- 📆 **Calendrier** semaine/mois/jour avec code couleur par sport
- 🏋️ **Séances sur-mesure** avec champs spécifiques par discipline
- 🖱️ **Drag & drop** pour réorganiser le planning en un geste
- 📋 **Templates** de séances réutilisables
- 📊 **Dashboard** de stats et graphiques de progression
- 😴 **Bien-être** — suivi sommeil, fatigue, alertes surentraînement
- 🏆 **Objectifs** avec countdown et périodisation inversée

---

## 🏗️ Stack technique

| Couche | Technologie |
|--------|------------|
| ⚛️ Frontend | Next.js 15 (App Router) + React 19 + Tailwind CSS |
| 🧩 UI | shadcn/ui + Radix UI + Lucide Icons |
| 📅 Calendrier | @dnd-kit + composant custom |
| 📈 Graphiques | Recharts |
| 🔌 Backend | Next.js Route Handlers + tRPC |
| 🗄️ Base de données | Vercel Postgres + Prisma ORM |
| 🔐 Auth | NextAuth.js (Google / Apple) |
| ☁️ Hébergement | Vercel |

---

## 📂 Structure du projet

```
vertik/
├── app/              # Pages & routes (App Router)
├── components/       # Composants React (ui, calendar, forms…)
├── lib/              # Utilitaires, config, helpers
├── hooks/            # Custom React hooks
├── prisma/           # Schéma & migrations
└── public/           # Assets statiques
```

---

## 🗺️ Plan d'action

Le développement est découpé en **15 phases** réparties sur **6 sprints**.

👉 Voir **[PLAN.md](./PLAN.md)** pour le détail complet des phases d'exécution.

| Sprint | Contenu | Statut |
|--------|---------|--------|
| Sprint 1 | Setup, BDD, Onboarding, Calendrier, Séances | 🔜 À venir |
| Sprint 2 | Drag & Drop, Dashboard & Stats | ⏳ |
| Sprint 3 | Templates, Ressenti, Bibliothèque exercices | ⏳ |
| Sprint 4 | Objectifs, Récupération & Alertes | ⏳ |
| Sprint 5 | Intégrations Strava/Garmin, Social | ⏳ |
| Sprint 6 | PWA Mobile, Polish, Production | ⏳ |

---

## 🏃 Quick Start

```bash
# Cloner le repo
git clone https://github.com/ton-user/vertik.git
cd vertik

# Installer les dépendances
pnpm install

# Lancer en dev
pnpm dev
```

Ouvrir [http://localhost:3000](http://localhost:3000) 🎉

---

## 📄 Licence

Projet privé — Tous droits réservés.
