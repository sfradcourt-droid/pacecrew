# PaceCrew 🏃

**L'outil de référence francophone pour préparer ta course comme un athlète pro.**

PaceCrew génère un plan de course complet et personnalisé grâce à l'IA — nutrition minute par minute, prévision de temps, budget complet, recommandations équipement et prévision météo.

---

## 🚀 Live

**Production** → [pacecrew.vercel.app](https://pacecrew.vercel.app)

---

## ✨ Fonctionnalités

- **Analyse GPX** — Upload ton fichier GPX, carte interactive Leaflet avec tracé et marqueurs ravitos
- **Nutrition IA** — Plan de ravitaillement heure par heure (calories, glucides, hydratation)
- **Prévision performance** — 3 scénarios (optimiste / réaliste / conservateur) basés sur ton volume réel
- **Budget complet** — Dossard, transport, logement, nutrition, équipement
- **Recommandations équipement** — Selon ta distance et ton D+
- **Auth magic link** — Connexion sans mot de passe via email
- **Profil coureur** — Niveau, poids, volume hebdo

---

## 🛠 Stack technique

| Technologie | Usage |
|---|---|
| Next.js 14 (App Router) | Framework frontend + backend |
| TypeScript | Typage statique |
| Tailwind CSS | Styling |
| Supabase | Base de données + Auth |
| Anthropic Claude | Génération IA des plans |
| Leaflet | Cartes interactives |
| Vercel | Déploiement |

---

## 📁 Structure du projet

```
pacecrew/
├── app/
│   ├── page.tsx                    # Landing page
│   ├── layout.tsx                  # Layout global
│   ├── actions.ts                  # Server Action waitlist
│   ├── api/
│   │   └── generate-plan/          # API route Anthropic
│   ├── auth/callback/              # Callback magic link
│   ├── login/                      # Page connexion
│   └── dashboard/
│       ├── page.tsx                # Dashboard principal
│       ├── profile/                # Profil coureur
│       └── race/
│           └── new/                # Nouvelle course + GPX
│               └── [id]/
│                   ├── plan/       # Génération plan IA
│                   └── result/     # Dashboard résultat
├── components/
│   ├── WaitlistForm.tsx            # Formulaire liste d'attente
│   ├── AppNav.tsx                  # Navigation app
│   └── RaceMap.tsx                 # Carte Leaflet
├── lib/
│   ├── supabase.ts                 # Client Supabase (client)
│   ├── supabase-server.ts          # Client Supabase (server)
│   ├── supabase-middleware.ts      # Middleware session
│   ├── gpx.ts                     # Parser GPX
│   └── plan-types.ts              # Types TypeScript plan
├── middleware.ts                   # Protection des routes
└── supabase-schema.sql             # Schéma base de données
```

---

## 🗄 Base de données (Supabase)

```sql
-- Liste d'attente
waitlist (id, email, created_at)

-- Profils coureurs
users (id, email, strava_id, weight, level, weekly_km)

-- Courses
races (id, user_id, gpx_data, distance, elevation, descent, date, name, created_at)

-- Plans générés
plans (id, race_id, nutrition_plan, performance_plan, budget_plan, equipment_plan, generated_at)
```

---

## ⚙️ Installation locale

### Prérequis
- Node.js 20+
- Compte Supabase
- Clé API Anthropic

### 1. Clone et installe

```bash
git clone https://github.com/sfradcourt-droid/pacecrew.git
cd pacecrew
npm install
```

### 2. Variables d'environnement

Crée un fichier `.env.local` :

```env
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...
ANTHROPIC_API_KEY=sk-ant-...
```

### 3. Base de données

Dans Supabase → SQL Editor → exécute `supabase-schema.sql`

### 4. Configuration Auth

Dans Supabase → Authentication → URL Configuration → ajoute :
```
http://localhost:3000/auth/callback
```

### 5. Lance le serveur

```bash
npm run dev
```

Ouvre [http://localhost:3000](http://localhost:3000)

---

## 🚀 Déploiement (Vercel)

1. Push sur GitHub
2. Import sur [vercel.com](https://vercel.com)
3. Ajoute les 3 variables d'environnement
4. Deploy
5. Ajoute l'URL Vercel dans Supabase → Authentication → Redirect URLs

---

## 🗺 Roadmap

- [ ] Intégration Strava (import profil automatique)
- [ ] Prévision météo jour J
- [ ] Export PDF du plan
- [ ] Recommandations équipement avec liens affiliés (Tonton Outdoor, iRun)
- [ ] Stripe — plan Pro 9€/mois
- [ ] App mobile

---

## 👤 Auteur

**Simon Fradcourt** — [@sfradcourt-droid](https://github.com/sfradcourt-droid)

---

## 📄 Licence

MIT
