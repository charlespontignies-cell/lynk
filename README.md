# Lynk — Application de messagerie (MVP)

Prototype initial pour une application de messagerie en temps réel, basée sur Next.js + Supabase.

But du dépôt
- Fournir un MVP de chat 1:1 avec authentification Supabase et mise à jour en temps réel.

Stack proposée
- Frontend: Next.js + React
- Backend/Realtime: Supabase (Auth, Postgres, Realtime)
- UI: Tailwind CSS (optionnel)

Fichiers ajoutés par le scaffold initial
- package.json — scripts et dépendances
- .gitignore
- supabase/schema.sql — schéma de base pour users, friendships, conversations, messages
- lib/supabaseClient.ts — initialisation du client Supabase
- pages/_app.tsx, pages/index.tsx — point d'entrée Next.js
- components/Chat.tsx — composant de chat minimal
- styles/globals.css — styles initiaux

Comment démarrer (local)
1. Cloner le repo
2. Installer les dépendances: `npm install`
3. Créer un projet Supabase et définir les variables d'environnement dans un fichier `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=public-anon-key
SUPABASE_SERVICE_ROLE_KEY=service-role-key  # optionnel pour certaines opérations coté serveur
```

4. Appliquer le schéma SQL (via Supabase SQL editor ou psql)
5. Lancer en local: `npm run dev`

Prochaines étapes
- Ajouter une page d'inscription/connexion plus complète
- Gérer la liste d'amis et l'UI des conversations
- Ajouter tests et déploiement

